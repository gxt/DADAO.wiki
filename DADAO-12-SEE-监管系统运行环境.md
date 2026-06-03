# DADAO Supervisor Execution Environment

监管系统运行环境：Supervisor Execution Environment

## 1. 地址空间

虚拟地址空间有效位数为48位

CPU不能直接访问IO地址，需通过CP1进行地址转换后访问

地址翻译规则如下：

```
MMU关闭：phys = VA（identity）（NOTE：仅48位有效）
MMU开启：
  VA[47..42]为index，若cp1_mmu_en的对应位为1，则采用对应的ptbr进行地址转换
  VA[47..42] = 0b000000，为用户态
  VA[47..42] = 0b111111，为系统态
  VA[47..42] = 0b100001，访问UART（IO region）（实际访问方式，无需走页表，直接屏蔽高位，用低位访问IO寄存器即可）
```

## 2. 处理器资源管理（CP0）

CP0 访问指令
- 读：`cprd cp0, cgN, crM, rd`
- 写：`cpwr cp0, cgN, crM, rd`

### 2.1 cg0-cg1：核芯控制部件

| RC | cgN | crM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version       | 0 | 0     | cp0_cg0_version   | 版本号（只读） |
| core status   | 0 | 2     | cp0_status        | 状态寄存器  |
| excp mask     | 0 | 8     | cp0_excp_mask     | 异常掩码，1表示可以触发对应异常，0表示不能触发对应异常 |
| intr mask     | 0 | 9     | cp0_intr_mask     | 异步中断掩码，1表示可以触发对应cg的中断，0表示不能触发对应cg的中断 |
| old intr mask | 0 | 10    | cp0_old_intr_mask | 发生异步中断时，保存intr mask中的值 |
| excp vector   | 0 | 12    | cp0_excp_vec      | 异常入口 |
| excp cause    | 0 | 13    | cp0_excp_cause    | 异常编号/故障原因（硬件写） |
| excp address  | 0 | 14    | cp0_excp_epc      | 发生异常的指令地址 |
| excp auxinfo  | 0 | 15    | cp0_excp_aux      | 发生异常的辅助信息 |
| scratch       | 0 | 60-63 | cp0_cg0_ss0 - cp0_cg0_ss3 | scratch寄存器（软件用） |

NOTE：发生异步中断时，intr mask为全1；

| core status | 名称 | 说明 |
|-----|------|----------|
| [7..0]    | 当前运行模式                 | 0为用户模式，1为监管模式，2为超管模式 |
| [15..8]   | 异常发生前的运行模式          | 0为用户模式，1为监管模式，2为超管模式 |
| [23..16]  | 二次嵌套异常发生前的运行模式  | 0为用户模式，1为监管模式，2为超管模式 |
| [31..24]  | 三次嵌套异常发生前的运行模式  | 0为用户模式，1为监管模式，2为超管模式 |

NOTE：每次异常发生，会向左移8位；每次异常返回，会向右移8位

| excp cause | 名称 | 触发条件 | excp auxinfo |
|--------|------|---------|---------|
| `1 << 0`  | SYSCALL   | 系统调用      | 指令编码 |
| `1 << 1`  | ILLI      | 非法指令      | 指令编码 |
| `1 << 8`  | ITRAP     | 取指页缺失    | 取指地址 |
| `1 << 9`  | NXPERM    | 执行不可执行页 | 取指地址 |
| `1 << 16` | DTRAP     | 数据读写页缺失 | 读写地址 |
| `1 << 17` | NRPERM    | 读不可读页    | 读写地址 |
| `1 << 18` | NWPERM    | 写不可写页    | 读写地址 |
| `1 << 32` | FPEXCP    | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 33` | RASOF     | RAS上溢       | 准备压栈的返回地址 |
| `1 << 34` | RASUF     | RAS下溢       | 全零（无效） |

### 2.2 cg2-cg3：性能计数部件

| RC | cgN | crM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version | 2 | 0 | cp0_cg2_version | 版本号（只读） |
| cycle lo | 2 | 2 | cp0_cycle_lo | 本地周期数低64位，每周期加1 |
| cycle hi | 2 | 3 | cp0_cycle_hi | 本地周期数高64位，每周期加1 |
| perf mask | 2 | 8 | cp0_perf_mask | 计数器异常掩码，1表示可以触发对应异常，0表示不能触发对应异常 |
| perf direction | 2 | 9 | cp0_perf_dir | 0为递减，1为递增；若结果为0，则触发中断 |
| perf vector | 2 | 12 | cp0_perf_vec | 异常入口 |
| perf cause | 2 | 13 | cp0_perf_cause | 异常编号/故障原因（硬件写） |
| perf address | 2 | 14 | cp0_perf_epc | 发生异常的指令地址 |
| perf insn | 2 | 15 | cp0_perf_insn | 发生异常的指令编码 |
| scratch | 2 | 60-63 | cp0_cg2_ss0 - cp0_cg2_ss3 | scratch寄存器（软件用） |
| watchdog | 3 | 0 | cp0_watchdog | 本地看门狗，每周期递减或递增 |
| timer | 3 | 1 | cp0_timer | 本地定时器，每周期递减或递增 |

| perf cause | 名称 | 触发条件 |
|--------|------|---------|
| `1 << 0` | WATCHDOG | 本地看门狗 |
| `1 << 1` | LOCAL TIMER | 本地定时器 |


### 2.3 cg4-cg5：地址转换部件

| RC | cgN | crM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| mmu mask | 4 | 8 | mmu_mask | 0表示disable对应的ptbr；1表示enable对应的ptbr |
| ptbr | 5 | 0-63 | mmu_ptbr[0..63] | 页表基址寄存器 |


## 3. 页表结构

### 3.1 二级页表结构

VA[47..42] -> PTBR index（64个寄存器，每个寄存器8字节）
VA[41..29] -> L1 index（2^13 个页表项，每项8字节）
VA[28..16] -> L2 index（2^13 个页表项，每项8字节）
VA[15..0] -> 页内偏移（普通页大小 64KB）

用户态页表基址： `PTBR[0] & 0xffff_ffff_0000`
系统态页表基址： `PTBR[63] & 0xffff_ffff_0000`

### 3.2 页表条目格式

| 位 | 含义 |
|----|------|
| bit0 | Present（条目有效） |
| bit1 | Superpage（是否是超页，仅L1时有效） |
| bit2 | Dirty（是否被修改过） |
| bit3 | Access（是否被访问过） |
| bit5 | EXEC（可执行） |
| bit6 | WRITE（可写） |
| bit7 | READ（可读） |
| bits[15:8] | 1=小页在内存，0=小页不在内存 |
| bits[47:16] | 页表物理首址高位，64KB对齐 |

普通页大小为2^16大小，分为8个小页，每个小页2^13大小
超页大小为2^29大小，分为8个小页，每个小页2^26大小
在物理页分配时，OS负责预留对应的物理地址空间
在物理页从外存加载时，OS负责具体加载的小页位置和数量

## 4. 外设资源

### 4.1 cg32 - power management

| RC | cgN | crM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version     | 32 | 0  | cp0_cg32_version   | 版本号（只读） |
| control     | 32 | 2  | cp0_cg32_ctrl      | 最低位写1，执行halt/poweroff |
| intr vector | 32 | 12 | cp0_cg32_intr_vec  | 异常入口 |

### 4.2 cg33 - uart

| RC | cgN | crM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version     | 33 | 0  | cp0_cg33_version   | 版本号（只读） |
| status      | 33 | 2  | cp0_cg33_status    | 1表示uart有效，0表示uart无效；最多可支持64个uart |
| intr mask   | 33 | 8  | cp0_cg33_intr_mask | 0表示disable；1表示enable |
| intr vector | 33 | 12 | cp0_cg33_intr_vec  | 中断入口 |
| intr cause  | 33 | 13 | cp0_cg33_cause     | 中断编号（硬件写，对应位的uart发生中断） |

uart寄存器的读写：用cpld/cpst进行寄存器读写：地址如下：

| RB | 内容 | 说明 |
|-----|------|----------|
| VA[47..42] | 33 | cg33 |
| VA[41..16] | 0-63 | uart0-uart63 |
| VA[15..0] | 内部偏移 | uart内部寄存器偏移 |

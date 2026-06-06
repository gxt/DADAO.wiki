# DADAO Supervisor Execution Environment

> [!TIP]
> 与其坐而论道，不如起而行之

- 监管系统运行环境：Supervisor Execution Environment
- `SEE运行环境` 不是一坨实心的意大利面，而是根根分明的意大利面

## 1. 地址空间

- 物理地址空间有效位数为56位，虚拟地址空间有效位数为48位
- CPU不能直接访问IO地址，需通过地址转换后访问

## 2. 处理器资源管理

系统启动时：
- `SEE 上下文` 的值为全1，即超管模式 + ctxg63，该上下文环境具有该核芯所有可用资源的管理权限
- 通过修改 `SEE 上下文` 寄存器的低8位，然后执行escape指令，可以跳转到对应ctxg的epc寄存器所保存的地址，从而实现运行模式和ctxg的切换

发生异常时：
- ctxn0_ctxg0_all_intr_mask的值会被设置为全1，原ctxn0_ctxg0_all_intr_mask的值会被复制到ctxn0_ctxg0_old_intr_mask中
- ctxn0_ctxg0_see_context的值左移8位，新的上下文写入低8位
- 设置对应的cause寄存器、epc寄存器和auxinfo寄存器
- 跳转到对应的vec寄存器的地址

ESCAPE指令
- escape指令会将 `SEE上下文` 改为core status[7:0]，且core status右移8位
- escape指令会将ctxn0_ctxg0_old_intr_mask的值复制到ctxn0_ctxg0_all_intr_mask中

ctxn0 寄存器访问指令：
- 读：`cprd ctxn0, ctxgN, ctxrM, rd`
- 写：`cpwr ctxn0, ctxgN, ctxrM, rd`

### 2.1 ctxn0：核芯控制部件

| RC | ctxgN | ctxrM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| see version   | 0 | 0     | ctxn0_ctxg0_version           | 版本号（只读） |
| see context   | 0 | 4     | ctxn0_ctxg0_see_context       | SEE上下文寄存器，8位一组，最多可嵌套8次    |
| all intr mask | 0 | 6     | ctxn0_ctxg0_all_intr_mask     | 异步中断掩码，0表示可以触发对应ctxg的中断，1表示不能触发对应ctxg的中断；初始值为全1 |
| old intr mask | 0 | 7     | ctxn0_ctxg0_old_intr_mask     | 发生异步中断时，保存原 all intr mask中的值 |
| excp mask     | 0 | 8     | ctxn0_ctxg0_excp_mask         | 异常掩码，0表示可以触发对应异常，1表示不能触发对应异常；初始值为全0 |
| excp vector   | 0 | 12    | ctxn0_ctxg0_excp_vec          | 异常入口 |
| excp cause    | 0 | 13    | ctxn0_ctxg0_excp_cause        | 异常编号/故障原因（硬件写） |
| excp address  | 0 | 14    | ctxn0_ctxg0_excp_epc          | 发生异常的指令地址 |
| excp auxinfo  | 0 | 15    | ctxn0_ctxg0_excp_aux          | 发生异常的辅助信息 |
| scratch       | 0 | 60-63 | ctxn0_ctxg0_ss0 - ctxn0_ctxg0_ss3 | scratch寄存器（软件用） |

NOTE：同步异常如果被屏蔽，意味着引发该异常的指令无法被正确执行，其实际行为类似于no-op，软件逻辑将无法预测，需慎重使用

#### see context

SEE上下文寄存器，8位一组，最多可嵌套8次，每8位的定义如下：

| see context | 名称 | 说明 |
|-----|------|----------|
| [7..6]    | 运行模式                     | 0b00为用户模式，0b10为监管模式，0b11为超管模式 |
| [5..0]    | ctxg号                        | 6位ctxgN |

- 发生异常时，SEE上下文寄存器左移8位，新的运行模式和ctxgN号会设置到低8位中
  - 如为系统调用，则为0b10000000
  - 如为定时器中断，则为0b10000010（定时器触发的ctxgN为2）
- 退出异常时，需执行escape指令，根据SEE上下文寄存器中的低8位，修改运行模式，且进行跳转：
  - escape指令实际返回地址示例：
    - `escape ctxn0, ctxgN, 0`：返回到ctxgN的epc地址（同步异常通常需要重新执行触发异常的指令）
    - `escape ctxn0, ctxgN, 4`：返回到ctxgN的epc+4地址（异步中断通常返回到intr_epc的下一条指令）

| [15..8]   | 异常发生前的运行模式和ctxg号    | [15..14]为运行模式，[13..8]为ctxgN |
| ...       | 可嵌套8次                    | 高两位为运行模式，低六位为ctxgN |

#### excp cause

| excp cause | 名称 | 触发条件 | excp auxinfo |
|--------|------|---------|---------|
| `1 << 0`  | SYSCALL   | 系统调用      | 指令编码 |
| `1 << 1`  | ILLI      | 非法指令      | 指令编码 |
| `1 << 2`  | UNDI      | 未定义指令    | 指令编码 |
| `1 << 8`  | IMEM      | 取指访问错误  | 取指地址 |
| `1 << 16` | DMEM      | 数据访问错误  | 读写地址 |
| `1 << 32` | FPEXCP    | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 33` | RASOF     | RAS上溢       | 准备压栈的返回地址 |
| `1 << 34` | RASUF     | RAS下溢       | 全零（无效） |

- 非法指令是指指令编码正确，但因权限等问题导致无法正常执行，如用户模式下执行ESCAPE指令会触发该同步异常
- 未定义指令是指指令编码未定义，因此，译码阶段会触发该同步异常

### 2.2 ctxg2-ctxg3：性能计数部件

| RC | ctxgN | ctxrM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version         | 2 | 0     | ctxn0_ctxg2_version     | 版本号（只读） |
| cycle lo        | 2 | 2     | ctxn0_ctxg2_cycle_lo    | 本地周期数低64位，每周期加1 |
| cycle hi        | 2 | 3     | ctxn0_ctxg2_cycle_hi    | 本地周期数高64位，每周期加1 |
| perf mask       | 2 | 8     | ctxn0_ctxg2_perf_mask   | 计数器异常掩码，0表示可以触发对应异常，1表示不能触发对应异常 |
| perf direction  | 2 | 9     | ctxn0_ctxg2_perf_dir    | 0为递减，1为递增；若结果为0，则触发异步中断 |
| perf vector     | 2 | 12    | ctxn0_ctxg2_perf_vec    | 异常入口 |
| perf cause      | 2 | 13    | ctxn0_ctxg2_perf_cause  | 异常编号/故障原因（硬件写） |
| perf address    | 2 | 14    | ctxn0_ctxg2_perf_epc    | 发生异常的指令地址 |
| scratch         | 2 | 60-63 | ctxn0_ctxg2_ss0 - ctxn0_ctxg2_ss3 | scratch寄存器（软件用） |
| watchdog        | 3 | 0     | ctxn0_ctxg3_watchdog    | 本地看门狗，每周期递减或递增 |
| timer           | 3 | 1     | ctxn0_ctxg3_timer       | 本地定时器，每周期递减或递增 |

| perf cause | 名称 | 触发条件 |
|--------|------|---------|
| `1 << 0` | WATCHDOG     | 本地看门狗 |
| `1 << 1` | LOCAL TIMER  | 本地定时器 |


### 2.3 ctxg4-ctxg5：地址转换部件

| RC | ctxgN | ctxrM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| mmu enable        | 4 | 3     | ctxn0_ctxg4_mmu_enable            | 0表示disable对应的ptbr；1表示enable对应的ptbr；初始值为全0 |
| tlb enable        | 4 | 4     | ctxn0_ctxg4_tlb_enable            | 0表示对应的ptbr没有tlb，1表示对应的ptbr有tlb（由硬件设置初始值） |
| cache enable      | 4 | 5     | ctxn0_ctxg4_cache_enable          | 0表示对应的ptbr访问memory不需要经过cache，1表示对应的ptbr访问需要经过cache |
| page range begin  | 4 | 6     | ctxn0_ctxg4_mmu_page_range_begin  | 页面区域起始地址，有效地址：VA[41..16] |
| page range end    | 4 | 7     | ctxn0_ctxg4_mmu_page_range_end    | 页面区域结束地址，有效地址：VA[41..16] |
| excp mask         | 4 | 8     | ctxn0_ctxg4_excp_mask             | 异常掩码，0表示可以触发对应异常，1表示不能触发对应异常；初始值为全0 |
| excp vector       | 4 | 12    | ctxn0_ctxg4_excp_vec              | 异常入口 |
| excp cause        | 4 | 13    | ctxn0_ctxg4_excp_cause            | 异常编号/故障原因（硬件写） |
| excp address      | 4 | 14    | ctxn0_ctxg4_excp_epc              | 发生异常的指令地址 |
| excp auxinfo      | 4 | 15    | ctxn0_ctxg4_excp_aux              | 发生异常的辅助信息 |
| scratch           | 4 | 60-63 | ctxn0_ctxg4_ss0 - ctxn0_ctxg4_ss3     | scratch寄存器（软件用） |
| ptbr              | 5 | 0-63  | ctxn0_ctxg5_ptbr[0-63]            | 页表基址寄存器，[55..16] 存放页表物理首址高位，64KB对齐 |

| excp cause | 名称 | 触发条件 | excp auxinfo |
|--------|------|---------|---------|
| `1 << 8`  | ITRAP     | 取指页缺失    | 取指地址 |
| `1 << 9`  | NXPERM    | 执行不可执行页 | 取指地址 |
| `1 << 16` | DTRAP     | 数据读写页缺失 | 读写地址 |
| `1 << 17` | NRPERM    | 读不可读页    | 读写地址 |
| `1 << 18` | NWPERM    | 写不可写页    | 读写地址 |

cpco指令示例：`cpco-crii`
- `cpco ctxn0, ctxg5, (ptbr_num << 6) | 6`
- `cpco ctxn0, ctxg4, (ptbr_num << 6) | 6`

| ctxgN | iii[17..12] | iii[11..0] | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| 4   | ptbr[0-63]  | 6  | invalid 对应ptbr的page range，即 ctxg4-ctxr6 至 ctxg4-ctxr7   |
| 5   | ptbr[0-63]  | 6  | invalid 对应ptbr的所有tlb                             |


## 3. 页表结构

### 3.1 二级页表结构

VA[47..42] -> PTBR index（64个寄存器，每个寄存器8字节）
VA[41..29] -> L1 index（2^13 个页表项，每项8字节）
VA[28..16] -> L2 index（2^13 个页表项，每项8字节）
VA[15..0] -> 页内偏移（普通页大小 64KB）

- 建议用户模式页表基址采用PTBR[ 0]
- 建议监管模式页表基址采用PTBR[32]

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
| bits[55:16] | 页表物理首址高位，64KB对齐 |
| bits[63:56] | 1=小页在内存，0=小页不在内存 |

普通页大小为2^16大小，分为8个小页，每个小页2^13大小
超页大小为2^29大小，分为8个小页，每个小页2^26大小
在物理页分配时，OS负责预留对应的物理地址空间
在物理页从外存加载时，OS负责具体加载的小页位置和数量

## 4. 外设资源

### 4.1 ctxg32 - power management

| RC | ctxgN | ctxrM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version           | 32 | 0      | ctxn0_ctxg32_version            | 版本号（只读） |
| control           | 32 | 2      | ctxn0_ctxg32_ctrl               | 最低位写1，执行halt/poweroff |
| intr mask         | 33 | 8      | ctxn0_ctxg32_intr_mask          | 0表示可以触发中断，1表示不能触发中断 |
| intr vector       | 32 | 12     | ctxn0_ctxg32_intr_vec           | 异常入口 |
| intr cause        | 32 | 13     | ctxn0_ctxg32_intr_cause         | 异常编号/故障原因（硬件写） |
| intr address      | 32 | 14     | ctxn0_ctxg32_intr_epc           | 发生异常的指令地址 |
| scratch           | 32 | 60-63  | ctxn0_ctxg32_ss0 - ctxn0_ctxg32_ss3 | scratch寄存器（软件用） |

### 4.2 ctxg33 - uart

| RC | ctxgN | ctxrM | DADAO 内部名 | 说明 |
|-----|------|----------|-------------|------|
| version           | 33 | 0      | ctxn0_ctxg33_version            | 版本号（只读） |
| status            | 33 | 3      | ctxn0_ctxg33_status             | 1表示uart有效，0表示uart无效；最多可支持4个uart（由硬件设置） |
| intr mask         | 33 | 8      | ctxn0_ctxg33_intr_mask          | 0表示可以触发对应uart的中断，1表示不能触发对应uart的中断 |
| intr vector       | 33 | 12     | ctxn0_ctxg33_intr_vec           | 中断入口 |
| intr cause        | 33 | 13     | ctxn0_ctxg33_intr_cause         | 中断编号（硬件写，对应位的uart发生中断） |
| intr address      | 33 | 14     | ctxn0_ctxg33_intr_epc           | 发生异常的指令地址 |
| scratch           | 33 | 28-31  | ctxn0_ctxg33_ss0 - ctxn0_ctxg33_ss3 | scratch寄存器（软件用） |
| uart0 regs        | 33 | 32-39  | ctxn0_ctxg33_uart0_r0 - ctxn0_ctxg33_uart0_r7 | uart0寄存器（参照硬件协议） |
| uart1 regs        | 33 | 40-47  | ctxn0_ctxg33_uart1_r0 - ctxn0_ctxg33_uart1_r7 | uart0寄存器（参照硬件协议） |
| uart2 regs        | 33 | 48-55  | ctxn0_ctxg33_uart2_r0 - ctxn0_ctxg33_uart2_r7 | uart0寄存器（参照硬件协议） |
| uart3 regs        | 33 | 56-63  | ctxn0_ctxg33_uart3_r0 - ctxn0_ctxg33_uart3_r7 | uart0寄存器（参照硬件协议） |

uart寄存器的读写：用cprd/cpwr进行寄存器读写

## 5. 超管模式

### ctxg63 - hypervisor monitor

TODO

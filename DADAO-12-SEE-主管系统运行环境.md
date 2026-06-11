# DADAO Supervisor Execution Environment（SEE）

本文档定义DADAO主管系统运行环境（Supervisor Execution Environment, SEE）的体系结构规范，涵盖地址空间组织、处理器资源管理、上下文环境设计、外设资源抽象及运行模式定义等内容。

## 1. 地址空间

物理地址空间有效位数为56位，虚拟地址空间有效位数为48位。CPU无法直接访问IO地址空间，所有IO访问需经由地址转换单元进行间接访问。

### 1.1 二级页表结构

VA[47..42] -> PTBR index（64个寄存器，每个寄存器8字节，存放一级页表的物理页号）
VA[41..29] -> L1 index（2^13 个页表项，每项8字节，存放二级页表的物理页号）
VA[28..16] -> L2 index（2^13 个页表项，每项8字节，存放所分配物理页的物理页号）
VA[15..0] -> 页内偏移（普通页大小 64KB）

### 1.2 页表条目格式

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[63:56] | 小页在内存标记 | PF     | 0不在内存，1在内存         |
| bits[55:16] | 页表物理首址  | PPN    | 64KB对齐             |
| bit7        | READ        | R      | 0不可读，1可读           |
| bit6        | WRITE       | W      | 0不可写，1可写           |
| bit5        | EXEC        | X      | 0不可执行，1可执行         |
| bit3        | Access      | A      | 0未被访问，1有访问         |
| bit2        | Dirty       | D      | 0未被修改，1有修改         |
| bit1        | Superpage   | S      | 0不是超页，1是超页（仅L1时有效） |
| bit0        | Present     | P      | 0无效，1有效            |

普通页大小为2^16字节（64 KiB），划分为8个小页（PF, Page Fragment），每个小页大小为2^13字节（8 KiB）。超页大小为2^29字节（512 MiB），划分为8个小页，每个小页大小为2^26字节（64 MiB）。PF字段的每一位对应一个小页是否在内存中。物理页分配由操作系统负责预留对应的物理地址空间；物理页从外存加载时，由操作系统决定具体加载的小页位置与数量。

## 2. 上下文环境与运行模式

运行模式有以下四种，用两位编码：

| 编码     | 模式     | 英文缩写 | 权限     | 说明         |
| ------ | ------ | ------ | ------ | ------     |
| 0b00   | 用户模式   | U-mode | 用户态    | 普通应用程序运行模式 |
| 0b01   | 沙盒模式   | B-mode | 用户态    | 受限应用程序运行模式 |
| 0b10   | 主管模式   | S-mode | 特权态    | 主管系统运行模式   |
| 0b11   | 超管模式   | H-mode | 特权态    | 超管系统运行模式   |

处理器资源划分为64个上下文环境，外设资源及IO空间亦通过上下文环境进行统一管理。

| ctx | 名称 | 说明 |
|-----|------|------|
| ctx0 | user monitor | 用户监控器，处理用户模式（U-mode）下发生的同步异常和系统调用 |
| ctx1 | sandbox monitor | 沙盒监控器，处理沙盒模式（B-mode）下受限程序的同步异常 |
| ctx2 | supervisor monitor | 主管监控器，处理主管模式（S-mode）下的同步异常 |
| ctx3 | hypervisor monitor | 超管监控器，处理超管模式（H-mode）下的同步异常 |
| ctx4 | address translation | 地址转换部件，管理页表和TLB |
| ctx16 | performance counter | 性能计数器，提供本地周期/指令计数、看门狗和定时器 |
| ctx62 | uart | 串口控制器，最多支持32个UART |
| ctx63 | power management | 电源管理，支持halt/poweroff |

## 3. 共有寄存器设计规范

cg0-cg7 为共有寄存器设计，不同的上下文环境设计规范相同。`X-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享此类寄存器。

### U-mode 寄存器

每个上下文环境中针对用户模式（U-mode）有以下5个寄存器（cg=0）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 0 | 1 | U-mode global ctx mask | ctxN_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 0 | 8 | U-mode switch run mode | ctxN_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，切换为该运行模式，缺省值为S-mode |
| 0 | 9 | U-mode switch ctx mask | ctxN_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 0 | 10 | U-mode excp vector | ctxN_u_mode_excp_vector | 从U-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 0 | 11 | U-mode excp cause mask | ctxN_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`U-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

为支持用户程序通过系统调用陷入操作系统内核，硬件应至少支持 `ctx0_u_mode_*` 这一组寄存器或 `ctx2_u_mode_*` 这一组寄存器。

### B-mode 寄存器

每个上下文环境中针对沙盒模式（B-mode）有以下5个寄存器（cg=1）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 1 | 1 | B-mode global ctx mask | ctxN_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 1 | 8 | B-mode switch run mode | ctxN_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，切换为该运行模式，缺省值为S-mode |
| 1 | 9 | B-mode switch ctx mask | ctxN_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 1 | 10 | B-mode excp vector | ctxN_b_mode_excp_vector | 从B-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 1 | 11 | B-mode excp cause mask | ctxN_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`B-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### S-mode 寄存器

每个上下文环境中针对主管模式（S-mode）有以下5个寄存器（cg=2）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 2 | 1 | S-mode global ctx mask | ctxN_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 2 | 8 | S-mode switch run mode | ctxN_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，切换为该运行模式，缺省值为S-mode |
| 2 | 9 | S-mode switch ctx mask | ctxN_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 2 | 10 | S-mode excp vector | ctxN_s_mode_excp_vector | 从S-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 2 | 11 | S-mode excp cause mask | ctxN_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`S-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### H-mode 寄存器

每个上下文环境中针对超管模式（H-mode）有以下5个寄存器（cg=3）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 3 | 1 | H-mode global ctx mask | ctxN_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 8 | H-mode switch run mode | ctxN_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，切换为该运行模式，缺省值为H-mode |
| 3 | 9 | H-mode switch ctx mask | ctxN_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 10 | H-mode excp vector | ctxN_h_mode_excp_vector | 从H-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 3 | 11 | H-mode excp cause mask | ctxN_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`H-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### 上下文环境配置寄存器

每个上下文环境都有以下3个通用寄存器（cg=4）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 4 | 0 | ctx id | ctxN_id | 上下文环境标识符 |
| 4 | 1 | ctx version | ctxN_version | 版本号 |
| 4 | 6 | ctx scratch regs num | ctxN_scratch_regs_num | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个 |

### 异常现场寄存器

每个上下文环境都有以下5个异常寄存器（cg=5）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 5 | 0 | excp prev run mode | ctxN_excp_prev_run_mode | 陷入该上下文环境前的运行模式 |
| 5 | 1 | excp prev ctx mask | ctxN_excp_prev_ctx_mask | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发 |
| 5 | 2 | excp cause id | ctxN_excp_cause_id | 异常编号/故障原因（硬件写） |
| 5 | 3 | excp cause ip | ctxN_excp_cause_ip | 异常发生前的指令指针 |
| 5 | 4 | excp cause info | ctxN_excp_cause_info | 发生异常的辅助信息 |

### 暂存寄存器

每个上下文环境都有以下暂存寄存器（cg=6）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 6 | 0-63 | scratch regs | ctxN_scratch_regs[0..63] | 暂存寄存器（软件用） |

## 4. 专有寄存器设计规范

cg8-cg63 为专有寄存器设计，不同的上下文环境设计规范不同。此外，不同上下文的异常编号不同，也在这部分分别说明。

### ctx0 - user monitor

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info                |
| --------   | ------  | --------- | ---------                   |
| `1 << 0`   | SYSCALL | 系统调用      | 指令编码                        |
| `1 << 1`   | ILLI    | 非法指令      | 指令编码                        |
| `1 << 2`   | UNDI    | 未定义指令     | 指令编码                        |
| `1 << 3`   | FPEXCP  | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 4`   | RASOF   | RAS上溢     | 准备压栈的返回地址                   |
| `1 << 5`   | RASUF   | RAS下溢     | 全零（无效）                      |

### ctx2 - supervisor monitor

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info                |
| --------   | ------  | --------- | ---------                   |
| `1 << 0`   | SYSCALL | 系统调用      | 指令编码                        |
| `1 << 1`   | ILLI    | 非法指令      | 指令编码                        |
| `1 << 2`   | UNDI    | 未定义指令     | 指令编码                        |
| `1 << 3`   | FPEXCP  | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 4`   | RASOF   | RAS上溢     | 准备压栈的返回地址                   |
| `1 << 5`   | RASUF   | RAS下溢     | 全零（无效）                      |

### ctx4 - address translation

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 1 | ptbr enable | ctx4_ptbr_enable | 0表示disable对应的ptbr；1表示enable对应的ptbr；初始值为全0 |
| 8 | 2 | tlb enable | ctx4_tlb_enable | 0表示对应的ptbr没有tlb，1表示对应的ptbr有tlb（由硬件设置初始值） |
| 8 | 3 | cache enable | ctx4_cache_enable | 0表示对应的ptbr访问memory不需要经过cache，1表示对应的ptbr访问需要经过cache |
| 8 | 4 | page range begin | ctx4_page_range_begin | 页面区域起始地址，有效地址：VA[41..16] |
| 8 | 5 | page range end | ctx4_page_range_end | 页面区域结束地址，有效地址：VA[41..16] |
| 9 | 0-63 | ptbr regs | ctx4_ptbr_regs[0..63] | 页表基址寄存器 |

**异常原因表**

| excp cause | 名称     | 触发条件      | excp cause info |
| --------   | ------ | --------- | ---------    |
| `1 << 8`   | ITRAP  | 取指页缺失     | 取指地址         |
| `1 << 9`   | NXPERM | 执行不可执行页   | 取指地址         |
| `1 << 16`  | DTRAP  | 数据读写页缺失   | 读写地址         |
| `1 << 17`  | NRPERM | 读不可读页     | 读写地址         |
| `1 << 18`  | NWPERM | 写不可写页     | 读写地址         |
 
### ctx16 - performance counter

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | intr pending | ctx16_intr_pending | 记录待处理的异步中断源，0表示无需处理，1表示待处理，缺省值为0 |
| 8 | 2 | cycle lo | ctx16_cycle_lo | 本地周期数低64位，每周期加1 |
| 8 | 3 | cycle hi | ctx16_cycle_hi | 本地周期数高64位，每周期加1 |
| 8 | 4 | insn lo | ctx16_insn_lo | 取指令计数低64位，每执行一条指令加1 |
| 8 | 5 | insn hi | ctx16_insn_hi | 取指令计数高64位，每执行一条指令加1 |
| 9 | 1 | watchdog mask | ctx16_watchdog_mask | 看门狗掩码，0表示可以触发对应看门狗异常，1表示不能触发对应看门狗异常 |
| 9 | 2 | watchdog direction | ctx16_watchdog_dir | 0为递减，1为递增；若结果为0，则触发中断 |
| 9 | 8-15 | watchdog counters | ctx16_watchdog_regs[0..7] | 本地看门狗计数器，每周期递减或递增 |
| 10 | 1 | timer mask | ctx16_timer_mask | 定时器掩码，0表示可以触发对应定时器异常，1表示不能触发对应定时器异常 |
| 10 | 2 | timer direction | ctx16_timer_dir | 0为递减，1为递增；若结果为0，则触发中断 |
| 10 | 8-15 | timer counters | ctx16_timer_regs[0..7] | 本地定时器计数器，每周期递减或递增 |

**异常原因表**

| excp cause | 名称          | 触发条件      |
| --------   | ------      | --------- |
| `1 << 9`   | WATCHDOG    | 本地看门狗     |
| `1 << 10`  | TIMER       | 本地定时器     |

### ctx62 - uart

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | intr pending | ctx62_intr_pending | 记录待处理的异步中断源，0表示无需处理，1表示待处理，缺省值为0 |
| 8 | 1 | uart status | ctx62_uart_status | bit[i]=1表示对应uart有效，bit[i]=0表示对应uart无效；最多可支持32个uart（由硬件设置） |
| 32 | 0-63 | uart0 regs | ctx62_uart0_regs[0..63] | uart0寄存器（参照硬件协议），其读写操作可通过 `ctx2rd`/`ctx2rc` 指令完成，若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号 |
| 33 | 0-63 | uart1 regs | ctx62_uart1_regs[0..63] | uart1寄存器（参照硬件协议），其读写操作可通过 `ctx2rd`/`ctx2rc` 指令完成，若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号 |
| 34 | 0-63 | uart2 regs | ctx62_uart2_regs[0..63] | uart2寄存器（参照硬件协议），其读写操作可通过 `ctx2rd`/`ctx2rc` 指令完成，若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号 |
| .. | ... | ... | ... | ... |
| 63 | 0-63 | uart31 regs | ctx62_uart31_regs[0..63] | uart31寄存器（参照硬件协议），其读写操作可通过 `ctx2rd`/`ctx2rc` 指令完成，若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号 |

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info |
| --------   | ------  | --------- | ---------       |
| `1 << 32`  | UART0   | UART0中断    |                  |
| `1 << 33`  | UART1   | UART1中断    |                  |
| `1 << 34`  | UART2   | UART2中断    |                  |
| ...        | ...     | ...        |                  |
| `1 << 63`  | UART31  | UART31中断   |                  |

### ctx63 - power management

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | intr pending | ctx63_intr_pending | 记录待处理的异步中断源，0表示无需处理，1表示待处理，缺省值为0 |
| 8 | 1 | power control | ctx63_power_ctrl | 最低位写1，执行halt/poweroff |

**异常原因表**

| excp cause | 名称          | 触发条件      |
| --------   | ------      | --------- |
| `1 << 0`   | POWEROFF    | 硬件关机      |
| `1 << 1`   | HARD RESET  | 硬件重启      |
| `1 << 2`   | SOFT RESET  | 软件重启      |

## 5. 异常进入与异常退出

X-mode（任意运行模式）下发生异常时，硬件自动执行以下操作序列：

1. **判断上下文环境**：
   - 执行触发的同步异常：根据发生异常前的运行模式（U-mode/B-mode/S-mode/H-mode）分别判断进入 ctx0/ctx1/ctx2/ctx3 上下文环境
   - 访存触发的同步异常：判断应进入 ctx4 上下文环境
   - 异步中断：根据中断源判断进入对应的上下文环境
2. **判断异常原因**：是否进入对应的上下文环境，需要判断对应上下文环境中的 `ctxN_x_mode_excp_cause_mask` 是否屏蔽了触发异常的异常原因
    - 如果异常原因被屏蔽，则忽略此次异常
    - 同步异常若被屏蔽，则引发该异常的指令无法被正确执行，其行为等价于空操作（no-op），将导致软件逻辑不可预测，需审慎配置异常掩码
    - 异步中断若被屏蔽，则处于待处理状态（pending），并记录到 `ctxN_intr_pending` 寄存器中
3. **保存现场**：`ctxN_excp_prev_run_mode` 记录异常前的运行模式，`ctxN_excp_prev_ctx_mask` 保存异常前的上下文环境掩码
4. **模式切换**：将运行模式和上下文环境掩码改为 `ctxN_x_mode_switch_run_mode` 和 `ctxN_x_mode_switch_ctx_mask` 寄存器的值
5. **保存异常信息**：
    - `ctxN_excp_cause_ip`：发生异常的指令地址（同步异常为触发异常的指令地址，异步中断为下一条指令地址）
    - `ctxN_excp_cause_id`：异常编号
    - `ctxN_excp_cause_info`：异常辅助信息
6. **跳转至异常向量**：跳转到 `ctxN_x_mode_excp_vector` 寄存器指示的异常处理程序地址

异常退出时，通过 `escape` 指令完成以下操作。`escape` 指令编码中指定了上下文环境编号 `ctxN`：

1. **恢复上下文环境掩码**：根据 `ctxN_excp_prev_ctx_mask` 寄存器的值恢复上下文环境掩码
2. **恢复运行模式**：依据 `ctxN_excp_prev_run_mode` 还原为异常发生前的运行模式
3. **计算返回地址**：根据 `ctxN_excp_cause_ip` 寄存器的地址和 `escape` 指令的 `imms18` 作为偏移值，计算出返回地址
4. **跳转返回**：跳转到计算出的返回地址继续执行

## 6. 代码示例

### 示例：系统启动（超管模式至主管模式切换）

系统启动后，运行模式是超管模式。超管系统在完成资源分配后，可以利用ctx3的上下文环境进行模式切换。

```simrisc
; 将S-mode值（2）加载到rd2
setrd   rd2, 2
; 设置ctx3的excp_prev_run_mode为S-mode
ctx2rc  ctx3_excp_prev_run_mode, rd2

; 设置excp_prev_ctx_mask为全1（不允许任何上下文发生异常）
setrd   rd2, -1
ctx2rc  ctx3_excp_prev_ctx_mask, rd2

; 将主管模式入口地址加载到rd2，因尚未开启ptbr，应为物理地址
setrd   rd2, target_addr
; 设置ctx3的excp_cause_ip为主管模式入口地址
ctx2rc  ctx3_excp_cause_ip, rd2

; 执行 escape 跳转到主管模式入口地址，并切换到主管模式，同时，不允许任何上下文环境发生异常
escape  ctx3, 0
```

### 示例：主管系统异常向量

根据 `X-mode global ctx mask` 值，不同上下文环境应具有多个异常向量入口；发生异常，进入异常向量入口后，再根据 `ctxN_excp_cause_id` 寄存器中的异常原因，选择对应的处理函数进行处理。

```simrisc
; ===== 系统初始化 =====
os_init:
    ; 设置ctx0的U-mode异常向量（从U-mode陷入时跳转到ctx0_u_mode_excp_handler）
    setrd   rd2, ctx0_u_mode_excp_handler
    ctx2rc  ctx0_u_mode_excp_vector, rd2

    ; 设置ctx16的U-mode和S-mode异常向量
    setrd   rd2, ctx16_u_mode_excp_handler
    ctx2rc  ctx16_u_mode_excp_vector, rd2
    setrd   rd2, ctx16_s_mode_excp_handler
    ctx2rc  ctx16_s_mode_excp_vector, rd2

    ; 设置ctx62的U-mode和S-mode异常向量
    setrd   rd2, ctx62_u_mode_excp_handler
    ctx2rc  ctx62_u_mode_excp_vector, rd2
    setrd   rd2, ctx62_s_mode_excp_handler
    ctx2rc  ctx62_s_mode_excp_vector, rd2

    ; 开启各上下文的全局异常掩码，允许U-mode和S-mode异常
    setrd   rd2, 1
    ctx2rc  ctx0_u_mode_global_ctx_mask, rd2
    ctx2rc  ctx16_u_mode_global_ctx_mask, rd2
    ctx2rc  ctx16_s_mode_global_ctx_mask, rd2
    ctx2rc  ctx62_u_mode_global_ctx_mask, rd2
    ctx2rc  ctx62_s_mode_global_ctx_mask, rd2

; ===== ctx0异常向量入口（U-mode） =====
ctx0_u_mode_excp_handler:
    ; 读取异常原因
    ctx2rd  ctx0_excp_cause_id, rd_cause

    ; 判断异常类型并分发
    beq     rd_cause, 1, syscall_handler    ; SYSCALL
    beq     rd_cause, 2, illi_handler        ; ILLI
    beq     rd_cause, 4, fpexcp_handler      ; FPEXCP
    ; 默认：未处理异常
    escape  ctx0, 0

; ===== ctx16异常向量入口（U-mode） =====
ctx16_u_mode_excp_handler:
    ctx2rd  ctx16_excp_cause_id, rd_cause
    beq     rd_cause, 9, watchdog_handler    ; WATCHDOG
    beq     rd_cause, 10, timer_handler       ; LOCAL TIMER
    escape  ctx16, 0

; ===== ctx16异常向量入口（S-mode） =====
ctx16_s_mode_excp_handler:
    ctx2rd  ctx16_excp_cause_id, rd_cause
    beq     rd_cause, 9, watchdog_handler    ; WATCHDOG
    beq     rd_cause, 10, timer_handler       ; LOCAL TIMER
    escape  ctx16, 0

; ===== ctx62异常向量入口（U-mode） =====
ctx62_u_mode_excp_handler:
    ctx2rd  ctx62_excp_cause_id, rd_cause
    ; UART中断根据中断源分发
    ; bit 32-63 对应 UART0-UART31
    escape  ctx62, 0

; ===== ctx62异常向量入口（S-mode） =====
ctx62_s_mode_excp_handler:
    ctx2rd  ctx62_excp_cause_id, rd_cause
    ; UART中断根据中断源分发
    ; bit 32-63 对应 UART0-UART31
    escape  ctx62, 0

; ===== 异常处理函数 =====
syscall_handler:
    ctx2rd  ctx0_excp_cause_ip, rd_return_addr      ; 读取返回地址
    ; ... 处理系统调用 ...
    escape  ctx0, 0

illi_handler:
    ; 处理非法指令异常
    escape  ctx0, 0

fpexcp_handler:
    ; 处理浮点异常
    escape  ctx0, 0

watchdog_handler:
    ; 处理看门狗中断
    escape  ctx16, 0

timer_handler:
    ; 处理定时器中断
    escape  ctx16, 0
```

### 示例：MMU初始化

MMU的启用需配置地址转换部件（ctx4）的相关寄存器，包括页表基址寄存器、页范围寄存器及MMU使能寄存器：

```simrisc
; 设置页表基址（PTBR）
ctx2rc  ctx4_ptbr_regs[ptbr_num], rd_ptbr_addr

; 设置页范围
ctx2rc  ctx4_page_range_begin, rd_range_begin
ctx2rc  ctx4_page_range_end, rd_range_end

; 使能MMU（设置ptbr enable寄存器为1）
ctx2rc  ctx4_ptbr_enable, rd_enable
```

### 示例：TLB无效化

通过 `ctx2rc` 指令向地址转换部件写入特定控制值可实现TLB无效化：

```simrisc
; 使指定ptbr的所有TLB无效
ctx2rc  ctx4_ptbr_regs[ptbr_num], rd_zero
```

### 示例：进程上下文切换

保存当前进程的寄存器状态，加载新进程的上下文：

```simrisc
; 保存当前进程的暂存寄存器
ctx2rd  ctx0_scratch_regs[0], rd_proc_state_0
ctx2rd  ctx0_scratch_regs[1], rd_proc_state_1
; ... 保存更多寄存器 ...

; 保存当前进程的PTBR
ctx2rd  ctx4_ptbr_regs[ptbr_num], rd_old_ptbr

; 加载新进程的PTBR
ctx2rc  ctx4_ptbr_regs[ptbr_num], rd_new_ptbr

; 恢复新进程的暂存寄存器
ctx2rc  ctx0_scratch_regs[0], rd_new_state_0
ctx2rc  ctx0_scratch_regs[1], rd_new_state_1
; ... 恢复更多寄存器 ...

; 返回到新进程
escape  ctx0, 0
```

### 示例：定时器配置

通过配置ctx16（性能计数部件）的相关寄存器实现定时器功能：

```simrisc
; 设置定时器计数方向为递减
ctx2rc  ctx16_timer_dir, rd_dir

; 设置定时器初始值
ctx2rc  ctx16_timer_regs, rd_timer0

; 使能定时器对应的excp cause mask（从S-mode陷入时使用）
ctx2rc  ctx16_s_mode_excp_cause_mask, rd_timer_mask
```

### 示例：电源管理

通过配置ctx63的power control寄存器实现系统电源管理：

```simrisc
; 执行halt，暂停当前hart
ctx2rc  ctx63_power_ctrl, rd_halt

; 执行poweroff，关闭系统
ctx2rc  ctx63_power_ctrl, rd_poweroff
```

### 示例：U-mode异常进入与退出

用户模式（U-mode）下发生异常时，硬件自动执行以下操作序列：

1. **保存现场**：`excp_prev_run_mode` 记录当前运行模式（U-mode），`excp_prev_ctx_mask` 保存当前上下文环境掩码
2. **模式切换**：查询 `U-mode switch run mode` 寄存器切换为目标运行模式（缺省为S-mode），查询 `U-mode switch ctx mask` 确定目标上下文掩码
3. **保存异常信息**：`excp_cause_ip` 记录发生异常的指令地址，`excp_cause_id` 记录异常编号，`excp_cause_info` 保存辅助信息
4. **更新异常掩码**：将 `U-mode excp cause mask` 更新为对应的 `switch ctx mask` 值
5. **跳转至异常向量**：根据 `U-mode excp vector` 寄存器指示的地址跳转到异常处理程序

异常退出时，通过 `escape` 指令返回用户模式：

```simrisc
escape  ctx0, 0     ; 返回到U-mode，重新执行触发指令（同步异常）
escape  ctx0, 4     ; 返回到U-mode，继续执行下一条（异步中断）
```

### 示例：系统调用发起

用户程序通过 `trap` 指令向操作系统请求服务：

```simrisc
; 发起系统调用
trap    ctx0, syscall_num   ; syscall_num为系统调用编号
; 返回后继续执行
```

注意：`trap` 指令在用户模式下 `ctxN` 必须为 `ctx0`，否则触发非法指令异常。

### 示例：系统调用封装

将系统调用封装为库函数，方便应用程序调用：

```simrisc
; 系统调用封装：read(fd, buf, count)
; rd2 = fd, rd3 = buf, rd4 = count
sys_read:
    ; 设置系统调用参数
    ctx2rc  ctx0_scratch_regs[0], rd2     ; 保存fd
    ctx2rc  ctx0_scratch_regs[1], rd3     ; 保存buf
    ctx2rc  ctx0_scratch_regs[2], rd4     ; 保存count
    ; 发起系统调用，syscall编号为1
    trap    ctx0, 1
    ; 从scratch_regs[3]获取返回值
    ctx2rd  ctx0_scratch_regs[3], rd_return
    ret

; 系统调用封装：write(fd, buf, count)
sys_write:
    ctx2rc  ctx0_scratch_regs[0], rd2
    ctx2rc  ctx0_scratch_regs[1], rd3
    ctx2rc  ctx0_scratch_regs[2], rd4
    trap    ctx0, 2
    ctx2rd  ctx0_scratch_regs[3], rd_return
    ret
```

### 示例：沙盒模式程序

沙盒模式（B-mode）下运行受限应用程序，资源访问受限：

```simrisc
; B-mode应用程序入口
; 该模式下只能访问ctx1，无法访问其他上下文
; 尝试访问ctx0的异常向量会触发非法指令异常

    ; 发起系统调用（允许）
    trap    ctx0, 1

    ; 尝试直接访问主管模式寄存器（不允许，触发异常）
    ctx2rd  ctx2_b_mode_global_ctx_mask, rd_prohibited   ; B-mode无权访问！触发ILLI异常
```

### 示例：用户主循环

应用程序主循环结构，包含系统调用和定时器中断处理：

```simrisc
; 应用程序主循环
loop:
    ; 执行计算任务
    add     rd3, rd1, rd2

    ; 发起系统调用
    trap    ctx0, 1             ; syscall编号1

    ; 定时器中断到来时，硬件自动保存上下文并跳转到异常向量，
    ; 中断处理完成后自动返回此处继续执行

    brnz    rd_continue, loop   ; 继续循环
```

### 示例：上下文切换机制

异常发生时，硬件自动保存当前运行模式到 `excp_prev_run_mode`，并根据 `switch run mode` 寄存器切换运行模式。系统调用场景下切换到S-mode；定时器中断场景下切换到S-mode。

异常退出时，执行 `escape` 指令，依据 `imms18` 计算出目标地址（epc + offset），同时恢复当前运行模式的 `excp cause mask` 和运行模式：

```simrisc
escape  ctx0, 0     ; 返回到当前上下文环境的epc地址（同步异常）
escape  ctx0, 4     ; 返回到epc+4地址（异步中断）
```
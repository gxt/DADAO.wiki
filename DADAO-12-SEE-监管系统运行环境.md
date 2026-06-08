# DADAO Supervisor Execution Environment（SEE）

本文档定义DADAO监管系统运行环境（Supervisor Execution Environment, SEE）的体系结构规范，涵盖地址空间组织、处理器资源管理、上下文环境设计、外设资源抽象及运行模式定义等内容。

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

## 2. 异常与运行模式

运行模式有以下四种，用两位编码：

| 编码     | 模式     | 英文缩写 | 权限     | 说明         |
| ------ | ------ | ------ | ------ | ------     |
| 0b00   | 用户模式   | U-mode | 用户态    | 普通应用程序运行模式 |
| 0b01   | 沙盒模式   | B-mode | 用户态    | 受限应用程序运行模式 |
| 0b10   | 监管模式   | S-mode | 特权态    | 监管系统运行模式   |
| 0b11   | 超管模式   | H-mode | 特权态    | 超管系统运行模式   |

### 异常进入与退出

异常发生时，硬件根据当前运行模式自动执行以下操作序列：

1. **保存现场**：`excp_prev_run_mode` 记录当前运行模式，`excp_prev_ctx_mask` 保存当前上下文环境掩码
2. **模式切换**：根据当前运行模式查询对应的 `switch run mode` 寄存器，确定目标运行模式；同时查询对应的 `switch ctx mask` 寄存器，确定目标上下文掩码
   - U-mode 下发生异常 → 查询 `U-mode switch run mode` 和 `U-mode switch ctx mask`
   - B-mode 下发生异常 → 查询 `B-mode switch run mode` 和 `B-mode switch ctx mask`
   - S-mode 下发生异常 → 查询 `S-mode switch run mode` 和 `S-mode switch ctx mask`
   - H-mode 下发生异常 → 查询 `H-mode switch run mode` 和 `H-mode switch ctx mask`
3. **保存异常信息**：`excp_cause_ip` 记录发生异常的指令地址，`excp_cause` 记录异常编号，`excp_cause_info` 保存辅助信息
4. **更新异常掩码**：当前运行模式的 `excp cause mask` 更新为对应的 `switch ctx mask` 值
6. **跳转至异常向量**：根据当前运行模式对应的 `excp vector` 寄存器指示的地址跳转到异常处理程序

异常退出时，通过 `escape` 指令完成以下操作：

1. **恢复上下文环境掩码**：异常前的 `excp cause mask` 值自动恢复
2. **计算返回地址**：根据 `imms18` 计算出返回地址（epc + offset）
3. **恢复运行模式**：依据 `excp_prev_run_mode` 还原运行模式
5. **跳转返回**：跳转到计算出的返回地址继续执行

```simrisc
escape  ctx0, 0     ; 同步异常：返回到epc地址，重新执行触发指令
escape  ctx0, 4     ; 异步中断：返回到epc+4地址，继续执行下一条
```

## 3. 上下文环境设计规范

处理器资源划分为64个上下文环境，外设资源及IO空间亦通过上下文环境进行统一管理。

每个运行模式的 `X-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### ctx0 - user monitor

| desc                   | cg     | rc         | name                        | 说明                                                      |
| -----                  | ------ | ---------- | -------------               | ------                                                  |
| U-mode global ctx mask | 0      | 1          | ctx0_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8          | ctx0_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9          | ctx0_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10         | ctx0_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11         | ctx0_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1          | ctx0_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8          | ctx0_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9          | ctx0_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10         | ctx0_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11         | ctx0_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1          | ctx0_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8          | ctx0_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9          | ctx0_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10         | ctx0_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11         | ctx0_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1          | ctx0_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8          | ctx0_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9          | ctx0_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10         | ctx0_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11         | ctx0_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0          | ctx0_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1          | ctx0_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6          | ctx0_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0          | ctx0_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1          | ctx0_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9          | ctx0_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11         | ctx0_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12         | ctx0_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63       | ctx0_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info                |
| --------   | ------  | --------- | ---------                   |
| `1 << 0`   | SYSCALL | 系统调用      | 指令编码                        |
| `1 << 1`   | ILLI    | 非法指令      | 指令编码                        |
| `1 << 2`   | UNDI    | 未定义指令     | 指令编码                        |
| `1 << 32`  | FPEXCP  | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 33`  | RASOF   | RAS上溢     | 准备压栈的返回地址                   |
| `1 << 34`  | RASUF   | RAS下溢     | 全零（无效）                      |

非法异常指指令编码正确但因权限不足导致无法正常执行的情况，例如用户模式下执行ESCAPE指令将触发该同步异常。未定义异常指指令编码未定义，译码阶段直接引发的同步异常。

### ctx1 - sandbox monitor

| desc                   | cg     | rc   | name                        | 说明                                                      |
| -----                  | ------ | ---- | -------------               | ------                                                  |
| U-mode global ctx mask | 0      | 1    | ctx1_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8    | ctx1_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9    | ctx1_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10   | ctx1_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11   | ctx1_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1    | ctx1_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8    | ctx1_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9    | ctx1_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10   | ctx1_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11   | ctx1_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1    | ctx1_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8    | ctx1_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9    | ctx1_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10   | ctx1_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11   | ctx1_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1    | ctx1_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8    | ctx1_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9    | ctx1_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10   | ctx1_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11   | ctx1_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0    | ctx1_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1    | ctx1_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6    | ctx1_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0    | ctx1_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1    | ctx1_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9    | ctx1_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11   | ctx1_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12   | ctx1_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63 | ctx1_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info                |
| --------   | ------  | --------- | ---------                   |
| `1 << 0`   | SYSCALL | 系统调用      | 指令编码                        |
| `1 << 1`   | ILLI    | 非法指令      | 指令编码                        |
| `1 << 2`   | UNDI    | 未定义指令     | 指令编码                        |
| `1 << 32`  | FPEXCP  | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 33`  | RASOF   | RAS上溢     | 准备压栈的返回地址                   |
| `1 << 34`  | RASUF   | RAS下溢     | 全零（无效）                      |

非法异常指指令编码正确但因权限不足导致无法正常执行的情况，例如用户模式下执行ESCAPE指令将触发该同步异常。未定义异常指指令编码未定义，译码阶段直接引发的同步异常。

### ctx2 - supervisor monitor

| desc                   | cg     | rc         | name                        | 说明                                                      |
| -----                  | ------ | ---------- | -------------               | ------                                                  |
| U-mode global ctx mask | 0      | 1          | ctx2_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8          | ctx2_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9          | ctx2_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10         | ctx2_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11         | ctx2_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1          | ctx2_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8          | ctx2_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9          | ctx2_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10         | ctx2_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11         | ctx2_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1          | ctx2_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8          | ctx2_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9          | ctx2_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10         | ctx2_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11         | ctx2_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1          | ctx2_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8          | ctx2_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9          | ctx2_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10         | ctx2_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11         | ctx2_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0          | ctx2_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1          | ctx2_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6          | ctx2_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0          | ctx2_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1          | ctx2_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9          | ctx2_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11         | ctx2_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12         | ctx2_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63       | ctx2_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |

NOTE：同步异常若被屏蔽，则引发该异常的指令无法被正确执行，其行为等价于空操作（no-op），将导致软件逻辑不可预测，需审慎配置异常掩码。

**异常原因表**

| excp cause | 名称      | 触发条件      | excp cause info                |
| --------   | ------  | --------- | ---------                   |
| `1 << 1`   | ILLI    | 非法指令      | 指令编码                        |
| `1 << 2`   | UNDI    | 未定义指令     | 指令编码                        |
| `1 << 32`  | FPEXCP  | 浮点异常      | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 33`  | RASOF   | RAS上溢     | 准备压栈的返回地址                   |
| `1 << 34`  | RASUF   | RAS下溢     | 全零（无效）                      |

非法异常指指令编码正确但因权限不足导致无法正常执行的情况，例如用户模式下执行ESCAPE指令将触发该同步异常。未定义异常指指令编码未定义，译码阶段直接引发的同步异常。

### ctx3 - hypervisor monitor

| desc                   | cg     | rc   | name                        | 说明                                                      |
| -----                  | ------ | ---- | -------------               | ------                                                  |
| U-mode global ctx mask | 0      | 1    | ctx3_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8    | ctx3_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9    | ctx3_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10   | ctx3_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11   | ctx3_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1    | ctx3_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8    | ctx3_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9    | ctx3_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10   | ctx3_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11   | ctx3_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1    | ctx3_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8    | ctx3_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9    | ctx3_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10   | ctx3_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11   | ctx3_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1    | ctx3_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8    | ctx3_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9    | ctx3_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10   | ctx3_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11   | ctx3_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0    | ctx3_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1    | ctx3_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6    | ctx3_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0    | ctx3_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1    | ctx3_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9    | ctx3_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11   | ctx3_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12   | ctx3_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63 | ctx3_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |

### ctx4 - address translation

| desc                   | cg     | rc         | name                        | 说明                                                      |
| -----                  | ------ | ---------- | -------------               | ------                                                  |
| U-mode global ctx mask | 0      | 1          | ctx4_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8          | ctx4_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9          | ctx4_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10         | ctx4_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11         | ctx4_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1          | ctx4_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8          | ctx4_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9          | ctx4_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10         | ctx4_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11         | ctx4_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1          | ctx4_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8          | ctx4_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9          | ctx4_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10         | ctx4_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11         | ctx4_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1          | ctx4_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8          | ctx4_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9          | ctx4_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10         | ctx4_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11         | ctx4_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0          | ctx4_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1          | ctx4_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6          | ctx4_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0          | ctx4_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1          | ctx4_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9          | ctx4_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11         | ctx4_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12         | ctx4_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63       | ctx4_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |
| ptbr enable            | 7      | 4          | ctx4_ptbr_enable            | 0表示disable对应的ptbr；1表示enable对应的ptbr；初始值为全0               |
| tlb enable             | 7      | 5          | ctx4_tlb_enable             | 0表示对应的ptbr没有tlb，1表示对应的ptbr有tlb（由硬件设置初始值）                |
| cache enable           | 7      | 6          | ctx4_cache_enable           | 0表示对应的ptbr访问memory不需要经过cache，1表示对应的ptbr访问需要经过cache      |
| page range begin       | 7      | 7          | ctx4_page_range_begin   | 页面区域起始地址，有效地址：VA[41..16]                                |
| page range end         | 7      | 8          | ctx4_page_range_end     | 页面区域结束地址，有效地址：VA[41..16]                                |
| ptbr regs              | 8      | 0-63       | ctx4_ptbr_regs[0..63]       | 页表基址寄存器                                               |

| excp cause | 名称     | 触发条件      | excp cause info |
| --------   | ------ | --------- | ---------    |
| `1 << 8`   | ITRAP  | 取指页缺失     | 取指地址         |
| `1 << 9`   | NXPERM | 执行不可执行页   | 取指地址         |
| `1 << 16`  | DTRAP  | 数据读写页缺失   | 读写地址         |
| `1 << 17`  | NRPERM | 读不可读页     | 读写地址         |
| `1 << 18`  | NWPERM | 写不可写页     | 读写地址         |

| ctxg  | iii[17..12] | iii[11..0] | DADAO 内部名                                           | 说明     |
| ----- | ------      | ---------- | -------------                                       | ------ |
| 4     | ptbr[0..63]  | 6          | invalid 对应ptbr的page range，即 ctx4-ctxr6 至 ctx4-ctxr7 |        |
| 5     | ptbr[0..63]  | 6          | invalid 对应ptbr的所有tlb                                |        |

### ctx16 - performance counter

| desc                   | cg     | rc         | name                              | 说明                                                      |
| -----                  | ------ | ---------- | -------------                     | ------                                                  |
| U-mode global ctx mask | 0      | 1          | ctx16_u_mode_global_ctx_mask      | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8          | ctx16_u_mode_switch_run_mode      | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9          | ctx16_u_mode_switch_ctx_mask      | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10         | ctx16_u_mode_excp_vector          | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11         | ctx16_u_mode_excp_cause_mask      | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1          | ctx16_b_mode_global_ctx_mask      | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8          | ctx16_b_mode_switch_run_mode      | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9          | ctx16_b_mode_switch_ctx_mask      | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10         | ctx16_b_mode_excp_vector          | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11         | ctx16_b_mode_excp_cause_mask      | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1          | ctx16_s_mode_global_ctx_mask      | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8          | ctx16_s_mode_switch_run_mode      | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9          | ctx16_s_mode_switch_ctx_mask      | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10         | ctx16_s_mode_excp_vector          | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11         | ctx16_s_mode_excp_cause_mask      | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1          | ctx16_h_mode_global_ctx_mask      | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8          | ctx16_h_mode_switch_run_mode      | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9          | ctx16_h_mode_switch_ctx_mask      | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10         | ctx16_h_mode_excp_vector          | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11         | ctx16_h_mode_excp_cause_mask      | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0          | ctx16_id                          | 上下文环境标识符                                                |
| ctx version            | 4      | 1          | ctx16_version                     | 版本号                                                     |
| ctx scratch regs num   | 4      | 6          | ctx16_scratch_regs_num            | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0          | ctx16_excp_prev_run_mode          | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1          | ctx16_excp_prev_ctx_mask          | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9          | ctx16_excp_cause                  | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11         | ctx16_excp_cause_ip               | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12         | ctx16_excp_cause_info             | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63       | ctx16_scratch_regs[0..63]         | 暂存寄存器（软件用）                                              |
| cycle lo               | 7      | 2          | ctx16_cycle_lo                    | 本地周期数低64位，每周期加1                                         |
| cycle hi               | 7      | 3          | ctx16_cycle_hi                    | 本地周期数高64位，每周期加1                                         |
| insn lo                | 7      | 4          | ctx16_insn_lo                     | 取指令计数低64位，每执行一条指令加1                                     |
| insn hi                | 7      | 5          | ctx16_insn_hi                     | 取指令计数高64位，每执行一条指令加1                                     |
| watchdog mask          | 8      | 5          | ctx16_watchdog_mask               | 看门狗掩码，0表示可以触发对应看门狗异常，1表示不能触发对应看门狗异常                     |
| watchdog direction     | 8      | 6          | ctx16_watchdog_dir                | 0为递减，1为递增；若结果为0，则触发中断                                   |
| watchdog counters      | 8      | 8-15       | ctx16_watchdog_regs[0..7] | 本地看门狗计数器，每周期递减或递增                                       |
| timer mask             | 9      | 5          | ctx16_timer_mask                  | 定时器掩码，0表示可以触发对应定时器异常，1表示不能触发对应定时器异常                     |
| timer direction        | 9      | 6          | ctx16_timer_dir                   | 0为递减，1为递增；若结果为0，则触发中断                                   |
| timer counters         | 9      | 8-15       | ctx16_timer_regs[0..7]       | 本地定时器计数器，每周期递减或递增                                       |

| excp cause | 名称          | 触发条件      |
| --------   | ------      | --------- |
| `1 << 8`   | WATCHDOG    | 本地看门狗     |
| `1 << 9`   | LOCAL TIMER | 本地定时器     |

### ctx62 - uart

| desc                   | cg     | rc         | name                               | 说明                                                        |
| -----                  | ------ | ---------- | -------------                      | ------                                                    |
| U-mode global ctx mask | 0      | 1          | ctx62_u_mode_global_ctx_mask       | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1           |
| U-mode switch run mode | 0      | 8          | ctx62_u_mode_switch_run_mode       | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                     |
| U-mode switch ctx mask | 0      | 9          | ctx62_u_mode_switch_ctx_mask       | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1   |
| U-mode excp vector     | 0      | 10         | ctx62_u_mode_excp_vector           | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                        |
| U-mode excp cause mask | 0      | 11         | ctx62_u_mode_excp_cause_mask       | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1                |
| B-mode global ctx mask | 1      | 1          | ctx62_b_mode_global_ctx_mask       | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1           |
| B-mode switch run mode | 1      | 8          | ctx62_b_mode_switch_run_mode       | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                     |
| B-mode switch ctx mask | 1      | 9          | ctx62_b_mode_switch_ctx_mask       | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1   |
| B-mode excp vector     | 1      | 10         | ctx62_b_mode_excp_vector           | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                        |
| B-mode excp cause mask | 1      | 11         | ctx62_b_mode_excp_cause_mask       | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1                |
| S-mode global ctx mask | 2      | 1          | ctx62_s_mode_global_ctx_mask       | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1           |
| S-mode switch run mode | 2      | 8          | ctx62_s_mode_switch_run_mode       | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                     |
| S-mode switch ctx mask | 2      | 9          | ctx62_s_mode_switch_ctx_mask       | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1   |
| S-mode excp vector     | 2      | 10         | ctx62_s_mode_excp_vector           | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                        |
| S-mode excp cause mask | 2      | 11         | ctx62_s_mode_excp_cause_mask       | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1                |
| H-mode global ctx mask | 3      | 1          | ctx62_h_mode_global_ctx_mask       | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1           |
| H-mode switch run mode | 3      | 8          | ctx62_h_mode_switch_run_mode       | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                     |
| H-mode switch ctx mask | 3      | 9          | ctx62_h_mode_switch_ctx_mask       | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1   |
| H-mode excp vector     | 3      | 10         | ctx62_h_mode_excp_vector           | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                        |
| H-mode excp cause mask | 3      | 11         | ctx62_h_mode_excp_cause_mask       | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1                |
| ctx id                 | 4      | 0          | ctx62_id                           | 上下文环境标识符                                                  |
| ctx version            | 4      | 1          | ctx62_version                      | 版本号                                                       |
| ctx scratch regs num   | 4      | 6          | ctx62_scratch_regs_num             | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个           |
| excp prev run mode     | 5      | 0          | ctx62_excp_prev_run_mode           | 陷入该上下文环境前的运行模式                                            |
| excp prev ctx mask     | 5      | 1          | ctx62_excp_prev_ctx_mask           | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                      |
| excp cause             | 5      | 9          | ctx62_excp_cause                   | 中断编号（硬件写，对应位的uart发生中断）                                    |
| excp cause ip          | 5      | 11         | ctx62_excp_cause_ip                | 异常发生前的指令指针                                                |
| excp cause info        | 5      | 12         | ctx62_excp_cause_info              | 发生异常的辅助信息                                                 |
| scratch regs           | 6      | 0-63       | ctx62_scratch_regs[0..63]          | 暂存寄存器（软件用）                                                |
| uart status            | 7      | 4          | ctx62_uart_status                  | bit[i]=1表示对应uart有效，bit[i]=0表示对应uart无效；最多可支持32个uart（由硬件设置） |
| uart0 regs             | 32     | 0-63       | ctx62_uart0_regs[0..63]   | uart0寄存器（参照硬件协议）                                          |
| uart1 regs             | 33     | 0-63       | ctx62_uart1_regs[0..63]   | uart1寄存器（参照硬件协议）                                          |
| uart2 regs             | 34     | 0-63       | ctx62_uart2_regs[0..63]   | uart2寄存器（参照硬件协议）                                          |
| ...                    | ..     | ...        | ...                                | ...                                                       |
| uart31 regs            | 63     | 0-63       | ctx62_uart31_regs[0..63] | uart31寄存器（参照硬件协议）                                         |

UART寄存器的读写操作通过 `ctx2rd`/`ctx2rc` 指令完成。

### ctx63 - power management

| desc                   | cg     | rc         | name                         | 说明                                                      |
| -----                  | ------ | ---------- | -------------                | ------                                                  |
| U-mode global ctx mask | 0      | 1          | ctx63_u_mode_global_ctx_mask | U-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| U-mode switch run mode | 0      | 8          | ctx63_u_mode_switch_run_mode | 从U-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| U-mode switch ctx mask | 0      | 9          | ctx63_u_mode_switch_ctx_mask | 从U-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| U-mode excp vector     | 0      | 10         | ctx63_u_mode_excp_vector     | 从U-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| U-mode excp cause mask | 0      | 11         | ctx63_u_mode_excp_cause_mask | 该上下文环境针对U-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| B-mode global ctx mask | 1      | 1          | ctx63_b_mode_global_ctx_mask | B-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| B-mode switch run mode | 1      | 8          | ctx63_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| B-mode switch ctx mask | 1      | 9          | ctx63_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| B-mode excp vector     | 1      | 10         | ctx63_b_mode_excp_vector     | 从B-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| B-mode excp cause mask | 1      | 11         | ctx63_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| S-mode global ctx mask | 2      | 1          | ctx63_s_mode_global_ctx_mask | S-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| S-mode switch run mode | 2      | 8          | ctx63_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，会切换为该运行模式，缺省值为S-mode                   |
| S-mode switch ctx mask | 2      | 9          | ctx63_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| S-mode excp vector     | 2      | 10         | ctx63_s_mode_excp_vector     | 从S-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| S-mode excp cause mask | 2      | 11         | ctx63_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| H-mode global ctx mask | 3      | 1          | ctx63_h_mode_global_ctx_mask | H-mode全局上下文环境异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1         |
| H-mode switch run mode | 3      | 8          | ctx63_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，会切换为该运行模式，缺省值为H-mode                   |
| H-mode switch ctx mask | 3      | 9          | ctx63_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，会采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| H-mode excp vector     | 3      | 10         | ctx63_h_mode_excp_vector     | 从H-mode陷入该上下文环境时，会跳转到该异常向量入口，缺省值为0                      |
| H-mode excp cause mask | 3      | 11         | ctx63_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1              |
| ctx id                 | 4      | 0          | ctx63_id                     | 上下文环境标识符                                                |
| ctx version            | 4      | 1          | ctx63_version                | 版本号                                                     |
| ctx scratch regs num   | 4      | 6          | ctx63_scratch_regs_num       | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个         |
| excp prev run mode     | 5      | 0          | ctx63_excp_prev_run_mode     | 陷入该上下文环境前的运行模式                                          |
| excp prev ctx mask     | 5      | 1          | ctx63_excp_prev_ctx_mask     | 陷入该上下文环境前的异常掩码，0表示可触发该ctx的异常，1表示不可触发                    |
| excp cause             | 5      | 9          | ctx63_excp_cause             | 异常编号/故障原因（硬件写）                                          |
| excp cause ip          | 5      | 11         | ctx63_excp_cause_ip          | 异常发生前的指令指针                                              |
| excp cause info        | 5      | 12         | ctx63_excp_cause_info        | 发生异常的辅助信息                                               |
| scratch regs           | 6      | 0-63       | ctx63_scratch_regs[0..63]    | 暂存寄存器（软件用）                                              |
| power control          | 7      | 4          | ctx63_power_ctrl             | 最低位写1，执行halt/poweroff                                   |

## 4. 超管系统代码示例

### 示例：系统启动（超管模式至监管模式切换）

系统启动后，运行模式是超管模式。超管系统在完成资源分配后，可以利用ctx3的上下文环境进行模式切换。具体流程为：设置ctx3的excp_prev_run_mode为S-mode，excp_cause_ip为目标地址，然后执行 `escape ctx3, 0` 指令。

```simrisc
; 设置ctx3的excp_prev_run_mode为S-mode (0b10)
ctx2rc  ctx3, 5, 0, rd_s_mode

; 设置ctx3的excp_cause_ip为监管模式入口地址
ctx2rc  ctx3, 5, 11, rd_target

; 执行escape切换到监管模式
escape  ctx3, 0
```

### 示例：H-mode初始化

超管模式启动后，需初始化ctx3的异常向量与上下文环境控制：

```simrisc
; 设置ctx3异常向量地址
; 设置S-mode excp vector（从S-mode陷入时使用）
ctx2rc  ctx3, 2, 4, rd_excp_handler

; 配置H-mode下可访问的上下文（允许访问ctx0-ctx3）
ctx2rc  ctx3, 3, 1, rd_h_mode_global_ctx_mask

; 设置excp cause mask，允许SYSCALL和定时器中断
; 设置S-mode excp cause mask（从S-mode陷入时使用）
ctx2rc  ctx3, 2, 5, rd_cause_mask

; 初始化ctx3暂存寄存器，保存系统配置信息
ctx2rc  ctx3, 6, 0, rd_system_config
```

### 示例：资源隔离

通过U/B/S/H-mode control寄存器限制不同运行模式的资源访问权限：

```simrisc
; U-mode下只能访问ctx0（用户监控器）
ctx2rc  ctx4, 0, 1, rd_u_ctrl    ; 设置ctx4的U-mode control

; B-mode下可访问ctx1（沙盒监控器）
ctx2rc  ctx4, 1, 1, rd_b_ctrl

; S-mode下可访问ctx2、ctx4、ctx16（监管+地址转换+性能计数）
ctx2rc  ctx4, 2, 1, rd_s_ctrl

; H-mode下可访问所有上下文
ctx2rc  ctx4, 3, 1, rd_h_ctrl
```

### 示例：电源管理

通过配置ctx63的control寄存器实现系统电源管理：

```simrisc
; 执行halt，暂停当前hart
ctx2rc  ctx63, 7, 4, rd_halt

; 执行poweroff，关闭系统
ctx2rc  ctx63, 7, 4, rd_poweroff
```

## 5. 监管系统代码示例

### 示例：异常处理流程

异常发生时，硬件自动执行以下操作序列：
- 将当前运行模式的 `excp cause mask` 的值设为全1，屏蔽所有异常
- `ctx0_see_context` 左移8位，新的上下文环境写入低8位
- 设置对应的 `cause` 寄存器、`epc` 寄存器及 `auxinfo` 寄存器
- 跳转至对应的 `vec` 寄存器所指示的地址

异常处理程序执行完毕后，通过 `escape` 指令返回：

```simrisc
escape  ctx0, 0     ; 返回到当前上下文环境的epc地址（同步异常）
escape  ctx0, 4     ; 返回到epc+4地址（异步中断）
```

### 示例：寄存器读写

以下示例展示通过 `ctx2rd` 与 `ctx2rc` 指令对不同上下文寄存器进行读写操作：

```simrisc
; 从ctx0的暂存寄存器scratch_regs[0]中读取值到rd0
ctx2rd  ctx0, 6, 0, rd0

; 将rd1的值写入到ctx0的暂存寄存器scratch_regs[1]
ctx2rc  ctx0, 6, 1, rd1

; 读取ctx4地址转换部件的ptbr寄存器
ctx2rd  ctx4, 2, ptbr_num, rd2

; 设置ctx4地址转换部件的页范围起始地址
ctx2rc  ctx4, 7, 7, rd3
```

### 示例：MMU初始化

MMU的启用需配置地址转换部件（ctx4）的相关寄存器，包括页表基址寄存器、页范围寄存器及MMU使能寄存器：

```simrisc
; 设置页表基址（PTBR）
ctx2rc  ctx4, 2, ptbr_num, rd_ptbr_addr

; 设置页范围
ctx2rc  ctx4, 7, 7, rd_range_begin
ctx2rc  ctx4, 7, 8, rd_range_end

; 使能MMU（设置ptbr enable寄存器为1）
ctx2rc  ctx4, 7, 4, rd_enable
```

### 示例：TLB无效化

通过 `ctx2rc` 指令向地址转换部件写入特定控制值可实现TLB无效化：

```simrisc
; 使指定ptbr的所有TLB无效
ctx2rc  ctx4, 2, ptbr_num, rd_zero
```

### 示例：异常分发

根据excp cause寄存器值将异常分发到对应的处理函数：

```simrisc
; 异常入口
excp_handler:
    ; 读取异常原因
    ctx2rd  ctx0, 5, 9, rd_cause

    ; 判断异常类型并分发
    ; SYSCALL (cause=1)
    beq     rd_cause, 1, syscall_handler
    ; ILLI (cause=2)
    beq     rd_cause, 2, illi_handler
    ; FPEXCP (cause=4)
    beq     rd_cause, 4, fpexcp_handler
    ; 默认：未处理异常
    escape  ctx0, 0

syscall_handler:
    ; 读取excp cause ip获取返回地址
    ctx2rd  ctx0, 5, 11, rd_return_addr
    ; ... 处理系统调用 ...
    escape  ctx0, 0

illi_handler:
    ; 处理非法指令异常
    escape  ctx0, 0

fpexcp_handler:
    ; 处理浮点异常
    escape  ctx0, 0
```

### 示例：进程上下文切换

保存当前进程的寄存器状态，加载新进程的上下文：

```simrisc
; 保存当前进程的暂存寄存器
ctx2rd  ctx0, 6, 0, rd_proc_state_0
ctx2rd  ctx0, 6, 1, rd_proc_state_1
; ... 保存更多寄存器 ...

; 保存当前进程的PTBR
ctx2rd  ctx4, 2, ptbr_num, rd_old_ptbr

; 加载新进程的PTBR
ctx2rc  ctx4, 2, ptbr_num, rd_new_ptbr

; 恢复新进程的暂存寄存器
ctx2rc  ctx0, 6, 0, rd_new_state_0
ctx2rc  ctx0, 6, 1, rd_new_state_1
; ... 恢复更多寄存器 ...

; 返回到新进程
escape  ctx0, 0
```

### 示例：定时器配置

通过配置ctx16（性能计数部件）的相关寄存器实现定时器功能：

```simrisc
; 设置定时器计数方向为递减
ctx2rc  ctx16, 9, 6, rd_dir

; 设置定时器初始值
ctx2rc  ctx16, 9, 8, rd_timer0

; 使能定时器对应的excp cause mask（从S-mode陷入时使用）
ctx2rc  ctx16, 2, 5, rd_timer_mask
```

## 6. 用户模式代码示例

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
; rd0 = fd, rd1 = buf, rd2 = count
sys_read:
    ; 设置系统调用参数
    ctx2rc  ctx0, 6, 0, rd0     ; 保存fd到scratch_regs[0]
    ctx2rc  ctx0, 6, 1, rd1     ; 保存buf到scratch_regs[1]
    ctx2rc  ctx0, 6, 2, rd2     ; 保存count到scratch_regs[2]
    ; 发起系统调用，syscall编号为1
    trap    ctx0, 1
    ; 从scratch_regs[3]获取返回值
    ctx2rd  ctx0, 6, 3, rd_return
    ret

; 系统调用封装：write(fd, buf, count)
sys_write:
    ctx2rc  ctx0, 6, 0, rd0
    ctx2rc  ctx0, 6, 1, rd1
    ctx2rc  ctx0, 6, 2, rd2
    trap    ctx0, 2
    ctx2rd  ctx0, 6, 3, rd_return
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

    ; 尝试直接访问监管模式寄存器（不允许，触发异常）
    ctx2rd  ctx2, 1, 1, rd_prohibited   ; B-mode无权访问ctx2的B-mode control！触发ILLI异常
```

### 示例：用户主循环

应用程序主循环结构，包含系统调用和定时器中断处理：

```simrisc
; 应用程序主循环
loop:
    ; 执行计算任务
    add     rd0, rd1, rd2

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
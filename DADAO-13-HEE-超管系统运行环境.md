# DADAO Hypervisor Execution Environment

> **版本：0.1**

本文档定义 DADAO 超管系统运行环境（Hypervisor Execution Environment, HEE）的体系结构规范。

## 1. H-mode 寄存器

每个上下文环境中针对超管模式（H-mode）有以下 6 个寄存器（cg=3）。这部分寄存器的读写，只有当前运行环境是 H-mode 时才能进行，否则触发非法指令异常。

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 3 | 1 | H-mode global ctx mask | ctxN_h_mode_global_ctx_mask | H-mode全局上下文环境掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 8 | H-mode switch run mode | ctxN_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，切换为该运行模式，缺省值为H-mode |
| 3 | 9 | H-mode switch ctx mask | ctxN_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 10 | H-mode excp vector | ctxN_h_mode_excp_vector | 从H-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 3 | 11 | H-mode excp cause mask | ctxN_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |
| 3 | 12 | H-mode cg reg delegation | ctxN_h_mode_cg_reg_deleg | 每一位对应一个 cg 编号。0 = 允许 S-mode 通过 ctx2rd/ctx2rc 访问该 cg 的寄存器；1 = 禁止。`1<<3` 固定为 1（cg3 H-mode 寄存器永远禁止 S-mode 访问），写入无效。缺省值为全 1 |

`H-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

## 2. ctx3 异常原因表

ctx3 为 H-mode monitor，处理 H-mode 下的同步异常。ctx3 上下文环境的寄存器的读写，只有当前运行环境是 H-mode 时才能进行，否则触发非法指令异常。

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info                |
| --------   | ------  | --------- | ---------- | ---------                   |
| `1 << 0`   | CTXTRAP | 功能调用      | 否 | 指令编码                        |
| `1 << 1`   | CTXMEM  | 访问核内地址空间故障 | 否 | 访存地址                        |
| `1 << 2`   | CTXREG  | 非法上下文寄存器访问 | 否 | 指令编码                        |
| `1 << 8`   | ILLI    | 非法指令      | 否 | 指令编码                        |
| `1 << 9`   | UNDI    | 未定义指令     | 否 | 指令编码                        |
| `1 << 10`  | FPEXCP  | 浮点异常      | 可 | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 11`  | RASOF   | RAS上溢     | 否 | 准备压栈的返回地址                   |
| `1 << 12`  | RASUF   | RAS下溢     | 否 | 全零（无效）                      |

ctx0-ctx2 的异常原因编码与此表基本一致，在触发条件上有所区别。

## 3. 启动和硬件复位后的行为

硬件复位后：

1. 运行模式初始化为 H-mode，`inner_ctx_num` 初始化为 ctx63，`inner_ctx_mask` 初始化为全 1（当前运行掩码屏蔽所有上下文环境；可通过 trap 或 escape 流程更新）
2. 所有 `global_ctx_mask` 初始化为全 1（所有上下文环境被屏蔽，无法触发异常）
3. `inner_inst_pointer` 跳转到 ctx63 的 `H-mode_excp_vector` 指示的地址（初始值为 `0xffff_ffff_0000`，为 DDR 未初始化前硬件可直接执行指令的一段地址空间）

H-mode 引导代码完成最小初始化后，通过 ctx63 切换到 S-mode：

```simrisc
; 清除各 ctx 的 cg reg delegation，允许 S-mode 访问所有 cg（cg3 固定禁止）
setrd   rd2, ~(1<<3)
ctx2rc  ctx0_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx1_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx2_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx4_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx5_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx6_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx7_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx16_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx62_h_mode_cg_reg_deleg, rd2
ctx2rc  ctx63_h_mode_cg_reg_deleg, rd2

; 设置ctx63的excp_prev_run_mode为S-mode
setrd   rd2, 2
ctx2rc  ctx63_excp_prev_run_mode, rd2

; 设置excp_prev_ctx_mask为全1（不允许任何上下文发生异常）
setrd   rd2, -1
ctx2rc  ctx63_excp_prev_ctx_mask, rd2

; 设置excp_cause_ip为主管模式入口地址
setrd   rd2, target_addr
ctx2rc  ctx63_excp_cause_ip, rd2

; 执行 escape 跳转到主管模式入口，切换到主管模式
escape  ctx63, 0
```

> 完整的引导移交约定（含传参寄存器）见 HBI 文档 §3。

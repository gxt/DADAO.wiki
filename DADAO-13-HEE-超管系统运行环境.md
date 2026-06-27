# DADAO Hypervisor Execution Environment

> **版本：0.1.0**（与 HBI 版本号一致，同步更新）

本文档定义 DADAO 超管系统运行环境（Hypervisor Execution Environment, HEE）的体系结构规范。

## 1. cg3 - hypv mode 寄存器

每个核芯功能扩展中针对超管模式（hypv）有以下 6 个寄存器（cg=3）。这部分寄存器的读写，只有当前运行环境是 hypv 时才能进行，否则触发非法指令异常。

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 3 | 1 | hypv global cfx mask | cfx_⟨cfxname⟩_hypv_global_cfx_mask | 全1 | RW | 全局核芯功能扩展掩码，0=可触发，1=屏蔽 |
| 3 | 8 | hypv switch run mode | cfx_⟨cfxname⟩_hypv_switch_run_mode | 3 (hypv) | RW | 从hypv陷入时切换的运行模式 |
| 3 | 9 | hypv switch cfx mask | cfx_⟨cfxname⟩_hypv_switch_cfx_mask | 全1 | RW | 从hypv陷入时采用的异常掩码，0=可触发，1=屏蔽 |
| 3 | 10 | hypv excp vector | cfx_⟨cfxname⟩_hypv_excp_vector | cfxcode<<42 + 0x3ff_ffff_0000 | RW | 从hypv陷入时的异常向量入口地址 |
| 3 | 11 | hypv excp mask | cfx_⟨cfxname⟩_hypv_excp_cause_mask | 全1 | RW | 异常原因掩码，0=可触发，1=屏蔽 |
| 3 | 12 | hypv cg reg delegation | cfx_⟨cfxname⟩_hypv_cg_reg_deleg | 全1 | RW | cg访问授权，bit=0时允许supv访问。bit3固定为1 |

`hypv global` 开头的寄存器为全局寄存器，即所有核芯功能扩展共享同一个寄存器。

## 2. cfx-hmon - hypervisor monitor

hmon 为 hypv 下的同步异常处理核芯功能扩展，处理 hypv 下的同步异常。hmon 核芯功能扩展的寄存器的读写，只有当前运行环境是 hypv 时才能进行，否则触发非法指令异常。

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info                |
| --------   | ------  | --------- | ---------- | ---------                   |
| `1 << 0`   | CFXTRAP | 功能调用      | 否 | 指令编码                        |
| `1 << 1`   | CFXMEM  | 访问核内地址空间故障 | 否 | 访存地址                        |
| `1 << 2`   | CFXREG  | 非法核芯功能扩展寄存器访问 | 否 | 指令编码                        |
| `1 << 8`   | ILLI    | 非法指令      | 否 | 指令编码                        |
| `1 << 9`   | UNDI    | 未定义指令     | 否 | 指令编码                        |
| `1 << 10`  | FPEXCP  | 浮点异常      | 可 | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 11`  | RASOF   | RAS上溢     | 否 | 准备压栈的返回地址                   |
| `1 << 12`  | RASUF   | RAS下溢     | 否 | 全零（无效）                      |

## 3. 启动和硬件复位后的行为

硬件复位后：

1. 运行模式初始化为 hypv，`inner_cfx_code` 初始化为 cfx-power，`inner_cfx_mask` 初始化为全 1（当前运行掩码屏蔽所有核芯功能扩展；可通过 trap 或 escape 流程更新）
2. 所有 `global_cfx_mask` 初始化为全 1（所有核芯功能扩展被屏蔽，无法触发异常）
3. `inner_inst_pointer` 跳转到 `cfx_power_hypv_excp_vector` 指示的地址（初始值为 `0xffff_ffff_0000`，为 DDR 未初始化前硬件可直接执行指令的一段地址空间）

hypv 引导代码完成最小初始化后，通过 cfx-power 切换到 supv：

```simrisc
; 清除各 cfx 的 cg reg delegation，允许 supv 访问所有 cg（cg3 固定禁止）
setrd   rd2, ~(1<<3)
cfx2rc  cfx_umon_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_jmon_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_smon_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_ptw_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_tlb_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_cache_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_hart_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_llc_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_phymem_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_timer_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_uart_hypv_cg_reg_deleg, rd2
cfx2rc  cfx_power_hypv_cg_reg_deleg, rd2

; 设置 cfx_power 的 excp_prev_run_mode 为 supv
setrd   rd2, 2
cfx2rc  cfx_power_excp_prev_run_mode, rd2

; 设置excp_prev_cfx_mask为全1（不允许任何核芯功能扩展发生异常）
setrd   rd2, -1
cfx2rc  cfx_power_excp_prev_cfx_mask, rd2

; 设置excp_cause_ip为supv入口物理地址
setrd   rd2, target_addr
cfx2rc  cfx_power_excp_cause_ip, rd2

; 传递设备树指针（rb16），与 HBI 引导约定一致
setrb   rb16, fdt_addr

; 执行 escape 跳转到 supv 入口，切换到 supv
escape cfx_power, 0
```

> 完整的引导移交约定（含传参寄存器）见 HBI 文档 §3。

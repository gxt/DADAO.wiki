# HBI（超管系统二进制接口）

> **版本：0.1（草案）**——本文档为 HBI 设计的初始草案，后续会有较大更改。

HBI 定义 H-mode（超管模式）上下文提供的功能调用，供 S-mode 内核或其它上下文请求需要 H-mode 权限的系统服务。

`trap ctxN, immu18` 中 ctxN 即为服务提供者，immu18 为功能编号。每个上下文独立提供一组功能，按照实际需求进行调用。

## 1. 调用约定

与 SBI 调用约定一致（参见 SBI §1）。

## 2. 系统信息（ctx3）

ctx3 为 H-mode monitor，提供 HBI 版本查询和硬件信息。

| immu18 | 名称 | 入参 | 出参 | 说明 |
|--------|------|------|------|------|
| 0 | HBI_GET_VERSION | — | rd31 = version | 返回 HBI 版本号：`(major << 24) \| minor`，当前 0.1 = `0x00000001` |

## 3. 引导移交约定

硬件复位后（参见 SEE 文档 §5 Reset 行为），CPU 进入 H-mode，`inner_ctx_num` = ctx63，跳转到 ctx63 的 `H-mode_excp_vector` 执行 H-mode 引导代码。

H-mode 引导代码完成最小初始化后，按以下流程将控制权移交 S-mode 内核：

```simrisc
; 设置 ctx63 的 excp_prev_run_mode 为 S-mode（值 2）
setrd   rd2, 2
ctx2rc  ctx63_excp_prev_run_mode, rd2

; 设置 excp_prev_ctx_mask 为全 1（不允许任何上下文发生异常）
setrd   rd2, -1
ctx2rc  ctx63_excp_prev_ctx_mask, rd2

; 设置 excp_cause_ip 为 S-mode 入口物理地址（尚未开启 ptbr，应为物理地址）
setrd   rd2, target_addr
ctx2rc  ctx63_excp_cause_ip, rd2

; 传递设备树或硬件信息指针（0 表示无）
setrb   rb16, fdt_addr

; 执行 escape 跳转到 S-mode 入口
escape  ctx63, 0
```

S-mode 内核入口通过 rb16 获取设备树指针。

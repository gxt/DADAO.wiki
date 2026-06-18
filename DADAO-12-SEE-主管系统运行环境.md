# DADAO Supervisor Execution Environment（SEE）

本文档定义DADAO主管系统运行环境（Supervisor Execution Environment, SEE）的体系结构规范，涵盖地址空间组织、处理器资源管理、上下文环境设计、外设资源抽象及运行模式定义等内容。

## 1. 地址空间

CPU 内部地址总线固定为 48 位，若对应的 PTBR 未开启，则不会发生地址转换，此时，仅可以访问核芯内部的资源，可称之为核内地址空间；若对应的 PTBR 开启，则会发生地址转换，则称之为虚拟地址空间。

CPU 外部地址总线固定为 64 位，只有对应的 PTBR 开启，通过地址转换，才会生成访问主存或 IO 的 64 位地址，统称之为物理地址空间。

### 1.1 核内地址空间

48 位核内地址的高 6 位（bits[47:42]）指定了上下文环境编号（ctxN）。

已分配的核内地址空间如下：

| ctxN      | 地址空间起始地址          | 地址空间大小          | regname |
| --------  | ------      | --------- | ---------- |
| 63        |  `0xffff_ffff_0000`       | 64KiB             | ctx63_h_mode_excp_vector |

说明：

- ctx63_h_mode_excp_vector 为硬件复位后的启动地址，这部分地址空间可由 CPU 直接取指并执行
- 对核内地址空间进行非法访问时，会触发对应上下文环境的 CTXMEM 异常

### 1.2 虚实地址转换

虚拟地址空间有效位数为 48 位，物理地址空间的有效位数为 64 位。

#### 1.2.0 TLB 查找

在 PTBR 已开启的前提下，每次虚实地址转换之前，若 `ctx4_tlb_enable` 对应位置 1，则先查 TLB：

- 以 48 位虚拟地址为索引查找 TLB。
- 若 TLB 命中且权限符合，则跳过页表步进（第二步），直接进入形成最终物理地址（第三步）。
- 若 TLB 未命中，则继续执行页表步进，步进完成后将结果填入 TLB。

#### 1.2.1 超页的地址转换

48位的虚拟地址划分为三个字段：

- `VA[47:42]` -> PTBR index（64 个寄存器，每个寄存器存放一级页表的物理页号，即 `bits[63:16]` ）
- `VA[41:29]` -> L1 index（一级页表的索引，每个一级页表 2^13 个页表项，每个表项 8 字节，即 64KiB）
- `VA[28:00]` -> 页内偏移（超页的页内偏移为 29 位，即 512MiB）

虚拟地址到物理地址的转换分为三步：

**第一步：访问 PTBR**

- 首先，检查当前运行模式是否允许访问该 PTBR 对应的地址空间 —— 通过 `ctx4_ptbr_u/b/s/h_mode_perm` 寄存器判断。
  - 若不允许，触发 NUPERM/NBPERM/NSPERM/NHPERM 异常。
- 其次，检查 `ctx4_ptbr_enable` 寄存器中的该 PTBR 对应位是否为 0，若为 0，则不进行地址转换，直接使用 48 位地址访问核芯内部资源。
- 最后，根据 `VA[47:42]` 选择对应的 `ctx4_ptbr_regs` ，该 PTBR 提供 64 位一级页表基地址（bits[63:16] × 64KiB 对齐）。
- TLB 查找（参见 1.2.0 TLB 查找）：若 `ctx4_tlb_enable` 对应位置 1，则先查 TLB；若命中且权限符合，则跳过第二步直接进入第三步；若未命中，则继续执行第二步。

**第二步：页表步进**

- 用 `VA[41:29]` × 8 计算 L1 页表项偏移，读取 8 字节。
- 若 Superpage 位为 0，则为二级页表 + 普通页，参见 普通页的地址转换。
- 若 Present 位为 0，且 Superpage 位为 1，则触发 ISPTRAP/DSPTRAP 异常。
- 若 Present 位为 1，且 Superpage 位为 1，则进一步检查 SPF 字段中对应小页的标记位；若对应位为 0，则触发 ISPFTRAP/DSPFTRAP 异常。
- 若 Present 位为 1，且 Superpage 位为 1，且 SPF 字段中对应小页的标记位为 1，则检查读/写/执行权限，若权限不符，则触发 NRPERM/NWPERM/NXPERM 异常。
  - 权限检查（R/W/X）也可在地址计算完成后进行。

**第三步：形成最终物理地址**

- 64 位物理地址由以下三部分拼接而成：
  - 根据 `VA[47:42]` 选择对应 `ctx4_pahi` 作为高 16 位，即 `PA[63:48]`
  - 根据 L1 页表项得到的 PPN（bits[47:16]，共32位），取其高19位得到 `PA[47:29]`；低13位 PPN[28:16] 因超页 512MiB 对齐而强制为零
  - 因为是超页，其虚拟地址的页内偏移 `VA[28:00]` 即为物理地址的页内偏移 `PA[28:00]`。

#### 1.2.2 普通页的地址转换

48位的虚拟地址划分为四个字段：

- `VA[47:42]` -> PTBR index（64 个寄存器，每个寄存器内容为一级页表的物理页号，即 `bits[63:16]` ）
- `VA[41:29]` -> L1 index（一级页表的索引，每个一级页表 2^13 个页表项，每个表项 8 字节，即 64KiB）
- `VA[28:16]` -> L2 index（二级页表的索引，每个二级页表 2^13 个页表项，每个表项 8 字节，即 64KiB）
- `VA[15:00]` -> 页内偏移（普通页的页内偏移为 16 位，即 64KiB）

虚拟地址到物理地址的转换分为三步：

**第一步：访问 PTBR**

- 首先，检查当前运行模式是否允许访问该 PTBR 对应的地址空间 —— 通过 `ctx4_ptbr_u/b/s/h_mode_perm` 寄存器判断。
  - 若不允许，触发 NUPERM/NBPERM/NSPERM/NHPERM 异常。
- 其次，检查 `ctx4_ptbr_enable` 寄存器中的该 PTBR 对应位是否为 0，若为 0，则不进行地址转换，直接使用 48 位地址访问核芯内部资源。
- 最后，根据 `VA[47:42]` 选择对应的 `ctx4_ptbr_regs` ，该 PTBR 提供 64 位一级页表基地址（bits[63:16] × 64KiB 对齐）。
- TLB 查找（参见 1.2.0 TLB 查找）：若 `ctx4_tlb_enable` 对应位置 1，则先查 TLB；若命中且权限符合，则跳过第二步直接进入第三步；若未命中，则继续执行第二步。

**第二步：页表步进**

- 用 `VA[41:29]` × 8 计算 L1 页表项偏移，读取 8 字节。
- 若 Superpage 位为 1，则为一级页表 + 超页，参见 超页的地址转换。
- 若 Present 位为 0，且 Superpage 位为 0，则触发 IGPTRAP/DGPTRAP 异常。
- 生成二级页表的访问地址，读取 8 字节：
  - 根据 `VA[47:42]` 选择对应 `ctx4_pthi` 作为高 16 位，即 `L2PA[63:48]`（pthi 用于页表结构的物理地址高位，与第三步最终数据页物理地址使用的 pahi 不同）
  - 根据 L1 页表项得到的 PPN ，作为中间 32 位，即 `L2PA[47:16]`
  - 用 `VA[28:16]` × 8 计算二级页表的索引，即 L2 页表项偏移 `L2PA[15:3]`
- 若 Present 位为 0，则触发 IGPTRAP/DGPTRAP 异常。
- 若 Present 位为 1，则进一步检查 GPF 字段中对应小页的标记位；若对应位为 0，则触发 IGPFTRAP/DGPFTRAP 异常。
- 若 Present 位为 1，且 GPF 字段中对应小页的标记位为 1，则检查读/写/执行权限，若权限不符，则触发 NRPERM/NWPERM/NXPERM 异常。
  - 权限检查（R/W/X）也可在地址计算完成后进行。

**第三步：形成最终物理地址**

- 64 位物理地址由以下三部分拼接而成：
  - 根据 `VA[47:42]` 选择对应 `ctx4_pahi` 作为高 16 位，即 `PA[63:48]`
  - 根据 L2 页表项得到的 PPN ，共32位，得到 `PA[47:16]`
  - 因为是普通页，其虚拟地址的页内偏移 `VA[15:00]` 即为物理地址的页内偏移 `PA[15:00]`。

#### 1.2.3 一级页表条目格式

**下一级为二级页表时**

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[47:16] | 物理页号     | PPN    | 指向二级页表，64KiB对齐 |
| bit1        | Superpage   | SP = 0 | 0不是超页，1是超页（仅L1时有效） |
| bit0        | Present     | P      | 0无效，1有效            |

**下一级为超页时**

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[63:56] | 小页在内存标记 | SPF     | SPF字段的每一位对应一个小页是否在内存中，0不在内存，1在内存 |
| bits[47:16] | 物理页号     | PPN    | 指向物理页，512 MiB对齐；非对齐的低位强制清零 |
| bit7        | READ        | R      | 0不可读，1可读           |
| bit6        | WRITE       | W      | 0不可写，1可写           |
| bit5        | EXEC        | X      | 0不可执行，1可执行         |
| bit4        | Global      | G      | 0表示非全局的tlb invalid，会将该页表项从tlb中无效，1表示不会 |
| bit3        | Access      | A      | 硬件置位；0未被访问，1有访问         |
| bit2        | Dirty       | D      | 硬件置位；0未被修改，1有修改         |
| bit1        | Superpage   | SP = 1 | 0不是超页，1是超页（仅L1时有效） |
| bit0        | Present     | P      | 0无效，1有效            |

超页大小为2^29字节（512 MiB），划分为8个小页，每个小页大小为2^26字节（64 MiB）。超页的虚拟地址和物理地址需要 512 MiB 对齐，其内部小页 64 MiB 对齐。

物理超页分配由操作系统负责预留对应的物理地址空间；物理超页从外存加载时，由操作系统决定具体加载的小页位置与数量。

#### 1.2.4 二级页表条目格式

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[63:56] | 小页在内存标记 | GPF     | GPF字段的每一位对应一个小页是否在内存中，0不在内存，1在内存 |
| bits[47:16] | 物理页号  | PPN    | 指向物理页，64KiB对齐；非对齐的低位强制清零 |
| bit7        | READ        | R      | 0不可读，1可读           |
| bit6        | WRITE       | W      | 0不可写，1可写           |
| bit5        | EXEC        | X      | 0不可执行，1可执行         |
| bit4        | Global       | G      | 0表示非全局的tlb invalid，会将该页表项从tlb中无效，1表示不会 |
| bit3        | Access      | A      | 硬件置位；0未被访问，1有访问         |
| bit2        | Dirty       | D      | 硬件置位；0未被修改，1有修改         |
| bit0        | Present     | P      | 0无效，1有效            |

普通页大小为2^16字节（64 KiB），划分为8个小页（SPF, Page Fragment），每个小页大小为2^13字节（8 KiB）。普通页的虚拟地址和物理地址需要 64 KiB 对齐，其内部小页 8 KiB 对齐。

物理页分配由操作系统负责预留对应的物理地址空间；物理页从外存加载时，由操作系统决定具体加载的小页位置与数量。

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
| ctx0-ctx3 | user/sandbox/supervisor/hypervisor monitor | 分别处理对应运行模式下的同步异常：U-mode→ctx0、B-mode→ctx1、S-mode→ctx2、H-mode→ctx3 |
| ctx4 | address translation | 地址转换部件，管理页表和TLB |
| ctx5-ctx15 | reserved | 保留，未定义。trap/escape/ctxld/ctxst/ctx2rd/ctx2rc 指定该上下文时触发 ILLI 异常 |
| ctx16 | performance counter | 性能计数器，提供本地周期/指令计数、看门狗和定时器 |
| ctx17-ctx61 | reserved | 保留，未定义。trap/escape/ctxld/ctxst/ctx2rd/ctx2rc 指定该上下文时触发 ILLI 异常 |
| ctx62 | uart | 串口控制器，最多支持32个UART |
| ctx63 | power management | 电源管理，支持halt/poweroff |

所有资源管理都在某个上下文环境中进行，因此，异常的进入和退出也都隶属于某个上下文环境。

- 指令执行过程中，核芯触发的同步异常，根据指令执行时的运行模式，分别由 ctx0-ctx3 进行异常处理
- 地址转换过程中，地址转换部件触发的异常，由 ctx4 进行异常处理
- 外部中断触发的异常，根据中断源，分别由相应的上下文环境进行处理

## 3. 共有寄存器设计规范

cg0-cg7 为共有寄存器设计，不同的上下文环境设计规范相同。`X-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享此类寄存器。

### U-mode 寄存器

每个上下文环境中针对用户模式（U-mode）有以下5个寄存器（cg=0）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 0 | 1 | U-mode global ctx mask | ctxN_u_mode_global_ctx_mask | U-mode全局上下文环境掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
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
| 1 | 1 | B-mode global ctx mask | ctxN_b_mode_global_ctx_mask | B-mode全局上下文环境掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 1 | 8 | B-mode switch run mode | ctxN_b_mode_switch_run_mode | 从B-mode陷入该上下文环境时，切换为该运行模式，缺省值为S-mode |
| 1 | 9 | B-mode switch ctx mask | ctxN_b_mode_switch_ctx_mask | 从B-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 1 | 10 | B-mode excp vector | ctxN_b_mode_excp_vector | 从B-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 1 | 11 | B-mode excp cause mask | ctxN_b_mode_excp_cause_mask | 该上下文环境针对B-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`B-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### S-mode 寄存器

每个上下文环境中针对主管模式（S-mode）有以下5个寄存器（cg=2）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 2 | 1 | S-mode global ctx mask | ctxN_s_mode_global_ctx_mask | S-mode全局上下文环境掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 2 | 8 | S-mode switch run mode | ctxN_s_mode_switch_run_mode | 从S-mode陷入该上下文环境时，切换为该运行模式，缺省值为S-mode |
| 2 | 9 | S-mode switch ctx mask | ctxN_s_mode_switch_ctx_mask | 从S-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 2 | 10 | S-mode excp vector | ctxN_s_mode_excp_vector | 从S-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 2 | 11 | S-mode excp cause mask | ctxN_s_mode_excp_cause_mask | 该上下文环境针对S-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`S-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### H-mode 寄存器

这部分寄存器的读写，只有当前运行环境是 H-mode 时才能进行，否则触发非法指令异常。

每个上下文环境中针对超管模式（H-mode）有以下5个寄存器（cg=3）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 3 | 1 | H-mode global ctx mask | ctxN_h_mode_global_ctx_mask | H-mode全局上下文环境掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 8 | H-mode switch run mode | ctxN_h_mode_switch_run_mode | 从H-mode陷入该上下文环境时，切换为该运行模式，缺省值为H-mode |
| 3 | 9 | H-mode switch ctx mask | ctxN_h_mode_switch_ctx_mask | 从H-mode陷入该上下文环境时，采用该异常掩码，0表示可触发对应ctx的异常，1表示不可触发，缺省值为全1 |
| 3 | 10 | H-mode excp vector | ctxN_h_mode_excp_vector | 从H-mode陷入该上下文环境时，跳转到该异常向量入口，缺省值为0 |
| 3 | 11 | H-mode excp cause mask | ctxN_h_mode_excp_cause_mask | 该上下文环境针对H-mode的异常原因掩码，0表示可触发，1表示不可触发，缺省为全1 |

`H-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### 上下文环境配置寄存器

每个上下文环境都有以下6个通用寄存器（cg=4）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 4 | 0 | ctx id | ctxN_id | 上下文环境标识符 |
| 4 | 1 | ctx version | ctxN_version | 版本号 |
| 4 | 2 | ctx trap num | ctxN_trap_num | trap指令陷入该上下文环境的次数（硬件维护） |
| 4 | 3 | ctx excp num | ctxN_excp_num | 非trap指令陷入该上下文环境的次数（硬件维护） |
| 4 | 4 | ctx escape num | ctxN_escape_num | 通过escape退出该上下文环境的次数（硬件维护） |
| 4 | 6 | ctx scratch regs num | ctxN_scratch_regs_num | 当前上下文环境的暂存寄存器数量，为实现上下文环境的切换，硬件实现至少2个暂存寄存器，最多64个 |

### 异常现场寄存器

每个上下文环境都有以下6个异常寄存器（cg=5）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 5 | 0 | excp prev run mode | ctxN_excp_prev_run_mode | 陷入时保存该上下文环境异常前的运行模式，退出时恢复 |
| 5 | 1 | excp prev ctx mask | ctxN_excp_prev_ctx_mask | 陷入时保存该上下文环境异常前的上下文环境掩码，退出时恢复 |
| 5 | 2 | excp cause id  | ctxN_excp_cause_id | 异常原因编号（硬件写） |
| 5 | 3 | excp cause ip | ctxN_excp_cause_ip | 异常发生前的指令指针 |
| 5 | 4 | excp cause info | ctxN_excp_cause_info | 发生异常的辅助信息 |
| 5 | 63 | excp cause nonmaskable | ctxN_excp_cause_nonmaskable | 不可屏蔽的异常原因掩码，由硬件根据异常原因表自动设置，只读（RO）。对应位置1表示该异常原因不可屏蔽 |

### 暂存寄存器

每个上下文环境都有以下暂存寄存器（cg=6）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 6 | 0-63 | scratch regs | ctxN_scratch_regs[0..63] | 暂存寄存器（软件用） |

### 内部存储（SRAM）

每个上下文环境可根据自身需求实现零个或多个内部存储块（SRAM），用于 ctxld/ctxst 指令在内存与上下文内部之间的批量数据传输。

- 内部存储块的数量与每块大小由各上下文环境的硬件实现决定，与暂存寄存器（cg6）无关联。
- 每块为一段连续的字节可寻址空间，大小按 64 字节对齐。
- ctxld/ctxst 通过 ctxN_sram_block_sel 选择目标块，通过 ctxN_sram_addr 指定块内传输起始偏移。

### 内部存储控制寄存器

每个上下文环境都有以下内部存储控制寄存器（cg=7）：

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 7 | 0 | ctx sram block select | ctxN_sram_block_sel | 选择 ctxld/ctxst 操作的目标内部存储块编号，缺省为 0 |
| 7 | 1 | ctx sram address | ctxN_sram_addr | 块内字节偏移（64 字节对齐），ctxld/ctxst 从此地址开始传输，缺省为 0 |

## 4. 专有寄存器设计规范

cg8-cg63 为专有寄存器设计，不同的上下文环境设计规范不同。此外，不同上下文的异常编号不同，也在这部分分别说明。

### ctx0-ctx3 - user/sandbox/supervisor/hypervisor monitor

四种运行模式的异常原因编码基本一致，在触发条件上有所区别，具体指令描述中会单独说明。ctx3 上下文环境的寄存器的读写，只有当前运行环境是 H-mode 时才能进行，否则触发非法指令异常。

**异常原因表**

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info                |
| --------   | ------  | --------- | ---------- | ---------                   |
| `1 << 0`   | CTXTRAP | 功能调用      | 否 | 指令编码                        |
| `1 << 1`   | CTXMEM  | 访问核内地址空间故障 | 否 | 访存地址                        |
| `1 << 8`   | ILLI    | 非法指令      | 否 | 指令编码                        |
| `1 << 9`   | UNDI    | 未定义指令     | 否 | 指令编码                        |
| `1 << 10`  | FPEXCP  | 浮点异常      | 可 | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 11`  | RASOF   | RAS上溢     | 否 | 准备压栈的返回地址                   |
| `1 << 12`  | RASUF   | RAS下溢     | 否 | 全零（无效）                      |

### ctx4 - address translation

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | ptbr u-mode perm | ctx4_ptbr_u_mode_perm | 0表示U-mode不能访问该ptbr对应的虚存地址，1表示可以访问，初始值为全0 |
| 8 | 1 | ptbr b-mode perm | ctx4_ptbr_b_mode_perm | 0表示B-mode不能访问该ptbr对应的虚存地址，1表示可以访问，初始值为全0 |
| 8 | 2 | ptbr s-mode perm | ctx4_ptbr_s_mode_perm | 0表示S-mode不能访问该ptbr对应的虚存地址，1表示可以访问，初始值为全1 |
| 8 | 3 | ptbr h-mode perm | ctx4_ptbr_h_mode_perm | 0表示H-mode不能访问该ptbr对应的虚存地址，1表示可以访问，初始值为全1 |
| 8 | 8 | ptbr enable | ctx4_ptbr_enable | 0表示disable对应的ptbr；1表示enable对应的ptbr；初始值为全0 |
| 8 | 9 | cache enable | ctx4_cache_enable | 0表示对应的ptbr访问memory不需要经过cache，1表示对应的ptbr访问需要经过cache |
| 9 | 0-63 | ptbr regs | ctx4_ptbr_regs[0..63] | bits[63:16] 指定物理页号，64KiB对齐；非对齐的低位强制清零 |
| 10 | 0-63 | pthi regs | ctx4_pthi_regs[0..63] | 页表结构物理地址高16位寄存器，用于指定对应ptbr的页表结构的高16位物理地址 |
| 11 | 0-63 | pahi regs | ctx4_pahi_regs[0..63] | 物理地址高16位寄存器，用于指定对应ptbr的高16位物理地址 |
| 12 | 1 | tlb enable | ctx4_tlb_enable | 0表示对应的ptbr没有tlb，1表示对应的ptbr有tlb（由硬件设置初始值） |
| 12 | 2 | tlb invalid addr | ctx4_tlb_invalid_addr | 使对应虚拟地址的tlb表项无效；低16位固定为0，写入无效 |
| 12 | 3 | tlb invalid size | ctx4_tlb_invalid_size | 指定tlb表项无效的区域大小，缺省为普通页大小，即64K；低16位固定为0，写入无效 |

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 8`   | NUPERM   | U-mode无权访问  | 否 | 访存地址         |
| `1 << 9`   | NBPERM   | B-mode无权访问  | 否 | 访存地址         |
| `1 << 10`  | NSPERM   | S-mode无权访问  | 否 | 访存地址         |
| `1 << 11`  | NHPERM   | H-mode无权访问  | 否 | 访存地址         |
| `1 << 12`  | NXPERM   | 执行不可执行页   | 否 | 取指地址         |
| `1 << 13`  | NWPERM   | 写不可写页     | 否 | 读写地址         |
| `1 << 14`  | NRPERM   | 读不可读页     | 否 | 读写地址         |
| `1 << 16`  | IGPTRAP  | 取指普通页缺失  | 否 | 取指地址         |
| `1 << 17`  | ISPTRAP  | 取指超页缺失    | 否 | 取指地址         |
| `1 << 18`  | IGPFTRAP | 取指普通页小页缺失 | 否 | 取指地址         |
| `1 << 19`  | ISPFTRAP | 取指超页小页缺失  | 否 | 取指地址         |
| `1 << 20`  | DGPTRAP  | 数据读写普通页缺失 | 否 | 读写地址         |
| `1 << 21`  | DSPTRAP  | 数据读写超页缺失  | 否 | 读写地址         |
| `1 << 22`  | DGPFTRAP | 数据读写普通页小页缺失 | 否 | 读写地址         |
| `1 << 23`  | DSPFTRAP | 数据读写超页小页缺失 | 否 | 读写地址         |

### ctx16 - performance counter

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 2 | cycle lo | ctx16_cycle_lo | 本地周期数低64位，每周期加1，溢出时高位（cycle hi）加1 |
| 8 | 3 | cycle hi | ctx16_cycle_hi | 本地周期数高64位，低64位（cycle lo）溢出时加1 |
| 8 | 4 | insn lo | ctx16_insn_lo | 取指令计数低64位，每执行一条指令加1，溢出时高位（insn hi）加1 |
| 8 | 5 | insn hi | ctx16_insn_hi | 取指令计数高64位，低64位（insn lo）溢出时加1 |
| 9 | 0 | watchdog pending | ctx16_watchdog_pending | 记录待处理的看门狗中断源，0表示无需处理，1表示待处理，缺省值为0；低8位分别记录对应的待处理的计数器中断源 |
| 9 | 1 | watchdog mask | ctx16_watchdog_mask | 看门狗掩码，0表示可以触发对应看门狗异常，1表示不能触发对应看门狗异常 |
| 9 | 2 | watchdog dir | ctx16_watchdog_dir | 0为递减，1为递增；若结果为0，则触发中断 |
| 9 | 8-15 | watchdog regs | ctx16_watchdog_regs[0..7] | 本地看门狗计数器，每周期递减或递增 |
| 10 | 0 | timer pending | ctx16_timer_pending | 记录待处理的定时器中断源，0表示无需处理，1表示待处理，缺省值为0；低8位分别记录对应的待处理的计数器中断源 |
| 10 | 1 | timer mask | ctx16_timer_mask | 定时器掩码，0表示可以触发对应定时器异常，1表示不能触发对应定时器异常 |
| 10 | 2 | timer dir | ctx16_timer_dir | 0为递减，1为递增；若结果为0，则触发中断 |
| 10 | 8-15 | timer regs | ctx16_timer_regs[0..7] | 本地定时器计数器，每周期递减或递增 |

**异常原因表**

| excp cause id | 名称          | 触发条件      | 是否可屏蔽 |
| --------   | ------      | --------- | ---------- |
| `1 << 0`   | CTXTRAP     | 功能调用      | 可 |
| `1 << 1`   | CTXMEM      | 访问核内地址空间故障 | 否 |
| `1 << 9`   | WATCHDOG    | 本地看门狗     | 可 |
| `1 << 10`  | TIMER       | 本地定时器     | 可 |

### ctx62 - uart

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | uart pending | ctx62_uart_pending | 记录待处理的异步中断源，0表示无需处理，1表示待处理，缺省值为0；高32位分别记录对应的待处理的中断源 |
| 8 | 1 | uart status | ctx62_uart_status | bit[i]=1表示对应uart有效，bit[i]=0表示对应uart无效；最多可支持32个uart（由硬件设置） |
| 32 | 0-63 | uart0 regs | ctx62_uart0_regs[0..63] | 参照硬件协议 |
| 33 | 0-63 | uart1 regs | ctx62_uart1_regs[0..63] | 参照硬件协议 |
| 34 | 0-63 | uart2 regs | ctx62_uart2_regs[0..63] | 参照硬件协议 |
| .. | ... | ... | ... | ... |
| 63 | 0-63 | uart31 regs | ctx62_uart31_regs[0..63] | 参照硬件协议 |

UART寄存器的读写操作通过 `ctx2rd`/`ctx2rc` 指令完成。若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号。

**异常原因表**

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------  | --------- | ---------- | ---------       |
| `1 << 0`   | CTXTRAP     | 功能调用      | 否 | 指令编码          |
| `1 << 1`   | CTXMEM  | 访问核内地址空间故障 | 否 | 访存地址 |
| `1 << 32`  | UART0   | UART0中断    | 可 |                  |
| `1 << 33`  | UART1   | UART1中断    | 可 |                  |
| `1 << 34`  | UART2   | UART2中断    | 可 |                  |
| ...        | ...     | ...        | 可 |                  |
| `1 << 63`  | UART31  | UART31中断   | 可 |                  |

### ctx63 - power management

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 说明 |
|----|----|---------|---------|------|
| 8 | 0 | pm pending | ctx63_pm_pending | 记录待处理的异步中断源，0表示无需处理，1表示待处理，缺省值为0 |
| 8 | 1 | power ctrl | ctx63_power_ctrl | 最低位写1，执行halt/poweroff |

**异常原因表**

| excp cause id | 名称          | 触发条件      | 是否可屏蔽 |
| --------   | ------      | --------- | ---------- |
| `1 << 0`   | CTXTRAP     | 功能调用      | 否 |
| `1 << 1`   | CTXMEM      | 访问核内地址空间故障 | 否 |
| `1 << 8`   | POWEROFF    | 硬件关机      | 否 |
| `1 << 9`   | HARD RESET  | 硬件重启      | 否 |
| `1 << 10`  | SOFT RESET  | 软件重启      | 可 |

## 5. Reset 行为

硬件复位后：

1. 运行模式初始化为 H-mode，`inner_ctx_num` 初始化为 ctx63，`inner_ctx_mask` 初始化为全 1（当前运行掩码屏蔽所有上下文环境；可通过 trap 或 escape 流程更新）
2. 所有 `global_ctx_mask` 初始化为全 1（所有上下文环境被屏蔽，无法触发异常）
3. `inner_inst_pointer` 跳转到 ctx63 的 `H-mode_excp_vector` 指示的地址（初始值为 `0xffff_ffff_0000`，为 DDR 未初始化前硬件可直接执行指令的一段地址空间）

软件的最小初始化流程：可以利用 ctx3 或 ctx63 的上下文环境进行模式切换。例如通过 ctx63 切换到 S-mode：

1. 设置 ctx63 的 `excp_prev_run_mode` = S-mode（值 2）
2. 设置 ctx63 的 `excp_cause_ip` = S-mode 入口物理地址（尚未开启 ptbr，应为物理地址）
3. 执行 `escape ctx63, 0` 切换到 S-mode

系统启动的完整示例代码如下：

```simrisc
; 将S-mode值（2）加载到rd2
setrd   rd2, 2
; 设置ctx63的excp_prev_run_mode为S-mode
ctx2rc  ctx63_excp_prev_run_mode, rd2

; 设置excp_prev_ctx_mask为全1（不允许任何上下文发生异常）
setrd   rd2, -1
ctx2rc  ctx63_excp_prev_ctx_mask, rd2

; 将主管模式入口地址加载到rd2，因尚未开启ptbr，应为物理地址
setrd   rd2, target_addr
; 设置ctx63的excp_cause_ip为主管模式入口地址
ctx2rc  ctx63_excp_cause_ip, rd2

; 执行 escape 跳转到主管模式入口地址，并切换到主管模式，同时，不允许任何上下文环境发生异常
escape  ctx63, 0
```

## 6. 异常进入与异常退出

trap 指令可以在任意运行模式下执行，陷入到任意已定义上下文环境中。若 ctxN 为 reserved 上下文（ctx5-15、ctx17-61），硬件触发 ILLI 异常。对于常见的操作系统而言，并不希望由 U-mode/B-mode 直接进入 ctx3-ctx63 的上下文环境，则需要在这些上下文环境的 TRAP 处理中，检查 `ctxN_excp_prev_run_mode`，如果异常前的运行模式为 U-mode/B-mode，则可按非法指令进行处理。

escape/ctxld/ctxst/ctx2rd/ctx2rc 指令同理：若 ctxN 为 reserved 上下文，触发 ILLI 异常。

escape 指令的第一个参数会指定 ctxN，通常该参数应该和当前的上下文环境编号相同，但是硬件实现并不检查其一致性，因此可以采用不同的上下文环境编号，从而可以跳过多层上下文环境的调用，直接跳到需要返回的指令指针。可以通过检查 `ctxN_trap_num + ctxN_excp_num` 是否与 `ctxN_escape_num` 相同，来判断是否有此类现象存在。

异常嵌套由软件解决：各上下文环境如可能发生同 ctx 嵌套异常，应在进入功能处理函数前保存当前异常现场（`excp_prev_*`、`excp_cause_*`），退出时恢复。硬件不阻止同 ctx 嵌套，但若软件未保存现场，再次进入会覆盖上一次的现场数据。

### 异常进入流程

X-mode（任意运行模式）下发生异常时，硬件自动执行以下操作序列：

1. **确定上下文环境**：
   - Trap指令触发的同步异常：根据trap指令的第一个参数 ctxN 作为陷入的上下文环境；若 ctxN 为 reserved 上下文，则改为触发 ILLI 异常，进入 ctx0-ctx3
   - escape/ctxld/ctxst 指令同理：若 ctxN 为 reserved 上下文，触发 ILLI 异常
   - 其它指令执行触发的同步异常：根据发生异常前的运行模式（U-mode/B-mode/S-mode/H-mode）分别判断进入 ctx0/ctx1/ctx2/ctx3 上下文环境
   - 访存触发的同步异常：判断应进入 ctx4 上下文环境
   - 异步中断：根据中断源判断进入对应的上下文环境
2. **判断是否为不可屏蔽异常**：检查 `ctxN_excp_cause_nonmaskable` 对应位，若置1则该异常不可屏蔽，跳过步骤3-5直接进入步骤6
3. **判断 inner_ctx_mask 是否屏蔽**：检查 `inner_ctx_mask` 第 ctxN 位，若为1则该上下文环境被当前运行掩码屏蔽
4. **判断 global_ctx_mask 是否屏蔽**：检查 `ctxN_x_mode_global_ctx_mask` 第 ctxN 位，若为1则该上下文环境被屏蔽
5. **判断异常原因是否被屏蔽**：检查 `ctxN_x_mode_excp_cause_mask` 对应位，若为1则该异常原因被屏蔽
    - 如果异常原因被屏蔽，则忽略此次异常
    - 同步异常若被屏蔽，则引发该异常的指令无法被正确执行，其行为等价于空操作（no-op），将导致软件逻辑不可预测，需审慎配置异常掩码
    - 异步中断若被屏蔽，则处于待处理状态（pending），并将对应位置1到 `ctxN_xxxx_pending` 寄存器中（OR语义，不影响其他pending位）。软件可通过写0清除对应pending位。
6. **更新陷入计数**：根据异常类型递增 `ctxN_trap_num`（trap 指令）或 `ctxN_excp_num`（其他异常）
7. **保存现场**：`ctxN_excp_prev_run_mode` 记录异常前的运行模式，`ctxN_excp_prev_ctx_mask` 保存异常前的上下文环境掩码
8. **模式切换**：将运行模式和上下文环境掩码改为 `ctxN_x_mode_switch_run_mode` 和 `ctxN_x_mode_switch_ctx_mask` 寄存器的值
9. **保存异常信息**：
    - `ctxN_excp_cause_ip`：发生异常的指令地址（同步异常为触发异常的指令地址，异步中断为下一条指令地址）
    - `ctxN_excp_cause_id`：异常编号
    - `ctxN_excp_cause_info`：异常辅助信息
10. **跳转至异常向量**：跳转到 `ctxN_x_mode_excp_vector` 寄存器指示的异常处理程序地址

```
// 注：伪代码中 cause 为位索引（0,1,2,...），非 one-hot 值；
//     异常原因表中 `1 << n` 的 n 即 cause 位索引。
// 1. 确定上下文环境
if cause == TRAP || cause == ESCAPE || cause == CTXLD || cause == CTXST:
    if ctxN ∈ {5..15, 17..61}:              // reserved上下文 → ILLI
        cause              <= ILLI
        temp_ctx_num       <= sync_ctx      // 进入当前运行模式对应的ctx0-3
    else:
        temp_ctx_num       <= ctxN
elif sync:
    case inner_run_mode of
        U-mode: temp_ctx_num <= 0
        B-mode: temp_ctx_num <= 1
        S-mode: temp_ctx_num <= 2
        H-mode: temp_ctx_num <= 3
elif mem_access:
    temp_ctx_num          <= 4                      // 访存异常 → ctx4
else:
    temp_ctx_num          <= intr_ctx               // 异步中断 → 硬件固定路由

// 2. 判断是否为不可屏蔽异常
if (ctxN_excp_cause_nonmaskable & (1 << cause)) == 0:

    // 3. 判断 inner_ctx_mask 是否屏蔽
    if (inner_ctx_mask & (1 << ctxN)) != 0:
        if sync:  instruction ← nop
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | (1 << cause)
        return

    // 4. 判断 global_ctx_mask 是否屏蔽
    if (ctxN_x_mode_global_ctx_mask & (1 << ctxN)) != 0:
        if sync:  instruction ← nop               // 同步异常被屏蔽 → no-op
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | (1 << cause) // 异步中断被屏蔽 → pending
        return

    // 5. 判断异常原因是否被屏蔽
    if (ctxN_x_mode_excp_cause_mask & (1 << cause)) != 0:
        if sync:  instruction ← nop
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | (1 << cause)
        return

// 6. 更新陷入计数
if cause == TRAP:
    ctxN_trap_num      <= ctxN_trap_num + 1
else:
    ctxN_excp_num      <= ctxN_excp_num + 1

// 7. 保存现场
ctxN_excp_prev_run_mode  <= inner_run_mode
ctxN_excp_prev_ctx_mask  <= inner_ctx_mask

// 8. 模式切换
inner_run_mode           <= ctxN_x_mode_switch_run_mode
inner_ctx_mask           <= ctxN_x_mode_switch_ctx_mask
inner_ctx_num            <= temp_ctx_num

// 9. 保存异常信息
ctxN_excp_cause_ip       <= inner_excp_cause_ip     // 同步异常为触发指令地址，异步中断为下一条指令地址
ctxN_excp_cause_id       <= inner_excp_cause_id     // 异常编号
ctxN_excp_cause_info     <= inner_excp_cause_info   // 异常辅助信息

// 10. 跳转至异常向量
inner_inst_pointer           <= ctxN_x_mode_excp_vector
```

### 异常退出流程

通过 `escape` 指令完成异常退出。`escape` 指令编码中指定了上下文环境编号 `ctxN`。下面的步骤和伪代码描述 `escape` 指令的硬件语义：

1. **恢复上下文环境掩码**：根据 `ctxN_excp_prev_ctx_mask` 寄存器的值恢复上下文环境掩码
2. **恢复运行模式**：依据 `ctxN_excp_prev_run_mode` 还原为异常发生前的运行模式
3. **更新退出计数**：`ctxN_escape_num` 递增 1
4. **计算返回地址并跳转**：根据 `ctxN_excp_cause_ip` 寄存器的地址和 `escape` 指令的 `imms18`（指令字偏移）作为偏移值，计算出返回地址并跳转

```
// 1. 恢复上下文环境掩码
inner_ctx_mask               <= ctxN_excp_prev_ctx_mask
// 2. 恢复运行模式
inner_run_mode               <= ctxN_excp_prev_run_mode
// 3. 更新退出计数
ctxN_escape_num             <= ctxN_escape_num + 1
// 4. 计算返回地址并跳转
inner_inst_pointer           <= ctxN_excp_cause_ip + (imms18 << 2)
```

## 7. 代码示例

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

    ; 允许ctx0/ctx16/ctx62从U-mode触发ctx2（清除对应位）
    ctx2rd  ctx2_u_mode_global_ctx_mask, rd2
    setrd   rd3, ~(1<<0 | 1<<16 | 1<<62)
    and     rd2, rd2, rd3
    ctx2rc  ctx2_u_mode_global_ctx_mask, rd2

    ; 允许ctx16/ctx62从S-mode触发ctx2（清除对应位）
    ctx2rd  ctx2_s_mode_global_ctx_mask, rd2
    setrd   rd3, ~(1<<16 | 1<<62)
    and     rd2, rd2, rd3
    ctx2rc  ctx2_s_mode_global_ctx_mask, rd2

; ===== ctx0异常向量入口（U-mode） =====
ctx0_u_mode_excp_handler:
    ; 读取异常原因
    ctx2rd  ctx0_excp_cause_id, rd2

    ; 判断异常类型并分发
    setrd   rd3, 32768                              ; TRAP (1<<15)
    breq    rd2, rd3, syscall_handler
    setrd   rd3, 2
    breq    rd2, rd3, illi_handler                  ; ILLI (1<<1)
    setrd   rd3, 8
    breq    rd2, rd3, fpexcp_handler                  ; FPEXCP (1<<3)
    ; 默认：未处理异常
    escape  ctx0, 1

; ===== ctx16异常向量入口（U-mode） =====
ctx16_u_mode_excp_handler:
    ctx2rd  ctx16_excp_cause_id, rd2
    setrd   rd3, 512
    breq    rd2, rd3, watchdog_handler    ; WATCHDOG
    setrd   rd3, 1024
    breq    rd2, rd3, timer_handler       ; TIMER
    escape  ctx16, 0

; ===== ctx16异常向量入口（S-mode） =====
ctx16_s_mode_excp_handler:
    ctx2rd  ctx16_excp_cause_id, rd2
    setrd   rd3, 512
    breq    rd2, rd3, watchdog_handler    ; WATCHDOG
    setrd   rd3, 1024
    breq    rd2, rd3, timer_handler       ; TIMER
    escape  ctx16, 0

; ===== ctx62异常向量入口（U-mode） =====
ctx62_u_mode_excp_handler:
    ctx2rd  ctx62_excp_cause_id, rd2
    ; UART中断根据中断源分发
    ; bit 32-63 对应 UART0-UART31
    escape  ctx62, 0

; ===== ctx62异常向量入口（S-mode） =====
ctx62_s_mode_excp_handler:
    ctx2rd  ctx62_excp_cause_id, rd2
    ; UART中断根据中断源分发
    ; bit 32-63 对应 UART0-UART31
    escape  ctx62, 0

; ===== 异常处理函数 =====
syscall_handler:
    ; ... 处理系统调用 ...
    escape  ctx0, 1

illi_handler:
    ; 处理非法指令异常（跳过非法指令）
    escape  ctx0, 1

fpexcp_handler:
    ; 处理浮点异常
    escape  ctx0, 1

watchdog_handler:
    ; 处理看门狗中断
    escape  ctx16, 0

timer_handler:
    ; 处理定时器中断
    escape  ctx16, 0
```

### 示例：TLB无效化

通过向 `ctx4_tlb_invalid_addr` 写入虚拟地址使对应TLB表项无效。缺省失效区域为普通页大小（64K），可通过 `ctx4_tlb_invalid_size` 指定区域大小。

```simrisc
; 使虚拟地址 addr 对应的单个普通页TLB表项无效
ctx2rc  ctx4_tlb_invalid_addr, rd_addr

; 使虚拟地址 addr 对应的扩展区域TLB表项无效
ctx2rc  ctx4_tlb_invalid_size, rd_size
ctx2rc  ctx4_tlb_invalid_addr, rd_addr

; 使对应ptbr的所有TLB表项无效（包括global位为1的TLB表项）
setrd   rd_size, 2^42
ctx2rc  ctx4_tlb_invalid_size, rd_size
ctx2rc  ctx4_tlb_invalid_addr, rd_addr

; 使所有ptbr的所有TLB表项无效（包括global位为1的TLB表项）
setrd   rd_size, 2^48
ctx2rc  ctx4_tlb_invalid_size, rd_size
ctx2rc  ctx4_tlb_invalid_addr, rd_addr
```

### 示例：定时器配置

通过配置ctx16（性能计数部件）的相关寄存器实现定时器功能。`ctx16_timer_dir` 和 `ctx16_timer_mask` 均为按位掩码寄存器，每位对应一个定时器。

下面的示例是对0号定时器的配置。

```simrisc
; 读出timer_dir当前值，将第0位置0（递减），再写回
ctx2rd  ctx16_timer_dir, rd2
setrd   rd3, ~(1<<0)
and     rd2, rd2, rd3
ctx2rc  ctx16_timer_dir, rd2

; 设置定时器0的初始值（rc=8对应定时器0）
ctx2rc  ctx16_timer_regs[0], rd_timer0_counter

; 读出timer_mask当前值，将第0位清零（允许触发），再写回
ctx2rd  ctx16_timer_mask, rd2
setrd   rd3, ~(1<<0)
and     rd2, rd2, rd3
ctx2rc  ctx16_timer_mask, rd2
```

### 示例：电源关闭

通过向 `ctx63_power_ctrl` 写入1关闭系统电源：

```simrisc
; 将1赋值给rd2
setrd   rd2, 1

; 写入power control寄存器，关闭系统电源
ctx2rc  ctx63_power_ctrl, rd2
```
# DADAO Supervisor Execution Environment（SEE）

> **版本：0.6**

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

虚拟地址空间有效位数为 48 位，物理地址空间的有效位数为 64 位。虚拟地址的高 16 位（bits[63:48]）在地址转换过程中被硬件忽略，寄存器中保持原值不变。

#### 1.2.1 超页的地址转换

48位的虚拟地址划分为三个字段：

- `VA[47:42]` -> PTBR index（64 个寄存器，每个寄存器存放一级页表的物理页号，即 `bits[63:16]` ）
- `VA[41:29]` -> L1 index（一级页表的索引，每个一级页表 2^13 个页表项，每个表项 8 字节，即 64KiB）
- `VA[28:00]` -> 页内偏移（超页的页内偏移为 29 位，即 512MiB）

虚拟地址到物理地址的转换分为四步：

**第一步：访问 PTBR**

- 首先，检查当前运行模式是否允许访问该 PTBR 对应的地址空间 —— 通过 `ctx4_ptbr_u/b/s/h_mode_perm` 寄存器判断。
  - 若不允许，触发 NUPERM/NBPERM/NSPERM/NHPERM 异常。
- 其次，检查 `ctx4_ptbr_enable` 寄存器中的该 PTBR 对应位是否为 0，若为 0，则不进行地址转换，直接使用 48 位地址访问核芯内部资源。
- 最后，根据 `VA[47:42]` 选择对应的 `ctx4_ptbr_regs` ，该 PTBR 提供 64 位一级页表基地址（bits[63:16] × 64KiB 对齐）。

**第二步：TLB 查找**

- 若 `ctx5_tlb_enable` 对应位置 1，则查 TLB。以 `VA[47:42]` 选择对应 TLB 集合，集合内以 L1 index（`VA[41:29]`）作为索引键。
- 若 TLB 命中且权限符合，则跳过第三步（页表步进），直接进入第四步（形成最终物理地址）。
- 若 TLB 未命中，则继续执行第三步。步进完成后将结果填入对应集合的 TLB。

**第三步：页表步进**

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

虚拟地址到物理地址的转换分为四步：

**第一步：访问 PTBR**

- 首先，检查当前运行模式是否允许访问该 PTBR 对应的地址空间 —— 通过 `ctx4_ptbr_u/b/s/h_mode_perm` 寄存器判断。
  - 若不允许，触发 NUPERM/NBPERM/NSPERM/NHPERM 异常。
- 其次，检查 `ctx4_ptbr_enable` 寄存器中的该 PTBR 对应位是否为 0，若为 0，则不进行地址转换，直接使用 48 位地址访问核芯内部资源。
- 最后，根据 `VA[47:42]` 选择对应的 `ctx4_ptbr_regs` ，该 PTBR 提供 64 位一级页表基地址（bits[63:16] × 64KiB 对齐）。

**第二步：TLB 查找**

- 若 `ctx5_tlb_enable` 对应位置 1，则查 TLB。以 `VA[47:42]` 选择对应 TLB 集合，集合内以 L1 index（`VA[41:29]`）和 L2 index（`VA[28:16]`）作为索引键。
- 若 TLB 命中且权限符合，则跳过第三步（页表步进），直接进入第四步（形成最终物理地址）。
- 若 TLB 未命中，则继续执行第三步。步进完成后将结果填入对应集合的 TLB。

**第三步：页表步进**

- 用 `VA[41:29]` × 8 计算 L1 页表项偏移，读取 8 字节。
- 若 Superpage 位为 1，则为一级页表 + 超页，参见 超页的地址转换。
- 若 Present 位为 0，且 Superpage 位为 0，则触发 IGPTRAP/DGPTRAP 异常。
- 生成二级页表的访问地址，读取 8 字节：
  - 根据 `VA[47:42]` 选择对应 `ctx4_pthi` 作为高 16 位，即 `L2PA[63:48]`（pthi 用于页表结构的物理地址高位，与第四步最终数据页物理地址使用的 pahi 不同）
  - 根据 L1 页表项得到的 PPN ，作为中间 32 位，即 `L2PA[47:16]`
  - 用 `VA[28:16]` × 8 计算二级页表的索引，即 L2 页表项偏移 `L2PA[15:3]`
- 若 Present 位为 0，则触发 IGPTRAP/DGPTRAP 异常。
- 若 Present 位为 1，则进一步检查 GPF 字段中对应小页的标记位；若对应位为 0，则触发 IGPFTRAP/DGPFTRAP 异常。
- 若 Present 位为 1，且 GPF 字段中对应小页的标记位为 1，则检查读/写/执行权限，若权限不符，则触发 NRPERM/NWPERM/NXPERM 异常。
  - 权限检查（R/W/X）也可在地址计算完成后进行。

**第四步：形成最终物理地址**

- 64 位物理地址由以下三部分拼接而成：
  - 根据 `VA[47:42]` 选择对应 `ctx4_pahi` 作为高 16 位，即 `PA[63:48]`
  - 根据 L2 页表项得到的 PPN ，共32位，得到 `PA[47:16]`
  - 因为是普通页，其虚拟地址的页内偏移 `VA[15:00]` 即为物理地址的页内偏移 `PA[15:00]`。

#### 1.2.3 一级页表条目格式

**下一级为二级页表时**

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[63:48] | 保留         | —      | 须写 0 |
| bits[47:16] | 物理页号     | PPN    | 指向二级页表，64KiB对齐 |
| bits[15:2]  | 保留         | —      | 须写 0 |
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
| bit3        | Access      | A      | 0未被访问，1有访问         |
| bit2        | Dirty       | D      | 0未被修改，1有修改         |
| bit1        | Superpage   | SP = 1 | 0不是超页，1是超页（仅L1时有效） |
| bit0        | Present     | P      | 0无效，1有效            |

超页大小为2^29字节（512 MiB），划分为8个小页，每个小页大小为2^26字节（64 MiB）。超页的虚拟地址和物理地址需要 512 MiB 对齐，其内部小页 64 MiB 对齐。

物理超页分配由操作系统负责预留对应的物理地址空间；物理超页从外存加载时，由操作系统决定具体加载的小页位置与数量。

A 位和 D 位为访问和修改标记，由硬件负责更新。硬件在更新 TLB 内条目的同时，对主存中的 PTE 表项执行原子读-修改-写，将对应位置 1。

#### 1.2.4 二级页表条目格式

| 位           | 含义        | 英文缩写 | 说明                 |
| ----------- | ----------- | ------ | ------------------ |
| bits[63:56] | 小页在内存标记 | GPF     | GPF字段的每一位对应一个小页是否在内存中，0不在内存，1在内存 |
| bits[47:16] | 物理页号  | PPN    | 指向物理页，64KiB对齐；非对齐的低位强制清零 |
| bit7        | READ        | R      | 0不可读，1可读           |
| bit6        | WRITE       | W      | 0不可写，1可写           |
| bit5        | EXEC        | X      | 0不可执行，1可执行         |
| bit3        | Access      | A      | 0未被访问，1有访问         |
| bit2        | Dirty       | D      | 0未被修改，1有修改         |
| bit0        | Present     | P      | 0无效，1有效            |

A 位和 D 位为访问和修改标记，由硬件负责更新。硬件在更新 TLB 内条目的同时，对主存中的 PTE 表项执行原子读-修改-写，将对应位置 1。

普通页大小为2^16字节（64 KiB），划分为8个小页（SPF, Page Fragment），每个小页大小为2^13字节（8 KiB）。普通页的虚拟地址和物理地址需要 64 KiB 对齐，其内部小页 8 KiB 对齐。

物理页分配由操作系统负责预留对应的物理地址空间；物理页从外存加载时，由操作系统决定具体加载的小页位置与数量。

#### 1.2.5 操作系统页管理

**Global 位**

页表项中不再设置 Global 位。TLB 按 VA[47:42]（PTBR 索引）划分为 64 个独立集合，每个 PTBR 独占一个集合。进程切换时，只需 invalid 该 PTBR 对应集合的 TLB 表项，其他 PTBR 的 TLB 缓存不受影响。需要在多个地址空间共享的页（如内核页），在各 PTBR 各自的页表中映射相同物理页即可，无需 G 位标记。

**小页（Fragment）**

超页（512 MiB）和普通页（64 KiB）均划分为 8 个小页，分别由 L1 PTE 的 SPF 字段和 L2 PTE 的 GPF 字段指示各小页是否已在物理内存中。Fragment 机制节省外存 I/O 而非物理内存——物理页完整空间须预先分配。若操作系统不需要按需加载，可将 SPF/GPF 全部置 1，此时等同于无 fragment 的整页加载。

**进程上下文切换**

操作系统在切换进程时须执行以下步骤：

1. 通过 ctx5 将旧进程的 PTBR 对应 TLB 集合 invalid（`tlb_addr_start[47:42]` = 旧 PTBR 编号，`tlb_addr_size` = 2^42）
2. 通过 ctx4 设置新进程的 PTBR（`SBI_SET_PTBR`）
3. 通过 ctx5 使能新 PTBR 的 TLB（设置 `ctx5_tlb_enable` 对应位置 1）
4. 保存和恢复暂存寄存器（cg6）

#### 1.2.6 异常检查优先级

当多个异常条件同时满足时，硬件按以下顺序检查，触发第一个满足条件的异常：

1. PTBR 模式权限不符 → NUPERM/NBPERM/NSPERM/NHPERM
2. L1 Present = 0 → IGPTRAP/DGPTRAP（超页则 ISPTRAP/DSPTRAP）
3. L1 Present = 1, Fragment 位 = 0 → 对应 I/DPFTRAP
4. L2 Present = 0（普通页）→ IGPTRAP/DGPTRAP
5. L2 Fragment 位 = 0（普通页）→ 对应 I/DPFTRAP
6. 权限不符（R/W/X）→ NRPERM/NWPERM/NXPERM

仅触发优先级最高的异常，后续检查不再执行。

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
| ctx4 | address translation | 地址转换部件，管理页表 |
| ctx5 | TLB management | TLB 管理，提供 TLB 刷新/无效化等操作 |
| ctx6 | cache organization | Cache 管理，提供指令和数据 Cache 的控制 |
| ctx7-ctx15 | reserved | 保留，未定义。trap/escape/ctxld/ctxst/ctx2rd/ctx2rc 指定该上下文时触发 ILLI 异常 |
| ctx16 | hart management | Hart 管理，提供 hart ID 和本地计数 |
| ctx17 | last level cache | 最后一级缓存管理，跨 hart 共享 |
| ctx18 | memory management | 存储器管理，定义物理存储器的属性和存储序 |
| ctx19 | timer/counter | 定时器/计数器，提供本地定时器和看门狗 |
| ctx20-ctx61 | reserved | 保留，未定义。trap/escape/ctxld/ctxst/ctx2rd/ctx2rc 指定该上下文时触发 ILLI 异常 |
| ctx62 | uart | 串口控制器，最多支持32个UART |
| ctx63 | power management | 电源管理，支持halt/poweroff |

所有资源管理都在某个上下文环境中进行，因此，异常的进入和退出也都隶属于某个上下文环境。

- 指令执行过程中，核芯触发的同步异常，根据指令执行时的运行模式，分别由 ctx0-ctx3 进行异常处理
- 地址转换过程中，地址转换部件触发的异常，由 ctx4 进行异常处理
- 外部中断触发的异常，根据中断源，分别由相应的上下文环境进行处理

多核系统中各资源的作用域：

| 资源 | 作用域 |
|------|:--:|
| rd/rb/rf/ra、inner_run_mode、inner_ctx_num、inner_ctx_mask | per-hart |
| ctx0-ctx15 | per-hart |
| ctx16-ctx63 | per-system |

## 3. 共有寄存器设计规范

cg0-cg7 为共有寄存器设计，不同的上下文环境设计规范相同。`X-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享此类寄存器。

### U-mode 寄存器

每个上下文环境中针对用户模式（U-mode）有以下5个寄存器（cg=0）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 0 | 1 | U-mode global ctx mask | ctxN_u_mode_global_ctx_mask | 全1 | RW | 全局上下文环境掩码，0=可触发，1=屏蔽 |
| 0 | 8 | U-mode switch run mode | ctxN_u_mode_switch_run_mode | 2 (S-mode) | RW | 从U-mode陷入时切换的运行模式 |
| 0 | 9 | U-mode switch ctx mask | ctxN_u_mode_switch_ctx_mask | 全1 | RW | 从U-mode陷入时采用的异常掩码，0=可触发，1=屏蔽 |
| 0 | 10 | U-mode excp vector | ctxN_u_mode_excp_vector | 0 | RW | 从U-mode陷入时的异常向量入口地址 |
| 0 | 11 | U-mode excp cause mask | ctxN_u_mode_excp_cause_mask | 全1 | RW | U-mode异常原因掩码，0=可触发，1=屏蔽 |

`U-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

为支持用户程序通过系统调用陷入操作系统内核，硬件应至少支持 `ctx0_u_mode_*` 这一组寄存器或 `ctx2_u_mode_*` 这一组寄存器。

### B-mode 寄存器

B-mode 为受限用户模式沙盒，MVP 阶段与 U-mode 行为一致。受限规则（如禁止指令、二阶段翻译等）留待后续版本定义。

每个上下文环境中针对沙盒模式（B-mode）有以下5个寄存器（cg=1）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 1 | 1 | B-mode global ctx mask | ctxN_b_mode_global_ctx_mask | 全1 | RW | 全局上下文环境掩码，0=可触发，1=屏蔽 |
| 1 | 8 | B-mode switch run mode | ctxN_b_mode_switch_run_mode | 2 (S-mode) | RW | 从B-mode陷入时切换的运行模式 |
| 1 | 9 | B-mode switch ctx mask | ctxN_b_mode_switch_ctx_mask | 全1 | RW | 从B-mode陷入时采用的异常掩码，0=可触发，1=屏蔽 |
| 1 | 10 | B-mode excp vector | ctxN_b_mode_excp_vector | 0 | RW | 从B-mode陷入时的异常向量入口地址 |
| 1 | 11 | B-mode excp cause mask | ctxN_b_mode_excp_cause_mask | 全1 | RW | B-mode异常原因掩码，0=可触发，1=屏蔽 |

`B-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### S-mode 寄存器

每个上下文环境中针对主管模式（S-mode）有以下5个寄存器（cg=2）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 2 | 1 | S-mode global ctx mask | ctxN_s_mode_global_ctx_mask | 全1 | RW | 全局上下文环境掩码，0=可触发，1=屏蔽 |
| 2 | 8 | S-mode switch run mode | ctxN_s_mode_switch_run_mode | 2 (S-mode) | RW | 从S-mode陷入时切换的运行模式 |
| 2 | 9 | S-mode switch ctx mask | ctxN_s_mode_switch_ctx_mask | 全1 | RW | 从S-mode陷入时采用的异常掩码，0=可触发，1=屏蔽 |
| 2 | 10 | S-mode excp vector | ctxN_s_mode_excp_vector | 0 | RW | 从S-mode陷入时的异常向量入口地址 |
| 2 | 11 | S-mode excp cause mask | ctxN_s_mode_excp_cause_mask | 全1 | RW | S-mode异常原因掩码，0=可触发，1=屏蔽 |

`S-mode global` 开头的寄存器为全局寄存器，即所有上下文环境共享同一个寄存器。

### H-mode 寄存器

H-mode 寄存器（cg=3）定义见 HEE 文档 §1。

### 上下文环境配置寄存器

每个上下文环境都有以下6个通用寄存器（cg=4）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 4 | 0 | ctx id | ctxN_id | — | RO | 上下文环境标识符 |
| 4 | 1 | ctx version | ctxN_version | — | RO | 版本号 |
| 4 | 2 | ctx trap num | ctxN_trap_num | 0 | HW | trap指令陷入该上下文环境的次数 |
| 4 | 3 | ctx excp num | ctxN_excp_num | 0 | HW | 非trap指令陷入该上下文环境的次数 |
| 4 | 4 | ctx escape num | ctxN_escape_num | 0 | HW | escape退出该上下文环境的次数 |
| 4 | 6 | ctx scratch regs num | ctxN_scratch_regs_num | — | RO | 暂存寄存器数量，至少2，最多64 |

### 异常现场寄存器

每个上下文环境都有以下6个异常寄存器（cg=5）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 5 | 0 | excp prev run mode | ctxN_excp_prev_run_mode | 0 | RW | 异常前运行模式，硬件陷入时保存，软件可写 |
| 5 | 1 | excp prev ctx mask | ctxN_excp_prev_ctx_mask | 0 | RW | 异常前上下文掩码，硬件陷入时保存，软件可写 |
| 5 | 2 | excp cause id | ctxN_excp_cause_id | 0 | HW | 异常原因编号（one-hot），硬件在异常进入时写入 |
| 5 | 3 | excp cause ip | ctxN_excp_cause_ip | 0 | RW | 异常发生前的指令指针，硬件陷入时保存，软件可写 |
| 5 | 4 | excp cause info | ctxN_excp_cause_info | 0 | HW | 发生异常的辅助信息 |
| 5 | 63 | excp cause nonmaskable | ctxN_excp_cause_nonmaskable | — | RO | 不可屏蔽异常掩码，硬件根据异常原因表静态设置 |

所有异常原因编码为 one-hot（64 位），各上下文环境的异常原因表定义该上下文环境可处理的异常位。表中未列出的位属于保留或未使用，若硬件错误触发此类位，表示该上下文环境出现不可恢复的错误。`1 << 3` 至 `1 << 7` 保留用于未来扩展（debug 异常等）。

### 暂存寄存器

每个上下文环境都有暂存寄存器（cg=6），数量由 `ctxN_scratch_regs_num`（cg=4, rc=6）指定，硬件实现至少 2 个、最多 64 个。

暂存寄存器从 rc=0 开始连续分配。`ctxN_scratch_regs_num` = N 时，有效的暂存寄存器为 rc=0 至 rc=N−1。读写不存在或超出数量的暂存寄存器（rc ≥ N）触发 CTXREG 异常。

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 6 | 0−(N−1) | scratch regs | ctxN_scratch_regs[0..N−1] | 未定义 | RW | 暂存寄存器（软件用） |

### 内部存储（SRAM）

每个上下文环境可根据自身需求实现零个或多个内部存储块（SRAM），用于 ctxld/ctxst 指令在内存与上下文内部之间的批量数据传输。

- 内部存储块的数量与每块大小由各上下文环境的硬件实现决定，与暂存寄存器（cg6）无关联。
- 每块为一段连续的字节可寻址空间，大小按 64 字节对齐。
- ctxld/ctxst 通过 ctxN_sram_block_sel 选择目标块，通过 ctxN_sram_addr 指定块内传输起始偏移。

### 内部存储控制寄存器

每个上下文环境都有以下内部存储控制寄存器（cg=7）：

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 7 | 0 | ctx sram block select | ctxN_sram_block_sel | 0 | RW | ctxld/ctxst 的目标内部存储块编号 |
| 7 | 1 | ctx sram address | ctxN_sram_addr | 0 | RW | 块内字节偏移（64字节对齐） |

## 4. 专有寄存器设计规范

cg8-cg63 为专有寄存器设计，不同的上下文环境设计规范不同。此外，不同上下文的异常编号不同，也在这部分分别说明。

### ctx0-ctx3 - user/sandbox/supervisor/hypervisor monitor

四种运行模式的异常原因编码基本一致。ctx3 的详细定义见 HEE 文档 §2。

**异常原因表**

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info                |
| --------   | ------  | --------- | ---------- | ---------                   |
| `1 << 0`   | CTXTRAP | 功能调用      | 否 | 指令编码                        |
| `1 << 1`   | CTXMEM  | 访问核内地址空间故障 | 否 | 访存地址                        |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |
| `1 << 8`   | ILLI    | 非法指令      | 否 | 指令编码                        |
| `1 << 9`   | UNDI    | 未定义指令     | 否 | 指令编码                        |
| `1 << 10`  | FPEXCP  | 浮点异常      | 可 | 异常结果（浮点运算部件给出，通常为qNaN或sNaN） |
| `1 << 11`  | RASOF   | RAS上溢     | 否 | 准备压栈的返回地址                   |
| `1 << 12`  | RASUF   | RAS下溢     | 否 | 全零（无效）                      |

### ctx4 - address translation

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | ptbr u-mode perm | ctx4_ptbr_u_mode_perm | 全0 | RW | U-mode的PTBR权限位图，0=禁止，1=允许 |
| 8 | 1 | ptbr b-mode perm | ctx4_ptbr_b_mode_perm | 全0 | RW | B-mode的PTBR权限位图 |
| 8 | 2 | ptbr s-mode perm | ctx4_ptbr_s_mode_perm | 全1 | RW | S-mode的PTBR权限位图 |
| 8 | 3 | ptbr h-mode perm | ctx4_ptbr_h_mode_perm | 全1 | RW | H-mode的PTBR权限位图 |
| 8 | 8 | ptbr enable | ctx4_ptbr_enable | 全0 | RW | PTBR使能位图，0=disable，1=enable |
| 9 | 0-63 | ptbr regs | ctx4_ptbr_regs[0..63] | 0 | RW | 页表基地址，bits[63:16]×64KiB对齐 |
| 10 | 0-63 | pthi regs | ctx4_pthi_regs[0..63] | 0 | RW | 页表结构物理地址高16位 |
| 11 | 0-63 | pahi regs | ctx4_pahi_regs[0..63] | 0 | RW | 物理地址高16位 |

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |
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

### ctx5 - TLB management

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | tlb exist | ctx5_tlb_exist | — | RO | 硬件设置，指示对应VA空间是否有TLB |
| 8 | 8 | tlb enable | ctx5_tlb_enable | 同 tlb_exist | RW | 软件配置，0=关闭，1=开启 |
| 12 | 0 | tlb control | ctx5_tlb_control | 0 | WO | bit0=invalid all；bit1=invalid by addr range |
| 12 | 2 | tlb addr start | ctx5_tlb_addr_start | 0 | RW | TLB操作的起始虚拟地址 |
| 12 | 3 | tlb addr size | ctx5_tlb_addr_size | 64K | RW | TLB操作的地址范围大小 |

TLB 按虚拟地址的 VA[47:42]（PTBR 索引）划分为 64 个独立集合，每个集合对应一个 PTBR 的 TLB 表项。硬件实现可简化集合数量，但必须与软件约定一致。

TLB 操作的目标集合由 `tlb_addr_start[47:42]` 指定，集合内的 VA 范围由 `tlb_addr_start[41:16]` 和 `tlb_addr_size` 限定。invalid all 操作作用于全部 64 个集合。

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |

### ctx6 - cache organization

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | cache exist | ctx6_cache_exist | — | RO | 硬件设置，指示对应VA空间是否有cache |
| 8 | 8 | cache enable | ctx6_cache_enable | 同 cache_exist | RW | 软件配置，0=关闭，1=开启 |
| 8 | 9 | cache ctrl | ctx6_cache_ctrl | 0 | WO | bit0=invalid icache；bit1=invalid dcache；bit2=flush dcache |

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |


### ctx16 - hart management

管理独立的指令流水线（hart）。多核时每个 hart 有独立的 ctx16。

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | hart id | ctx16_hart_id | — | RO | 硬件设置，hart 编号（0-based） |
| 8 | 2 | cycle lo | ctx16_cycle_lo | 0 | RO | 本地周期数低64位 |
| 8 | 3 | cycle hi | ctx16_cycle_hi | 0 | RO | 本地周期数高64位 |
| 8 | 4 | insn lo | ctx16_insn_lo | 0 | RO | 指令计数低64位 |
| 8 | 5 | insn hi | ctx16_insn_hi | 0 | RO | 指令计数高64位 |

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |
| `1 << 8`   | IPI       | 核间中断      | 可 |                  |

### ctx17 - last level cache

最后一级缓存（LLC）管理，跨 hart 共享。

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | llc exist | ctx17_llc_exist | — | RO | 硬件设置，指示是否有 LLC |
| 8 | 8 | llc ctrl | ctx17_llc_ctrl | 0 | WO | bit0=invalid all LLC |

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |

### ctx18 - memory management

ctx7 管理物理存储器（Physical Memory, PM）区域，最多支持 64 个不连续 PM 区域。PM 仅指普通 DRAM 存储器，与 device 或 MMIO 无关——device 的存储空间由各设备上下文环境自行管理。

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | pm exist | ctx18_pm_exist | — | RO | 硬件设置，指示PM区域是否存在 |
| 12 | 0-63 | pm start | ctx18_pm_start[0..63] | 0 | RW | PM区域起始物理地址 |
| 13 | 0-63 | pm size | ctx18_pm_size[0..63] | 0 | RW | PM区域大小（0=未使用） |
| 14 | 0-63 | pm attr | ctx18_pm_attr[0..63] | 0 | RW | bit0=prefetchable，bit1=coherent |

多个 PM 区域可以不连续。若区域地址重叠，按编号小的优先级高。硬件访问物理地址时，按 PM 编号从 0 开始匹配，匹配到的第一个区域的属性决定该访问的行为（预取策略、Cache 一致性等）。

**异常原因表**

| excp cause id | 名称     | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------ | --------- | ---------- | ---------    |
| `1 << 0`   | CTXTRAP  | 功能调用      | 否 | 指令编码         |
| `1 << 1`   | CTXMEM   | 访问核内地址空间故障 | 否 | 访存地址         |
| `1 << 2`   | CTXREG   | 非法上下文寄存器访问 | 否 | 指令编码         |

> shareability、inner/outer cacheability 等进阶属性留待多核 SMP 阶段再定义。当前单核 MVP 仅需 prefetchable 和 coherent 位即可满足。

### ctx19 - timer/counter

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 9 | 0 | watchdog pending | ctx19_watchdog_pending | 0 | RW | 待处理看门狗中断源，写0清位 |
| 9 | 1 | watchdog mask | ctx19_watchdog_mask | — | RW | 看门狗掩码，0=可触发，1=屏蔽 |
| 9 | 7 | watchdog ctrl | ctx19_watchdog_ctrl | 0 | RW | bit0=enable，bit1=mode，bit2=dir |
| 9 | 8-15 | watchdog regs | ctx19_watchdog_regs[0..7] | 0 | RW | 看门狗计数器 |
| 10 | 0 | timer pending | ctx19_timer_pending | 0 | RW | 待处理定时器中断源，写0清位 |
| 10 | 1 | timer mask | ctx19_timer_mask | — | RW | 定时器掩码，0=可触发，1=屏蔽 |
| 10 | 7 | timer ctrl | ctx19_timer_ctrl | 0 | RW | bit0=enable，bit1=mode，bit2=dir |
| 10 | 8-15 | timer regs | ctx19_timer_regs[0..7] | 0 | RW | 定时器计数器 |

**异常原因表**

| excp cause id | 名称          | 触发条件      | 是否可屏蔽 |
| --------   | ------      | --------- | ---------- |
| `1 << 0`   | CTXTRAP     | 功能调用      | 否 |
| `1 << 1`   | CTXMEM      | 访问核内地址空间故障 | 否 |
| `1 << 2`   | CTXREG      | 非法上下文寄存器访问 | 否 |
| `1 << 9`   | WATCHDOG    | 本地看门狗     | 可 |
| `1 << 10`  | TIMER       | 本地定时器     | 可 |

### ctx62 - uart

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | uart pending | ctx62_uart_pending | 0 | RW | 待处理UART中断源，写0清位 |
| 8 | 1 | uart exist | ctx62_uart_exist | — | RO | 硬件设置，指示UART是否有效 |
| 32 | 0-63 | uart0 regs | ctx62_uart0_regs[0..63] | — | RW | 参照硬件协议 |
| 33 | 0-63 | uart1 regs | ctx62_uart1_regs[0..63] | — | RW | 参照硬件协议 |
| ... | ... | ... | ... | ... | ... | ... |
| 63 | 0-63 | uart31 regs | ctx62_uart31_regs[0..63] | — | RW | 参照硬件协议 |

UART寄存器的读写操作通过 `ctx2rd`/`ctx2rc` 指令完成。若寄存器的读写宽度为8位或16位，则单独分配一个64位寄存器号。

**异常原因表**

| excp cause id | 名称      | 触发条件      | 是否可屏蔽 | excp cause info |
| --------   | ------  | --------- | ---------- | ---------       |
| `1 << 0`   | CTXTRAP     | 功能调用      | 否 | 指令编码          |
| `1 << 1`   | CTXMEM  | 访问核内地址空间故障 | 否 | 访存地址 |
| `1 << 2`   | CTXREG  | 非法上下文寄存器访问 | 否 | 访存地址 |
| `1 << 32`  | UART0   | UART0中断    | 可 |                  |
| `1 << 33`  | UART1   | UART1中断    | 可 |                  |
| `1 << 34`  | UART2   | UART2中断    | 可 |                  |
| ...        | ...     | ...        | 可 |                  |
| `1 << 63`  | UART31  | UART31中断   | 可 |                  |

### ctx63 - power management

**专有寄存器表**

| cg | rc | 寄存器名 | regname | 初始值 | 访问 | 说明 |
|----|----|---------|---------|--------|------|------|
| 8 | 0 | pm pending | ctx63_pm_pending | 0 | RW | 待处理电源管理中断源，写0清位 |
| 8 | 1 | power ctrl | ctx63_power_ctrl | 0 | WO | bit0=关机，bit1=硬复位，bit2=软复位 |

**异常原因表**

| excp cause id | 名称          | 触发条件      | 是否可屏蔽 |
| --------   | ------      | --------- | ---------- |
| `1 << 0`   | CTXTRAP     | 功能调用      | 否 |
| `1 << 1`   | CTXMEM      | 访问核内地址空间故障 | 否 |
| `1 << 2`   | CTXREG      | 非法上下文寄存器访问 | 否 |
| `1 << 8`   | POWEROFF    | 硬件关机      | 否 |
| `1 << 9`   | HARD RESET  | 硬件重启      | 否 |
| `1 << 10`  | SOFT RESET  | 软件重启      | 可 |

## 5. 异常进入与异常退出

trap 指令可以在任意运行模式下执行，陷入到任意已定义上下文环境中。若 ctxN 为 reserved 上下文（ctx8-15、ctx20-61），硬件触发 ILLI 异常。对于常见的操作系统而言，并不希望由 U-mode/B-mode 直接进入 ctx3-ctx63 的上下文环境，则需要在这些上下文环境的 TRAP 处理中，检查 `ctxN_excp_prev_run_mode`，如果异常前的运行模式为 U-mode/B-mode，则可按非法指令进行处理。

escape/ctxld/ctxst/ctx2rd/ctx2rc 指令同理：若 ctxN 为 reserved 上下文，均触发 ILLI 异常。

escape 指令的第一个参数会指定 ctxN，通常该参数应该和当前的上下文环境编号相同，但是硬件实现并不检查其一致性，因此可以采用不同的上下文环境编号，从而可以跳过多层上下文环境的调用，直接跳到需要返回的指令指针。可以通过检查 `ctxN_trap_num + ctxN_excp_num` 是否与 `ctxN_escape_num` 相同，来判断是否有此类现象存在。

异常嵌套由软件解决：各上下文环境如可能发生同 ctx 嵌套异常，应在进入功能处理函数前保存当前异常现场（`excp_prev_*`、`excp_cause_*`），退出时恢复。硬件不阻止同 ctx 嵌套，但若软件未保存现场，再次进入会覆盖上一次的现场数据。

### 异常进入流程

X-mode（任意运行模式）下发生异常时，硬件自动执行以下操作序列：

1. **确定上下文环境**：
   - Trap/escape/ctxld/ctxst/ctx2rd/ctx2rc 指令触发的异常：根据指令的 ctxN 参数作为目标上下文；若 ctxN 为 reserved 上下文（ctx8-15、ctx20-61），则触发 ILLI 异常，进入 ctx0-ctx3
   - 其它指令执行触发的同步异常：根据发生异常前的运行模式（U-mode/B-mode/S-mode/H-mode）分别判断进入 ctx0/ctx1/ctx2/ctx3 上下文环境
   - 访存触发的同步异常（页缺失/权限等 MMU 异常）：判断应进入 ctx4 上下文环境
   - CTXMEM（核内地址空间非法访问，仅在对应 PTBR 未开启时触发）：根据核内地址高 6 位 bits[47:42] 指定的 ctxN 作为目标上下文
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
10. **跳转至异常向量**：跳转到 `ctxN_x_mode_excp_vector` 寄存器指示的异常处理程序地址。该地址与普通访存规则一致：若对应 PTBR 未开启则为核内地址，若 PTBR 开启则为虚拟地址。软件须保证异常向量所在页不会发生页缺失，硬件不提供向量缺失的恢复机制。

**中断处理说明**

中断信号为电平触发：硬件源持续有效且 mask 开启时，中断在指令边界检查并触发。mask 解除后若 pending 仍置 1，在下一指令边界触发中断。多个 pending 位同时置 1 或不同 ctx 同时产生中断时，低编号 ctxN 优先。

```
// 注：伪代码中 cause 为 one-hot 值（如 CTXTRAP = 1<<0 = 1，ILLI = 1<<8 = 256）；
//     异常原因表中 `1 << n` 的 n 即位索引，cause = 1 << n。
// 1. 确定上下文环境
if instruction ∈ {TRAP, ESCAPE, CTXLD, CTXST, CTX2RD, CTX2RC}:
    if ctxN ∈ {7..15, 20..61}:
        cause      <= ILLI
        temp_ctx_num <= sync_ctx
    else:
        temp_ctx_num <= ctxN
elif sync:
    case inner_run_mode of
        U-mode: temp_ctx_num <= 0
        B-mode: temp_ctx_num <= 1
        S-mode: temp_ctx_num <= 2
        H-mode: temp_ctx_num <= 3
elif mem_access:
    if cause == CTXMEM:                         // 核内地址空间异常 → addr[47:42]
        temp_ctx_num  <= addr[47:42]
    else:
        temp_ctx_num  <= 4                      // MMU异常 → ctx4
else:
    temp_ctx_num          <= intr_ctx               // 异步中断 → 硬件固定路由

// 2. 判断是否为不可屏蔽异常
if (ctxN_excp_cause_nonmaskable & cause) == 0:

    // 3. 判断 inner_ctx_mask 是否屏蔽
    if (inner_ctx_mask & (1 << ctxN)) != 0:
        if sync:  instruction ← nop
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | cause
        return

    // 4. 判断 global_ctx_mask 是否屏蔽
    if (ctxN_x_mode_global_ctx_mask & (1 << ctxN)) != 0:
        if sync:  instruction ← nop               // 同步异常被屏蔽 → no-op
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | cause // 异步中断被屏蔽 → pending
        return

    // 5. 判断异常原因是否被屏蔽
    if (ctxN_x_mode_excp_cause_mask & cause) != 0:
        if sync:  instruction ← nop
        else:     ctxN_xxxx_pending ← ctxN_xxxx_pending | cause
        return

// 6. 更新陷入计数
if cause == CTXTRAP:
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

imms18 按指令字偏移（×4 字节），常见用法：

| 用例 | 指令 | 返回位置 |
|------|------|---------|
| 重新执行触发异常的指令 | `escape ctxN, 0` | cause_ip |
| 跳过触发指令（继续执行） | `escape ctxN, 1` | cause_ip + 4 |
| 跳过 N 条指令（N 可为负数表示回退） | `escape ctxN, N` | cause_ip + N×4 |
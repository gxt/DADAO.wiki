
# ABI

通过制定ABI，使得独立编译、汇编得到的代码，可以被正确链接、执行。手工编写的汇编代码，也应遵循ABI规范。

## 寄存器规范

Dadao提供了四组64个64位寄存器，所有这些寄存器对于一个运行中的进程而言都是全局可见的。

### RD寄存器（Data registers）

RD寄存器的约定如下：

| Name          | ABI Mnemonic  | Meaning           | Callee-saved ?    |
|   ---         | ---           | ---               | ---               |
| rd0           | rdzero        | Zero              | Immutable         |
| rd1           | rderrno       | error number      | -                 |
| rd2 - rd7     |               | reserved          | -                 |
| rd8 - rd15    | rdt0 - rdt7   | temporary regs    | No                |
| rd16 - rd31   | rda0 - rda15  | temporary regs    | No                |
| rd32 - rd63   |               | callee saved regs | Yes               |

<!-- [TIP]
参考ARM的设计，rd7/rb7/rf7用作intra-procedure-call scratch reg，不管caller还是callee都无需进行保存恢复；
但是编译器或手写汇编的开发人员需要保证其正确性。
需要注意的是，汇编伪指令不能使用这几个寄存器作为scratch寄存器，以免开发人员使用伪指令时，不清楚展开之后的结果导致错误。

rd6，拟用于linker offset reserved
-->

### RB寄存器（Base regiseters）

RB寄存器的约定如下：

| Name          | ABI Mnemonic  | Meaning               | Callee-saved ?    |
|   ---         | ---           | ---                   | ---               |
| rb0           | rbip          | instruction pointer   | -                 |
| rb1           | rbsp          | stack pointer         | Yes               |
| rb2           | rbfp          | frame pointer         | Yes               |
| rb3           | rbgp          | global pointer        | -                 |
| rb4           | rbtp          | thread pointer        | -                 |
| rb5 - rb7     |               | reserved              | -                 |
| rb8 - rb15    | rbt0 - rbt7   | temporary regs        | No                |
| rb16 - rb31   | rba0 - rba15  | temporary regs        | No                |
| rb32 - rb63   |               | callee saved regs     | Yes               |

### RF寄存器（Floating-point registers）

RF寄存器的约定如下：

| Name          | ABI Mnemonic  | Meaning               | Callee-saved ?    |
|   ---         | ---           | ---                   | ---               |
| rf0 - rf1     |               | fp status regs        | -                 |
| rf2 - rf7     |               | temporary regs        | No                |
| rf8 - rf15    | rft0 - rft7   | temporary regs        | No                |
| rf16 - rf31   | rfa0 - rfa15  | temporary regs        | No                |
| rf32 - rf63   |               | callee saved regs     | Yes               |

### RA寄存器（Return address registers）

RA寄存器的约定如下：

| Name          | ABI Mnemonic  | Meaning               |
|   ---         | ---           | ---                   |
| ra0           |               | MemRAS pointer        |
| ra1 - ra63    |               | ra reg stack          |
| ra63          | rasp          | RegRAS pointer        |

## 数据表示

在Dadao中，我们使用术语`byte`表示8位的数据，`wyde`表示16位数据，`tetra`表示32位数据，`octa`表示64位数据。

### Fundamental Types

下表显示了ISO C中的标量类型和Dadao的标量类型对应关系：

|   Type            | C                     | sizeof    | Alignment | Dadao             |
|   ---             | ---                   | :---:     | :---:     | ---:              |
| Integral          | `_Bool`               | 1         | 1         | boolean           |
|                   | `char`                | 1         | 1         | signed byte       |
|                   | `signed char`         | 1         | 1         | signed byte       |
|                   | `unsigned char`       | 1         | 1         | unsigned byte     |
|                   | `short`               | 2         | 2         | signed wyde       |
|                   | `signed short`        | 2         | 2         | signed wyde       |
|                   | `unsigned short`      | 2         | 2         | unsigned wyde     |
|                   | `int`                 | 4         | 4         | signed tetra      |
|                   | `signed int`          | 4         | 4         | signed tetra      |
|                   | `enum`                | 4         | 4         | signed tetra      |
|                   | `unsigned int`        | 4         | 4         | unsigned tetra    |
|                   | `long`                | 8         | 8         | signed octa       |
|                   | `signed long`         | 8         | 8         | signed octa       |
|                   | `long long`           | 8         | 8         | signed octa       |
|                   | `signed long long`    | 8         | 8         | signed octa       |
|                   | `unsigned long`       | 8         | 8         | unsigned octa     |
|                   | `unsigned long long`  | 8         | 8         | unsigned octa     |
| Pointer           | `any-type *`          | 8         | 8         | unsigned octa     |
|                   | `any-type (*)()`      | 8         | 8         | unsigned octa     |
| Floating-point    | `float`               | 4         | 4         | single(IEEE-754)  |
|                   | `double`              | 8         | 8         | double(IEEE-754)  |

指向任何类型的空指针，即`NULL`，的值为`0`。

`size_t`类型的定义为`unsigned long long`。

### Aggregates

聚合体（Aggregate）包括结构体（struct）和共用体（union），其内部的标量数据成员依照各自的规定对齐。

聚合体数据类型至少 8 字节对齐，若内部成员最大对齐量大于 8 字节，则采用对齐量最大的那个成员的对齐量作为自己的对齐量，否则采用 8 字节对齐方式。

聚合体数据可能需要填充来满足大小限制和对齐量限制。如果未指定填充内容，则默认填充 `0` 。

### Array type

若数组元素的对齐要求小于 8 字节，则 array 的起始地址按照 8 字节方式对齐，否则按照满足数组元素要求的对齐方式。

数组的数据大小等于所有元素的数据大小之和。

## 函数调用规范

本节描述标准的函数调用过程，包括栈帧的布局和参数传递等。

### The Stack Frame

除了寄存器之外，每个函数都有一个属于自己的帧，该帧位于运行时的栈上。

栈从高地址向下增长。栈与帧的组织如下：

|  Position         | Contents                  | Frame     |
| ---               | ---                       | ---       |
| rbfp + 8n + 8     | memory argument octa n    |           |
| ...               | ...                       |           |
| rbfp + 8          | memory argument octa 0    | Previous  |
| rbfp              | previous rbfp value       | Current   |
| rbfp - 8          | Saved regs or local vars  |           |
| ...               | ...                       |           |
| rbsp              | Saved regs or local vars  |           |
| rbsp - 128        |                           | Red zone  |

采用rbfp作为栈帧的frame pointer是一种传统的用法，而实际上，可以采用rbsp直接访问帧上的数据；
这样做的好处在于函数的入口和出口可以缩减指令数量和访存行为，并且节省了一个寄存器。

rbsp向下128字节的地方，被认为是保留的，不会被信号处理函数更改。
因此，函数可以使用这一区域存储那些不会跨越函数调用的临时数据。
尤其是对于叶节点函数，可以利用这一区域作为整个帧；从而无需在函数入口和出口调整rbsp的值。
这一区域也被称为red zone。

<!--
采用128字节的原因，在amd64-abi中的解释是：Locations within 128 bytes can be addressed using one-byte displacements.
-->

### 传参：Parameter Passing

在参数值被计算出来后，这些参数值会放到寄存器中或压到栈上。

#### 参数寄存器：Parameter registers

Dadao使用以下寄存器传送参数，当参数超过寄存器数量时，使用栈传送。

- `rd16 - rd31`：数据参数寄存器
- `rb16 - rb31`：地址参数寄存器
- `rf16 - rf31`：浮点参数寄存器

#### 标量参数：Scalar type parameter

标量参数传参时，按照如下规则转换后传递：

- 少于 8 字节的参数类型，例如_Bool，char，short，int，long，将类型提升到 8 字节后再传递，应保证符号位不变
- 参数类型为float，double，属于浮点型，参数传递时使用浮点寄存器，单精和双精浮点都使用单个寄存器存放相应数据
- 指针类参数传递时使用基址寄存器

#### 聚合类型参数：Aggregate parameter

将结构体、数组和共用体类型数据视为连续区域，使用 rd16 - rd31 传送前 16 * 8 个字节，其他部分使用栈传递。

### 返回值：Returning of Values

Dadao中，通常采用最后一个参数寄存器存放返回值。
当需要多个返回值时，可以以参数寄存器的逆序提供多个返回值寄存器。

#### 标量类型返回值：Scalar type return

- 当返回值为绝对地址时，采用rb31作为返回值寄存器
- 当返回值为浮点数时，采用rf31作为返回值寄存器
- 其它情况，采用rd31作为返回值寄存器

#### 聚合类型返回值：Aggregate return

将结构体、数组和共用体类型数据视为连续区域，当其长度小于等于64位时，采用 rd31 作为返回值寄存器。
长度大于64位的聚合体类型数据，将其视为连续区域，使用 rd16 - rd31 传送前 16 * 8 个字节，其他部分使用栈传递。

## 系统调用规范

系统调用号存放在RD15寄存器中，参数使用RD16 - RD31 和 RB16 - RB31传参，返回值放在RD31寄存器中。

## 测试规范

### 指令测试ABI规范

指令测试程序中用到rd寄存器时的规范如下：

| Name          | Meaning
| ---           | ---
| rd0           | Zero, Immutable
| rd1           | >0：未产生异常，结果FAIL；0：未产生异常，结果PASS；<0：产生异常
| rd2           | 存放TESTNUM
| rd8 - rd15    | 测试框架使用（rd15存放预期结果，需要两个预期结果时采用rd14和rd15）
| rd16 - rd31   | 测试实例使用（rd31存放指令测试结果，需要两个目的寄存器时采用rd30和rd31）

***非法指令处理***

- 非法指令异常地址设置为：0x200000
- 非法指令处理流程：设置rd1的最高位为1，然后跳转到发生非法指令异常的位置的下一条指令

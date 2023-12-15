# SimRISC指令系统

SimRISC名称有三重含义：

- 一是Simple RISC，顾名思义，其基础设计理念是“Simple is beautiful" + RISC
- 二是Simulated RISC，其设计初衷是基于教学目的，故完全基于模拟环境进行设计开发
- 三是Similar RISC，基于RISC而不局限于RISC，在很多设计想法上希望在RISC基础上进行探索和突破

## 基础运行环境

### 数据类型

SimRISC 以0和1的模式，即二进制数字，来进行工作，而且通常一次处理64位，即机器字长64位。

8个二进制位，或2个十六进制数字的一个序列，被称为一个字节。

对于只考虑数据长度的术语定义，SimRISC采用了如下四种基础数据类型：

***基础数据类型***

| 术语   | 缩写 | 位数 | 字节数 |
| ---   | :---: | ---:      | ---:      |
| byte  | b     | 8-bit     | 1-byte    |
| wyde  | w     | 16-bit    | 2-byte    |
| tetra | t     | 32-bit    | 4-byte    |
| octa  | o     | 64-bit    | 8-byte    |

> 这四个术语的定义参考了Knuth在MMIX中的定义。

#### 原始数据类型

现代处理器设计，通常是用指令opcode来区分数据类型。
SimRISC中目前接收如下数据类型：

- 四种定点类型：8bit、16bit、32bit、64bit
- 两种浮点类型：32bit、64bit

### 存储模型

SimRISC采用64位地址空间，高16位在特权模式和用户模式下均不可见，实际可见的地址空间为48位。

### 寄存器

以一个程序员的观点看，用户可见寄存器有4组，每组寄存器64个，需要6位编码，每个寄存器64位（也是机器字长，即2的6次幂）：

- 数据寄存器64个：`rd0 - rd63`
- 基址寄存器64个：`rb0 - rb63`
- 浮点寄存器64个：`rf0 - rf63`
- 返回地址寄存器64个：`ra0 - ra63`

#### 数据寄存器

数据寄存器又可称为通用寄存器，主要用于各种运算，如下：

- 共64个数据寄存器，每个寄存器64位
- `rd0`固定为0，只读，写无效

#### 基址寄存器

基址寄存器又可称为地址寄存器，但是在SimRISC中只能用于基址，即绝对地址，简要说明如下：

- 共64个基址寄存器，每个寄存器64位
- `rb0`固定为当前指令的绝对地址，只读，写无效

#### 浮点寄存器

浮点寄存器只能用于浮点类指令，简要说明如下：

- 浮点寄存器区分单精和双精两种格式：
  - ft：tetra-size（单精）
  - fo：octa-size（双精）
- `rf0`和`rf1`为浮点状态寄存器
- rf寄存器字长64位，当存放单精32位数据时，只使用低32位，高32位不做特殊规定

#### 返回地址寄存器

返回地址寄存器专门用于支持函数的调用和返回，采用Return Address Stack的方式，将函数的返回地址统一存放在寄存器栈上，简要说明如下：

- `ra1 - ra63`：构成RegRAS，`ra63`为RegRAS的栈顶
  - 当单个ra寄存器内容为全0时，表示无效地址；否则，表示有效地址
- `ra0`：采用一段内存空间作为MemRAS，`ra0`为MemRAS的栈顶
  - 当`ra0`为0时，只有一个RAS，即RegRAS，因此，最多可以存放63个返回地址，调用深度超过时通常会触发异常
  - 当`ra0`不为0时，有两个RAS，RegRAS和MemRAS
- RegRAS的操作如下：
  - 压栈操作：新的返回地址压入ra63，原ra63的内容压入ra62，原ra62的内容压入ra61，依次向下，直至原ra2的内容压入ra1
  - 弹栈操作：弹出ra63的内容作为返回地址，ra62的内容存入ra63，ra61的内容存入ra62，依次向下，直至ra1的内容存入ra2，ra1清0，设为无效地址
- MemRAS的操作如下：
  - 压栈操作：ra0寄存器的内容减8，然后将压入的内容存放到ra0地址中
  - 弹栈操作：将ra0地址所在的内容弹出，然后ra0寄存器的内容加8

一个用户进程开始执行时，RegRAS的寄存器应全部为零，并且，运行时环境通常会事先设置好MemRAS空间。
在进程运行过程中，返回地址寄存器无需程序干预，可以利用`call`和`ret`指令的动态一一对应的关系实现正确的压栈弹栈操作。

当`ra0`为0时，只有一个RAS，即RegRAS：

| RegRAS状态    | 指令       | 行为                      |
| ---:          | :---:     | ---                     |
| `ra1 == 0`    | `call`    | RegRAS不满，正常压栈      |
| `ra1 != 0`    | `call`    | RegRAS满，产生异常        |
| `ra63 != 0`   | `ret`     | RegRAS不空，正常弹栈      |
| `ra63 == 0`   | `ret`     | RegRAS空，产生异常        |

当`ra0`不为0时，有两个RAS，即RegRAS和MemRAS：

| RegRAS状态    | 指令       | 行为                                                       |
| ---:          | :---:     | ---                                                       |
| `ra1 == 0`    | `call`    | RegRAS不满，正常压栈                                       |
| `ra1 != 0`    | `call`    | RegRAS满，先将`ra1`压入MemRAS栈，再将返回地址压入RegRAS栈      |
| `ra63 != 0`   | `ret`     | RegRAS不空，正常弹栈                                        |
| `ra63 == 0`   | `ret`     | RegRAS空，则MemRAS执行弹栈操作，弹出的内容用作ret占领的返回地址   |

## 指令设计

SimRISC中的每条指令都是四个字节，即32位。所有指令必须4字节对齐。

### 指令域说明

通常，一个32位的指令会被分解为5个部分：8/6/6/6/6。
头8位是op，主要指明指令功能，隐含指令分类。
后面四个6位记为ha/hb/hc/hd，主要指明具体的操作数，包括格式和内容。

op是操作码，简称为opcode，或者称之为major-opcode。
某些情况下，ha或ha+hb也可作为opcode，或称为minor-opcode。
特殊情况下（后16位作为立即数时），hb的头两位用来指定wyde在64位数据中的位置。

ha/hb/hc/hd通过不同的寻址方式组合成操作数，h含义为hexagram，既是六，也是六十四。
操作数的寻址方式分别用以下几个字母表示：

- `o`：六位的minor-opcode
- `r`：寄存器
- `i`：立即数（立即数域需要区分有符号数和无符号数）
- `w`：头两位为wyde-position，后四位为立即数
- `z`：未使用，应为零，（SBZ：Should Be Zero）

SimRISC没有在编码上进行过多的拆分，操作数类型简单而规整，用4个字母可以表示某条指令的操作数类型，其中也隐含了操作数位置和操作数个数：

- `iiii`：一个操作数，24位立即数
- `oiii`：一个操作数，18位立即数
- `orii`：两个操作数，其中一个寄存器，一个12位立即数
- `orri`：三个操作数，其中两个寄存器，一个6位立即数
- `orrr`：三个操作数，都是寄存器
- `rrrr`：四个操作数，都是寄存器
- `rrri`：四个操作数，其中三个寄存器，一个6位立即数
- `rrii`：三个操作数，其中两个寄存器，一个12位立即数
- `riii`：两个操作数，其中一个寄存器，一个18位立即数
- `rwii`：三个操作数，其中一个寄存器，一个wyde-position，一个16位立即数

关于目的寄存器的位置，SimRISC中通常采用指令域中的第一个寄存器为目的寄存器。
将目的操作数放在前面，从而可以把立即数放在最后，并且立即数通常为最后一个源操作数，可以直观的从二进制上判断出立即数。
其好处是便于调试，根据二进制可以直观地猜出部分指令内容。

### 标识符说明

SimRISC不提供专门的标识符寄存器，而是根据数据寄存器所存放的数值来判断是否满足条件，共有8种条件判断：

| 助记符 | 条件 | 操作数个数 | 判断方法 |
| ---: | ---    | ---       | --- |
| `N`  | 负数   | 一个操作数 | 第63位为1                    |
| `NN` | 非负数 | 一个操作数 | 第63位为0                    |
| `Z`  | 零    | 一个操作数 | [63..0]全为0                  |
| `NZ` | 非零  | 一个操作数 | [63..0]不全为0                |
| `P`  | 正数   | 一个操作数 | 第63位为0，且[62..0]不全为0      |
| `NP` | 非正数 | 一个操作数 | 第63位为1，或[63..0]全为0        |
| `EQ` | 相等   | 两个操作数 | 所有位数相等                     |
| `NE` | 不相等 | 两个操作数 | 至少有一位不相等                 |

## 用户态指令

### 存取类指令

装入指令是把数据从存储器带进寄存器中，进行零扩展或符号扩展。存储指令是把寄存器中的数据放入存储器中。

操作数类型有两种，一种为：`rrii`，属于单load/store类型，地址计算公式为基址寄存器 + 立即数。
另一种操作数类型为：`rrri`，属于多load/store类型，地址计算公式为基址寄存器 + 数据寄存器。

#### 存取RD寄存器

单load/store类指令如下：

```simrisc
ldbs    rdha, rbhb, imms12
ldbu    rdha, rbhb, imms12
ldws    rdha, rbhb, imms12
ldwu    rdha, rbhb, imms12
ldts    rdha, rbhb, imms12
ldtu    rdha, rbhb, imms12
ldo     rdha, rbhb, imms12

stb     rdha, rbhb, imms12
stw     rdha, rbhb, imms12
stt     rdha, rbhb, imms12
sto     rdha, rbhb, imms12
```

多load/store类指令如下：

```simrisc
ldmbs   rdha, rbhb, rdhc, immu6
ldmbu   rdha, rbhb, rdhc, immu6
ldmws   rdha, rbhb, rdhc, immu6
ldmwu   rdha, rbhb, rdhc, immu6
ldmts   rdha, rbhb, rdhc, immu6
ldmtu   rdha, rbhb, rdhc, immu6
ldmo    rdha, rbhb, rdhc, immu6

stmb    rdha, rbhb, rdhc, immu6
stmw    rdha, rbhb, rdhc, immu6
stmt    rdha, rbhb, rdhc, immu6
stmo    rdha, rbhb, rdhc, immu6
```

`ldm/stm`指令处理多个寄存器的读写操作。
`rdha`用来指定第一个寄存器，`rbhb+rdhc`用来指定地址，`immu6`为立即数，存在hd位域中，用来指定寄存器的个数，有效范围为1~63。
`ldm/stm`指令存取8位/16位/32位的数据时，每个寄存器只存放一个数据，多个数据分别使用多个连续的寄存器。
例如：`stmb rd16, rb2, rd0, 8` 是将`rd16 - rd23`这8个连续寄存器中的低8位数据，分别存放到以rb2为基址的8字节连续地址中。

限制如下：

- 装入类指令的`rdha`不能为`rd0`
- `immu6`不能为`0`
- 当多寄存器读写的范围包括`rdhc`时，地址计算仍然按照原始的`rdhc`中的数据进行

#### 存取RB寄存器

RB寄存器都是64位，因此不需要指定数据长度，共有4条指令如下：

```simrisc
ldrb    rbha, rbhb, imms12
strb    rbha, rbhb, imms12

ldmrb   rbha, rbhb, rdhc, immu6
stmrb   rbha, rbhb, rdhc, immu6
```

限制如下：

- 装入类指令的`rbha`不能为`rb0`
- `immu6`不能为`0`
- 当多寄存器读写的范围包括`rbhb`时，地址计算仍然按照原始的`rbhb`中的数据进行

#### 存取RF寄存器

RF寄存器分为ft和fo两种情况，ft为32位，fo为64位，共有8条指令如下：

```simrisc
ldft    rfha, rbhb, imms12
stft    rfha, rbhb, imms12
ldfo    rfha, rbhb, imms12
stfo    rfha, rbhb, imms12

ldmft   rfha, rbhb, rdhc, immu6
stmft   rfha, rbhb, rdhc, immu6
ldmfo   rfha, rbhb, rdhc, immu6
stmfo   rfha, rbhb, rdhc, immu6
```

限制如下：

- 装入类指令的`rfha`不能为`rf0`
- `immu6`不能为`0`

#### 存取RA寄存器

RA寄存器都是64位，共有2条指令如下：

```simrisc
ldmra raha, rbhb, rdhc, immu6
stmra raha, rbhb, rdhc, immu6
```

限制如下：

- `immu6`不能为`0`

### 赋值类指令

#### 寄存器组之间块赋值

不同寄存器组或相同寄存器组之间，可以互相进行块传输，块传输过程中不进行数据类型的转换，保持64位二进制不变，但是必需是多个连续的寄存器。
操作数类型为 `orri`，指令如下：

```simrisc
rd2rd   rdhb, rdhc, immu6
rb2rd   rdhb, rbhc, immu6
rd2rb   rbhb, rdhc, immu6
rb2rb   rbhb, rbhc, immu6

rf2rd   rdhb, rfhc, immu6
rd2rf   rfhb, rdhc, immu6
rf2rf   rfhb, rfhc, immu6

ra2rd   rdhb, rahc, immu6
rd2ra   rahb, rdhc, immu6
```

以 `rb2rd` 为例，指令语义为，将rbhc开始的immu6个寄存器复制到rdhb开始的immu6个寄存器中。
immu6为立即数，存在hd位域中，用来指定寄存器的个数，有效范围为1~63。

限制如下：

- 根据语义，rb/rf/ra之间不能进行直接赋值，ra与ra之间不能进行相互赋值
- `immu6`不能为`0`

#### 立即数常数赋值：Immediate constant

立即数设置类指令直接用立即数对寄存器内的不同wyde进行赋值、或、与非、零扩展赋值。
由于立即数域为16位，因此，需要指定具体的wyde的位置，分别采用 `w3/w2/w1/w0`，对应 `MSW..LSW`。

操作数类型为 `rwii`，指令如下：

```simrisc
setow   rdha, ww, immu16
setzw   rdha, ww, immu16
orw     rdha, ww, immu16
andnw   rdha, ww, immu16
```

由于rd寄存器为64位，而setow/setzw指令只设置了其中16位，两者的区别在于setow指令则将其余48位置1，setzw指令将其余48位置0。

针对rb寄存器，提供了orw/andnw/setzw指令，操作数类型为 `rwii`，指令如下：

```simrisc
setzw   rbha, ww, immu16
orw     rbha, ww, immu16
andnw   rbha, ww, immu16
```

针对rf寄存器，提供了setw指令，操作数类型为 `rwii` ，指令如下：

```simrisc
setw    rfha, ww, immu16
```

setw指令只设置相应的16位，其余48位不变。
因此，32位单精浮点需要两条指令设置立即数的值，而64位双精浮点则需要四条指令进行设置。

#### 条件赋值：Conditional Assignment

第一类条件赋值指令需要先根据`rdha`的内容进行条件判断，然后分别将`rdhc`或`rdhd`赋值给`rdhb`，即 `if (rdha is negative/zero/positive) rdhb = rdhc; else rdhb = rdhd`。
操作数类型为 `rrrr`，指令如下：

```simrisc
csn     rdha, rdhb, rdhc, rdhd
csz     rdha, rdhb, rdhc, rdhd
csp     rdha, rdhb, rdhc, rdhd
```

第二类条件赋值指令需要先根据`rdha`与`rdhb`是否相等进行条件判断，如果条件成立则将`rdhd`的值赋值给`rdhc`，即 `if (rdha ==/!= rdhb) rdhc = rdhd`。
操作数类型为 `rrrr`，指令如下：

```simrisc
cseq    rdha, rdhb, rdhc, rdhd
csne    rdha, rdhb, rdhc, rdhd
```

### 算术运算类指令

#### 加减操作

加减操作需要两个源操作数，一个目的操作数。
操作数类型为 `rrrr`。
两个源操作数寄存器为`rdhc`和`rdhd`。
目的操作数可能超出64位，故采用两个寄存器存放目的操作数，即`rdha`和`rdhb`，`rdha`存放结果的高64位，`rdhb`存放结果的低64位。
计算过程将首先按照补码方式扩展两个源操作数为128位，然后进行加减操作，计算结果放入`rdha`和`rdhb`中。

具体指令如下：

```simrisc
add     rdha, rdhb, rdhc, rdhd
sub     rdha, rdhb, rdhc, rdhd
```

当`rdha`为`rd0`寄存器时，由于`rd0`只读，意味着丢弃溢出的数据值。

针对rb寄存器的加减运算，操作数类型为 `orrr`。
两个源操作数寄存器为`rbhc`和`rdhd`。操作结果不会产生溢出，采用`rbhb`作为目的寄存器。
具体指令如下：

```simrisc
add     rbhb, rbhc, rdhd
sub     rbhb, rbhc, rdhd
```

#### 自增自减

自增自减指令需要两个源操作数，一个目的操作数。
操作数类型是 `rrii`，立即数为12位有符号数，虽然有位数限制，但是具有很好的便利性。
由于立即数采用补码的编码方式，无需区分加减操作。
具体指令如下：

```simrisc
addi    rdha, rdhb, imms12
addi    rbha, rbhb, imms12
```

注意，采用这种操作数类型的加法指令，无法判断是否溢出。
由于imms12为有符号数，该加法指令也隐含实现了减法指令。
针对rb寄存器的addi指令的重要性在于对栈指针的操作，在没有提供专门的push/pop类指令的情况下，栈指针需要通过显式的加减移动其位置。

#### 比较操作

比较操作需要通过指令编码区分数据类型，对于整型，主要区分的是有符号数和无符号数。cmp指令中的rb寄存器也看作是无符号数。
比较操作会根据两个源操作数的比较结果，小于、等于、大于，分别设置目的操作数为-1、0、1。
后续的指令可以根据负数、非负数、零、非零、正数、非正数做出组合判断。

有两种操作数类型，一种是 `rrii`，还有一种是`orrr`。
具体指令如下：

```simrisc
cmps    rdha, rdhb, imms12
cmpu    rdha, rdhb, immu12
cmps    rdhb, rdhc, rdhd
cmpu    rdhb, rdhc, rdhd
cmp     rdhb, rbhc, rbhd
```

#### 乘除操作

乘除运算都是四个操作数，操作数类型为 `rrrr`。

无符号数的乘法mulu和有符号数的乘法muls，rdhc和rdhd为源操作数，形成16字节的运算结果，分别写入rdha和rdhb中，rdha存放结果的高64位，rdhb存放结果的低64位。

无符号数的除法divu指令和有符号数的divs指令，被除数、除数、商和余数分别占用一个寄存器。
其中，rdhc为被除数，rdhd为除数，rdha为余数，rdhb为商。

```simrisc
muls rdha, rdhb, rdhc, rdhd
mulu rdha, rdhb, rdhc, rdhd
divu rdha, rdhb, rdhc, rdhd
divs rdha, rdhb, rdhc, rdhd
```

特例：乘法指令中，如果rdha为rd0寄存器时，由于rd0只读，意味着丢弃高64位的数据。

#### PC相对寻址

PC相对寻址指令需要两个源操作数，一个目的操作数；其中一个源操作数为RB0寄存器，即PC值。
操作数类型是 `riii` ，立即数为18位有符号数，虽然有位数限制，但是具有很好的便利性。
由于立即数采用补码的编码方式，无需区分加减操作。
具体指令如下：

```simrisc
adrp    rbha, imms18
```

注意，采用这种操作数类型的加法指令，无法判断是否溢出。
由于imms18为有符号数，该加法指令也隐含实现了减法指令。

adrp指令根据PC的偏移地址计算目标页地址。
adrp指令将一个18位有符号立即数左移12位，得到一个30位的有符号数，接着将PC地址的低12位清零，这样就得到了当前PC地址所在页的地址；
然后将当前PC地址所在页的地址加上30位的有符号数，就得到了目标页地址，最后将目标页地址写入rbha寄存器。

此处页大小为4KB，通常的使用场景是先通过adrp获取一个基地址，然后再通过存取类指令或跳转类指令的偏移地址获取具体变量的地址。
采用adrp指令只能处理偏移地址在512MB以内的PC相对寻址问题，对于更大范围的PC相对寻址，仍然需要采用显式的rb0参与寻址。

### 逻辑运算类指令

#### Logic operators：逻辑运算

逻辑运算指令需要两个源操作数，一个目的操作数。操作数类型为 `orrr`。

```simrisc
and     rdhb, rdhc, rdhd
orr     rdhb, rdhc, rdhd
xor     rdhb, rdhc, rdhd
xnor    rdhb, rdhc, rdhd
```

and指令为逻辑与运算，运算规则：全一为一，有零为零。即只有两个操作数都为1时，结果才为1，其他情况均为0；也可以说，只要有0，结果就为0。
orr指令为逻辑或运算，运算规则：全零为零，有一为一。即只有两个操作数都为0时，结果才为0，其他情况均为1；也可以说，只要有1，结果就为1。
xor指令为逻辑异或运算，运算规则：相异为一，相同为零。即两个操作数不一样时结果为1，两个操作数相同时结果为0。
xnor指令为逻辑同或运算，运算规则：相同为一，相异为零。与异或运算规则相反。即两个操作数值相同时结果为1，两个操作数不一样时结果为0。

无需提供专门的not指令，可以采用xnor指令实现相同的功能。当rdhc或rdhd为rd0时，xnor指令实现了另一操作数的64位取反的操作，即逻辑非运算。逻辑非的运算规则：一变零，零变一。即操作数为1时结果为0，操作数为0时结果为1。

逻辑与运算指令还提供了立即数为源操作数的指令格式，操作数类型为 `rrii`。

```simrisc
andi    rdha, rdhb, immu12
```

无需提供专门的ori指令，可以采用orw指令实现相同的功能。

#### Bit manipulating：位操作指令

位操作指令需要两个源操作数，一个目的操作数。

shlu是逻辑左移，shru是逻辑右移，shrs是算数右移；hd指定移动的位数。
exts是符号扩展，extz是零扩展，hd指定扩展的位数。
其中，exts相当于先逻辑左移hd位，再算数右移hd位；extz相当于先逻辑左移hd位，再逻辑右移hd位。

操作数类型有两种，一种是 `orrr`，还有一种是 `orri`。

```simrisc
shlu    rdhb, rdhc, rdhd
shru    rdhb, rdhc, rdhd
shrs    rdhb, rdhc, rdhd

exts    rdhb, rdhc, rdhd
extz    rdhb, rdhc, rdhd

shlu    rdhb, rdhc, immu6
shru    rdhb, rdhc, immu6
shrs    rdhb, rdhc, immu6

exts    rdhb, rdhc, immu6
extz    rdhb, rdhc, immu6
```

### 控制流指令

由于SimRISC的指令都是4字节，并且4字节对齐，因此，当采用立即数作为偏移地址参与计算时，都会将其左移2位，以增大该指令可跳转到的地址范围。

#### 空指令

当指令地址需要对齐或特意留出空白时，需要使用到空指令。

通常需要填空的是no-operation指令；虽然很多指令也具有no-operation的效果，但是一条专门的指令在编码和语义上更为直观。
SimRISC中，借鉴Knuth的创意，采用了swym助记符作为“划水”指令。

Swym一词参考Knuth的MMIX中的定义，含义为：sympathize with your machinery，Knuth是这样描述的：

> It does, however, keep the machine runnning smoothly, just as real-world swimming helps to keep programmers healthy.

此外，还有一些情况，是不希望指令流运行到这部分空白指令处，此时，需要的是能够引发illegal instruction的空指令。
SimRISC中，采用了unimp助记符作为未实现指令，即unimplemented。

swym指令和unimp指令的操作数类型为 `oiii`：

```simrisc
swym    0

unimp   0
```

说明如下：

- swym和unimp指令的后18位立即数并无特殊含义，用户可自行定义以用于语义的区分，建议缺省为0
- 由于unimp会引发非法指令异常，可采用该指令进行指令扩展

#### 条件跳转指令

条件跳转指令采用的都是相对地址。

第一类跳转指令的操作数类型为：`rrii`。前两个操作数为rd寄存器，根据两个寄存器的值是否相等进行判断，选择是否跳转。

```simrisc
breq    rdha, rdhb, imms12
brne    rdha, rdhb, imms12
```

跳转地址计算公式：`Addr = rb0 + (imms12 << 2)`。

> COD P226页指出，brne和breq这两条指令的占比为7.4%

第二类跳转指令的操作数类型为：`riii`。一个操作数为rd寄存器，根据该寄存器的值进行判断，选择是否跳转。

```simrisc
brn     rdha, imms18
brnn    rdha, imms18
brz     rdha, imms18
brnz    rdha, imms18
brp     rdha, imms18
brnp    rdha, imms18
```

跳转地址计算公式：`Addr = rb0 + (imms18 << 2)`。

一个重要的特例是，当rdha为rd0时，brz的条件必为真，brnz的条件必为假。

#### 无条件跳转指令

无条件跳转指令既支持相对地址，也支持绝对地址。

支持相对地址的操作数类型为：`iiii`。

```simrisc
jump    imms24
```

跳转地址计算公式：`Addr = rb0 + (imms24 << 2)`。

支持绝对地址的操作数类型为：`rrii`

```simrisc
jump    rbha, rdhb, imms12
```

跳转地址计算公式：`Addr = rbha + rdhb + (imms12 << 2)`。
其中，ha为基址寄存器，故为rb寄存器；hb为偏移地址，故为rd寄存器。

一个重要的特例是：当ha为rb0时，rdhb + (imms12 << 2)仍然是相对地址跳转。

#### 函数调用

函数调用指令与无条件跳转指令类似，既支持相对地址，也支持绝对地址；区别在于函数调用指令会计算返回地址，并将其压入ra寄存器中。

支持相对地址的操作数类型为： `iiii`。

```simrisc
call    imms24
```

跳转地址计算公式： `Addr = rb0 + (imms24 << 2)`。

支持绝对地址的操作数类型为： `rrii`

```simrisc
call    rbha, rdhb, imms12
```

跳转地址计算公式：`Addr = rbha + rdhb + (imms12 << 2)`。
其中，ha为基址寄存器，故为rb寄存器；hb为偏移地址，故为rd寄存器。

一个重要的特例是：当ha为rb0时，rdhb + (imms12 << 2)实际上也是相对地址跳转。

#### 函数返回

函数返回指令ret弹出返回地址栈的栈顶，并跳转过去。

ret指令增加了返回值的赋值功能，操作数类型为 `riii` ，即在函数返回的同时，修改一个rd寄存器的值为18位立即数；
通常，该寄存器为返回值寄存器，从而可以用一条ret指令实现C语言中的return 0或return -1。
无需设置返回值寄存器时，可以采用ret rd0, 0实现普通的ret指令。

操作数类型为： `riii`

```simrisc
ret     rdha, imms18
```

## 浮点指令

浮点指令的定义符合IEEE754标准。

### 浮点数据类型

支持的数据类型如下：

- ft：32位单精
- fo：64位双精

### 浮点状态寄存器

`rf0`和`rf1`为浮点状态寄存器。

`rf0`的定义如下：

- [63..58]：SBZ（Should Be Zero）
- [57..56]：舍入模式（Rounding Mode）
- [55..53]：SBZ（Should Be Zero）
- [52..48]：异常状态（Accured exception）
- [47..34]：SBZ（Should Be Zero）
- [33]：双精epsilon值是否有效，`1`有效，`0`无效
- [32]：单精epsilon值是否有效，`1`有效，`0`无效
- [31..0]：32位单精的epsilon值

舍入模式定义如下：

| Rounding Mode | Mnemonic  | Meaning                           |
| :---:         | :---:     | ---                               |
| 00            | `RNE`     | Round to Nearest, ties to Even    |
| 01            | `RTZ`     | Round towards Zero                |
| 10            | `RDN`     | Round Down (towards -inf)         |
| 11            | `RUP`     | Round Up (towards +inf)           |

异常状态定义如下：

| Bit   | Mnemonic  | Meaning           |
| :---: | :---:     | ---               |
| 0     | `NV`      | Invalid Operation |
| 1     | `DZ`      | Divide by Zero    |
| 2     | `OF`      | Overflow          |
| 3     | `UF`      | Underflow         |
| 4     | `NX`      | Inexact           |

`rf1`为64位双精的epsilon值。

### 格式转换指令

格式转换指令是不同格式的数据之间的转换，其中rd表示64位整点数，ft表示32位单精浮点数，fo表示64位双精浮点数。
操作数类型为 `orri`，指令如下：

```simrisc
ft2fo   rfhb, rfhc, immu6
fo2ft   rfhb, rfhc, immu6

ft2rd   rdhb, rfhc, immu6
fo2rd   rdhb, rfhc, immu6

rd2ft   rfhb, rdhc, immu6
rd2fo   rfhb, rdhc, immu6
```

ft2fo为单精度浮点数转换为双精度浮点数，fo2ft为双精度浮点数转换为单精度浮点数；
ft2rd为单精度浮点数转换为整点数，fo2rd为双精度浮点数转换为整点数；
rd2ft为整点数转换为单精度浮点数，rd2ro为整点数转换为双精度浮点数。

immu6用来指定寄存器个数，有效范围为1 - 63，含义为连续多个寄存器进行强制类型转换。

限制如下：

- `immu6`不能为`0`

### 浮点运算指令

浮点运算类指令，一种是两个源操作数，一个目的操作数，即操作数类型为 `orrr`：

```simrisc
ftadd   rfhb, rfhc, rfhd
ftsub   rfhb, rfhc, rfhd
ftmul   rfhb, rfhc, rfhd
ftdiv   rfhb, rfhc, rfhd

foadd   rfhb, rfhc, rfhd
fosub   rfhb, rfhc, rfhd
fomul   rfhb, rfhc, rfhd
fodiv   rfhb, rfhc, rfhd
```

还有一种是一个源操作数，一个目的操作数，操作数类型为 `orri`。

```simrisc
ftabs   rfhb, rfhc, immu6
ftneg   rfhb, rfhc, immu6
ftsqrt  rfhb, rfhc, immu6
foabs   rfhb, rfhc, immu6
foneg   rfhb, rfhc, immu6
fosqrt  rfhb, rfhc, immu6
```

immu6用来指定寄存器个数，有效范围为1 - 63，含义为连续多个寄存器进行abs/neg/sqrt操作。

限制如下：

- `immu6`不能为`0`

### 浮点比较指令

浮点比较运算，参与比较运算的两个浮点数存放在rfhc和rfhd中，比较结果存放在rdhb中：

```simrisc
ftcne   rdhb, rfhc, rfhd
ftceq   rdhb, rfhc, rfhd
ftclt   rdhb, rfhc, rfhd
ftcge   rdhb, rfhc, rfhd
ftcgt   rdhb, rfhc, rfhd
ftcle   rdhb, rfhc, rfhd
ftcor   rdhb, rfhc, rfhd
ftcun   rdhb, rfhc, rfhd

focne   rdhb, rfhc, rfhd
foceq   rdhb, rfhc, rfhd
foclt   rdhb, rfhc, rfhd
focge   rdhb, rfhc, rfhd
focgt   rdhb, rfhc, rfhd
focle   rdhb, rfhc, rfhd
focor   rdhb, rfhc, rfhd
focun   rdhb, rfhc, rfhd
```

rdhb中的比较结果有三种情况：

- 1：结果为true
- 0：结果为false
- -1：结果为其它

因此，分别对应了p/z/n三种条件判断。

## 特权指令

用户态指令用于提供一个完备的用户态运行环境，特权态指令用来进行资源管理和状态配置等功能。

特权指令的执行会检查其地址空间是否合法。

特权态指令和用户态指令的指令域说明相类似。
一个32位的指令会被分解为5个部分：8/6/6/6/6，即op/ha/hb/hc/hd，其中ha专门用来指定协处理器号。

### 陷入指令

陷入指令用于将控制权转移到相应协处理器的异常向量地址。

操作数类型为：`ciii`

```simrisc
trap    cpha, immu18
```

其中，cpha指定协处理器号；cp0的陷入在权限控制上通常设置为可以从用户空间调用，即系统调用，专门用于用户态进程调用操作系统内核服务。

### 退出指令

退出指令用于退出当前的特权态，将控制权交还给陷入异常前的状态。

操作数类型为：`ciii`

```simrisc
escape  cpha, immu18
```

其中，cpha指定协处理器号；cp0的退出在权限控制上通常设置为退出后回到用户空间，即退出系统调用，专门用于从操作系统内核返回用户态进程。

### 协作指令

协作指令发送具体的命令给协处理器，协处理器根据命令完成相应的功能。

操作数类型为：`ciii`

```simrisc
cpco    cpha, immu18
```

其中，cpha指定协处理器号；immu18由协处理器自行扩展其含义，既可以是立即数，也可以是三个协处理器的寄存器组或寄存器号。

trap指令是处理器主动触发异常，并跳转执行相应的代码来处理异常。
cpco指令则是由处理器发送给cp的协作指令，并由cp执行其内部逻辑功能来完成该命令，该指令通常不会触发异常。

### 寄存器传输指令

这类指令用于协处理器的寄存器与rd寄存器之间进行相互赋值。

操作数类型为：`crrr`

```simrisc
cprd    cpha, rghb, rchc, rdhd
cpwr    cpha, rghb, rchc, rdhd
```

其中，cpha指定协处理器号，rghb和rchc指定该协处理器内的寄存器组和寄存器号。

### SRAM块传输指令

这类指令用于协处理器内部的SRAM与内存之间的块传输，要求64字节对齐，并且是64字节的倍数。

操作数类型为：`crii`

```simrisc
cpld    cpha, rbhb, immu12
cpst    cpha, rbhb, immu12
```

其中，cpha指定协处理器号，rbhb指定内存地址，要求是64字节对齐，传输长度为 (immu12 * 64)字节。

## 原子指令

### fence指令

fence 指令对外部可见的访存请求,如设备 I/O 和内存访问等进行串行化。

操作数类型为：`oiii`

```simrisc
fence   immu18
```

### LR-SC指令

LR 指令是 Load Reserved 的缩写，读取保留；SC 指令是 Store Conditional 的缩写，条件存储。

操作数类型为：`orrr`

```simrisc
lro_nn   rd0, rdhc, rbhd
lro_an   rd0, rdhc, rbhd
lro_nr   rd0, rdhc, rbhd
lro_ar   rd0, rdhc, rbhd

sco_nn   rdhb, rdhc, rbhd
sco_an   rdhb, rdhc, rbhd
sco_nr   rdhb, rdhc, rbhd
sco_ar   rdhb, rdhc, rbhd
```

o是 octa 的缩写，表示存取的数据是64位。
a是 acquire 的缩写，表示该指令前序所有访问存储的指令的结果必须在该指令执行之前被观察到。
r是 release 的缩写，表示该指令后序所有访问存储的指令必须等该指令执行完成后才开始执行。
n表示没有对应的a或r的顺序限制。

lro 指令是从内存地址 rbhd 中加载内容到 rdhc 寄存器，然后在 rbhd 对应地址上设置保留标记（reservation set）。
sco 指令会先判断 rbhd 内存地址是否有设置保留标记，如果设置了，则把 rdhc 值正常写入到 rbhd 内存地址里，并把 rdhb 寄存器设置成 0，表示写入成功；如果 rbhd 内存地址没有设置保留标记，则不执行写入操作，并把 rdhb 寄存器设置成 1， 表示写入失败；不管成功还是失败，sco 指令都会把当前 hart 上的所有保留标记全部清除。

对于 lro/sco 指令，要求 rbhd 寄存器中的地址是按数据宽度对齐的，即8字节对齐，否则会出发非对齐异常。

## 未尽事宜

### TBD：指令扩展

1开头的指令完全保留。

<!--

#### 融合指令

一种方案是提供融合指令，用一个32位编码实现多条指令的直接替代，从而大幅度缩减指令密度。

具体方案如下：
在链接时刻，进行代码扫描，确定可替换指令以及参数；然后存到ELF文件中的专门的节。
在加载时刻，加载该节的内容，设置好替代方案，每条指令都需要说明ha/hb/hc/hd是否需要替换，以及用哪个输入进行替换。
在运行时刻，运行到1开头的指令，则采用对应的多条指令进行替换，并且在替换时用输入参数替换对应的位域。

指令域仍然为8/6/6/6/6，最高4位为1xxx，后4位提供指令条数，最大为15条指令。
ha为融合指令编码，共支持32条融合指令。
其余三个位域为hb/hc/hd，分别提供了三个输入参数，用于替换事先设置好的位域。

例如，替代指令为3条，并且需要两个输入参数：

```simrisc

 insn1  replace-ha, origin-hb, origin-hc
 insn2  origin-ha, origin-hb, replace-ha
 insn3  replace-hb, origin-hb, origin-hc
```

关键问题在于：
1、由于是多条指令替换成一条指令，该指令后续的地址产生了变化，需要链接器保证程序逻辑的正确性；
2、br/call/jump/ret等指令不应作为候选，也就是说，不能发生跳转，被替换的指令应该在basic block内部；
3、异常如何处理是个关键问题？包括ld/st指令产生的MMU异常以及中断等。

#### 压缩指令

将每个32位指令的后28位进行拼接，然后在CPU内部解压。
CPU内部提供UID，因此解压后的代码只能在该CPU下进行执行。

### TBD：指示类指令

指示类指令用于传递编译指示或中间表示的语义信息到CPU硬件实现。

典型的指示类指令包括：

- 基本块信息：如循环嵌套层次，基本块长度，可能的循环次数等
- 跳转预测信息
- 并行指导
- 数据类型的专门说明

需要考虑好以下几个事情：

- 指示类指令是否允许有指示错误？
- 如何处理进程切换的情况，或者，进程切换前后如何保存恢复指示类指令的指示
- 现有的指示类扩展通常是用指令域的一部分来进行指示的，直接用完整指令的优缺点是什么？

-->

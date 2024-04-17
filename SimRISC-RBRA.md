# SimRISC地址类指令

## 存取类指令

### 存取RB寄存器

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

### 存取RA寄存器

RA寄存器都是64位，共有2条指令如下：

```simrisc
ldmra raha, rbhb, rdhc, immu6
stmra raha, rbhb, rdhc, immu6
```

限制如下：

- `immu6`不能为`0`

## 赋值类指令

### 寄存器组之间块赋值

不同寄存器组或相同寄存器组之间，可以互相进行块传输，块传输过程中不进行数据类型的转换，保持64位二进制不变，但是必需是多个连续的寄存器。
操作数类型为 `orri`，指令如下：

```simrisc
rb2rd   rdhb, rbhc, immu6
rd2rb   rbhb, rdhc, immu6
rb2rb   rbhb, rbhc, immu6

ra2rd   rdhb, rahc, immu6
rd2ra   rahb, rdhc, immu6
```

以 `rb2rd` 为例，指令语义为，将rbhc开始的immu6个寄存器复制到rdhb开始的immu6个寄存器中。
immu6为立即数，存在hd位域中，用来指定寄存器的个数，有效范围为1~63。

限制如下：

- 根据语义，rb/rf/ra之间不能进行直接赋值，ra与ra之间不能进行相互赋值
- `immu6`不能为`0`

### 立即数常数赋值：Immediate constant

立即数设置类指令直接用立即数对寄存器内的不同wyde进行赋值、或、与非、零扩展赋值。
由于立即数域为16位，因此，需要指定具体的wyde的位置，分别采用 `w3/w2/w1/w0`，对应 `MSW..LSW`。

针对rb寄存器，提供了orw/andnw/setzw指令，操作数类型为 `rwii`，指令如下：

```simrisc
setzw   rbha, ww, immu16
orw     rbha, ww, immu16
andnw   rbha, ww, immu16
```

## 算术运算类指令

### 加减操作

针对rb寄存器的加减运算，操作数类型为 `orrr`。
两个源操作数寄存器为`rbhc`和`rdhd`。操作结果不会产生溢出，采用`rbhb`作为目的寄存器。
具体指令如下：

```simrisc
add     rbhb, rbhc, rdhd
sub     rbhb, rbhc, rdhd
```

### 自增自减

自增自减指令需要两个源操作数，一个目的操作数。
操作数类型是 `rrii`，立即数为12位有符号数，虽然有位数限制，但是具有很好的便利性。
由于立即数采用补码的编码方式，无需区分加减操作。
具体指令如下：

```simrisc
addi    rbha, rbhb, imms12
```

注意，采用这种操作数类型的加法指令，无法判断是否溢出。
由于imms12为有符号数，该加法指令也隐含实现了减法指令。
针对rb寄存器的addi指令的重要性在于对栈指针的操作，在没有提供专门的push/pop类指令的情况下，栈指针需要通过显式的加减移动其位置。

### 比较操作

比较操作需要通过指令编码区分数据类型，cmp指令中的rb寄存器看作是无符号数。
比较操作会根据两个源操作数的比较结果，小于、等于、大于，分别设置目的操作数为-1、0、1。
后续的指令可以根据负数、非负数、零、非零、正数、非正数做出组合判断。

操作数类型是`orrr`。
具体指令如下：

```simrisc
cmp     rdhb, rbhc, rbhd
```

### PC相对寻址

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

## 控制流指令

由于SimRISC的指令都是4字节，并且4字节对齐，因此，当采用立即数作为偏移地址参与计算时，都会将其左移2位，以增大该指令可跳转到的地址范围。

### 空指令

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

### 条件跳转指令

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

### 无条件跳转指令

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

### 函数调用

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

### 函数返回

函数返回指令ret弹出返回地址栈的栈顶，并跳转过去。

ret指令增加了返回值的赋值功能，操作数类型为 `riii` ，即在函数返回的同时，修改一个rd寄存器的值为18位立即数；
通常，该寄存器为返回值寄存器，从而可以用一条ret指令实现C语言中的return 0或return -1。
无需设置返回值寄存器时，可以采用ret rd0, 0实现普通的ret指令。

操作数类型为： `riii`

```simrisc
ret     rdha, imms18
```

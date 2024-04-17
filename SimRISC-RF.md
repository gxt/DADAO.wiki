# SimRISC浮点类指令

浮点格式的定义符合IEEE754标准。

## 存取RF寄存器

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

- `immu6`不能为`0`

## 寄存器组之间块赋值

不同寄存器组或相同寄存器组之间，可以互相进行块传输，块传输过程中不进行数据类型的转换，保持64位二进制不变，但是必需是多个连续的寄存器。
操作数类型为 `orri`，指令如下：

```simrisc
rf2rd   rdhb, rfhc, immu6
rd2rf   rfhb, rdhc, immu6
rf2rf   rfhb, rfhc, immu6
```

指令语义为，将hc开始的immu6个寄存器复制到hb开始的immu6个寄存器中。
immu6为立即数，存在hd位域中，用来指定寄存器的个数，有效范围为1~63。

限制如下：

- `immu6`不能为`0`

## 立即数常数赋值：Immediate constant

针对rf寄存器，SimRISC提供了setw指令，操作数类型为 `rwii` ，指令如下：

```simrisc
setw    rfha, ww, immu16
```

setw指令只设置相应的16位，其余48位不变。
因此，32位单精浮点需要两条指令设置立即数的值，而64位双精浮点则需要四条指令进行设置。

## 格式转换指令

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

## 浮点运算指令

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

## 浮点比较指令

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

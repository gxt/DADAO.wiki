# SimRISC系统类指令

## 空指令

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

## 特权指令

用户态指令用于提供一个完备的用户态运行环境，特权态指令用来进行资源管理和状态配置等功能。

特权指令的执行会检查其地址空间是否合法。

特权态指令和用户态指令的指令域说明相类似。
一个32位的指令会被分解为5个部分：8/6/6/6/6，即op/ha/hb/hc/hd，其中ha专门用来指定上下文编号。

### 陷入指令

陷入指令用于将控制权转移到相应协处理器的异常向量地址。

操作数类型为：`ciii`

```simrisc
trap    ctxn, immu18
```

其中，ctxn指定上下文编号；ctxn0的陷入在权限控制上通常设置为可以从用户空间调用，即系统调用，专门用于用户态进程调用操作系统内核服务。

### 退出指令

退出指令用于退出当前的特权态，将控制权交还给陷入异常前的状态。

操作数类型为：`ciii`

```simrisc
escape  ctxn, imms18
```

其中，ctxn指定上下文编号；imms18指定退出时需要调整的偏移量和特权级；ctxn0的退出在权限控制上通常设置为退出后回到用户空间，即退出系统调用，专门用于从操作系统内核服务返回用户态进程。

### 协作指令

协作指令发送具体的命令给协处理器，协处理器根据命令完成相应的功能。

操作数类型为：`ciii`

```simrisc
cpco    ctxn, immu18
```

其中，ctxn指定上下文编号；immu18由协处理器自行扩展其含义，既可以是立即数，也可以是三个协处理器的寄存器组或寄存器号。

trap指令是处理器主动触发异常，并跳转执行相应的代码来处理异常。
cpco指令则是由处理器发送给cp的协作指令，并由cp执行其内部逻辑功能来完成该命令，该指令通常不会触发异常。

### 寄存器传输指令

这类指令用于协处理器的寄存器与rd寄存器之间进行相互赋值。

操作数类型为：`crrr`

```simrisc
cprd    ctxn, ctxg, ctxr, rdhd
cpwr    ctxn, ctxg, ctxr, rdhd
```

其中，ctxn指定上下文编号，ctxg和ctxr指定该协处理器内的寄存器组和寄存器号。

### SRAM块传输指令

这类指令用于协处理器内部的SRAM与内存之间的块传输，要求64字节对齐，并且是64字节的倍数。

操作数类型为：`crii`

```simrisc
cpld    ctxn, rbhb, immu12
cpst    ctxn, rbhb, immu12
```

其中，ctxn指定上下文编号，rbhb指定内存地址，要求是64字节对齐，传输长度为 (immu12 * 64)字节。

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

# SimRISC特权指令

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

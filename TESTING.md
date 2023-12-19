# 指令测试

## 指令测试规范

指令测试程序中用到rd寄存器时的规范如下：

| Name          | Meaning
| ---           | ---
| rd1           | >0：未产生异常，结果FAIL；0：未产生异常，结果PASS；<0：产生异常
| rd2           | 存放TESTNUM
| rd8 - rd15    | 测试框架使用（rd15存放预期结果，需要两个预期结果时采用rd14和rd15）
| rd16 - rd31   | 测试实例使用（rd31存放指令测试结果，需要两个目的寄存器时采用rd30和rd31）

***非法指令处理***

- 非法指令异常地址设置为：0x200000
- 非法指令处理流程：设置rd1的最高位为1，然后跳转到发生非法指令异常的位置的下一条指令

## 指令测试状态

### 存取类指令

TODO

### 赋值类指令

寄存器组之间块赋值

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| rd2rd     | Y     | N     |       |
| rb2rd     | Y     | N     |       |
| rd2rb     | Y     | N     |       |
| rb2rb     | Y     | N     |       |
| rf2rd     | N     | N     |       |
| rd2rf     | N     | N     |       |
| rf2rf     | N     | N     |       |
| ra2rd     | N     | N     |       |
| rd2ra     | N     | N     |       |

立即数常数赋值

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| setow-rd  | Y     | N     |       |
| setzw-rd  | Y     | N     |       |
| orw-rd    | Y     | N     |       |
| andnw-rd  | Y     | N     |       |
| setow-rb  | N     | N     |       |
| setzw-rb  | N     | N     |       |
| andnw-rb  | N     | N     |       |
| setw-rf   | N     | N     |       |

条件赋值

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| csn       | Y     | N     |       |
| csz       | Y     | N     |       |
| csp       | Y     | N     |       |
| cseq      | Y     | N     |       |
| csne      | Y     | N     |       |

### 算术运算类指令

加减操作

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| add-rd    | Y     | N     |       |
| sub-rd    | Y     | N     |       |
| add-rb    | N     | N     |       |
| sub-rb    | N     | N     |       |

自增自减

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| addi-rd    | Y     | N     |       |
| addi-rb    | N     | N     |       |

比较操作

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| cmps-rrii | Y     | N     |       |
| cmpu-rrii | Y     | N     |       |
| cmps-orrr | Y     | N     |       |
| cmpu-orrr | Y     | N     |       |
| cmp-rb    | Y     | N     |       |

乘除操作

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| muls      | Y     | N     |       |
| mulu      | Y     | N     |       |
| divs      | Y     | N     |       |
| divu      | Y     | N     |       |

PC相对寻址

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| adrp      | Y     | N     |       |

### 逻辑运算类指令

逻辑运算

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| and       | Y     | N     |       |
| orr       | Y     | N     |       |
| xor       | Y     | N     |       |
| xnor      | N     | N     |       |
| andi      | Y     | N     |       |

位操作指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| shlu-orrr | Y     | N     |       |
| shru-orrr | Y     | N     |       |
| shrs-orrr | Y     | N     |       |
| exts-orrr | Y     | N     |       |
| extz-orrr | Y     | N     |       |
| shlu-orri | Y     | N     |       |
| shru-orri | Y     | N     |       |
| shrs-orri | Y     | N     |       |
| exts-orri | Y     | N     |       |
| extz-orri | Y     | N     |       |

### 控制流指令

TODO

### 浮点指令

TODO

### 特权指令

TODO

### 原子指令

TODO

# 指令测试

测试代码目录：`./DADAO-testset/isa/`

## 指令测试规范

指令测试程序中用到rd寄存器时的规范如下：

| Name          | Alias         | Meaning   |
| ---           | ---           | ---       |
| rd1           | RD_FLAG       | 0：未产生异常，结果PASS；非0：产生异常或FAIL  |
| rd2           | RD_NAME       | 名称                                      |
| rd3           | RD_PASS       | 正在测试第几个case                        |
| rd4 - rd5     | RD_EXP1 - 2   | 存放期待结果                              |
| rd6 - rd7     | RD_RET1 - 2   | 存放返回结果                              |
| rd8 - rd15    |               | 测试框架使用                              |
| rd16 - rd31   |               | 测试实例使用                              |

***非法指令处理***

- 非法指令异常地址设置为：0x200000
- 非法指令处理流程：设置rd1的最高位为1，然后跳转到发生非法指令异常的位置的下一条指令

## 数据类指令

存取类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| rrii-ldxx     | Y     | N     | ldo/ldbu/ldbs/ldwu/ldws/ldtu/ldts         |
| rrii-stxx     | Y     | N     | sto/stb/stw/stt                           |
| rrri-ldmxx    | Y     | N     | ldmo/ldmbu/ldmbs/ldmwu/ldmws/ldmtu/ldmts  |
| rrri-stmxx    | Y     | N     | stmo/stmb/stmw/stmt      |

赋值类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---           |
| orri-rd2rd    | Y     | N     |               |
| rwii-setxw    | Y     | N     | setzw/setow   |
| rwii-orw      | Y     | N     |               |
| rwii-andnw    | Y     | N     |               |
| rrrr-csx      | Y     | N     | csn/csz/csp   |
| rrrr-csxx     | Y     | N     | cseq/csne     |

算术运算类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| rrrr-add      | Y     | N     |       |
| rrrr-sub      | Y     | N     |       |
| rrii-addi     | Y     | N     |       |
| rrii-cmpx     | Y     | N     | cmpu/cmps |
| orrr-cmpx     | Y     | N     | cmpu/cmps |
| rrrr-mulx     | Y     | N     | mulu/muls |
| rrrr-divx     | Y     | N     | divu/divs |

逻辑运算类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orrr-and      | Y     | N     |       |
| orrr-orr      | Y     | N     |       |
| orrr-xor      | Y     | N     |       |
| orrr-xnor     | Y     | N     |       |
| rrii-andi     | Y     | N     |       |
| orrr-shxx     | Y     | N     | shlu/shru/shrs    |
| orri-shxx     | Y     | N     | shlu/shru/shrs    |
| orrr-extx     | Y     | N     | exts/extz         |
| orri-extx     | Y     | N     | exts/extz         |

## 地址类指令

存取类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| rrii-ldrb     | Y     | N     |       |
| rrii-strb     | Y     | N     |       |
| rrri-ldmrx    | Y     | N     | ldmrb/ldmra   |
| rrri-stmrb    | Y     | N     | stmrb/stmra   |

赋值类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orri-rx2rx    | Y     | N     | rb2rb/rd2rb/rb2rd，缺rd2ra/ra2rd  |
| rwii-setzw    | Y     | N     |       |
| rwii-orw      | Y     | N     |       |
| rwii-andnw    | Y     | N     |       |

算术运算类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orrr-add      | Y     | N     |       |
| orrr-sub      | Y     | N     |       |
| rrii-addi     | Y     | N     |       |
| orrr-cmp      | Y     | N     |       |
| riii-rela     | Y     | N     |       |

控制流指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| rrii-brxx     | Y     | N     | breq/brne      |
| riii-brxx     | Y     | N     | brn/brnn/brz/brnz/brp/brnp    |
| iiii-jump     | Y     | N     |       |
| rrii-jump     | Y     | N     |       |
| iiii-call     | Y     | N     |       |
| rrii-call     | Y     | N     |       |
| riii-ret      | Y     | N     |       |

## 浮点类指令

存取类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| rrii-ldfx     | Y     | N     | ldft/ldfo     |
| rrii-stfx     | Y     | N     | stft/stfo     |
| rrri-ldmfx    | Y     | N     | ldmft/ldmfo   |
| rrri-stmfx    | Y     | N     | stmft/stmfo   |

赋值类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orri-rx2rx    | Y     | N     | rf2rf/rd2rf/rf2rd |
| rwii-setw     | Y     | N     |       |

格式转换指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orri-fx2fx    | Y     | N     | ft2fo/fo2ft               |
| orri-fx2ix    | Y     | N     | ft2it/fo2it/ft2io/fo2io   |
| orri-fx2ux    | Y     | N     | ft2ut/fo2ut/ft2uo/fo2uo   |
| orri-ix2fx    | Y     | N     | it2ft/io2ft/it2fo/io2fo   |
| orri-ux2fx    | Y     | N     | ut2ft/uo2ft/ut2fo/uo2fo   |

浮点运算指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---           |
| orrr-fxadd    | Y     | N     | ftadd/foadd   |
| orrr-fxsub    | Y     | N     | ftsub/fosub   |
| orrr-fxmul    | Y     | N     | ftmul/fomul   |
| orrr-fxdiv    | Y     | N     | ftdiv/fodiv   |
| orrr-fxrem    | N     | N     | TODO          |
| orrr-fxsclb   | N     | N     | TODO          |
| rrrr-fxmadd   | Y     | N     | ftmadd/fomadd |
| orri-fxroot   | Y     | N     | ftroot/foroot |
| orri-fxlog    | N     | N     | TODO          |

浮点符号位操作指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orrr-fxsgnj   | Y     | N     | ftsgnj/fosgnj     |
| orrr-fxsgnn   | Y     | N     | ftsgnn/fosgnn     |

浮点比较指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---   |
| orrr-fxqcmp   | Y     | N     | ftqcmp/foqcmp     |
| orrr-fxscmp   | Y     | N     | ftscmp/foscmp     |

浮点条件赋值指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---       | :---: | :---: | ---   |
| rrrr-csx  | Y     | N     | csn/csz/csp   |
| orrr-csxx | Y     | N     | csp1/csnp1    |

浮点分类指令

| 指令 | 基本测试 | 边界条件 | 备注 |
| ---           | :---: | :---: | ---               |
| orri-fxcls    | Y     | N     | ftcls/focls       |

# SimRISC-QFC

## SimRISC 0.2版本的指令opcode布局

|               | xxxx-x000 | xxxx-x001 | xxxx-x010 | xxxx-x011 | xxxx-x100 | xxxx-x101 | xxxx-x110 | xxxx-x111     |
| ---           | ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---           |
| 0000-0xxx     |           |           |           |           |           |           |           |               |
| 0000-1xxx     |           |           |           |           |           |           |           |               |
| 0001-0xxx     | MISC-Norm |           | cmps-rrii | cmpu-rrii | orw-rwii  | andnw-rwii| setzw-rwii| setow-rwii    |
| 0001-1xxx     | andi-rrii | addi-rrii | add-rrrr  | sub-rrrr  | muls-rrrr | mulu-rrrr | divs-rrrr | divu-rrrr     |
| 0010-0xxx     | csn-rrrr  |           | csz-rrrr  |           | csp-rrrr  |           | cseq-rrrr | csne-rrrr     |
| 0010-1xxx     | brn-riii  | brnn-riii | brz-riii  | brnz-riii | brp-riii  | brnp-riii | breq-rrii | brne-rrii     |
| 0011-0xxx     | ldbs-rrii | ldws-rrii | ldts-rrii | ldo-rrii  | ldmbs-rrri| ldmws-rrri| ldmts-rrri| ldmo-rrri     |
| 0011-1xxx     | stb-rrii  | stw-rrii  | stt-rrii  | sto-rrii  | stmb-rrri | stmw-rrri | stmt-rrri | stmo-rrri     |
| 0100-0xxx     | ldbu-rrii | ldwu-rrii | ldtu-rrii | ldrb-rrii | ldmbu-rrri| ldmwu-rrri| ldmtu-rrri| ldmrb-rrri    |
| 0100-1xxx     | adrp-riii | addi-rrii |           | strb-rrii | orw-rwii  | andnw-rwii| setzw-rwii| stmrb-rrri    |
| 0101-0xxx     | MISC-RF   |           | ldft-rrii | ldfo-rrii | setw-rwii |           | ldmft-rrri| ldmfo-rrri    |
| 0101-1xxx     |           |           | stft-rrii | stfo-rrii |           |           | stmft-rrri| stmfo-rrri    |
| 0110-0xxx     |           |           |           |           | jump-iiii | jump-rrii |           | ldmra-rrri    |
| 0110-1xxx     |           |           |           |           | call-iiii | call-rrii | ret-riii  | stmra-rrri    |
| 0111-0xxx     | MISC-AMO  | cpco-ciii | cprd-crrr | cpwt-crrr | cpld-crii | cpst-crii | trap-ciii | escape-ciii   |
| 0111-1xxx     |           |           |           |           |           |           |           |               |

- 0000开头的两行预留给hint类指令
- 0100开头的一行是专门操作rb寄存器的，这一行的addi/orw/andnw/setzw指令，其操作数为rb寄存器
- 0111开头的两行为特权指令

### MISC-Norm指令编码

|           | xxx-000   | xxx-001   | xxx-010   | xxx-011   | xxx-100   | xxx-101   | xxx-110   | xxx-111       |
| ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---           |
| 000-xxx   | swym-oiii |           |           |           |           |           |           |               |
| 001-xxx   | and-orrr  | orr-orrr  | xor-orrr  | xnor-orrr |           |           |           |               |
| 010-xxx   |           | shlu-orrr | shrs-orrr | shru-orrr | exts-orrr | extz-orrr |           |               |
| 011-xxx   |           | shlu-orri | shrs-orri | shru-orri | exts-orri | extz-orri |           |               |
| 100-xxx   |           |           |           |           | cmps-orrr | cmpu-orrr |           |               |
| 101-xxx   | rd2rd-orri| rd2rb-orri| rb2rd-orri| rb2rb-orri|           | cmp-orrr  | add-orrr  | sub-orrr      |
| 110-xxx   |           | rd2rf-orri| rf2rd-orri| rf2rf-orri|           |           |           |               |
| 111-xxx   |           | rd2ra-orri| ra2rd-orri|           |           |           |           | unimp-oiii    |

- 101开头的cmp/add/sub指令是专门操作rb寄存器的
- unimp = un-implemented：此编码专门保留给需要触发illi异常的情况；（16进制为0x10FC0000 - 0x10FFFFFF）

### MISC-RF指令编码

|           | xxx-000   | xxx-001   | xxx-010   | xxx-011   | xxx-100   | xxx-101   | xxx-110   | xxx-111       |
| ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---           |
| 000-xxx   |           | ft2fo     | ft2rd     | rd2ft     | ftabs     | ftneg     | ftsqrt    |               |
| 001-xxx   |           | fo2ft     | fo2rd     | rd2fo     | foabs     | foneg     | fosqrt    |               |
| 010-xxx   | ftadd     | ftsub     | ftmul     | ftdiv     |           |           |           |               |
| 011-xxx   | foadd     | fosub     | fomul     | fodiv     |           |           |           |               |
| 100-xxx   | ftcun     | ftcor     | ftcne     | ftceq     | ftclt     | ftcge     | ftcgt     | ftcle         |
| 101-xxx   | focun     | focor     | focne     | foceq     | foclt     | focge     | focgt     | focle         |
| 110-xxx   |           |           |           |           |           |           |           |               |
| 111-xxx   |           |           |           |           |           |           |           |               |

### MISC-AMO指令编码

|           | xxx-000   | xxx-001   | xxx-010   | xxx-011   | xxx-100   | xxx-101   | xxx-110   | xxx-111       |
| ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---           |
| 000-xxx   | fence-oiii|           |           |           |           |           |           |               |
| 001-xxx   |           |           |           |           |           |           |           |               |
| 010-xxx   |           |           |           |           |           |           |           |               |
| 011-xxx   |           |           |           |           |           |           |           |               |
| 100-xxx   | ldo_nn    | ldo_nr    | ldo_an    | ldo_ar    |           |           |           |               |
| 101-xxx   | sco_nn    | sco_nr    | sco_an    | sco_ar    |           |           |           |               |
| 110-xxx   |           |           |           |           |           |           |           |               |
| 111-xxx   |           |           |           |           |           |           |           |               |

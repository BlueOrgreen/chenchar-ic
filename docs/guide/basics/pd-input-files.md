---
title: 数字后端输入需要哪些文件
description: Physical Design 的七类输入——Netlist、SDC、LEF、LIB、Tech File、ITF、MAP；各自在后端流程里干什么，MAP 为什么影响 SPEF / GDS
date: 2026-11-16
---

# 数字后端输入需要哪些文件

> 类型：基础知识  
> 图：Physical Design 的输入文件清单

![数字后端输入文件：Netlist / SDC / LEF / LIB / Tech File / ITF / MAP](./images/pd-input-files.png)

## 七类文件

- **Netlist**：网表，设计对象——门级连接关系，P&R 改的就是它
- **SDC**：时序约束——clock、input / output delay、false path、max_transition / max_cap 等
- **LEF**：抽象物理信息——cell / macro 的 SIZE、pin、OBS；Tech LEF 还给层和规则
- **LIB**：Cell delay——时序 / 功耗 / 功能模型，NLDM 或 CCS
- **Tech File**：工艺参数——layer、via、width / spacing 规则
- **ITF**：寄生参数提取——工艺栈的 R/C 模型，StarRC 用它生成 nxtgrd
- **MAP**：物质层映射（layer map）——层名和 GDS layer / datatype 的对应关系

## 容易混的几组

**LEF vs LIB**：LEF 管“长什么样”（物理），LIB 管“多快、多耗电、什么逻辑”（时序功耗）。详见 [LEF / lib / SDC 文件描述什么](./lef-file.md)。

**Tech File vs LEF**：Tech LEF 里也有层和规则；Tech File 更偏 foundry 给的全套工艺参数（有时是 ICT / TF），和 Tech LEF 配合用。

**ITF vs MAP**：ITF 描述“每层是什么材料、多厚、电阻电容多少”；MAP 描述“这一层在工具里叫什么、在 GDS 里是几号”。

## MAP 干什么

**map 文件：利用它生成正确的 SPEF 文件和 GDS 文件。**

- 导 GDS：把 LEF / DEF 里的层名映射到 GDS 的 layer / datatype，层号错了 GDS 就错了
- 抽 SPEF：StarRC 按 MAP 把版图的层对回工艺层，层对不上，RC 就挂错层，SPEF 不可信，甚至出 short / open
- 所以它文件不大，但少了或错了，后面全错

## 一套 flow 里怎么用

- Innovus 导入设计：netlist + LEF + LIB + SDC + tech file
- 绕线、DRC：tech file / tech LEF 里的层和规则
- StarRC 抽 RC：ITF → nxtgrd，再配 LEF、DEF、MAP、netlist 得到 SPEF
- 出 GDS：用 MAP 做层映射

## 相关笔记

- [LEF / lib / SDC 文件描述什么](./lef-file.md)
- [Chip Finish & StarRC 需要哪些文件](../../experience/t12nm/chipFinish.md)
- [CMOS 管基础（NMOS 结构 / 源漏）](./cmos-transistor.md)

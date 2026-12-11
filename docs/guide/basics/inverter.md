---
title: 反相器（Inverter）
description: 反相器 = PMOS + NMOS 互补；原理图、版图、VDD/GND bus、poly 输入输出、well tie 与 substrate tie
date: 2026-12-05
---

# 反相器（Inverter）

> 反相器：其实就是 NMOS + PMOS。

- 输入 0：PMOS 导通、NMOS 关断 → 输出接 VDD → 1
- 输入 1：NMOS 导通、PMOS 关断 → 输出接 VSS → 0

![反相器原理图与版图](./images/inverter-schematic-and-layout.png)

![反相器版图：VDD bus / GND bus、poly 输入输出、well tie 与 substrate tie](./images/inverter-layout-vdd-gnd.png)

版图里能看到：

- 上方 **VDD bus**、下方 **GND bus**
- 输入输出走 **poly1**
- 左上 **n+ well tie down**（N-well 接 VDD）、左下 **p+ substrate tie down**（P-sub 接 VSS）


#### 反相器刨面图

![TapCell 剖面示意（N-well tie / P-sub tie）](./images/tapcell-cross-section-annotated.png)


## 相关笔记

- [CMOS 管基础](./cmos-transistor.md)
- [Physical Cell（EndCap / TapCell / Decap）](./physical-cell.md)

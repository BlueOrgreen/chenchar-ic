---
title: CMOS 管基础（NMOS 结构 / 源漏 / CMOS 反相器）
description: 一张 NMOS 剖面图：P 衬底、N+ 源漏、栅氧与 Poly 栅极；源漏怎么按电位区分；CMOS 互补结构为什么静态不耗电；和 12nm FinFET 的关系
date: 2026-11-16
---

# CMOS 管基础

> 类型：基础知识  
> 图：NMOS 剖面（平面 MOS 教学示意图）

![NMOS 剖面：P 衬底上的 N+ 源漏、栅氧和 Poly 栅极](./images/cmos-nmos-structure.png)

## 图上是什么

- 底部是 **P 型衬底**（Substrate P）。
- 两个深色区是 **N+ 源极 / 漏极**，靠 N+ 掺杂做出来。注意它们不是 N-well——N-well 是 PMOS 用的整块 N 型阱，这里只是两个 N+ 注入区。
- 两个 N+ 之间、栅极下面的区域是 **沟道区**。
- 栅极下面是薄薄一层 **SiO2 栅氧**；两边厚的是场氧，用来隔离。
- 最上面橙色 / 黄色那条是 **Poly（多晶硅）栅极**。栅氧 + Poly 合起来才是 gate 结构。

## 怎么导通

- **NMOS**：`Vgs > Vt` 时，正栅压把 P 衬底表面的电子吸到栅氧下面，形成一层 N 型反型层（沟道），源漏导通。
- **PMOS**：`Vgs < Vt`（Vt 为负）时导通，靠空穴导电。
- `Vt` 就是**阈值电压**。RVT / LVT / ULVT 换的就是这个值：Vt 低 → 同样 VDD 下过驱动大 → 电流大、cell 快、漏电也大。

## CMOS 是什么

CMOS = complementary MOS，NMOS 和 PMOS 互补着用。以反相器为例：

- 输入 0：PMOS 导通、NMOS 关断 → 输出接 VDD → 1
- 输入 1：NMOS 导通、PMOS 关断 → 输出接 GND → 0
- 稳态时上下总有一个关着，VDD 到 GND 没有直流通路 → 静态只耗 leakage

反相器：其实就是 NMOS + PMOS。

![CMOS 反相器剖面：N-well 里的 PMOS + P 衬底上的 NMOS](./images/cmos-inverter-cross-section.png)

![Tapcell 剖面示意](./images/tapcell-cross-section.png)

这也接上之前的结论：**翻转时才有动态电流**（给负载电容充放电），静止时只剩漏电；IR drop 的电流尖峰也就出现在翻转那一刻。

## 和 12nm 的关系

这张图是**平面 MOS** 的教学示意。T12nm 实际器件是 **FinFET**：沟道做成一条竖起来的“鳍”，栅极从三面裹住它，控制力更强、漏电更小。但源漏、沟道、Vt、栅氧这些概念是一样的。

## 相关笔记

- [Transition（slew）](./transition.md)
- [HVT / SVT / LVT 的 PPA 差异](../../experience/t12nm/low-power-design.md)
- [Leakage 优化：VT Swap](../../experience/t12nm/leakage-optimization.md)
- [为何 Signoff 后还要看 IR Drop](../../experience/t12nm/ir-drop-after-signoff.md)

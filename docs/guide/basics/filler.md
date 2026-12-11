---
title: Chip Finish 为什么要插 Filler（填充单元）
description: Filler 填满 Row 里剩余的 site，让 N-well / P-well 和 VDD/VSS rail 在整行连续；断开会出 well spacing DRC、PG 断开
date: 2026-11-28
---

# Chip Finish 为什么要插 Filler

> 插入 filler 为了将 n-well 连通。

## 这句话在说什么

标准单元是按 row 摆的，摆完不可能严丝合缝，行里会剩下一些空 site。

**Filler 就是把这些空 site 填满的“空壳单元”**：没有逻辑、没有输入输出，但自带和标准单元一样的 **N-well / P-well 图形**和 **VDD / VSS 电源轨**。

填进去之后，整行的 well 和电源轨就连成了一条。

## 为什么 N-well 必须连通

标准单元的 N-well 不是每个 cell 独立的，而是在 row 上**连续**铺过去，作为 PMOS 的公共 body。

如果中间留了空 site：

- N-well 图形断开，出现 **well 到 well 的间距 DRC**（NWELL spacing）
- 断点两侧的 well 电位靠什么连？只能靠更远的 tapcell，供电路径变长
- 严重时局部 well 浮空，latch-up 风险上升

插 filler 后，well 在几何上连成一片，后面的 tapcell 再把 well tie 到电源，body 电位才稳定。

## 一个容易混的点：filler ≠ tapcell

| | 作用 |
|---|---|
| **Filler** | 填满空 site，让 **well / rail 图形连续** |
| **Tapcell** | 在 well 上打 **body tie**，把 well 接到 VDD / VSS |

所以准确说法是：**filler 负责“连通图形”，tapcell 负责“接通电位”**，两者缺一不可。

## 除了 well，还解决什么

1. **电源轨连续**：filler 带 VDD/VSS rail，行内供电不断开
2. **密度规则**：metal / poly / OD 的 density 要满足上下限，filler 帮着凑
3. **CMP 平坦化**：版图密度不均匀会影响化学机械抛光
4. **消除空隙 DRC**：row 内空 site 容易触发 spacing / 边界类 DRC

## FinFET 下的 filler 变体

12nm 这类 FinFET 工艺，filler 不只有一种：

- 带 implant 的 filler / 不带 implant 的 filler
- 不带 OD（diffusion）的 filler

你 placeopt 脚本里的 `-place_detail_no_filler_without_implant`、`-place_detail_use_no_diffusion_oxide_filler` 就是在控制这些变体，目的是同时满足 implant / OD 层的规则。

## 插入顺序

```text
DCAP → Filler → Via1
```

- DCAP 也占 site，**必须先插**，否则位置被 filler 占了
- Filler 最后把剩下的空 site 填满
- 然后才插 via1、出 GDS

Innovus 里对应 `addFiller` / `removeFiller`，插完跑一遍 DRC 和 connectivity 确认。

## 相关笔记

- [Chip Finish & StarRC](../../experience/t12nm/chipFinish.md)
- [数字后端输入需要哪些文件](./pd-input-files.md)
- [QRC 是什么（寄生参数提取）](./qrc.md)

---
title: Routing 做什么
description: Routing 把逻辑 net 转成物理金属 net shape，并保证时序与 Routing DRC；分 global route、detail route、search & repair 三阶段
date: 2026-11-30
---

# Routing 做什么

> 将设计中所有逻辑 net 转换成物理金属的 net shape，同时确保时序和 Routing DRC 没有问题。

![Routing 三阶段：global route → detail route → search & repair](./images/routing-overview.png)

## 图里三阶段

### 1. Global Route：分配层和轨道

- 把 core 划成 **gcell** 网格，给每条 net 分配走哪层、大致走哪条轨道
- 目标是**拥塞可控、线长合理**，不做精确形状
- 图左能看到 net 还是示意路径（红线/蓝线），标了 M4 和 via 的规划
- 输出 route guide，给 detail route 用

### 2. Detail Route：画真实金属

- 在分配好的区域内画**真实几何**：每段线在哪个层、多宽、在哪打 via
- 图右：M3 竖线、M2 / M1 横线，以及 via1 / via2 / via3
- 底部那句：**通过 VIA3、VIA2、VIA1 实现 M4 到 M1 的物理连接**
- 同时处理 pin access、DRC、双曝光 coloring

### 3. Search & Repair：修 DRC

- 扫 spacing、short、open、via enclosure、min area
- 局部 rip-up & reroute，一轮轮收敛
- 也可能带 timing-driven / SI-driven 的修复

## 几个关键概念

**net shape** = 金属矩形 + via。一条逻辑 net 在版图上可能就是好几段不同层的金属，加一串 via。

**层分配**：M1 通常留给 std cell 内部短线和 pin access，高层给长线、时钟。图里 M4 到 M1 的跨层连接就靠 via 堆。

**pin access**：std cell 的 pin 在 M1/M2，detail route 必须从合法位置接出来，不然会出 pin access DRC。

**double patterning**：12nm 下 M2/M3 要满足 coloring 约束，同色、异色的间距规则不同，routing 必须 color-aware。

## 时序和 DRC 是一起收敛的

```text
route 完 → 提取 RC（QRC / StarRC）→ 时序才有真实值
修 DRC 要动线 → 线动了时序又变 → post-route opt 再修
```

所以 routing 不是“画完就结束”，而是 **DRC 和 timing 来回迭代**，直到两边都干净。

## 常见 Routing DRC

- **spacing**：线到线、线到 via 的间距不够
- **short**：两条 net 连在一起
- **open**：线断了，或 via 没接上
- **via enclosure**：金属包 via 的余量不够
- **min area**：金属面积太小
- **antenna**：长线在制造中积累电荷，需要跳层或加 diode

## 相关笔记

- [GRC / GCell 是什么（Global Routing Cell）](./gcell.md)
- [Routing（Double Patterning / Power Aware）](../../experience/t12nm/routing.md)
- [QRC 是什么（寄生参数提取）](./qrc.md)
- [CTS 做什么](./cts.md)
- [Placement 做什么](./placement.md)

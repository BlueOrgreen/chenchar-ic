---
title: Placement 做什么
description: Placement 把设计中所有 cell 摆到 core 区域，并保证时序与拥塞；分三步——coarse placement 粗摆、refinePlace 落到 row、时序与 congestion 优化；线延迟靠 early global route 估算
date: 2026-11-30
---

# Placement 做什么

> Placement 做了哪些事情？
>
> 将设计中的所有 cell 摆放到 core 区域，同时确保时序和 congestion 没有问题，其分为以下几个步骤：
>
> 1. Coarse placement，粗摆
> 2. RefinePlace，将 std cell 摆放到 row 上
> 3. 时序 & congestion 优化

![Placement 三阶段：coarse placement → refinePlace → 时序与 congestion 优化](./images/placement-flow.png)

## 图里在讲什么

图从左到右正好是三阶段：

- **左（Coarse placement）**：cell 大致落在 core 里，但没对齐 row，允许重叠
- **中（RefinePlace）**：cell 落到 row 上；虚线标的是“逻辑连接 net”，说明逻辑上相连的 cell 被放得比较近
- **右（优化后）**：插了 buffer、挪了 cell，路径变短、拥塞缓解

图底部那句很关键：**逻辑 net 对应的线延时是通过 early global route 估算得到的。**

## 1. Coarse placement：粗摆

这一步只决定“大致放哪”：

- 目标是把逻辑上相连的 cell 放近，**总总线长最短**
- 关注密度均匀，避免局部堆太满
- **允许重叠，不要求对齐 row**
- 此时还没布线，net delay 只能用 **early global route** 估一个大概

它输出的是一个粗略布局，给后两步做基础。

## 2. RefinePlace：落到 row 上

粗摆的 cell 是“飘”的，这一步做合法化：

- 把 cell **对齐到 row / site**
- **消除 overlap**
- 尽量保持粗摆时的相对位置，否则前面的优化白做
- 顺带处理 base layer 的间距、pin access 相关 DRC

Innovus 里对应 `refinePlace`，之后用 `checkPlace` 检查摆放合法性。

## 3. 时序 & congestion 优化

布局合法之后，再围绕时序和拥塞做优化：

- **cell sizing**：换驱动更强的 cell
- **插 buffer**：修长线、修 max_transition
- **挪 cell**：把关键路径上的 cell 拉近
- **swap VT**：setup 紧的时候换 LVT
- 同时压 congestion hot spot，避免后面绕不开

`place_opt_design` 把这三步串起来跑，内部就是 global place → legalize → timing / DRV / congestion / density 优化。

### 优化阶段会插 buffer 吗

会。图右侧那个标着 **buffer** 的方块，就是优化阶段插进去的。

| 场景 | 目的 |
|---|---|
| 长线 / 高扇出 net | 打断长线，修 max_transition、max_cap |
| setup 紧的路径 | 加 buffer 增强驱动（常配合 sizing） |
| 高 fanout 控制信号 | 隔离扇出，避免一个 driver 带太多负载 |
| DRV 违例 | 修 slew、cap |

但插 buffer 是双刃剑：

- **对时序**：可能变好（驱动强、线短）
- **对 congestion**：可能变差——多一个 cell 就多占面积、多几条线

所以工具是在两者之间权衡的。设计本来就拥塞时，opt 会更保守，宁可不插。

两个容易混的点：

1. **这里插的是 data path buffer，不是 clock buffer。** Clock tree 的 buffer 归 CTS，placement 阶段时钟还是理想的，只做 clock-aware placement（比如 ICG 靠近扇出寄存器）。
2. **placement 插的 buffer 基于估算。** 线延迟还是 early global route 估的，route 后真实 RC 出来，这些 buffer 可能被保留、resize，或者在 post-route opt 里被删掉重来。

## 为什么 placement 阶段的时序不能全信

因为还没 detailed route：

```text
placement：early global route 估算 RC → 时序是“预估”
routing  ：真实绕线 → 提取 RC → 时序才准
```

所以 placement 阶段要设 OCV / derate，让优化目标贴近 signoff；真正的结论还是要等 route 后提取再看。

## 常见检查指标

- **congestion / overflow**：局部绕线资源够不够
- **density**：cell 密度是否过高
- **WNS / TNS**：时序收敛趋势
- **max_transition / max_cap**：DRV 有没有压住

## 相关笔记

- [Placement 做什么（T12nm 经验口径）](../../experience/t12nm/placement.md) —— 约束、checkPlace、OCV setting
- [CTS 要点](../../experience/t12nm/cts.md)
- [Routing（Double Patterning / Power Aware）](../../experience/t12nm/routing.md)
- [Chip Finish 为什么要插 Filler](./filler.md)

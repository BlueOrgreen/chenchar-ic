---
title: CTS 做什么
description: CTS 从时钟起点 clk 长 clock inverter tree 到各个 sink 点，保证 latency 尽可能短、skew 尽可能平；分 clustering、balance、clock net routing 三阶段
date: 2026-11-30
---

# CTS


## 做什么

> 从时钟起点 clk 长 clock inverter tree 到各个 sink 点，同时确保 latency 尽可能短，skew 尽可能平。

![CTS 三阶段：clustering → balance → clock net routing](./images/cts-overview.png)

####  图上的两句话
1. **从时钟起点 clk 长 clock inverter tree 到各个 sink 点（终点）**
2. **确保各路时钟路径延迟相等，各路时钟路径延时（长度）最短**

第 1 句是“建树”，第 2 句是“调平”。对应到指标就是：

- 路径短 → **latency 小**
- 延迟相等 → **skew 小**

## 基本概念

- **sink**：时钟的终点——触发器 CK pin、ICG 的时钟端、memory 的 clock pin
- **latency / insertion delay**：从 clk root 到某个 sink 的延迟
- **skew**：两个 sink 到达时间的差
- **时钟定义点**: create_clock
- **默认的起点和终点**: DFF/CK 、 Memory/CK 、 IP/CK 、 子模块/CK

理想情况是所有 sink 同一时刻收到时钟：latency 小、skew = 0。实际做不到，CTS 就是尽量靠近。

## 三个阶段

1. **Clustering：建初始树**

- 把 sink 按**物理位置、时钟域**分组（cluster）
- 长出一棵初始的 inverter / buffer 树，决定拓扑和级数
- 图左边蓝线就是刚长出来的树，还没调平

这一步主要回答：**从 root 到各个区域，怎么分层、几级驱动。**

2. **Balance：把延迟调相等**

- 插入 **clock balance inverter（cdb）** 或调整 buffer
- 让每条路径的总延迟尽量一致
- 图右边那两处虚线标的就是补上去的 balance inverter

调平不是简单“拉齐长度”，而是让**延迟**相等——长度一样不代表延迟一样，负载、层、slew 都会影响。

3. **Clock net routing：时钟走线**

- clock net 按 **NDR（double width / double spacing）** 走
- 关键时钟做 **shielding**，减少串扰
- 这一步之后，时钟的 RC 才是真实的，latency / skew 要用提取后的数据再看


4. **post conditioning**



## 其他

#### inverter 和 buffer




#### latency 和 skew 怎么取舍

- 通常**先保 skew，再压 latency**
- latency 太短，可能驱动级数不够、slew 变差；所以“最短”是有前提的
- 有时候故意做 **useful skew**：让某条路径的 capture 晚一点，换 setup 余量

#### 和 signoff 的关系

- **CTS 前**：时钟是 ideal 的，工具假设零延迟
- **CTS 后**：时钟变成 propagated，latency / skew 都是真实值
- 所以 CTS 之后 setup/hold 会明显变化，需要再修一轮





## 相关笔记

- [CTS 要点：Sink Type / SDC→CCOpt / Clock NDR / Routing](../../experience/t12nm/cts.md)
- [CTS：Clock Path / Data Path 预算](../../experience/t12nm/cts-path-budget.md)
- [CTS：CCOpt Mode、步骤、漏 Tree 与 Debug](../../experience/t12nm/cts-ccopt-mode-debug.md)
- [Placement 做什么](./placement.md)

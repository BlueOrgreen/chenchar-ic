---
title: GRC / GCell 是什么（Global Routing Cell）
description: early global route 把设计切成 Gcell 网格，按每个 Gcell 能提供的绕线资源和实际占用估算 congestion
date: 2026-12-01
---

# GRC / GCell 是什么（Global Routing Cell）

> early global route 需要用到 GRC（global routing cell，也写作 **Gcell**）。工具会把设计拆成很多个 Gcell 网格，看每个 Gcell 能提供多少绕线资源、实际需要占用多少绕线资源，估算这个 Gcell 的线能不能绕通。它是工具用来估算 **congestion** 的。

## 怎么估 congestion

每个 Gcell 都有两笔账：

- **supply**：这个格子里、这一层能走多少条 track——可用绕线资源
- **demand**：有多少 net 需要穿过这个格子——实际要占的绕线资源

**demand > supply 就是 overflow**，也就是拥塞。global route 先按 Gcell 粗算，找出哪里要爆，再决定怎么调。

## early global route 拿它做什么

- 粗略规划每条 net 走哪层、大致走哪片区域
- 提前看出 floorplan / placement 留下的拥塞热点
- 拥塞严重的地方，后面可能要靠调摆放、加 buffer、改层分配来解

它只看 Gcell 级别的资源账，不画真实金属——真实几何是 detail route 的事。

## 相关笔记

- [Routing 做什么](./routing.md)
- [Placement 做什么](./placement.md)
- [CTS 做什么](./cts.md)

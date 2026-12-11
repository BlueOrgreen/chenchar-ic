---
title: Physical Cell（EndCap / TapCell / Decap）
description: physical cell 没有逻辑功能：EndCap 保证 row 两端环境一致，TapCell 做 N-well / P-sub 的 tie 防 latch-up，Decap 滤波稳压降 IR drop，Filler 填 row 空隙
date: 2026-12-05
---

# Physical Cell

> physical cell：指的是没有逻辑功能的 cell，主要有 endcap cell、tapcell、decap cell、filler cell。

## EndCap Cell

为了保证栅层以及氧化层的一致性，需要在标准单元 row 两端放置 EndCap。它相当于一种 dummy 管子，用来保证两边标准单元左右环境的一致性，避免在光刻时由于两端环境不一致导致性能差异。（不加 EndCap 会报 DRC 问题。）

## TapCell

![regular std-cell 与 tapless std-cell 的 well tie 对比；上半部分可以看成一个反相器的 CMOS 结构](./images/tapcell-regular-vs-tapless.png)

TapCell：N-well 连接到 VDD，P-sub 连接到 VSS，根据 latch-up 的要求每隔一定距离加上。



## Decap Cell

Decap：电容，降低 IR drop，起到滤波、稳压作用。

## Filler Cell

Filler 用来填标准单元 row 里的空隙，保证 well 连续性和密度。详见 [Chip Finish 为什么要插 Filler](./filler.md)。

## 相关笔记

- [反相器（Inverter）](./inverter.md)
- [CMOS 管基础](./cmos-transistor.md)

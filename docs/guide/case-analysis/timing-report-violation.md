---
title: 时序报告分析：从 Fanout / Cap / Transition 看违例
description: 一条 setup slack −10.48ns 的时序报告，沿 path 看 Fanout / Cap / Trans，定位 fanout 过大和底层走线导致的两类 cap 问题
date: 2026-12-05
---

# 时序报告分析：从 Fanout / Cap / Transition 看违例

![时序报告：Fanout / Cap / Trans 三列，slack −10.48ns（VIOLATED）](./images/timing-report-violation.png)

## 出现违例先看哪几列

时序报告出现违例时，先看 **Fanout、Cap、Trans** 这三列：

- fanout 是否大
- cap 是否大
- transition 是否大

## 这条 path 的情况

- data arrival time = 23.15ns
- data required time = 12.67ns
- **slack = −10.48ns（VIOLATED）**

## 两个 cap 大的点

图里有 2 个 cap 比较大的点：

1. **Cap = 32.59**（`Q4 (net)`，Fanout = 30）
   - fanout 大，所以 cap 也大
   - 大扇出把负载和 net cap 拉高，相关段的 delay 都会变大

2. **Cap = 15.61**（`n12 (net)`，Fanout = 1）
   - fanout 不大，cap 却大，更可能是**底层走线**导致的
   - 它的 transition 也比较大

## 小结

- 先沿 path 看哪一段 Incr 大，再回到该点看 Fanout / Cap / Trans；
- fanout 大 → cap 大（例：32.59）；
- fanout 小但 cap 大 → 看走线（底层长线等），同时看 transition（例：15.61）。

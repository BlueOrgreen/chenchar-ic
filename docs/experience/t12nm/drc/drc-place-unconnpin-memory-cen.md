---
title: DRC Case：Memory CEN pin 报 UnConnPin（VSS 悬空，tie cell 未插）
description: Place · UnConnPin · memory 的信号输入 pin 需要拉到低电平，当前阶段还没插 tie cell，属流程中的正常现象
date: 2026-12-15
---

# DRC Case：Memory CEN pin 报 UnConnPin

> 工艺：T12nm  
> 阶段：Place（信号还没走线、tie cell 还没插）  
> 工具 / 规则：Innovus · Violation Browser · Connectivity → UnConnPin

## 现象

Violation Browser 里 `Connectivity → UnConnPin` 报 4 个，全部挂在 `VSS` 上：

```text
Net  VSS
Pin  DTMF_INST/RAM_128x16_TEST_INST/RAM_128x16_INST/CEN
Direction: INPUT   Use: SIGNAL
bbox = (897.42, 816.09) (898.52, 817.19)
```

![Violation Browser：UnConnPin 报在 VSS 上，对象是 memory 的 CEN pin](./images/drc-unconnpin-memory-cen-01.png)

版图上 zoom 到 memory 的 port 处，能看到 floating 的黄色标记（图 2）。

![memory port 处出现 floating 标记](./images/drc-unconnpin-memory-cen-02.png)

## 根因

**不是工艺 DRC，是连接性检查。** 在这个阶段：

1. 信号还没走线
2. `CEN` 这类 memory 输入信号需要**拉到低电平**（接 VSS）
3. 但 tie cell 还没插，所以这个 pin 在物理上是悬空的

工具发现它在 `VSS` 网络上、但没有实际连接，就按 `UnConnPin` 报出来。

> 分析原因：在 Violation Browser 中报 VSS 问题，是因为在这个阶段信号还没走线，它要拉到低电平信号，后续会加 Tie cell 就能解决。

## 确认方法（tips）

选中信号后按 **`v`**，可以看该 memory pin 的详情（图 3，DB Browser 里 `Object Type: instTerm`）：

- `cellTerm` / `defName` 都是 `CEN`
- `isInput` 为真

![按 v 查看 memory pin 详情：instTerm CEN，isInput](./images/drc-unconnpin-memory-cen-03.png)

## 修复

**流程走到 tie cell 插入时会自动连上**，当前阶段不用单独修：

```text
place → ... → addTieHiLo / tie cell 插入 → tie net 接到 VSS → UnConnPin 消失
```

需要检查的是：

- tie cell 有没有按时插
- tie cell 的 tie-low 是不是接在 `VSS` 上
- 这颗 memory 的 CEN 有没有被 tie net 覆盖

详细的 tie cell 机制见 [Tie Cell](../tie-cell.md)。

## 验证

- tie cell 插完重跑 `verifyConnectivity` / Violation Browser，`UnConnPin` 应该消失
- route 后再看一遍 connectivity，确认不是“逻辑连了、物理没连”
- 不要在这个阶段把它当 DRC 去删线、挪 cell 或手动拉线

## 小结

1. `UnConnPin` 是 connectivity 问题，不是 spacing / short 这类 DRC
2. memory 的 CEN 是信号输入、需要拉低，tie cell 没插之前悬空是正常的
3. 选中 pin 按 `v` 看 DB Browser 里的 instTerm，最快确认它是什么 pin
4. 等 tie cell 插入后重跑检查，而不是现在硬修

## 相关笔记

- [DRC 问题整理](./index.md)
- [Tie Cell](../tie-cell.md)
- [Placement 做什么](../../../guide/basics/placement.md)
- [Place 后检查 Input Floating](../../../tcl/check/input-floating.md)

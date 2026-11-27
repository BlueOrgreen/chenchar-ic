---
title: 结果报告
description: T12nm 各阶段工具输出（timeDesign / density / overflow 等）的截图与数字归档
date: 2026-10-25
---

# 结果报告

> 工艺：T12nm（12nm ARM A55，design `ananke_core`）  
> 类型：报告归档

这里按阶段存放实际的工具输出截图，并把图里的关键数字抄成文字，方便前后阶段对比、也方便搜索。

## 目录约定

- 文件名：`<阶段>-<报告类型>.md`，例如 `prects-timing-report.md`。
- 截图放 `images/`，文件名带阶段前缀，例如 `prects-reports.png`。
- 每条笔记写清：**报告来源**（命令 / 工具版本 / 时间 / 输出目录）、**关键数字**、**怎么读**（结论与存疑点）。
- 新建文件后把文件名加到同目录 `_meta.json`。

## 已有报告

| 阶段 | 报告 | 看什么 |
|----|----|----|
| Placement → PreCTS | [PreCTS Timing Report](./prects-timing-report.md) | setup 的 WNS / TNS 分组、DRV、density、overflow |
| CTS 之后 | 待补 | setup + hold（真实 clock） |
| Post-Route | 待补 | setup + hold + DRV + 串扰 |

## 读报告时的通用口径

- pre-CTS 报告通常带 `-idealClock`，时钟是理想的，**只看 setup**；hold 要等 CTS 之后建了真实时钟树才有意义。
- WNS 看最差一条路径，TNS 看整体缺口；**两者要结合违例条数**看，条数多但 TNS 很小通常只是擦边。
- 分析 setup 缺口先看分布在哪个 path group，再回到脚本里的 `setPathGroupOptions` 权重，确认是“工具没优化”还是“本来就放弃了”。

## 相关笔记

- [项目经验首页](../../index.md)
- [Flow Checklist](../flow-checklist.md)
- [T12nm Flow 脚本：04 Placeopt](../../../tcl/t12nm-flow/innovus-04-placeopt.md)
- [T12nm Flow 脚本：06 CTS Opt](../../../tcl/t12nm-flow/innovus-06-ctsopt.md)

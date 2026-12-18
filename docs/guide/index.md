---
title: 芯片知识
description: chenchar-ic 芯片知识库入口
---

# 芯片知识

本分区用于体系化笔记。建议从入门地图开始，再进入时序与工艺等基础主题。

## 目录

### 入门

- [数字 IC 学习地图](./intro/learning-map.md)
- [图片暂存（待整理）](./intro/inbox.md)

### 基础

- [建立时间与保持时间（Setup / Hold）](./basics/timing-basics.md)
- [工艺节点与命名速览](./basics/process-nodes.md)
- [PVT 与 MMMC（Multi-Mode Multi-Corner）](./basics/pvt-mmmc.md)
- [CMOS 管基础（NMOS 结构 / 源漏 / CMOS 反相器）](./basics/cmos-transistor.md)
- [反相器（Inverter）](./basics/inverter.md)
- [触发器是什么](./basics/flip-flop.md)
- [Physical Cell（EndCap / TapCell / Decap）](./basics/physical-cell.md)
- [LEF / lib / SDC 文件描述什么](./basics/lef-file.md)
- [数字后端输入需要哪些文件](./basics/pd-input-files.md)
- [Placement 做什么](./basics/placement.md)
- [CTS 做什么](./basics/cts.md)
- [Routing 做什么](./basics/routing.md)
- [GRC / GCell 是什么（Global Routing Cell）](./basics/gcell.md)
- [Chip Finish 为什么要插 Filler](./basics/filler.md)
- [QRC 是什么（寄生参数提取）](./basics/qrc.md)
- [Transition / Cell Delay / Net Delay](./basics/transition.md)

### 工艺

- [WPE（Well Proximity Effect，阱邻近效应）](./technology/wpe.md)

### 面试题

- [时序约束例题：Generate Clock 与 Clock Group](./interview/timing-constraints-example.md)

### 案例分析

- [时序报告分析：从 Fanout / Cap / Transition 看违例](./case-analysis/timing-report-violation.md)
- [Transition 违例分析：高扇出 + 长线，ECO 插 Buffer Offload](./case-analysis/transition-violation-buffer-insert.md)

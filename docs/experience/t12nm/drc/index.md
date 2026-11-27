---
title: DRC 问题整理
description: T12nm 项目 DRC 问题索引与记录模板：现象、触发条件、根因、修复、验证
date: 2026-10-25
---

# DRC 问题整理

> 工艺：T12nm（12nm ARM A55）  
> 阶段：Floorplan / Place / CTS / Route / Chip Finish  
> 类型：问题索引 / 踩坑记录

这里按「遇到一次、记一条」的方式整理 T12nm 的 DRC 问题。每条记录只回答五件事：**什么现象、什么条件触发、根因是什么、怎么修、修完怎么验证**。


## drc 有哪些

1. spacing 问题（Metal spacing、 cell pin spacing、 double patterning spacing）

2. enclosur 孔包边问题

3. danglingwire

4. antenna 

5. floating


## 目录约定

- 文件名：`drc-<阶段>-<关键词>.md`，例如 `drc-place-m0p0-spacing.md`、`drc-route-dp-color.md`。
- **一条问题一个文件**，不要把多个不相关的问题塞进同一页。
- 「现象」保留报错原文或截图；「根因」区分是**工艺规则、工具设置、数据问题**还是**流程顺序问题**。
- 「修复」写实际执行的命令或操作；「验证」写修完后重跑了什么检查、结果如何。
- 新文件建好后，记得把文件名加到同目录的 `_meta.json` 里，否则侧边栏不会显示。

## 记录模板

新建 case 时复制 [DRC 记录模板](./template.md)，或直接按下面结构写：

```markdown
---
title: DRC Case：<一句话现象>
description: <阶段> · <规则类型> · <根因一句话>
date: YYYY-MM-DD
---

# DRC Case：<一句话现象>

> 工艺：T12nm  
> 阶段：  
> 工具 / 规则：  

## 现象

报错原文、图层、坐标、截图。

## 触发条件

什么操作之后出现；是否只在某个 corner / view / domain 下出现。

## 根因

工艺规则、工具设置、数据或流程顺序，具体到哪一条。

## 修复

实际执行的命令或操作，必要时贴 Tcl。

## 验证

修完后重跑了哪些检查，结果是否干净。

## 相关笔记
```

## 常见分类

| 分类 | 典型问题 |
|------|----------|
| **Base layer / M0P0** | std cell 摆放、pin 出在低层金属、M0P0 spacing |
| **Double patterning** | 同色 spacing、color 冲突、M1–M3 双曝光规则 |
| **Placement** | row / site、endcap、tap cell、cell spacing、padding |
| **PG** | via / enclosure、via pillar keepout、PG short / floating |
| **Routing** | spacing、enclosure、via array、antenna |
| **Chip Finish** | via1、filler / DCAP 插入后的 DRC |

## 已有相关记录

这些笔记里已经记了部分 DRC 相关问题，后续可以逐步整理成独立 case：

- [Pin 不要出在 M1–M2](../pin-avoid-m1-m2.md)
- [FinFET Row 角处 EndCap 类型不同](../endcap-row-corner.md)
- [Placement 做什么](../placement.md) —— M0P0 DRC relaxation、base layer DRC
- [Routing（Double Patterning / Power Aware）](../routing.md) —— DP、antenna
- [Chip Finish](../chipFinish.md) —— via1 / filler 相关
- [Via Pillar 下方不摆放特殊 cell](../../../tcl/via-pillar-pg-keepout.md)

## 问题索引

> 新 case 按阶段追加到这里；没有条目时保留「暂无」，避免空表。

### Floorplan

- 暂无

### Placement

- 暂无

### CTS

- 暂无

### Route

- [DRC Case：std cell pin 出线导致 via1 spacing](./drc-route-via1-spacing.md)

### PG

- [DRC Case：tapcell secondary PG 只连到 M3，没接上高层 VDD_CORE](./drc-pg-tapcell-pg-short.md)

### Chip Finish

- 暂无

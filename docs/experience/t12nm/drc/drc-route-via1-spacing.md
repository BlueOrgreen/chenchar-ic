---
title: DRC Case：std cell pin 出线导致 via1 spacing
description: Route · via1 spacing · std cell pin 引出线与邻线距离不足
date: 2026-10-25
---

# DRC Case：std cell pin 出线导致 via1 spacing

> 工艺：T12nm  
> 阶段：Route / Post-Route  
> 工具 / 规则：Innovus · via1 spacing

## 现象

图 1：std cell 内部/边界附近的 via 出现 spacing violation，DRC 标记为红色叉。

![std cell 内部 via spacing](./images/drc-via1-spacing-cell.png)

## 定位过程

1. 先在图 1 确认违例发生在 via 上，记录坐标和所在 cell。
2. 打开 via 相邻的 Metal（图 2），看 via 周围的金属图形和相邻走线，而不是只盯 via 本身。
3. 对比后发现：真正冲突的是 **std cell pin 连接的 routing 与旁边走线距离不够**（图 3）。via1 的 spacing 只是结果，根因在 pin 的引出路径。

![打开相邻 Metal 查看](./images/drc-via1-metal-open.png)

![std cell pin 引出 routing 与邻线 spacing](./images/drc-via1-routing-spacing.png)

## 根因

std cell pin 必须引出连线，pin 附近布线空间有限；工具在局部把这条引出线和相邻 routing 排得太近，导致 via1 的 spacing 不满足规则。

所以这不是单纯“挪一个 via”能解决的问题，要改的是 **pin 引出线周围的 routing 环境**。

## 修复

常规做法是：在违例区域盖上 **routing blockage**，让工具重新做 ECO routing，把走线推开；**ECO routing 做完后一定要再跑 `verify_drc`**。

但这里有一个限制：违例和 **std cell pin 的出线**有关，不能直接粗暴地大面积盖 blockage，否则 pin 可能无法引出，或者工具只能绕很远。

这个case通过 挪cell来解决drc问题

可选的两类修法：

1. **挪 cell**  
   把相关 std cell 挪开，改变 pin 出线方向和周边布线空间，从根上避开冲突。

2. **局部盖 routing blockage**  
   只盖冲突的局部区域，保留 std cell pin 的出线通道；然后让工具 ECO routing，把邻线推开。blockage 的形状和范围要控制，不能把 pin 出口一起堵死。

3. 搬线，手动改线

## 验证

- ECO routing 后重新跑 `verify_drc`。
- 确认 via1 spacing 违例消失。
- 同时确认 std cell pin 仍然连通，没有被 blockage 切断，也没有引入新的 open / unrouted。

## 小结

修复这类 DRC 的方法：

1. **挪 cell**
2. **盖上 routing blockage**，让工具 ECO routing，再做 `verify_drc`

关键是：blockage 要局部、要给 std cell pin 留出出线通道，不能一刀切。

## 相关笔记

- [DRC 问题整理](./index.md)
- [Routing（Double Patterning / Power Aware）](../routing.md)
- [Placement 做什么](../placement.md)
- [Innovus 03 Powerplan](../../../tcl/t12nm-flow/innovus-03-powerplan.md)

---
title: DRC Case：tapcell secondary PG 只连到 M3，没接上高层 VDD_CORE
description: PG / Post-Route ECO · PG short · tapcell secondary PG 缺 M4 到 power switch 的通路
date: 2026-10-29
---

# DRC Case：tapcell secondary PG 只连到 M3，没接上高层 VDD_CORE

> 工艺：T12nm  
> 阶段：Post-Route / ECO 修 DRC  
> 工具 / 规则：Innovus · PG connectivity（short 报出）、verify_PG_short

## 现象

某个 tapcell 的 **secondary PG** 上报 short 类 DRC。

从版图上看（图 1），这颗 tapcell 身上的 secondary PG 引脚标着 `VDD_CORE`（旁边还有 `VPP`），但往上打不开：**该处只有 M1–M3 有图形，M4 及以上没有和 `VDD_CORE` 主干（以及附近的 power switch）形成通路**。

注意区分两个网：row 上跟着 cell 走的 local rail 是 `VDD_LOCAL`（由 power switch 供），而 tapcell 的 secondary PG 属于 `VDD_CORE`。**两者不是同一个网，靠 follow-pin 自动连是接不上的**，必须单独用高层金属引出去。

![tapcell secondary PG 只连到 M3，M4 以上断开](./images/tapcell-pg-short01.jpg)

## 定位过程

1. 在版图上把这颗 tapcell 打开到 M4 以上，确认 secondary PG 的引出止步于 M3，上面没有任何金属。
2. 检查逻辑连接：netlist / connectivity 里这颗 tapcell 的 secondary PG 确实是 `VDD_CORE`，所以**逻辑是连的、物理是断的**——这类问题报表按 PG short 报出来，实际是 PG 在网络某个局部没有打通。
3. 找一颗正常的 tapcell 做对照（图 2）：正常的位置上，**有一根 M4 从 tapcell 拉出来，走到附近的 power switch，再由 switch 接上高层 `VDD_CORE`**。缺失的就是这一根。

![对比正常的 tapcell：有一根 M4 拉到附近 power switch，再连高层](./images/tapcell-pg-short02.jpg)

## 根因

tapcell 的 secondary PG（`VDD_CORE`）在物理上要靠 **M4 及以上** 的走线接到附近的 power switch / 高层 PG 主干。这一处缺了这段 M4，导致 `VDD_CORE` 在该 tapcell 上悬空，PG 网络不连续。

属于**流程顺序 / 数据问题**：PG 布线或后续 ECO 时这条支路被漏掉，逻辑视图看不出来，只有跑 PG connectivity / short 检查才暴露。

## 修复

思路就是「照抄正常的那一颗」：

1. 找一颗正常的 tapcell，把它那根 **M4** 的形状、走向、连接关系摸清楚（拉到哪颗 power switch、在哪个坐标接高层）。
2. 把这根 M4 复制/拉到待修复的 tapcell 附近，接到同一个 `VDD_CORE` 通路上。
3. 在 tapcell 的 M3 与这根 M4 之间**打 via（M3–M4）**，把次级 PG 接上去。

### 打孔大不了时的两个 tips

打孔打不上，一般是有 DRC 卡住（空间不够、enclosure 不满足等，图 3 里用标尺量出来可用距离只有 0.336 这类数值，via 被白色叉标出）：

1. **`setViaGenMode -reset`**  
   先把之前设置过的 via 生成模式清掉、恢复默认，再重新打孔。很多时候是旧的 via 生成选项（间距、阵列方式）把 via 卡死了。

2. **把线砍断，挪到空旷的地方，再重新 `ecoRoute`**  
   不要在拥挤的局部硬挤，把这段 M4 断开、整体挪到旁边空旷区域，重新做 ECO routing 让它自己接回去（图 3 → 图 4）。

![打孔被 DRC 卡住：可用间距不足，via 打不下](./images/tapcell-pg-short03.jpg)

![砍线挪到空旷处后重新 ecoRoute，M3–M4 接通](./images/tapcell-pg-short04.jpg)

## 验证

- `verify_drc`：确认该处 DRC 清干净。
- `verify_PG_short` / `verifyConnectivity`：确认 `VDD_CORE` 在这颗 tapcell 上已经连通，没有 short / open / floating。
- 顺便看一眼 **PG weakness**：这类缺口往往不是孤例，同一列/同一区域的 tapcell 可能都缺同一段 M4，沿 power switch 的行列扫一遍。
- 修完再跑一次 IR drop（RedHawk）确认供电没有异常点。

## 小结

1. tapcell 的 **secondary PG 和 row 上的 local rail 不是同一个网**（`VDD_CORE` vs `VDD_LOCAL`），不能指望 follow-pin 自动接上。
2. 判断方法：**逻辑连通 ≠ 物理连通**。看 M4 以上有没有图形，再拿正常 tapcell 做对照最快。
3. 修法：抄一根正常的 M4 走线 → 接到 power switch / 高层 → M3–M4 打孔。
4. 打孔打不上先 `setViaGenMode -reset`，还不行就砍线挪位置再 `ecoRoute`。

## 相关笔记

- [DRC 问题整理](./index.md)
- [Chip Finish](../chipFinish.md) —— verify_PG_short / PG weakness
- [Powerplan](../powerplan.md)
- [Power Switch 与 core channel](../power-switch-core-channel.md)
- [UPF 电源意图](../upf-power-intent.md)

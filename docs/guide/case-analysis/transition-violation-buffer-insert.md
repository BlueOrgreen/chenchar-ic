---
title: Transition 违例分析：高扇出 + 长线，ECO 插 Buffer Offload
description: timeDesign -drvReports 报 tdsp_port0[7] 上升沿 TranSlack −3.987ns；高扇出 net 上一条到 IO 的长线拖垮 transition，用 Interactive ECO 的 Add Repeater（BUFX8，offload by location）拆负载修复
date: 2026-12-16
---

# Transition 违例分析：高扇出 + 长线，ECO 插 Buffer Offload

## 现象：report 里的 TranSlack

`timeDesign -preCTS -drvReports` 报 transition 违例：

![Transition 违例报告：tdsp_port0[7] 的 TranSlack −3.987r / 0.601f](./images/transition-report-tranSlack.png)

关键列：

| 列 | 含义 |
|---|---|
| `MaxTranTime` | 这根 net 允许的最大 transition |
| `TranTime` | 实际 transition |
| `TranSlack` | 余量，负数就是违例 |

这条 net `tdsp_port0[7]`：

```text
MaxTranTime  2.700r / 2.700f
TranTime     6.687r / 2.099f
TranSlack   -3.987r / 0.601f
```

`r` 是 rise、`f` 是 fall：

- **rise**：实际 6.687ns，超出上限，slack **−3.987ns → 违例**
- **fall**：实际 2.099ns，没超，slack 还有 0.601ns

report 下面一长串 InstPin 都是这根 net 的 endpoint：

```text
IOPADS_INST/Ptdspop07/I          ← driver
DTMF_INST/.../data_out_reg_8/SI
DTMF_INST/.../top_reg_7/D
DTMF_INST/.../TDSP_CORE_GLUE_INST/.../A0、B0 ...
DTMF_INST/.../data_out_reg_7/Q
```

一个 driver 挂这么多 sink，fanout 很大。

## 定位：先选 net 看版图

```tcl
selectNet {tdsp_port0[7]}
```

图 2 里高亮的 net：

- 圈起来的是 **driver 的输出**
- 一长串叉叉就是 report 里 net 下面的那些 InstPin（各 endpoint）

![高亮 tdsp_port0[7]：圈为 driver 输出，叉为各 endpoint](./images/transition-net-highlight.png)

再 zoom 看（图 3）：

![net 右侧有一条到 IO 的线很长](./images/transition-long-wire-io.png)

可以看到这是一条 **high fanout net**，其中右侧有一条到 IO 的线**很长**，估计就是这条长线把整根 net 的 transition 拖差了，导致其余叉叉的 transition 一起出问题。

## 修复：Interactive ECO 插 buffer

用 Interactive ECO 的 **Add Repeater** 拆负载（图 4）：

```text
Add Repeater
  Net         ← 选中 net 后点 Get Selected
  New Cell    → BUFX8
  Place Mode  → Offload
                 By Location  X = 955.1385  Y = 751.128
  → Apply
```

![Interactive ECO：Add Repeater，BUFX8，Offload By Location](./images/transition-eco-add-repeater.png)

步骤：

1. 选中 net，在弹窗里 `Get Selected` 拿到 net 名
2. `New Cell` 选 `BUFX8`
3. `Place Mode` 选 **Offload**，**By Location** 填新 buffer 的位置
4. `Apply` 插进去
5. 之后 `refinePlace` + `ecoRoute`，让新 buffer 合法化并重新连线上

## 为什么这样能修

- 一条 net 拆成两段，**每段 fanout 和电容都变小**
- buffer 放在 offload 的位置，长线那一支由新 buffer 单独驱动
- `BUFX8` 驱动更强，transition 更快
- 原来那个 driver 的负载被卸掉，其余 endpoint 的 transition 也跟着改善

## 验证

插完 buffer 后重新跑：

```tcl
timeDesign -preCTS -drvReports
```

确认：

- `tdsp_port0[7]` 的 `TranSlack` 转正
- 新 buffer 的 placement 合法、路由 DRC 干净
- 顺便看 setup 有没有因为多了一级 buffer 变差

## 小结

1. transition 违例先看 `TranTime` 和 `MaxTranTime`，分清是 rise 还是 fall 违例
2. 同一根 net 的 InstPin 列一长串 = 高 fanout
3. 高 fanout + 长线 → RC 大 → transition 变差
4. 修法：在合适位置插 buffer 把负载拆开（ECO Add Repeater / offload）

## 相关笔记

- [Transition / Cell Delay / Net Delay](../basics/transition.md)
- [时序报告分析：从 Fanout / Cap / Transition 看违例](./timing-report-violation.md)
- [Placement 做什么](../basics/placement.md)

---
title: WPE（Well Proximity Effect，阱邻近效应）
description: well 注入时 resist 侧壁散射离子进入 active area，离 well mask edge 越近 Vt 偏得越多；影响 μ、Leff、Rext、Idsat 和器件匹配
date: 2026-12-08
---

# WPE（Well Proximity Effect，阱邻近效应）

> 问题：什么是 WPE？为什么离 well 边界越近的管子 Vt 会变大？对匹配有什么影响？

![WPE：高能 well implant 的离子在 resist 侧壁散射进入 active area，ΔVt 随到 well mask edge 的距离增大而下降](./images/wpe-well-proximity-effect.png)

## 一句话

做 well 注入时，well mask（光刻胶）边缘会把高能离子散射进旁边的 active area，导致**离 well 边界越近的管子，沟道掺杂越多，Vt 越大**。

## 机理

- well implant 能量很高，离子打到 **resist sidewall** 会反射/散射；
- 散射出来的离子进入旁边的 active area，相当于额外增加了 well doping；
- 距离 well mask edge 越近，收到的散射离子越多；越远影响越弱。

图里红色箭头画的就是：一部分注入离子从光刻胶侧壁弹进了 active island。

## 影响

- **|Vt| ↑**：NMOS 的 P-well 掺杂变多，Vt 变大；PMOS 的 N-well 掺杂变多，|Vt| 也变大；
- **μ ↓**：掺杂升高，库仑散射增强，迁移率下降；
- **Leff ↑、Rext ↑**；
- 最终 **Idsat ↓**，驱动变弱、delay 变大。

ΔVt 的大小主要取决于：

1. 器件沟道到 **well mask edge** 的距离；
2. 注入离子的**种类和能量**。

右图是 90nm core nFET：横轴是沟道到 well mask edge 的平均距离，纵轴 ΔVt；**距离越近，ΔVt 越大**（对数坐标上近似线性下降）。

## 对匹配的影响

两个版图上一模一样的管子，如果到 well 边界的距离不同，Vt 就会不同 → **mismatch**。

- 差分对、电流镜、SRAM 这类敏感电路特别怕 WPE；
- **well mask 的对称性很关键**：匹配器件要同方向、同 well 边距、对称摆放；
- 必要时加 dummy device / dummy well，让边界环境一致。

## 版图上怎么处理

- 关键器件离 well mask edge 留够距离（具体值看工艺，通常 µm 量级）；
- 匹配对做对称布局，well 的 enclosure 和形状也对称；
- 先进工艺的 SPICE 模型里有 **WPE / LDE 模型**，提取工具会按实际距离算 ΔVt，仿真要带上这些参数；
- 对数字后端来说，std cell 靠近 well 边界时也可能受影响，只是 std cell 版图固定，更多靠库和 LDE 模型来覆盖。

## 小结

WPE 就是 well 注入时 mask 边缘散射离子改变了附近管子的掺杂，**离边界越近 Vt 偏得越多**；做匹配电路必须靠距离和对称性把这个效应控制住。

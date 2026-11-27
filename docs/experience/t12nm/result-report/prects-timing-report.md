---
title: PreCTS Timing Report：Placement 后 setup 汇总
description: T12nm ananke_core 在 placement 后 preCTS 阶段的 timeDesign 汇总：WNS / TNS / 违例路径按 path group 分布、DRV、density 与 routing overflow，以及这份报告为什么只有 setup
date: 2026-10-25
---

# PreCTS Timing Report：Placement 后 setup 汇总

> 工艺：T12nm（12nm ARM A55，design `ananke_core`）  
> 阶段：Placement → PreCTS  
> 工具：Innovus 20.16-s101_1  
> 类型：结果报告（ideal clock，只有 setup）

![PreCTS timeDesign Summary](./images/prects-reports.png)

## 报告来源

```tcl
timeDesign -preCTS -idealClock -pathReports -drvReports -slackReports -numPaths 50 -prefix preCTS -outDir ../report/preCTS
```

截图头部信息：Cadence Innovus 20.16-s101_1，Linux x86_64(Host ID eda)，生成时间 Thu Oct 15 23:33:12 2026，design `ananke_core`。

报告放在 `../report/preCTS`，前缀 `preCTS`，每个 path group 取 50 条路径。

## Setup 汇总

| Path group | WNS (ns) | TNS (ns) | Violating paths | All paths |
|----|----|----|----|----|
| all | -0.364 | -199.425 | 2848 | 1.04e+05 |
| reg2reg | -0.006 | -0.817 | 888 | 94040 |
| in2reg | -0.364 | -152.488 | 1402 | 16938 |
| reg2out | -0.182 | -45.880 | 415 | 557 |
| default | 0.000 | 0.000 | 0 | 0 |
| feedthr | -0.102 | -0.102 | 1 | 4 |
| mem2mem | N/A | N/A | N/A | N/A |
| mem2reg | -0.002 | -0.023 | 33 | 3630 |
| reg2cg | -0.003 | -0.062 | 77 | 6022 |
| reg2mem | -0.007 | -0.057 | 42 | 1929 |

## DRV

| DRV | Real Nr nets(terms) | Worst Vio | Total Nr nets(terms) |
|----|----|----|----|
| max_cap | 343 (343) | -0.036 | 343 (343) |
| max_tran | 16 (16) | -0.179 | 16 (16) |
| max_fanout | 0 (0) | 0 | 0 (0) |
| max_length | 0 (0) | 0 | 0 (0) |

## 物理信息

- Density：**71.185%**
- Routing Overflow：**0.89% H / 1.30% V**

## 怎么读这份报告

- **缺口几乎全在边界路径**：TNS 合计 -199.425 ns，其中 in2reg（-152.488）与 reg2out（-45.880）占掉 99.5%；reg2reg 只有 -0.817 ns，WNS -0.006 ns，基本收敛。WNS 的 -0.364 ns 也正好等于 in2reg 的 WNS，最差路径是一条输入到寄存器的路径。
- **违例的“性质”分两类**：reg2reg 有 888 条违例但 TNS 只有 -0.817 ns，平均每条不到 1 ps，属于擦边；in2reg 1402 条违例、平均 -0.109 ns，reg2out 415 条、平均 -0.111 ns，是真正要修的量级。
- **和 path group 权重对得上**：placement 脚本里 `in2reg`、`reg2out`、`feedthr` 都被设成 `-effortLevel low -weight 0`，`place_opt_design` 基本不优化这三组，违例自然留在它们身上。如果这三个组是真实需要收敛的边界（IO 时序），pre-CTS 之后要把权重调回来再跑一轮；如果是有意放弃，那这份报告的数字就是预期结果。
- **feedthr 只有 1 条违例**（-0.102 ns），属于个别 feedthrough 路径，不构成整体问题。
- **mem2mem 是 N/A**：没有约束出 mem 到 mem 的路径，或设计里确实不存在这类路径，不是报表出错。
- **DRV 已经清得差不多**：只剩 `max_cap` 343 条（worst -0.036）和 `max_tran` 16 条（worst -0.179），`max_fanout` / `max_length` 都是 0。CTS 插完 clock buffer 后要复查一遍，这些违例可能被时钟网络带起来。
- **density 71.185%**：离 78% 的经验目标还有余量，后面插 CTS / hold buffer 有空间，不至于做到没地方做 ECO。
- **overflow 0.89% H / 1.30% V**：pre-CTS 阶段这点溢出可以接受，V 方向略高，布线后要盯。
- **这份汇总只有 setup，没有 hold**：命令带了 `-idealClock`，pre-CTS 的时钟还是理想时钟，skew 没有建模，hold 数字没有参考价值，所以只报 setup。CTS 之后才会同时看 setup 和 hold。

## 相关笔记

- [结果报告](./index.md)
- [Placement 做什么](../placement.md)
- [PR 后 Density 目标](../pr-density.md)
- [Hold Time Analysis](../hold-time-analysis.md)
- [Innovus 04 Placeopt（path group 权重来源）](../../../tcl/t12nm-flow/innovus-04-placeopt.md)
- [Innovus 06 CTS Opt（CTS 后的 setup / hold）](../../../tcl/t12nm-flow/innovus-06-ctsopt.md)
- [Flow Checklist](../flow-checklist.md)

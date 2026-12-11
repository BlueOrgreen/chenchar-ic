---
title: Transition / Cell Delay / Net Delay
description: Transition（slew）、cell delay 与 net delay 的含义；clock / data path transition 的影响与修法
date: 2026-12-05
---

# Transition / Cell Delay / Net Delay

## 含义

![Transition time：电压从 10% VDD 到 90% VDD 的上升/下降时间](./images/transition-time.png)

指信号从低到高或从高到低的翻转时间


## clock transition 与 data path transition

**clock transition**: 时钟信号在 clock tree 传播时候, 到达触发器CK pin的翻转时间（不是指到达触发器CK pin的时间，而是）

由这些因素决定:

- 时钟树的 buffer/inverter 驱动能力和级数
- 时钟net 的 RC
- fanout大小 （一个 clock buffer带几十上百个 sink）
- 是否存在串扰

控制手段: sdc文件里设置 max_transition、做cts设置约束 max_trans

**data path transition**: 指数据从上一级输出，经过组合逻辑和连线，到达下一级 输入pin 的翻转时间。

由这些因素决定:

- 驱动cell的驱动强度
- 输出负载: fanout 数量、net cap、pin cap
- 走线长度和层（长线、跨 macro 绕线）

控制手段: 

set_max_transition 给全局上限，配合 max_cap、max_fanout 一起构成 DRV 约束；修法就是 resize 驱动、插 buffer、降 fanout


## clock transition 与 data path transition的区别

1. 影响面不同。时钟是全局的，root附近一段 slew 变差，整个时钟所有触发器被影响。数据是局部的：一条data path slew变差，主要影响自己和下游几级。

2. 目标值不同，时钟设置会更紧（set target_max_trans 0.1），因为高扇出、高翻转率；data path更多的来自库的 max_transition 规则

3. 优化手段不同。 时钟靠 CTS 的 buffer 选型、NDR、shielding、树结构来保证；数据靠 place/route 的 driver sizing、插 buffer、控制 fanout 来保证。CTS 之后数据路径会被时钟 buffer 挤占空间，所以 post-CTS 还要复查一遍 max_tran。

#### 为什么要修 transition (max transition 问题)

![Max Slew / Capacitance Constraint（TSMC Timing Signoff）](./images/slew.png)

出max不一定要修，比如如果出现200个点的max_tran 问题，但是我报timing，其slack 最少的为 1ns，对我的timing没有影响

## Cell Delay

> cell delay：逻辑单元的传播延时，指信号从逻辑门的输入端到输出端所需要的时间。不同的 timing arc 传播延时不一样。

![Cell Delay / Propagation Delay：输入跳变到输出跳变之间的时间](./images/cell-delay-net-delay.png)

算时序的时候，要考虑最差的那个 timing arc 的 cell delay。

cell delay 跟什么有关？跟 **input transition** 和 **output load（Cap）** 有关：

- transition 越小（变化时间越快），cell delay 越小（理想 transition 为 0）
- cap 越大，cell delay 越大

![Cell Delay = f(Input Transition Time, C_net + C_pin)；Net Delay = f(R_net, C_net + C_pin)](./images/cell-delay-factors.png)

图中公式：

```text
Cell Delay = f(Input Transition Time, C_net + C_pin)
Net Delay  = f(R_net, C_net + C_pin)
```

## Net Delay

net delay：PR阶段会由QRC来计算

`走线越长+走线Metal越低(电阻越大)，net delay越大`

net delay大可以考虑几点：net 太长、fanout 多（net cap大）、底层走线

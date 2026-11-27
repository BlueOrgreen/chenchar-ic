# transition

## 含义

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

slew = transition

![Max Slew / Capacitance Constraint（TSMC Timing Signoff）](./images/slew.png)

出max不一定要修，比如如果出现200个点的max_tran 问题，但是我报timing，其slack 最少的为 1ns，对我的timing没有影响
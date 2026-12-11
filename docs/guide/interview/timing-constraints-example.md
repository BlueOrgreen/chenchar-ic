---
title: 时序约束例题：Generate Clock 与 Clock Group
description: 反相 + 门控产生 CLKA_INV 的 generated clock 定义、MUX 后多时钟的 -add 与 logically exclusive clock group，以及 ICG、CTS、动态切换的拓展问题
date: 2026-12-01
---

# 时序约束例题：Generate Clock 与 Clock Group

![时序约束例题：Generate Clock 与 Clock Group](./images/timing-constraints-example.png)

## 已知条件

- `CLKA`：周期 10ns，`waveform {0 5}` → 0ns 上升、5ns 下降
- `CLKB`：周期 20ns，`waveform {0 10}` → 0ns 上升、10ns 下降
- 拓扑：`CLKA → 反相器 → AND_1(A)`，`EN → 锁存单元 → AND_1(B)`，AND 输出 `CLKA_INV → MUX_1(A)`；`CLKB → MUX_1(B)`；`SEL` 选择后从 `Y` 输出

## 核心问题 1：红框里的时序单元起什么作用？用哪种 Cell 更好？

红框里是**时钟门控里的电平敏感锁存器（latch）**，作用是**把 EN 锁在安全窗口里**：

- 时钟为低时 latch 透明，EN 可以变化；
- 时钟变高前 latch 关闭，把 EN 保持住；
- 这样 EN 在整个时钟高电平期间不会变，AND 门输出就不会被 EN 的跳变切成**毛刺/窄脉冲**。

所以它保证的是**门控后的时钟没有 glitch**，同时让 EN 的 setup/hold 有明确的检查点。

**更好的选择：专用的 ICG（Integrated Clock Gating）cell**，而不是用普通 latch + AND 自己拼。原因：

- 内部时序经过专门设计，保证 latch 在时钟沿前关断，**结构上无毛刺**；
- 自带 **test enable（TE）**，方便 DFT/扫描链，不用额外逻辑；
- 面积、功耗、insertion delay 都更优，且时序模型里带 clock gating check；
- CTS / power 工具认识 ICG cell，能正确传播时钟、做 clock gating check、支持 clone/balance；
- 自己拼的 latch + AND 容易被 CTS 当成普通组合逻辑，带来 race、毛刺和时钟树质量差的问题。

## 核心问题 2：定义 CLKA_INV 的 generated clock

```tcl
create_generated_clock -name CLKA_INV \
    -source [get_ports CLKA] \
    -master_clock CLKA \
    -combinational \
    [get_pins AND_1/Y]
```

解释：

- `-source [get_ports CLKA]`：master clock 的来源是 CLKA 端口；
- `-master_clock CLKA`：明确指定 master clock；
- `-combinational`：告诉工具 CLKA_INV 是 CLKA 经过**组合逻辑**（反相器 + 门控与门）得到的，工具会沿这条路径推相位——反相器带来的翻转就包含在里面；
- `[get_pins AND_1/Y]`：generated clock 定义在门控后的输出 pin 上。

注意 `CLKA_INV` 相对 CLKA 是反相的：CLKA 在 0 上升、5 下降，CLKA_INV 对应就是 5 上升、10 下降（EN 有效时）。

> 如果流程里不想依赖 `-combinational` 自动推相位，也可以显式用 `-invert` 翻相；两种方式二选一，不要重复反相。

## 核心问题 3：MUX_1/Y 处两个 generated clock 的 clock group

题目已经用 `-add` 在同一个 pin 上定义了两个时钟：

```tcl
create_generated_clock -name CLKA_INV_mux -combinational \
    -source [get_pins MUX_1/A] -master_clock CLKA_INV [get_pins MUX_1/Y] -add

create_generated_clock -name CLKB_mux -combinational \
    -source [get_pins MUX_1/B] -master_clock CLKB [get_pins MUX_1/Y] -add
```

它们之间的关系应该定义成 **logically exclusive**：

```tcl
set_clock_groups -logically_exclusive \
    -group {CLKA_INV_mux} \
    -group {CLKB_mux}
```

原因：

- 两个时钟定义在**同一个 MUX 输出 pin** 上，`-add` 让它们共存；
- `SEL` 保证**同一时刻只有一个时钟通到下游**，两个时钟不会同时有效；
- 不加约束的话，STA 会把 `CLKA_INV_mux` 和 `CLKB_mux` 之间的跨时钟组合也纳入分析，产生大量**假违例**；
- `set_clock_groups -logically_exclusive` 就是告诉 STA：这两组时钟逻辑互斥，组间路径不用分析。

和另外两种写法的区别：

- `-asynchronous`：两个时钟都可能同时存在、只是没有相位关系——适合真正异步的两个独立时钟；
- `-physically_exclusive`：两个时钟定义在同一个**物理源/端口**上，因物理原因不能共存（比如同一个 port 上的 test clock / functional clock）——MUX 这里不是这种；
- MUX 选择出来的时钟属于**逻辑互斥**，所以用 `-logically_exclusive` 最贴切。

## 拓展 1：默认情况，MUX 两个输入的时钟会做同步吗？

**不会。** STA 不会因为电路里有个 MUX 就自动知道 `SEL` 的互斥关系：

- 两个时钟都会被传播到 MUX 输出（尤其是 `-add` 之后）；
- 默认不会替你判断“这两个时钟是同步还是异步”；
- 如果不显式写 `set_clock_groups`，跨时钟路径默认仍在分析范围内，容易出现假违例。

同步/异步是**设计意图**，必须用 SDC 显式声明。

## 拓展 2：如果 CLKA 和 CLKB 有交互，CTS 要额外处理吗？

**要，而且不能简单把它们设成互斥/异步切断。**

如果两个时钟域之间真的有数据交互：

- 不能再用 `set_clock_groups -asynchronous / -logically_exclusive` 把真实路径切掉，否则 STA 不检查，风险被隐藏；
- CTS 需要把两棵时钟树纳入**统一的 skew 预算**，控制 MUX 两个输入到输出的 insertion delay，保证跨域路径的建立/保持时间可控；
- MUX 要按**时钟单元**处理，两路时钟都要正确 propagate，并做 clock gating check；
- 如果交互本质是异步的（两个独立源），数据路径要加 **CDC 同步器**，STA 侧用异步约束，同时 CTS 仍要分别把各自时钟树的 skew 收敛好；
- `SEL` 的控制也要明确：静态选择还是动态切换，直接影响 MUX 的输出质量和下游时序。

## 拓展 3：这个 MUX 能实现动态切换吗？

**用这个普通 2:1 MUX 做动态切换是不安全的，通常不行。**

原因：

- `SEL` 和两路时钟是异步的，切换瞬间可能在输出产生**窄脉冲/毛刺**；
- 下游时钟树和触发器会看到 min pulse width 违例、甚至亚稳态/功能错误；
- 切换过程中输出时钟的周期、相位都变了，下游跨时钟关系也变成未定义；
- 这个电路里 `CLKA_INV` 还受 `EN` 门控，切换还多一层依赖。

安全的动态切换需要**无毛刺时钟 MUX（glitch-free clock mux）**：

- 内部把 `SEL` 同步到两路时钟；
- 先确认要关掉的那一路时钟为低，再打开另一路；
- 保证任何时刻不会两路同时导通。

如果 `SEL` 是**静态配置**（上电固定、不动态改），这个 MUX 没问题；要做运行中动态切换，就得换专门的 clock mux 电路。

## 这题的核心考点

一句话串起来：**反相 + 门控 → 用 `-combinational` 建 generated clock；MUX 后多时钟用 `-add` 分别建 generated clock，再用 `-logically_exclusive` 切断互斥路径；门控要用专用 ICG cell；MUX 动态切换要 glitch-free。**

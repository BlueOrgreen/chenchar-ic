---
title: LEF / lib / SDC 文件描述什么（物理抽象、时序模型与时序约束）
description: LEF 是 cell / macro 的物理抽象（SIZE / SITE / PIN / OBS）；lib（Liberty）描述 std cell 的时序、功耗与功能模型，Cell Delay 由 Input Transition 和 output load 决定；SDC 描述 design 的时序约束（单位、DRV、clock、IO delay、时序例外）
date: 2026-11-16
---

# LEF / lib / SDC 文件描述什么

> 类型：基础知识  
> 图：Layout → Abstract，P&R 只看 abstract

![LEF：Layout 到 Abstract，只保留 pin 和 OBS](./images/lef-abstract.png)

## LEF 一句话

LEF（Library Exchange Format）是 **cell / macro 的物理抽象**：占多大、pin 在哪一层哪个位置、内部哪里不能走线。它不含晶体管，也不含完整版图，是给 P&R 工具看的“物理接口说明书”。

核心就三样：**几何（SIZE / SITE）、pin 位置、OBS**，再加上 CLASS / ORIGIN / SYMMETRY 这些摆放属性。

## 左边这段 LEF 在说什么

```text
MACRO IV
  CLASS CORE;            # cell 类型
  ORIGIN 0.00 0.00;      # 原点，坐标相对它
  SIZE 3.00 BY 12.00;    # 宽 3μm、高 12μm
  SYMMETRY X Y;          # 允许 X / Y 镜像摆放
  SITE CORE;             # 按 site 摆放（std cell 靠 row / site 对齐）
  PIN A
    DIRECTION INPUT;     # 方向
    ANTENNA SIZE 1.4;    # 天线规则用的面积
    PORT
      LAYER metal1;      # pin 在 metal1
      RECT 0.5 5.0 1.0 5.50;   # pin 形状（μm）
    END
  END A
  OBS
    LAYER metal1;
    RECT 1.9 6.5 2.6 7.2;      # 内部阻挡
  END
END IV
```

- `MACRO ... END IV`：一个 cell / macro 的定义块。
- `CLASS CORE`：类型，常见还有 BLOCK、PAD。std cell 和 macro 都是这套格式。
- `ORIGIN / SIZE / SYMMETRY / SITE`：摆放用的几何信息。
- `PIN`：名字、方向、所在层、矩形坐标、天线信息。一个 pin 可以有多个 `PORT` / `RECT`，表示多个可接入点。
- `OBS`：obstruction，cell 内部不让信号线穿过的区域。

> 图中这个是 `SIZE 3.00 BY 12.00` 的 macro；典型 std cell 用同一套格式，只是通常只有一行高，SITE 也固定。

## 右边抽象掉了什么

- **Layout**：内部走线、via、电源条、晶体管全画出来。
- **Abstract**：只留边界、`vdd!` / `gnd!` 电源地 pin、`PIN A` 的小方块、几块 OBS。

因为 P&R 不需要知道内部怎么实现，只需要三件事：

1. 占地：SIZE / SITE，决定占几个 row、能不能摆
2. 接口：pin 在哪层、什么形状，决定怎么接出去
3. 障碍：OBS，决定哪些区域不能走线

这也是 LEF 比 GDS 小得多的原因：只保留跟摆放、布线、DRC 有关的信息。

## Tech LEF 和 Cell LEF

- **Tech LEF**：工艺侧——layer 定义、via 定义、width / spacing 规则、routing pitch、单位。
- **Cell LEF**：库侧——每个 cell / macro 的 abstract，就是上面这一段。

Innovus 做 P&R 两个都要；StarRC 抽 RC 也是 Tech LEF + Cell LEF + DEF 一起给。

## 和 GDS / DEF 的分工

- **GDS**：完整版图，交给制造 / LVS。
- **LEF**：abstract，告诉工具“有哪些 cell、长什么样”。
- **DEF**：design 侧，告诉工具“哪个实例放在哪、线怎么走”。

一句话记：**LEF 描述“零件长什么样”，DEF 描述“零件怎么装”。**

## lib（Liberty）文件描述什么

> 图：Liberty 模板 + 一个 std cell（AND）

![Liberty 模板：library → cell → pin → timing](./images/liberty-lib-template.png)

> lib文件定义了std cell的时序信息 和功能模型，其文件内容如图包含 cell、pin、timing
>
> lib可以用来计算 Cell Delay，其由 Input Transition 和 output load 决定

### 层次

```text
library
  └─ cell
       └─ pin
            └─ timing
```

- **library 级**：单位、delay model（NLDM / CCS）、operating conditions（PVT）、查表模板
- **cell 级**：area、leakage、下面若干 pin
- **pin 级**：direction、capacitance、function、DRC 上限
- **timing 级**：`related_pin`、`cell_rise` / `cell_fall`、`rise_transition` / `fall_transition`，setup / hold 的 `rise_constraint` / `fall_constraint`

Cell Delay 的查表就是二维的：

```text
index_1 = Input Transition
index_2 = output load
表里的值 = 延迟
```

同一个 cell，输入越慢、负载越大，延迟越大。

### NLDM 和 CCS

**lib的功能模型包括 NLDM、CCS模型，NLDM即二维查找表，如果超过NLDM表定义范围，这时候继续计算会出现精度不高的问题，可以通过带有CCS的模型文件，如图，会多描述一个电流随时间变化的差值函数，工具会根据输出电流计算cell delay**

![CCS：电流是 tran、load、I(time) 的函数](./images/ccs-model.png)

- **NLDM**：二维表，`index_1` = input transition，`index_2` = output load，表里直接是 delay / transition。表内插值够用；超出表范围只能外推，精度会掉。
- **CCS**：多一维时间，变成 `tran × load × time → current` 的三维表，描述的不是 delay，而是**输出电流波形**。
- 工具拿这个电流波形去驱动负载 RC，积分出电压波形，再取阈值点算 delay。负载非线性、长线、串扰、低压场景下，比二维表准。

图里这段就是 CCS 的一个 timing arc：

```text
output_current_fall () {
  vector ("LOOKUP_TABLE_1x1x5") {
    reference_time : 5.06;      /* 输入穿过阈值的时间 */
    index_1("0.040")            /* Input transition */
    index_2("0.900")            /* Output capacitance */
    index_3("...")              /* Time values */
    values("...")               /* Output charging current */
  }
}
```

- `related_pin : "IN"`：说明这条 arc 是从 IN 到 OUT
- `index_1`：输入 transition
- `index_2`：输出负载电容
- `index_3`：时间点
- `values`：每个时间点对应的输出电流（充电电流为负）

所以 CCS 的表是 **tran、load、I(time) 的函数**；NLDM 只有前两维，给的是延迟结果。

代价是 CCS 文件大、工具读得慢，有些流程 NLDM 精度够用就不上 CCS。

### 除了时序，还描述什么

- 功能：`function : "A & B"`；时序单元的 `ff` / `latch`
- 功耗：`cell_leakage_power`、`internal_power`
- 设计规则：`max_transition`、`max_capacitance`、`max_fanout`
- 每个 PVT corner 一份 lib（ssgnp / ffgnp / tt），MMMC 里一个 view 就是配一组 lib

### 和 LEF 的分工

- LEF：长什么样——SIZE、pin 形状、OBS
- lib：多快、多耗电、什么逻辑——时序表、功耗、function
- `.db`：lib 编译后的二进制
- GDS：完整版图；CDL / SPICE：LVS 网表

一句话：**LEF 管物理，lib 管电气和逻辑。**

## SDC 文件描述什么

> **SDC 文件内容**
>
> 1. timing 相关单位的设置
> 2. drv设置（max_fanout、max_transition）
> 3. 模块 io port的驱动
> 4. 创建时钟，定义时钟周期
> 5. 设置时序例外（set_false_path、set_multiple_path）
> 6. 设置input delay、output delay

SDC（Synopsys Design Constraints，Tcl 语法）描述的是 **design 要满足什么时序**：约束对象是 design 的端口、时钟、路径，而不是 cell 本身。lib 说 cell 有多快，SDC 说你的设计要多快。

### 1. 单位设置

```tcl
set_units -time ns -capacitance pF -voltage V -current mA
```

工具默认单位和 lib / 工艺不一致时，数值会差几个数量级。先定单位，后面所有数字才有意义。

### 2. DRV 设置

```tcl
set_max_transition 0.15 [current_design]
set_max_fanout    32   [current_design]
set_max_capacitance 0.5 [current_design]
```

这是给综合 / PR 优化设的**上限**（design rule violation），不是时序路径。超了会报 DRV violation，工具在优化时顺带修。

### 3. IO port 的驱动

```tcl
set_driving_cell -lib_cell BUFX4 -pin Z [all_inputs]
# 或
set_input_transition 0.05 [all_inputs]
```

告诉工具 input 端口外面是什么在驱动它。不设就等于假设理想驱动、输入 slew 为 0，进来第一级 cell 的 delay 会算得偏乐观。

### 4. 创建时钟

```tcl
create_clock -name clk -period 1.0 -waveform {0 0.5} [get_ports clk]
```

定义周期就是定义 timing 的起点。除了主时钟，还会配：

- `create_generated_clock`：分频 / 倍频 / 门控后产生的时钟
- `set_clock_uncertainty`：jitter + skew 余量
- `set_clock_transition`：时钟沿的 slew
- `set_clock_groups -asynchronous`：异步时钟域，不用做时序分析

### 5. 时序例外

```tcl
set_false_path       -from [get_ports test_mode] -to [all_registers]
set_multicycle_path 2 -setup -from [get_clocks clk_slow] -to [get_clocks clk]
```

- `set_false_path`：逻辑上不可能同时发生的路径，不分析
- `set_multicycle_path`：数据要多个周期才稳定，放宽 setup / hold（原文的 `set_multiple_path` 应为 `set_multicycle_path`）
- 还有 `set_max_delay` / `set_min_delay`、`set_case_analysis`、`set_disable_timing`

例外写多了容易把真问题盖掉，signoff 前要逐条 review。

### 6. input / output delay

```tcl
set_input_delay  -clock clk 0.3 [get_ports data_in*]
set_output_delay -clock clk 0.4 [get_ports data_out*]
```

描述端口**外部**的延迟：input delay 是上游逻辑到端口的时间，output delay 是端口到下游寄存器的时间。和第 3 条的驱动一起，IO 约束才完整。

### 在后端流程里

SDC 从综合一路传到 PR、CTS（CCOpt 读 SDC 建 tree）、PT signoff，**同一份 SDC 贯穿全流程**。改了约束要全流程同步，否则 PR 优化的目标和 signoff 检查的口径对不上。

## 相关笔记

- [Chip Finish & StarRC 需要哪些文件](../t12nm/chipFinish.md)
- [CMOS 管基础（NMOS 结构 / 源漏）](./cmos-transistor.md)
- [Placement OCV Setting（ssg corner）](../t12nm/ocv-setting.md)
- [T12nm 有哪些 Corner 怎么答](../t12nm/corner-interview.md)

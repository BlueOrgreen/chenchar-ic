---
title: T12nm · Chip Finish & StarRC
description: 芯片物理实现收尾（Chip Finish）与 StarRC RC 抽取，含版图完善、数据输出与提取检查
date: 2026-10-20
---

# Chip Finish & StarRC

> 阶段：Chip Finish（芯片物理实现收尾）  
> 类型：流程检查项

Chip Finish 阶段主要完成版图收尾、通孔补充，以及最终设计数据输出。

## 主要工作

- 插入 **DCAP cell** 和 **Filler cell**。
- 插入 **via1 通孔**。
- 完成绕线后的相关数据输出：**GDS、DEF、Netlist、LEF、Lib**。
- online lvs check


## DCAP cell 

改善动态IR Drop 特别是对Arm CPU 都会加（CPU里的dpu模块翻转率很大），decap本身有 leakage，插入多了也会导致功耗变大


## Filer

Filler 的作用是填满 Row 行里剩下空白的 site，将 N-well连接起来

## 输出 GDS、DEF、Netlist、LEF、Lib

Netlist有2个作用： 1.用来PT检查时序 2.lvs用的

LEF：提供给顶层用的、给到starrc抽rc


## 抽取 starrc 需要什么文件

lef、def：
    - Tech LEF：
        1. 层定义：每层 metal / cut / via 的层名、顺序、用途（routing / cut / masterslice）
        2. 工艺规则：最小线宽、spacing、area、enclosure、端头规则
        3. via 定义：VIA1、VIA2… 的 cut 尺寸与上下层 enclosure
        4. 布线资源：track、routing pitch、preferred direction
        5. 单位：DATABASE MICRONS
    - Cell LEF
        1. SIZE：单元宽高（
        2. PIN / PORT：pin 名、形状（矩形/多边形）、所在层、方向
        3. OBS：obstruction，单元内部不允许布线的区域
    - DEF

nxtgrd： rc模型文件，描述单位面积r和c是多少

layermap文件： innovus 和nxtgrd 的mapping关系

**starrc checkList：**

![StarRC 提取后检查 star 目录下的 shorts_all.sum / opens_all.sum](./images/starrc-check-short-open.png)

RC 提取完成后，到 star 目录下检查有没有 `shorts_all.sum` 和 `opens_all.sum` 这两个文件：有，说明存在 short / open；没有，说明当前设计既没有 short 也没有 open。

## PT 

**需要什么文件：** netlist、spef、sdc、lib（不同corner下的lib）


**pt跑完检查什么** 

1. rc反标 `report_annotated_parasitics -check`

2. 检查 约束是否完整 

```tcl
check_timing -verbose
report_clocks
report_case_analysis
```

3. 时序过不过 **report_timing**

4. DRV 是否干净 **report_constraint**

5. 检查功耗和 vt 比例 **report_power** 

**完整的顺序**

```tcl
report_annotated_parasitics -check  # rc 反标
check_timing -verbose  ## 约束是否完整
report_clocks    
report_qor     ## 检查时序是否收敛
report_constraint -all_violators -nosp  ## 检查 drv 是否干净
report_timing -max_paths 50 -slack_lesser_than 0
report_power
```

**插入buffer和size_cell**

**PT 侧**

```tcl
# 插入 buffer：net + 目标 lib cell
insert_buffer u_core/n123 BUFFD4BWP40P140

# 换cell：实例 + 目标 lib cell
size_cell u_core/u_alu/add_32 BUFFD8BWP40P140

# 换vt
size_cell u_core/u_alu/add_32 BUFFD8BWP16P90CPDLVT

# 删 buffer
remove_buffer u_core/FE_PHC203791
```

**Innovus 侧**

```tcl
# 插 buffer：net + cell
ecoAddRepeater -net u_core/n123 -cell BUFFD4BWP40P140

# 换 cell
ecoChangeCell -inst u_core/u_alu/add_32 -cell BUFFD8BWP40P140

# 换 vt
ecoChangeCell -inst u_core/u_alu/add_32 -cell BUFFD8BWP16P90CPDLVT

# get_lib_cells 判断是否有vt版本的cell
get_lib_cells *CPDLVT*


# 删 buffer
ecoDeleteRepeater -inst u_core/FE_PHC203791
```


## Calibre 中检查 lvs

需要的文件:  GDS、foundry提供的rule check、layer map、参考网表（chipfinish输出的netlist）

比对的就是: 参考网表和从gds识别的网表进行比对

检查什么: 1.检查连接 2。

## online LVS Check（Pr 工具的 lvs检查）

- 检查 PG 连接性 （pg open、pg short、信号的open） **verify_PG_short** **verifyConnectivity**
- 检查 PG drc  **verify_drc**
- 检查 PG Weakness

**检查 PG Weakness**既不是 到redHark中 分析IR Drop，也不算通过脚本，而是分析电阻比较大的点（R < 250）


**动态IR Drop** 瞬间大电流在供电网络上产生压降（翻转高峰那一下会不会把局部电压拉垮）

```text
V_drop(t) ≈ I(t) × R + L × dI/dt
```

**具体引起动态 IR Drop**

1.大量寄存器同时翻转，时钟沿几乎同时到达成千上万个触发器，触发器输出和下游组合逻辑一起翻转

2.高翻转率模块，CPU 的 DPU模块

3.时钟树，时钟树做得越长、驱动越大，动态电流越大，就更容易产生IR Drop

**电流一样的条件下，阻抗越大，压降越大。项目里用 M1/M2 dual rail 并联、via pillar 并联，本质都是在降 R**

降低 R 的直接目的，是减小电流在供电网络上产生的压降，让每个 cell 实际拿到的 VDD/VSS 更接近理想电压

电压掉了，cell 延迟变大，setup 余量被吃掉。降 R 是在保电压裕量，也就是保 timing margin。



## 输出数据

| 数据 | 用途 |
|------|------|
| **GDS** | 输出最终版图数据，用于后续版图签核和制造数据交付 |
| **DEF** | 输出单元、布局、布线等物理实现信息 |
| **Netlist** | 输出绕线后的网表，用于后续 LVS、STA 等检查 |
| **LEF** | 输出物理抽象信息，供后续物理实现或集成使用 |

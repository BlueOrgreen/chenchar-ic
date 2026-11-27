---
title: Innovus 05 CTS
description: CTS 完整脚本：restore preCTS、CTS buffer/inverter/clock gating cell 选型、ccopt 属性（use_inverters / clone / merge）、NDR 与 route_type、target_max_trans 与 target_skew、ccopt_design -cts、skew group 报告与存盘
date: 2026-10-25
---

# Innovus 05 CTS

> 日期：2026-10-25  
> 来源：截图识别整理（picture-tcl，2 张连续截图）  
> 阶段：CTS（承接 [Innovus 04 Placeopt](./innovus-04-placeopt.md)，`restoreDesign ../db/preCTS.enc.dat`，末尾 `saveDesign ../db/CTS.enc`）

2 张图是同一段 CTS 脚本的连续片段，图 1 末尾的 `set_ccopt_property -net_type trunk target_max_trans` 与图 2 首行的 top 那一条正好接上，整合为一份完整脚本如下（`# ===== 图 N =====` 为整理时加入的分图标记）。

## 完整脚本

| 段（图） | 内容 |
|----|------|
| 图 1 | restore preCTS + CTS cell 选型（buffer / inverter / clock gating）+ ccopt 属性（inverter、clock gating、clone、merge）+ NDR 与 route_type + max_trans 变量 |
| 图 2 | 顶层/trunk max_trans、useful skew 开关（注释）、NanoRoute 选项、target_skew / max_fanout、routing layer 范围、`ccopt_design -cts`、skew group 报告、存盘 |

```tcl
# ===== 图 1 =====
setMultiCpuUsage -localCpu 8 -cpuAutoAdjust true

restoreDesign ../db/preCTS.enc.dat ananke_core

set_interactive_constraint_modes [all_constraint_modes -active];

set cts_buffer_cells      [list CKBD8BWP16P90CPDULVT CKBD12BWP16P90CPDULVT CKBD16BWP16P90CPDULVT ]
set cts_inv_cells         [list CKND8BWP16P90CPDULVT CKND12BWP16P90CPDULVT CKND16BWP16P90CPDULVT ]
set cts_gate_cells        [list CKLNQD8BWP16P90CPDULVT CKLNQD12BWP16P90CPDULVT CKLNQD16BWP16P90CPDULVT]

#set delay_cell [list DELLN1X2 DELLN2X2 DELLN3X2]

set_ccopt_property use_inverters true
set_ccopt_property inverter_cells $cts_inv_cells
set_ccopt_property clock_gating_cells $cts_gate_cells

set_ccopt_property clone_clock_logic true
set_ccopt_property clone_clock_gates true
set_ccopt_property merge_clock_gates true
set_ccopt_property merge_clock_logic true

#add_ndr -name cts_w2s2 -width_multiplier {M5:M7 2} -spacing_multiplier {M5:M7 2}

#create_route_type -name TOP -top_preferred_layer M7 -bottom_preferred_layer M5 -preferred_routing_layer_effort medium -non_default_rule cts_w2s2
#create_route_type -name TRUNK -top_preferred_layer M7 -bottom_preferred_layer M5 -preferred_routing_layer_effort medium -non_default_rule cts_w2s2
# #create_route_type -name LEAF -top_preferred_layer M7 -bottom_preferred_layer M5 -preferred_routing_layer_effort medium
#
#create_route_type -name LEAF -top_preferred_layer M4 -bottom_preferred_layer M2 -preferred_routing_layer_effort medium

#create_route_type -name trunk_rule -non_default_rule cts_w2s2 -top_preferred_layer M8 -bottom_preferred_layer M5

set_ccopt_property route_type TOP -net_type top
set_ccopt_property route_type TRUNK -net_type trunk
set_ccopt_property route_type LEAF -net_type leaf

#set_ccopt_property route_type trunk_rule -net_type trunk

set target_max_trans 0.1

set_ccopt_property -net_type leaf target_max_trans $target_max_trans
set_ccopt_property -net_type trunk target_max_trans $target_max_trans

# ===== 图 2 =====
set_ccopt_property -net_type top target_max_trans $target_max_trans
setVar LS_PLACEOPT::poEarlyClockFlowWNSOptSlackBandMultiplier 8.0
##
#
#setOptMode -usefulSkew true
#setOptMode -usefulSkewCCOpt standard

setNanoRouteMode -routeAutoTuneOptionsForAdvancedDesign true
setNanoRouteMode -routeWithViaOnlyForStandardCellPin 1:1 -routeWithViaInPin 1:1

#set_ccopt_property target_max_trans 0.1
set_ccopt_property target_skew 0.02
set_ccopt_property max_fanout 16

setDesignMode -bottomRoutingLayer 2 -topRoutingLayer 9

#create_ccopt_clock_tree_spec -file ../output/clock.spec
#source -echo -verbose ../output/clock.spec

ccopt_design -cts

file mkdir ../report/CTS
report_ccopt_skew_groups -summary -file ../report/CTS/skew_group.rpt

#source /data/scripts/innovus_clock_debug_scripts/finding_geometrically_farthest_sink.tcl
#findingFarthestSink -in_clock_tree coreclk -root coreclk -skew_group coreclk/func

source ../script/check_vt_ratio.tcl > ../report/CTS/vt_ratio.rpt

saveDesign ../db/CTS.enc
```

## 原图

图 1（restore preCTS、CTS cell 选型、ccopt 属性、route_type）：

![图 1：CTS cell 选型与 ccopt 属性](./images/cts/cts01.png)

图 2（max_trans / skew / fanout、routing layer、ccopt_design、报告与存盘）：

![图 2：ccopt_design -cts 与存盘](./images/cts/cts02.png)

## 转录注记

- **NDR 与 route_type 全部被注释**：`#add_ndr -name cts_w2s2`、`#create_route_type -name TOP/TRUNK/LEAF`、`#create_route_type -name trunk_rule ...` 在图里都是注释状态，实际生效的只有后面三条 `set_ccopt_property route_type <名字> -net_type <类型>`。也就是说这份脚本跑的时候没有引用 NDR，也没自建 route type，CTS 走工具默认布线规则。
- **中途改过 layer 方案**：`# #create_route_type -name LEAF -top_preferred_layer M7 -bottom_preferred_layer M5 ...` 与下一行 `#create_route_type -name LEAF -top_preferred_layer M4 -bottom_preferred_layer M2 ...` 并存，前者是双重注释的旧版本，后者是改过 layer 后的版本；两行都没启用，照实转录保留演进痕迹。
- **clock tree spec 未使用**：`#create_ccopt_clock_tree_spec -file ../output/clock.spec` 和 `#source -echo -verbose ../output/clock.spec` 都被注释，说明这版 CTS 没有手工 spec，由工具按 SDC 自动推导。
- **useful skew 关闭**：`#setOptMode -usefulSkew true`、`#setOptMode -usefulSkewCCOpt standard` 均为注释；`##` 和 `#` 两个空注释行照实保留。
- **`setVar LS_PLACEOPT::...`**：这是 Cadence 内部变量，不属于公开命令；图里写作 `poEarlyClockFlowWNSOptSlackBandMultiplier 8.0`，属早期 clock flow 的 WNS 优化带参数，照实转录。
- **`report_ccopt_skew_groups -summary -file`**：图 2 中这一行是命令，但管道里的 `-file` 与前面空白位置容易看成注释，实际是 `-summary -file ../report/CTS/skew_group.rpt`。
- **cell 后缀都是 ULVT**：buffer / inverter / clock gating 三组 cell 全是 `...CPDULVT`，转录时逐字核对过，与前几阶段脚本里的 `CPD` / `CPDLVT` 命名不同，属 CTS 专用低功耗选型。
- **`set cts_gate_cells` 的 `CKLNQD`**：库内 clock gating cell 名，图里三档驱动 8 / 12 / 16；`#set delay_cell [list DELLN1X2 DELLN2X2 DELLN3X2]` 整行注释。

## 相关笔记

- [TCL 脚本](../index.md)
- [Innovus 06 CTS Opt](./innovus-06-ctsopt.md)
- [Innovus 04 Placeopt](./innovus-04-placeopt.md)
- [Innovus 03 Powerplan](./innovus-03-powerplan.md)
- [Innovus CCOpt CTS 脚本](../innovus-ccopt-cts.md)
- [set_ccopt_property target_skew](../ccopt-target-skew.md)
- [CCOpt clock tree debug](../ccopt-clock-tree-debug.md)
- [CTS 相关脚本](../cts-related-scripts.md)
- [T12nm · CTS](../../experience/t12nm/cts.md)
- [T12nm · CCOpt mode debug](../../experience/t12nm/cts-ccopt-mode-debug.md)

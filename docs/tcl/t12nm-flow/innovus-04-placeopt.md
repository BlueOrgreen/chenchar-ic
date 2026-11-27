---
title: Innovus 04 Placeopt
description: placeopt 完整脚本：restore powerplan、power effort、OCV/AOCV 与 timing derate、placeMode 细节开关、path group 分组与权重、N12 database checker、place_opt_design、tie cell、preCTS timeDesign 与存盘
date: 2026-10-25
---

# Innovus 04 Placeopt

> 日期：2026-10-25  
> 来源：截图识别整理（picture-tcl，5 张连续截图）  
> 阶段：Placeopt（承接 [Innovus 03 Powerplan](./innovus-03-powerplan.md)，脚本末尾回显 `END : 04_placeopt`）

5 张图是同一段 placeopt 脚本的连续片段，按 图 1 → 图 5 即脚本执行顺序，整合为一份完整脚本如下（`# ===== 图 N =====` 为整理时加入的分图标记）。

## 完整脚本

| 段（图） | 内容 |
|----|------|
| 图 1 | restoreDesign powerplan + power effort + source high_opt / insert_port_buffer + OCV 与 derate + placeMode 基础设置 |
| 图 2 | placeMode 细项（MEOL / abutted IB / VT filler / OD filler / EEQ）+ route 与 power domain 约束 + path group 变量准备 |
| 图 3 | group_path 建 9 个 path group + setPathGroupOptions 权重 + clock uncertainty |
| 图 4 | report_clocks、cell pad、route layer 范围、N12 database/setting checker、place_opt_design、tie cell |
| 图 5 | preCTS timeDesign + vt ratio 检查 + saveDesign + 运行时间记录 + close |

```tcl
# ===== 图 1 =====
setMultiCpuUsage -localCpu 8 -cpuAutoAdjust true
restoreDesign ../db/powerplan.enc.dat ananke_core

setDesignMode -powerEffort high
setOptMode -leakageToDynamicRatio 1
setOptMode -powerEffort high

source -echo -verbose ../script/high_opt.tcl
source -echo -verbose ../script/insert_port_buffer.tcl

set_interactive_constraint_modes [all_constraint_modes -active];

#=OCV Analysis
reset_timing_derate
setAnalysisMode -analysisType onChipVariation -cppr both -aocv true

set_global_timing_aocv_analysis_mode combine_launch_capture
set_global_timing_aocv_derate_mode aocv_additive

set_global_report_timing_format {instance cell slew load delay arrival user_derate aocv_derate total_derate stage_count}

setDelayCalMode -engine default -siAware true

##Timing Derate

set_analysis_view -setup {func_rcmax_ss_125} -hold {func_rcmin_ff_m40} -leakage {func_tt_25} -dynamic {func_tt_25}
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.119-0.003] -clock -add [get_lib_cells *CPD]
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.076-0.002] -clock -add [get_lib_cells *CPDLVT]
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.057-0.004] -clock -add [get_lib_cells *CPDULVT]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.003+0.004] -clock -add [get_lib_cells *CPD]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.058+0.005] -clock -add [get_lib_cells *CPDLVT]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.042+0.007] -clock -add [get_lib_cells *CPDULVT]

setPlaceMode -reset
setPlaceMode -place_global_ignore_scan true
setPlaceMode -place_global_reorder_scan false
setPlaceMode -place_global_place_io_pins false
setPlaceMode -place_detail_color_aware_legal true

# ===== 图 2 =====
# Turn-on to check MOPO max_length
setPlaceMode -place_detail_check_MEOL_max_length true

# Set for check Max In-bound cell abut max length
setPlaceMode -place_detail_abutted_IB_cell_max_length 20

### VT feature ###
### ALL FILLER with VT layer, false by default ###
setPlaceMode -place_detail_no_filler_without_implant true

### OD feature ###
### ALL FILLER is no OD layer, false by default ###
setPlaceMode -place_detail_use_no_diffusion_oxide_filler true

## For EEQ flow purpose, replace old style option "setPlaceMode -swapEEQ true"
setPlaceMode -place_detail_swap_eeq_cells true

setRouteMode -earlyGlobalHonorMvRouteConstraint true
setNanoRouteMode -routeHonorPowerDomain true
setOptMode -addAOFeedThruBuffer false
#=====================================
# routing settings
#=====================================
setNanoRouteMode -dbProcessNode N12

setDesignMode -process 12

# Reset all existing path groups, including basic path groupsreset_path_group -#? Reset all options set on all path groups.resetPathGroupOptions?{CUI :reset_path_group_options)
reset_path_group -all
### get sequentials
set reg [filter_collection [all_registers ] "is_integrated_clock_gating_cell != true"]
set inp [all_inputs]
set out [all_outputs]
set mem [get_cells -q -hier -filter " @is_hierarchical == false && @is_macro_cell == true"]
set ckgating [filter_collection [all_registers] "is_integrated_clock_gating_cell == true"]

set_ignore_path_groups [list inp2reg reg2out feedthr]

# ===== 图 3 =====
## create path groups
group_path -name reg2reg -from $reg -to $reg
group_path -name mem2reg -from $mem -to $reg
group_path -name mem2cg -from $mem -to $ckgating
group_path -name reg2mem -from $reg -to $mem
group_path -name mem2mem -from $mem -to $mem
group_path -name reg2cg -from $reg -to $ckgating
group_path -name in2reg -from $inp
group_path -name reg2out -to $out
group_path -name feedthr -from $inp -to $out

### set weight
setPathGroupOptions reg2reg -effortLevel high -weight 10
setPathGroupOptions reg2cg -effortLevel high -weight 10
setPathGroupOptions mem2cg -effortLevel high -weight 10
setPathGroupOptions reg2mem -effortLevel high -weight 10
setPathGroupOptions mem2reg -effortLevel high -weight 10
setPathGroupOptions mem2mem -effortLevel high -weight 10
setPathGroupOptions in2reg -effortLevel low -weight 0
setPathGroupOptions reg2out -effortLevel low -weight 0
setPathGroupOptions feedthr -effortLevel low -weight 0

#setPathGroupOptions? $name? -effortLevel $effort -weight $weight -slackAdjustment $slack_adj

puts "ignore path groups for hold : \${ignore_path_groups} ."
setOptMode -ignorePathGroupsForHold $ignore_path_groups

set_clock_uncertainty -setup 0.12 [all_clocks]

# ===== 图 4 =====
report_clocks

specifyCellPad OAI* 4
specifyCellPad AOI* 4

setRouteMode -earlyGlobalMinRouteLayer 2 -earlyGlobalMaxRouteLayer 9

source /pdk/TSMC_HOME/tech_t12/design_flow/Cadence/Innovus/N12_database_checker/tsmc_n12_innovus_database_check_encrypted.tcl
#Checker List :
#P48_layer_check
#PG_VIA1_check_design_finish
PG_VIA1_check_previous_stage

source /pdk/TSMC_HOME/tech_t12/design_flow/Cadence/Innovus/N12_database_checker/tsmc_n12_innovus_setting_check_encrypted.tcl
#Checker List :
common_setting_check

source -echo -verbose ../script/early_clock_flow.tcl

place_opt_design

#===== Add Tie Cell =====
setTieHiLoMode -prefix Tie -maxFanout 8 -cell "TIEHBWP16P90CPD TIELBWP16P90CPD"
addTieHiLo -powerDomain PD_PSO
addTieHiLo -powerDomain PD_AW_ON

# ===== 图 5 =====
set_interactive_constraint_modes [all_constraint_modes -active];

timeDesign -preCTS -idealClock -pathReports -drvReports -slackReports -numPaths 50 -prefix preCTS -outDir ../report/preCTS
#setOptMode -fixCap true -fixTran true -fixFanoutLoad true
#optDesign -preCTS -drv
#optDesign -preCTS
#
#
#timeDesign -preCTS -idealClock -pathReports -drvReports -slackReports -numPaths 50 -prefix preCTS_opt -outDir ../report/preCTS
#setOptMode -fixCap true -fixTran true -fixFanoutLoad true
#optDesign -preCTS -incr
##timeDesign -preCTS -idealClock -pathReports -drvReports -slackReports -numPaths 50 -prefix preCTS_opt_incr -outDir ../report/preCTS

source ../script/check_vt_ratio.tcl > ../report/preCTS/vt_ratio.rpt

saveDesign ../db/preCTS.enc

set rundate [clock format [clock seconds] -format %Y_%m_%d_%H:%M:%p]
echo "END : 04_placeopt $rundate" >> ../report/runtime.log

close
```

## 原图

图 1（restore powerplan、power effort、OCV 与 derate、placeMode 基础设置）：

![图 1：restore powerplan、OCV 与 derate](./images/placeopt/placeopt01.png)

图 2（placeMode 细项、MV routing 约束、path group 变量）：

![图 2：placeMode 细项与 path group 变量](./images/placeopt/placeopt02.png)

图 3（group_path 与权重）：

![图 3：group_path 与 setPathGroupOptions](./images/placeopt/placeopt03.png)

图 4（checker、place_opt_design、tie cell）：

![图 4：checker、place_opt_design、tie cell](./images/placeopt/placeopt04.png)

图 5（preCTS timeDesign、vt ratio、存盘）：

![图 5：preCTS timeDesign 与存盘](./images/placeopt/placeopt05.png)

## 转录注记

- **图 2 的 reset path group 段落**：原图中注释与命令重叠渲染成一行（`# Reset all existing path groups, including basic path groupsreset_path_group -#? Reset all options set on all path groups.resetPathGroupOptions?{CUI :reset_path_group_options)`），无法还原原始换行。上面照实保留了这一行，紧跟的 `reset_path_group -all` 是清晰可辨的实际命令；重叠部分疑似是注释 + `reset_path_group_options`（Common UI 写法）被压在同一行，使用前请以本地脚本为准。
- **图 2 的 `set_ignore_path_groups`**：原文写作 `inp2reg`，而图 3 里建的 path group 叫 `in2reg`，两者对不上。`setOptMode -ignorePathGroupsForHold` 引用一个不存在的组名时 Innovus 会告警并忽略，若本意是忽略输入到寄存器的 hold，这里应改成 `in2reg`。
- **图 2 的注释与命令不一致**：注释写 `MOPO max_length`，命令是 `-place_detail_check_MEOL_max_length`；按图保留，二者是否为同一项请对 Innovus 手册确认。
- **图 3 的 `puts`**：原图写作 `\${ignore_path_groups}`，照实转录；Tcl 里 `\{` 会打印成 `{`，与直写 `$ignore_path_groups` 结果相同。
- **图 3 的注释行**：`#setPathGroupOptions? $name? -effortLevel ...` 中的 `?` 为原图字形，属注释内残留。
- **图 4 的 checker 列表**：`PG_VIA1_check_previous_stage` 和 `common_setting_check` 在没有 `#` 的情况下显示，其余检查项都带 `#`。按语义这几行都是清单注释，缺 `#` 的行直接执行会报 invalid command，使用前确认。
- **图 4 的 tie cell 库名**：`TIEHBWP16P90CPD` / `TIELBWP16P90CPD`，用前对 BWP16P90 库核一遍。
- **阶段编号**：脚本末尾回显为 `END : 04_placeopt`，与本篇编号一致。
- **域名写法**：本篇 `addTieHiLo -powerDomain PD_PSO` 用的是字母 O，而 [Innovus 02 Floorplan](./innovus-02-floorplan.md) 中的 `setObjFPlanBox` / `addObjFPlanCutBox` / `modifyPowerDomainAttr` 写作 `PD_PS0`（数字 0）。`reportPowerDomain` 输出显示工具里的域名是 `PD_PSO`，02 那篇的数字 0 疑为截图识别笔误。

## 相关笔记

- [TCL 脚本](../index.md)
- [Innovus 03 Powerplan](./innovus-03-powerplan.md)
- [Power Switch Stapling Stripe（power_stape_pso）](./power-stape-pso.md)
- [Innovus 02 Floorplan](./innovus-02-floorplan.md)
- [T12nm · UPF 传递功耗设计意图](../../experience/t12nm/upf-power-intent.md)
- [T12nm · CTS](../../experience/t12nm/cts.md)

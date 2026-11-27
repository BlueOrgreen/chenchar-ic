---
title: Innovus 06 CTS Opt
description: ctsopt 完整脚本：restore CTS、OCV/AOCV 与三档 VT 的 setup/hold derate、propagated clock 与 clock uncertainty、optDesign -postCTS、setup/hold timeDesign、hold 修复配置（hold_fix_list / ignore group / setOptMode）、optDesign -postCTS -hold 与存盘 postCTS
date: 2026-10-25
---

# Innovus 06 CTS Opt

> 日期：2026-10-25  
> 来源：截图识别整理（picture-tcl，2 张连续截图）  
> 阶段：CTS Opt（承接 [Innovus 05 CTS](./innovus-05-cts.md)，`restoreDesign ../db/CTS.enc.dat`，末尾 `saveDesign ../db/postCTS.enc`）

2 张图是同一段 ctsopt 脚本的连续片段，图 1 末尾的 `optDesign -postCTS` 与图 2 首行是同一行（滚动截图重叠），整合为一份完整脚本如下（`# ===== 图 N =====` 为整理时加入的分图标记）。

## 完整脚本

| 段（图） | 内容 |
|----|------|
| 图 1 | restore CTS + OCV/AOCV 设置 + 三档 VT 的 setup/hold derate + propagated clock + clock uncertainty + `optDesign -postCTS` |
| 图 2 | setup/hold timeDesign 报告 + hold 修复配置（hold_fix_list / ignore group / setOptMode）+ `optDesign -postCTS -hold` + 复测 + vt ratio 检查 + saveDesign |

```tcl
# ===== 图 1 =====
setMultiCpuUsage -localCpu 8 -cpuAutoAdjust true

restoreDesign ../db/CTS.enc.dat ananke_core

set_interactive_constraint_modes [all_constraint_modes -active];

#=OCV Analysis
reset_timing_derate
setAnalysisMode -analysisType onChipVariation -cppr both -aocv true

set_global_timing_aocv_analysis_mode combine_launch_capture
set_global_timing_aocv_derate_mode aocv_additive

set_global_report_timing_format {instance cell slew load delay arrival user_derate aocv_derate total_derate stage_count}

setDelayCalMode -engine default -siAware true

#=Timing Derate
set_analysis_view -setup {func_rcmax_ss_125} -hold {func_rcmin_ff_m40} -leakage {func_tt_25} -dynamic {func_tt_25}
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.119-0.003] -clock -add [get_lib_cells *CPD]
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.076-0.002] -clock -add [get_lib_cells *CPDLVT]
set_timing_derate -delay_corner {corner_rcmax_ss_125} -cell_delay -early [expr -0.057-0.004] -clock -add [get_lib_cells *CPDULVT]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.083+0.004] -clock -add [get_lib_cells *CPD]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.058+0.005] -clock -add [get_lib_cells *CPDLVT]
set_timing_derate -delay_corner {corner_rcmin_ff_m40} -cell_delay -late [expr +0.042+0.007] -clock -add [get_lib_cells *CPDULVT]

set_propagated_clock [remove_from_collection [get_clocks] [get_clocks *_cdc]]

set_clock_uncertainty -setup 0.15 [all_clocks]
set_clock_uncertainty -hold 0.05 [all_clocks]

setOptMode -fixCap true -fixTran true -fixFanoutLoad true
#optDesign -postCTS -drv
optDesign -postCTS

# ===== 图 2 =====
#optDesign -postCTS

timeDesign -postCTS -pathReports -slackReports -numPaths 50 -prefix postCTS_opt_setup -outDir ../report/postCTS
timeDesign -postCTS -hold -pathReports -slackReports -numPaths 50 -prefix postCTS_opt_setup -outDir ../report/postCTS

set hold_fix_list [list DELGD1BWP16P90CPD DELFD1BWP16P90CPD DELED1BWP16P90CPD DELDD1BWP16P90CPD DELCD1BWP16P90CPD DELBD1BWP16P90CPD DELAD1BWP16P90CPD BUFFD1BWP16P90CPD BUFFD2BWP16P90CPD ]
set ignore_group [list in2reg reg2out feedthr]

setOptMode \
  -fixHoldAllowOverlap auto \
  -fixHoldAllowSetupTnsDegrade true \
  -fixHoldAllowResizing true \
  -fixHoldOnExcludedClockNets false \
  -holdFixingCells $hold_fix_list \
  -holdTargetSlack 0 \
  -holdSlackFixingThreshold -0.21 \
  -ignorePathGroupsForHold $ignore_group \
  -reclaimArea default \
  -setupTargetSlack 0.04 \
  -postRouteAreaReclaim holdAndSetupAware

#setOptMode -fixCap true -fixTran true -fixFanoutLoad true
optDesign -postCTS -hold

timeDesign -postCTS -pathReports -slackReports -numPaths 50 -prefix postCTS_opt_hold_setup -outDir ../report/postCTS
timeDesign -postCTS -hold -pathReports -slackReports -numPaths 50 -prefix postCTS_opt_hold -outDir ../report/postCTS

source ../script/check_vt_ratio.tcl > ../report/postCTS/vt_ratio.rpt

saveDesign ../db/postCTS.enc
```

## 原图

图 1（restore CTS、OCV/AOCV、derate、propagated clock、uncertainty、`optDesign -postCTS`）：

![图 1：OCV 设置、三档 VT derate 与 optDesign -postCTS](./images/ctsopt/ctsopt01.png)

图 2（timeDesign 报告、hold 修复配置、`optDesign -postCTS -hold`、复测与存盘）：

![图 2：hold 修复与 postCTS 存盘](./images/ctsopt/ctsopt02.png)

## 转录注记

- **截图重叠的一行**：图 1 最后一行与图 2 第一行都是 `optDesign -postCTS`，是滚动截图造成的重叠，代码块里只保留一次；紧随其后的 `#optDesign -postCTS` 是原图就有的注释行，照实保留。
- **OCV / derate 段与前置阶段同构**：AOCV 用 `combine_launch_capture` + `aocv_additive`，`setAnalysisMode` 开 `onChipVariation`、`-cppr both`、`-aocv true`；derate 按 `*CPD` / `*CPDLVT` / `*CPDULVT` 三档 VT 分 setup（`-early`）和 hold（`-late`）两套，写法与 [Innovus 04 Placeopt](./innovus-04-placeopt.md) 一致。
- **CPD 的 late derate 数值对不上**：本图放大核对为 `[expr +0.083+0.004]`，而 04 Placeopt 篇同一行转录成 `+0.003+0.004`。两处必有一处需要复核，实际用时以脚本原文件为准。
- **报告格式打开 derate 明细**：`set_global_report_timing_format` 里同时列了 `user_derate`、`aocv_derate`、`total_derate`，timeDesign 输出能直接看到手工 derate 与 AOCV derate 的拆分。
- **`set_propagated_clock` 排除 cdc 时钟**：`[remove_from_collection [get_clocks] [get_clocks *_cdc]]` 表示除 `*_cdc` 之外的所有时钟都按 propagated clock 计算。
- **clock uncertainty**：setup 给 0.15、hold 给 0.05，两条都作用在 `[all_clocks]` 上，即所有时钟统一加不确定度。
- **DRV 修与不修**：`#optDesign -postCTS -drv` 被注释，实际执行的是不带 `-drv` 的 `optDesign -postCTS`；到 hold 修复前 `#setOptMode -fixCap true -fixTran true -fixFanoutLoad true` 又被注释掉，避免 hold 阶段再动 DRV。
- **两次 timeDesign 的 `-prefix` 都是 `postCTS_opt_setup`**：第二条是 `-hold` 报告，但 `-prefix` 没改成 `_hold`，与第一条同名。图上确实如此（放大核对过），会导致 hold 报告写进同一前缀；用前建议确认是否为脚本遗留。
- **`hold_fix_list` 的 delay cell 名字存疑**：`DELGD1BWP16P90CPD DELFD1BWP16P90CPD DELED1BWP16P90CPD DELDD1BWP16P90CPD DELCD1BWP16P90CPD DELBD1BWP16P90CPD DELAD1BWP16P90CPD` 是按 6 倍放大后逐字转录的，中间字母按 G→F→E→D→C→B→A 递减；这一组是否与库内真实 cell 名一致请对库核对，转录未做修正。末尾 `BUFFD1BWP16P90CPD`、`BUFFD2BWP16P90CPD` 是 hold buffer。
- **`ignore_group` 与 04 的 path group 呼应**：`set ignore_group [list in2reg reg2out feedthr]` 正好是 04 Placeopt 里建的三个低权重 path group 名，通过 `setOptMode -ignorePathGroupsForHold $ignore_group` 排除在 hold 修复之外。
- **hold 修复 `setOptMode` 续行块**：`-fixHoldAllowOverlap auto`、`-fixHoldAllowSetupTnsDegrade true`、`-fixHoldAllowResizing true`、`-fixHoldOnExcludedClockNets false`、`-holdFixingCells $hold_fix_list`、`-holdTargetSlack 0`、`-holdSlackFixingThreshold -0.21`、`-reclaimArea default`、`-setupTargetSlack 0.04`、`-postRouteAreaReclaim holdAndSetupAware`；续行反斜杠照原图保留（`-fixHoldAllowOverlap` 那一行之后每行末尾都有 `\`）。
- **`-holdSlackFixingThreshold -0.21`**：放大核对过，是 `holdSlackFixingThreshold` 而不是 `holdFixTargetThreshold`；`-setupTargetSlack` 的值是 `0.04`（不是 0.05）。
- **收尾顺序**：`optDesign -postCTS -hold` → setup / hold 两次 timeDesign（前缀 `postCTS_opt_hold_setup` / `postCTS_opt_hold`）→ `source ../script/check_vt_ratio.tcl > ../report/postCTS/vt_ratio.rpt` → `saveDesign ../db/postCTS.enc`。

## 相关笔记

- [TCL 脚本](../index.md)
- [Innovus 05 CTS](./innovus-05-cts.md)
- [Innovus 04 Placeopt](./innovus-04-placeopt.md)
- [Innovus 03 Powerplan](./innovus-03-powerplan.md)
- [Innovus CCOpt CTS 脚本](../innovus-ccopt-cts.md)
- [CTS 相关脚本](../cts-related-scripts.md)
- [T12nm · CTS](../../experience/t12nm/cts.md)

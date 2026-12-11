---
title: TCL 脚本
description: chenchar-ic TCL 脚本收集区
---

# TCL 脚本

本栏目用于收集数字 IC / EDA 流程里常用的 **Tcl** 片段与小工具脚本，方便检索复用。

新增脚本时，建议在 `docs/tcl/` 下新建一页 Markdown，写清：场景、工具环境、用法，并把脚本放在代码块中。

## 脚本列表

- [脚本页模板](./template.md)
- [示例：统计 cell 数量](./report-cells.md)
- [PT DMSA Hold ECO 脚本](./pt-dmsa-hold-eco.md)
- [Innovus CCOpt CTS 脚本](./innovus-ccopt-cts.md)
- [set_ccopt_property target_skew](./ccopt-target-skew.md)
- [PT 查看功耗](./pt-report-power.md)
- [Innovus 估算 Chip 面积](./innovus-estimate-area.md)

### T12nm 项目 Flow

- [01 Import Design](./t12nm-flow/innovus-01-import-design.md)
- [02 Floorplan](./t12nm-flow/innovus-02-floorplan.md)
- [03 Powerplan](./t12nm-flow/innovus-03-powerplan.md)
- [04 Placeopt](./t12nm-flow/innovus-04-placeopt.md)
- [05 CTS](./t12nm-flow/innovus-05-cts.md)
- [06 CTS Opt](./t12nm-flow/innovus-06-ctsopt.md)
- [Power Switch Stapling Stripe（power_stape_pso）](./t12nm-flow/power-stape-pso.md)

### 其它脚本

- [M10 Power Stripe（addStripe M10）](./m10-power-stripe.md)
- [globalNetConnect 覆盖 VDD 逻辑连接](./globalnetconnect-vdd-override.md)
- [PowerVia 打上与删除（dual_rail_via1）](./power-via-add-delete.md)
- [VIA1 插入（PG VIA1 Insertion）](./via1-insert.md)
- [PT 入口：source run_pt.tcl](./pt-source-run-pt.md)
- [Innovus PG Special（Memory M5）](./innovus-pg-special.md)
- [选中 Macro 并导出 DEF](./innovus-select-macros.md)
- [Innovus 复制走线并改层改线宽](./innovus-edit-duplicate-change-layer.md)
- [Via Pillar 下方不摆放特殊 cell](./via-pillar-pg-keepout.md)
- [Innovus Place Padding（cell / instance / module）](./innovus-place-padding.md)
- [dbGet 里 ref 名与 instance 名的区别](./innovus-ref-vs-inst-name.md)
- [Path Group 分组与权重（group_path / setPathGroupOptions）](./path-group-weight.md)
- [Create Region 区域约束（createInstGroup / createRegion）](./create-region.md)
- [统计 VT Cell 比例（RVT / LVT）](./vt-cell-ratio.md)
- [high_opt.tcl（High Effort Opt + LVT）](./high-opt.md)
- [PowerAware Opt（setDesignMode / setOptMode）](./power-aware-opt.md)
- [ecoDeleteRepeater（删除 Buffer / Repeater）](./eco-delete-repeater.md)
- [Function ECO：clock tree 根改接（disconnect_net / connect_net）](./function-eco-clock-reconnect.md)
- [Clock Tree Debug 高频命令](./ccopt-clock-tree-debug.md)
- [CTS 涉及脚本](./cts-related-scripts.md)
- [hilitePath_1 高亮 Timing Path](./hilite-path.md)
- [insert_port_buffer（端口插 Buffer）](./insert-port-buffer.md)
- [自动加 Antenna Diode（解析 Antenna Report）](./add-antenna-diode.md)
- [Place 后检查 Input Floating](./check/input-floating.md)
- [检查 Always-on Isolation 前是否插 Buf](./check/iso-buf-always-on.md)
- [检查 VT Cell 数量与比例（BWP16P90）](./check/vt-ratio-bwp16p90.md)
- [报告 Path 逻辑深度](./timing_report/report-logic-depth.md)
- [report_clocks 查看 Design 频率](./timing_report/report-clocks.md)

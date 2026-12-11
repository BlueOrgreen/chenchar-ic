---
title: Function ECO：clock tree 根改接（disconnect_net / connect_net）
description: route 后后仿发现 clock tree 接错源，用 dbGet 查根输入上的 net，disconnect_net 从旧 pin 断开、connect_net 接到新 pin，再 ecoRoute 收尾
date: 2026-11-30
---

# Function ECO：clock tree 根改接（disconnect_net / connect_net）

> 日期：2026-11-30  
> 工具：Innovus  
> 阶段：Route 后 Function ECO  
> 用途：clock tree 的根驱动 pin 接错了，把树根那根 net 从旧 pin 改接到新 pin

## 场景

设计已经 route 完，后仿发现某条 clock tree 的时钟源接错了：这条树现在挂在 `design_A/xin_osc_1` 上，实际上应该由 `design_A/xin_osc_0` 驱动。

```text
design_A ── xin_osc_0   （正确的时钟源）
         └─ xin_osc_1 ──► INV ──► INV ──► …   （整条 clock tree，接错了）
```

已经布好线的版图，重做整条 tree 代价太大，所以只改**根上方那一根 net 的连接关系**，下游 clock tree 完全不动，改完 ecoRoute 收尾。

![Function ECO：clock tree 根改接](./images/function-eco-clock-reconnect.png)

## 脚本

```tcl
set ref_drv  design_A/xin_osc_0     ;# 正确的新驱动源（reference driver）
set func_drv design_A/xin_osc_1     ;# 当前错误的驱动源（functional driver）

set cts_load U_CLK_XIN_OSC_INV/I    ;# clock tree 根上那颗反相器的输入 pin

set load_net [dbGet [dbGet top.insts.instTerms.name $cts_load -p].net.name]

disconnect_net $load_net $func_drv  ;# 把这根 net 从旧 pin 断开
connect_net    $load_net $ref_drv   ;# 再接到新 pin 上
```

## 逐行说明

- `set ref_drv design_A/xin_osc_0` —— 要接上去的正确源。写法是 Innovus 的 `instance/pin`（instTerm）命名。
- `set func_drv design_A/xin_osc_1` —— 当前接错、要断开的源。
- `set cts_load U_CLK_XIN_OSC_INV/I` —— 待改接的负载端：clock tree 最上游反相器 `U_CLK_XIN_OSC_INV` 的输入脚 `I`。
- `set load_net ...` —— 运行时查出挂在该 pin 上的 net 名，避免手写工具生成的 net 名。
- `disconnect_net $load_net $func_drv` —— 把这根 net 从旧驱动 pin 上摘掉。
- `connect_net $load_net $ref_drv` —— 再把同一根 net 接到新驱动 pin 上。

## dbGet 那行拆开看

```tcl
[dbGet top.insts.instTerms.name U_CLK_XIN_OSC_INV/I -p]   ;# 找到那个 instTerm 对象
                          .net.name                       ;# 取它挂的 net 名
```

- `top.insts.instTerms`：遍历所有 instance 的 pin；
- `.name U_CLK_XIN_OSC_INV/I`：按名字过滤；
- `-p`：让 dbGet 返回**对象本身**而不是属性值，这样才能继续点 `.net.name`；
- 外层 `.net.name`：取连接到这个 pin 的 net 名。

结果就是「旧驱动 pin 和 clock tree 根输入之间那根线」的名字。

## 改完还要做的

脚本只改了**逻辑连接**，后面还要：

- 跑 `ecoRoute`（必要时先 `checkPlace`）把新连接在版图上真正走通，否则这根 net 是 open / 未布线。
- SDC 里如果 `create_clock` 还挂在 `xin_osc_1` 上，要同步改到 `xin_osc_0`，否则时序分析测的还是错时钟。
- 换源后重新检查 clock tree / 时序，确认新源驱动的树没有新问题。

## 相关笔记

- [ecoDeleteRepeater（删除 Buffer / Repeater）](./eco-delete-repeater.md)
- [dbGet 里 ref 名与 instance 名的区别](./innovus-ref-vs-inst-name.md)
- [insert_port_buffer（端口插 Buffer）](./insert-port-buffer.md)

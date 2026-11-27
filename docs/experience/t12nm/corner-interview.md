---
title: 面试：T12nm 有哪些 Corner 怎么答
description: 面试口径整理——先用 MMMC view 名讲清 setup / hold / leakage 三个 corner，再解释为什么这样选；含 PT 第一版 6 个 hold corner 的两种常见拼法、追问应答与面试前检查清单
date: 2026-10-31
---

# 面试：T12nm 有哪些 Corner 怎么答

> 日期：2026-10-31  
> 工艺：T12nm（12nm ARM A55，design `ananke_core`）  
> 阶段：PR + PT signoff  
> 类型：面试口径 / 经验整理

## 口径先说清

面试官问“你们 T12nm 有哪些 corner”，考的通常不是背名字，而是三件事：

1. 你知道 corner 由哪些维度组成（PVT + RC + 模式）；
2. 你知道每个 corner 拿来卡什么（setup / hold / 功耗）；
3. 你知道 corner 太多时怎么收敛。

所以回答顺序建议是：**先报 PR 实际用的 view，再解释为什么，最后说 PT signoff 怎么展开、怎么挑代表角**。只报一串名字，容易被下一个问题问穿。

本文里标了“示例”的组合是行业常见拼法，**具体名字以项目 PT 脚本 / MMMC view 文件为准**，不要当成项目事实背。

## 60 秒回答（可直接背）

> 我们 T12nm 项目是 ARM A55，design 叫 `ananke_core`，PR 阶段用 MMMC 的 analysis view 管 corner，命名是 `模式_RC_PVT`。主流程固定三个 view：setup 用 `func_rcmax_ss_125`(rc_worst)，hold 用 `func_rcmin_ff_m40`(rc_best)，leakage 和 dynamic 用 `func_tt_25`。翻译过来就是：setup 走慢工艺、最大 RC、125℃；hold 走快工艺、最小 RC、−40℃；功耗优化走 typical、25℃。到 PT signoff 会展开更多，尤其 hold 第一版会先把一组 corner 都跑一遍（笔记里举例是 6 个），再按 WNS 和违例 endpoint 分布挑 2～3 个进 PR 的 hold view，避免 view 太多导致过修。

这段话已经覆盖了面试官想听的四个信息：**有哪些 view、怎么命名、每个 view 干什么用、为什么不全跑**。

## PR 阶段实际用的三个 view

| View | 含义 | 用途 |
|---|---|---|
| `func_rcmax_ss_125` | function 模式 + RC max + SS + 125℃ | setup signoff |
| `func_rcmin_ff_m40` | function 模式 + RC min + FF + −40℃ | hold signoff |
| `func_tt_25` | function 模式 + typical RC + TT + 25℃ | leakage、dynamic 功耗优化 |

命名拆开看就是 `模式_RC_PVT`：

- `func`：function 模式，对应还有 scan / low-power 等模式；
- `rcmax` / `rcmin`：互连寄生的最大 / 最小 RC corner，**不属于 PVT**，是独立维度；
- `ss` / `ff` / `tt`：工艺 global corner；
- `125` / `m40` / `25`：温度，`m40` 就是 minus 40，即 −40℃。

view 名里没有写电压，电压档在 library set 的 lib 名里。T12nm 这档库常见 nominal 0.8V，SS 取 0.72V、FF 取 0.88V；被问到就照实说“电压在 lib 名里，view 名只体现 RC、P、T”，不要硬编一个数。

![MMMC：为什么 setup / hold 要不同 PVT 与 RC corner](./images/why-mmmc-setup-hold-pvt-rc-ocv.jpg)

![Sign-off corner：Setup / Hold 与 WCL / WC / BCH / BC 及 CWORST / RCWORST / CBEST / RCBEST 的组合](./images/signoff-corner-table.png)

## 为什么这么选

**Setup 选 SS + rcmax + 125℃**：慢工艺、互连寄生最大、高温下 cell 延迟最大，三者叠加最容易把建立时间打穿。

**Hold 选 FF + rcmin + −40℃**：快工艺、互连最短、低温下延迟最小，数据跑得最快，最容易冲过 capture 的保持窗口。

**功耗选 TT + 25℃**：PR 阶段做 leakage / dynamic 优化需要一个稳定的基准点，`tt_25` 是这套库的典型工作点。真正评估最差 leakage 要看 FF + 高温；项目里对比过 `tt_85`，leakage 大约是 `tt_25` 的 10 倍，见 [Power Optimization](./power-optimization.md)。

**12nm 和 28nm 的差别**：28nm placement 阶段只在 `ssg` 一个 corner 下设 OCV；12nm 是 OCV + AOCV（SBOCV），按逻辑深度给 derate，再叠加 CPPR、setup 0.15 / hold 0.05 的 uncertainty，以及按 `CPD` / `CPDLVT` / `CPDULVT` 三档 VT 分别设的 derate。这段能明显区分“只背过概念”和“真跑过 flow”，细节见 [Placement OCV Setting](./ocv-setting.md)。

## 关于“6 个 hold corner”

### 先纠正一个细节

[Hold Time Analysis](./hold-time-analysis.md) 里的原话是“先跑第一版 PT（**例如** 6 个 hold corner 都看一眼）”。这里的 6 是举例，不是项目写死的标准数字。面试时不要说成“我们一定跑 6 个”，否则被追问具体名字容易翻车。

### 这 6 个通常怎么拼

12nm 的 hold 看的是**快工艺 + 小 RC**。foundry 的 hold 表里 library PVT 一般是 `FFGNP/0.88V`，温度列 `−40 / 0 / 125℃`，RC 列 `rcmin / rcbest`。最常见的两种拼法：

**方案 A：一个工艺 × 三个温度 × 两个 RC（6 个）**

| # | 工艺 / 电压 | 温度 | RC |
|---|---|---|---|
| 1 | FF / 0.88V | −40℃ | rcmin |
| 2 | FF / 0.88V | 25℃ | rcmin |
| 3 | FF / 0.88V | 125℃ | rcmin |
| 4 | FF / 0.88V | −40℃ | rcbest |
| 5 | FF / 0.88V | 25℃ | rcbest |
| 6 | FF / 0.88V | 125℃ | rcbest |

**方案 B：两个工艺 × 三个温度 × 一个 RC（6 个）**

| # | 工艺 / 电压 | 温度 | RC |
|---|---|---|---|
| 1 | FF / 0.88V | −40℃ | rcmin |
| 2 | FF / 0.88V | 25℃ | rcmin |
| 3 | FF / 0.88V | 125℃ | rcmin |
| 4 | SS / 0.72V | −40℃ | rcmin |
| 5 | SS / 0.72V | 25℃ | rcmin |
| 6 | SS / 0.72V | 125℃ | rcmin |

方案 B 里的 SS 冷角主要防**温度反转**：低电压下低温不一定最快，有些路径反而更慢，不能只按“FF + 低温”一刀切。

PR 里固定的 hold view 是 `func_rcmin_ff_m40`，说明 RC 用的是 `rcmin` 这一套，所以更接近上面两个方案的 `rcmin` 分支。**具体是哪 6 个，要以 PT 脚本为准。**

### 30 秒确认实际名字

去工程目录找 `*.view`、`mmmc.tcl` 或 PT 的 signoff 脚本，搜关键字：

```tcl
create_analysis_view    # Innovus MMMC
create_scenario         # PT DMSA
```

6 个 view / scenario 的名字就在里面，连同 lib、RC corner、温度一起写着。抄下来，面试直接报全名，比说“6 个左右”有说服力得多。

### 面试不翻车的答法

> PR 阶段 hold 固定用 `func_rcmin_ff_m40` 一个 view；到 PT 第一版会展开一组 hold corner，覆盖 FF 和 SS 在 −40/0/125 三个温度、`rcmin` / `rcbest` 两个 RC 角的组合。跑完按 WNS 和违例 endpoint 分布挑 2～3 个进 PR 的 hold view，避免 view 太多导致过修。

这段话没有硬报具体名字，但把“有哪些维度、为什么这么选、怎么收敛”都讲到了，面试官真正想听的是这个。

## 面试官大概率追问的问题

### 1. 为什么 hold 要看多个 corner？

Hold 挂了就是功能挂掉，不像 setup 还能靠降频、降压救回来，所以只能靠多场景 signoff 提前覆盖。做法是先跑第一版 PT，找 WNS 最差且违例 endpoint 最多的那个作为代表，再加一个“按它修会多插很多 buffer”的特异 corner，一般 2～3 个就够，见 [Hold Time Analysis](./hold-time-analysis.md)。

### 2. 为什么 setup 是 125℃，hold 是 −40℃？

延迟随温度的变化方向不同：常规区间里温度越高越慢，所以 setup 看高温；温度越低越快，所以 hold 看低温。如果面试官提到先进节点的**温度反转**，补一句：低电压下低温也可能变慢，所以 signoff 表里冷角也要确认，不能只按“高温最慢”一刀切。

### 3. 为什么 hold 还要跑 125℃？

常规最差是 FF + 低温，但 clock path 和 data path 的温度特性不完全一致，加上温度反转，foundry 的 hold 表仍要求 −40 / 0 / 125 三个温度都看；最后用 PT 结果决定哪几个进 view，而不是凭经验只留低温。

### 4. Corner 太多怎么收敛？

先 PT 全跑，按“WNS 最差 + 违例面最广 + 修复行为差异大”挑代表 corner；再用 AOCV/POCV 替代固定 derate、CRPR 去掉 clock 公共路径的悲观量；PR 里只保留 2～3 个 hold view，防止过修。

### 5. PVT 和 corner 是一回事吗？

PVT 是工艺、电压、温度三个坐标轴，corner 是选定的一个点；而且 corner 不只 PVT，还包括 RC corner（`rcmax` / `rcmin`）、工作模式、aging。view 名里 `rcmax` 和 `ss` 并列，正好说明 RC 是独立维度。

### 6. leakage 为什么用 tt25，不用 ff/125？

PR 里的 `tt_25` 是**优化基准点**，不是最差 leakage 点。最差 leakage 要看 FF + 高温；项目里用 `tt_85` 对比过，leakage 约是 `tt_25` 的 10 倍。回答时把“优化 corner”和“signoff 最差 corner”分开说，见 [Power Optimization](./power-optimization.md)。

## 面试前检查清单

- [ ] 打开 PT 脚本 / MMMC view 文件，抄下那 6 个 hold corner 的全名；
- [ ] 确认 lib 名里的电压档（T12nm 常见 nominal 0.8V，FF 0.88V / SS 0.72V）；
- [ ] 能完整拆解 `func_rcmax_ss_125` 和 `func_rcmin_ff_m40` 的命名；
- [ ] 能说清 PR 只留 1 个 hold view、PT 展开一组、最后挑 2～3 个的理由；
- [ ] 能区分 PVT corner、RC corner、OCV derate 三件事；
- [ ] 想清楚自己实际负责哪部分，别把“看过文档”说成“我跑过”。

## 记忆口诀

**setup 慢大热，hold 快小冷，功耗 typical 25。**

- 慢大热：SS + rcmax + 高温；
- 快小冷：FF + rcmin + 低温；
- 功耗 typical 25：TT + 25℃ 做优化基准。

## 相关笔记

- [设计规模速览](./design-scale.md) —— 项目背景、CTS 阶段实际用的 setup / hold view
- [Hold Time Analysis](./hold-time-analysis.md) —— hold view 怎么选、为什么 2～3 个就够
- [Placement OCV Setting](./ocv-setting.md) —— 28nm `ssg` 与 12nm OCV + SBOCV 的差别
- [Power Optimization](./power-optimization.md) —— `tt25` / `tt85` 与 leakage 口径
- [Innovus 04 Placeopt](../../tcl/t12nm-flow/innovus-04-placeopt.md) —— `set_analysis_view` 实际写法
- [Innovus 06 CTS Opt](../../tcl/t12nm-flow/innovus-06-ctsopt.md) —— CTS 后的 setup / hold view 与 derate

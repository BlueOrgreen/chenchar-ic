---
title: QRC 是什么（寄生参数提取）
description: QRC（Cadence Quantus QRC Extraction）把版图的几何形状提取成 RC 网络并输出 SPEF；没有提取，STA 只能按 fanout 估算，signoff 不可信
date: 2026-11-28
---

# QRC 是什么

> QRC 是 Cadence 的寄生参数提取工具，做的事跟 StarRC 一样，能提取不同的 RC corner，输出对应的 SPEF。
>
> 为什么需要它？版图画完只是几何形状，需要 QRC 来告诉工具每条 net 的 RC。

## 第一句：工具是什么

QRC 全称 **Quantus QRC Extraction**，是 Cadence 的 RC 提取引擎。Innovus 里的 `extractRC` 用的就是它，也可以独立跑 Quantus。

StarRC 是 Synopsys 的同类工具，两家干的活完全对应，只是厂商不同。

**“把版图变成 RC 网络”具体做了什么：**

- 把每条 net 按几何切成一段段
- 算每段的**电阻 R**（线宽、长度、层、via 数量决定）
- 算每段对地的**电容 C**（和下层、侧壁、邻近图形有关）
- 算和邻居 net 之间的**耦合电容 Cc**（SI 分析靠它）
- 拼成一个 SPICE 风格的 RC 网络

**输出的 SPEF** 是标准格式（Standard Parasitic Exchange Format），PT、Tempus、RedHawk 都能读，所以提取工具和 STA 工具可以跨厂商搭配。

## 第二句：为什么需要它

几何形状本身不含电气信息。同样长度的一根线：

- 在 M1 和在 M5，电阻差很多
- 旁边有没有并行走线，耦合电容差很多
- 打几个 via，电阻差很多

这些只有提取之后才知道。

STA 算一条路径：

```text
path delay = Σ cell delay + Σ net delay
net delay  = f(R, C, slew)
```

没有 QRC，工具只能按 fanout、估算线长来猜 net delay，误差可能到几十 ps，**signoff 就不能信**。

除了 STA，IR drop / EM 工具也要读这份 RC，才能算电源网络上的压降和电流密度。

## 在流程里的位置

```text
routing → chip finish → QRC / StarRC 提取 → STA signoff → ECO
                              ↑                    │
                              └──── ECO 后重抽 ─────┘
```

注意那个回环：**ECO 改了线、加了 cell，就必须重新提取**，否则 STA 看的还是旧 RC。查违例时第一步就该确认 SPEF 是不是最新的。

## 输入输出

**输入**

- DEF / GDS + LEF
- QRC tech file（foundry 工艺栈，通常由 ITF 转成 Cadence 格式）
- layer map
- netlist

**输出**

- SPEF（含 coupling）
- 可选的 RC 报告，用来 debug 某条 net 为什么 delay 大

## 和 StarRC 的区别

| | StarRC | QRC / Quantus |
|---|---|---|
| 厂商 | Synopsys | Cadence |
| 常见搭配 | PrimeTime | Tempus / Innovus |
| 输入 tech | ITF → nxtgrd | ITF → QRC techfile |
| 输出 | SPEF | SPEF |

竞品关系，不是上下游。国内最常见的组合是 **StarRC 抽 + PT 签核**，Cadence 全家桶则用 QRC + Tempus。

## 几个容易混的点

- **QRC 不是 STA 工具**：只算 RC，不算 setup/hold
- **QRC 不是 IR 工具**：但 RedHawk / Voltus 会读它抽的 RC
- **corner 要对应**：rcmax / rcmin / cmax / cmin 各抽一份，STA 才能配 ss / ff corner
- **coupling 必须打开**：关了就没有 SI 数据
- **tech file 要和工艺版本匹配**：拿错版本，RC 全错

## 相关笔记

- [数字后端输入需要哪些文件](./pd-input-files.md) —— ITF / MAP 在提取里的作用
- [Chip Finish & StarRC 需要哪些文件](../../experience/t12nm/chipFinish.md)
- [LEF / lib / SDC 文件描述什么](./lef-file.md)

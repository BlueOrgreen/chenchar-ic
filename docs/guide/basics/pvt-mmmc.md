---
title: PVT 与 MMMC（Multi-Mode Multi-Corner）
description: PVT 是 STA 执行时的工艺、电压、温度条件；MMMC 把不同 PVT + RC corner 组合起来做 timing check；常见 corner：WCS、BCF、Typical、WCL
date: 2026-12-05
---

# PVT 与 MMMC（Multi-Mode Multi-Corner）

![PVT：Delay vs Process / Voltage / Temperature，以及 WCS / BCF / Typical / WCL 四种 corner](./images/pvt-process-voltage-temperature.png)

## 温度反转效应

**现象**

- 40nm 以上的工艺：温度越高，cell delay 越大；温度越低，cell delay 越小。
- 40nm 以下的工艺：温度越低，cell delay 反而越大。

**为什么**

- **40nm 及以上**：电流受迁移率（mobility）影响较大。温度越高 → 迁移率越小 → 电流越小 → cell delay 越大。
- **40nm 以下**：`(VDD − Vt)²` 这一项占主导。温度越高 → 阈值电压 Vt 越小 → overdrive 变大 → 电流越大 → cell delay 越小。

![温度反转效应：40nm 以上 mobility dominating，40nm 以下 Vt dominating](./images/pvt-temperature-inversion.png)

## MMMC

> MMMC：不同的 PVT + RC corner 组合，进行 timing check。

MMMC = Multi-Mode Multi-Corner，把不同的 mode / corner 组合起来分别做时序检查。

## 为什么要 MMMC

![Signoff 要求：Setup / Hold 对应的 Library PVT、RC Corner、Temp 与 OCV / Design Margin](./images/why-mmmc-signoff.png)

从 signoff 表可以看出，**不同的 timing check，用的条件不一样**：

- **Setup**：SSG 库，125C 和 -40C 两种温度；RC corner 取 Cworst / Rcworst；OCV 里叠加 SBOCV、clock jitter、setup margin（如 25ps）。
- **Hold**：除了 SSG，还要看 FF 库；温度同样覆盖 125C / -40C；RC corner 要 Cworst / Cbest / Rcworst / Rcbest；OCV 里是 hold margin（如 50ps）、flop hold constraint variation 等。

所以一次 timing signoff 不是只跑一个 corner，而是 **多组 library PVT + RC corner + 温度 + OCV/margin 的组合**。温度要同时看 125C 和 -40C，也正是前面温度反转效应的原因。MMMC 就是把这些组合组织成多个 view 分别检查、分别报告，避免用单一 corner 漏掉违例。

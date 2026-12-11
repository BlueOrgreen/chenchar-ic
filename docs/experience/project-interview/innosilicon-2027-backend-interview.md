---
title: 芯动科技 2027 届数字后端面经
description: 芯动科技 2027 届数字后端面试题记录：TCD、ESD Power Clamp、CTS cell 与 skew、模块尺寸与出 pin、12nm 尺寸限制、isolation 电源域、OCV margin、hold uncertainty、pre/post-color
date: 2026-12-04
---

# 芯动科技 2027 届数字后端面经

## 面试题

#### 1. 项目中 TCD Cell 的主要用途是什么？

> **TCD 是工艺校准用 dummy cell，分为 FEOL 的 OD/POLY 校准和 BEOL 的 VIA 校准，主要是给 foundry 做工艺监控和模型校准的，本身不实现功能。项目中按 PDK 要求以 physical cell 的方式摆放，摆放在 core 区域右下角，并盖上 routing blockage。**

**具体用途**

- **FEOL 校准（前端）**：针对 OD、Poly 等前端工艺参数（CD、fin/gate 相关尺寸）；给 foundry 提供可测量的结构，用来校准工艺模型、监控工艺窗口。所以有方向约束：FE 结构不能 90° 翻转，std cell 的 poly 方向必须一致。
- **BEOL 校准（后端）**：针对 VIA / 金属等后端参数（via 电阻、金属 CD、多 patterning / CMP 相关），帮助校准互连模型和工艺。
- **满足流片 / PDK 要求**：很多 12nm FinFET 项目里，TCD 是 foundry 要求必须放的（尤其 MPW / shuttle 或特定工艺校准要求）；它不参与功能、不参与时序，属于 physical-only 结构。

**项目里的落地方式**

- 用 `N12_DTCD_*` 这类 cell，`addInst ... -physical` 摆进去；
- 放在 core 区域右下角（通用做法也有放左下角或塞进 channel 的），不摆中间——因为它占 base layer / via 资源，放核心区会挡布线；
- 给 TCD 区域加 Routing Blockage（比如 M1–M10），防止信号/电源自动布线穿进去；
- FE 方向受限，poly 取向保持一致。

#### 2. 什么是 ESD Power Clamp Cell？添加的依据是什么？你的这个项目是按照什么标准来添加 ESD Power Clamp Cell 的？它的 PG Mesh 是如何画的？


#### 3. CTS 用了什么类型的 Cell？Clock Tree 长度是多少？clock skew 做到了多少？为什么要关注这 2 个方面？从 2 个方面谈谈你的看法？


#### 4. 模块的长宽尺寸有没有特殊规则？模块出 pin 位置和选择的 layer 可以随便改吗，为什么？

5. 12nm 工艺下，芯片尺寸能否直接取 800um × 800um？有什么尺寸限制？memory 摆放是否有特殊要求？

6. isolation cell 应该放在哪一侧的电源域？如果把 isolation cell 放在 power off domain，会有什么影响？

7. PT signoff 阶段用到哪种 ocv 模型？

8. 除 AOCV 文件带来的 margin 外，还有没有温度、电压相关的 margin，以及可靠性的 margin？

9. PT 中的 hold uncertainty 设置为多少？为什么 hold uncertainty 比 setup uncertainty 小？

10. 说说 pre-color 和 post-color？

## 写在最后

> 只会跑通 flow 是远远不够的，项目中的每一个参数、每一种 cell 选型、每一种 signoff 指标，都要能解释其设计依据、物理原理及潜在影响——不仅要知道怎么做，还要知道为什么这样做！

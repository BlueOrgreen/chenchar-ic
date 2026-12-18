---
title: 触发器是什么
description: 触发器（Flip-Flop）是时序逻辑，与门/或门/与非门是组合逻辑；内部是主从两级 latch——反相器、传输门、时钟反相器、复位门，scan FF 再多一个 MUX
date: 2026-12-17
---

# 触发器是什么

## 触发器和与门、或门、与非门的区别

**与门、或门、与非门是组合逻辑；触发器是时序逻辑。** 这两类不一样。

### 组合逻辑

与门、或门、与非门、或非门、异或门、MUX、加法器……

- 输出**只取决于当前输入**
- 没有时钟、没有记忆
- 输入一变，输出跟着变

```text
Y = A & B      // 与门
Y = ~(A & B)   // 与非门
Y = A | B      // 或门
```

### 时序逻辑

触发器（flip-flop）、锁存器（latch）、寄存器（register）……

- **有时钟、有记忆**
- 输出取决于“当前输入 + 之前存的状态”
- 触发器是**边沿触发**的：时钟沿到来才更新

```verilog
always @(posedge clk)
  q <= d;      // 一个 D 触发器
```

只有时钟上升沿到来，`q` 才采 `d`；平时 `q` 保持。

| | 组合逻辑 | 时序逻辑 |
|---|---|---|
| 例子 | AND / OR / NAND / XOR / MUX | DFF / Latch / Register |
| 时钟 | 不需要 | 需要（FF 边沿，Latch 电平） |
| 记忆 | 无 | 有 |
| 输出 | 只看当前输入 | 看输入 + 之前状态 |

## 触发器里有哪些门

触发器内部确实由门搭成，常见 D 触发器是**主从结构（master-slave）**：两级锁存器 + 时钟控制。

```text
D ──► [传输门] ──► 主 latch ──► [传输门] ──► 从 latch ──► Q
        ↑              ↑            ↑             ↑
       CLK           反馈         CLK           反馈
        │
      CLK 反相器（产生互补时钟）
```

**1. 反相器（INV）**

每个 latch 用 2 个反相器：

```text
输入反相器 + 输出反相器首尾相接，形成正反馈 → 存住状态
```

**2. 传输门（Transmission Gate）**

由 **一个 NMOS + 一个 PMOS** 并联组成，用 CLK / CLKb 控制通断：

- CLK 高时，输入传输门通
- CLK 低时，反馈传输门通，锁住数据

**3. 时钟反相器**

把 CLK 反相成 CLKb，给传输门两个管子用。

**4. 复位 / 置位门**

带异步复位的触发器（如 `DFFR`）会多：

- NAND / NOR 门
- 复位管，把节点强制拉 0 或 1

**5. 扫描 MUX（scan FF 才有）**

带 scan 的触发器（`SDFF`）在 D 前面多一个 **2:1 MUX**：

```text
D ──┐
    ├── MUX ──► 内部 D
SI ─┘
```

用 `SE`（scan enable）选择普通数据还是 scan 数据。

### 用 NAND 搭的版本

不用传输门，也可以全用 NAND 搭：

```text
一个 gated D latch = 4 个 NAND（2 个做输入门控，2 个交叉耦合做存储）
主从 DFF = 两个这样的 latch + 时钟反相
```

## 网表里为什么不展开

门级网表里触发器是**一颗 cell**：

```verilog
DFFRHQX1 q_reg (.D(d), .CK(clk), .Q(q));
```

不会展开成里面的 NAND、传输门。这些在库的版图 / 晶体管级里，后端工具只关心它的：

- 时序（setup / hold / clk-to-Q）
- 功耗
- 面积、引脚

## 一句话

> 触发器 = 主从两级 latch：每级是“反相器 + 传输门 / NAND 交叉耦合”存数据；外面再配时钟反相器、复位门；scan FF 再多一个 MUX。网表里它就是一颗 DFF cell。

## 相关笔记

- [建立时间与保持时间（Setup / Hold）](./timing-basics.md)
- [反相器（Inverter）](./inverter.md)
- [CMOS 管基础](./cmos-transistor.md)

---
title: 自动加 Antenna Diode（解析 Antenna Report）
description: 读 Innovus antenna 报告，解析违例 instance / pin，在原位 attachDiode 插二极管，再 refinePlace + ecoRoute 收尾
date: 2026-12-11
---

# 自动加 Antenna Diode

## 干什么

从 Innovus 的 antenna 检查报告里读出「哪个 instance 的哪个 pin 有天线违例」，在**不改变布局位置**的前提下自动挂上 antenna diode，最后合法化并重新绕线。

```text
antenna report → 解析 inst / pin → dbGet 拿坐标
→ attachDiode 原位插二极管 → refinePlace → ecoRoute
```

## 脚本（修正版）

```tcl
proc addDiode {antennaFile antennaCell} {

  unlogCommand dbGet
  if {[catch {open $antennaFile r} fileId]} {
    puts stderr "Cannot open $antennaFile: $fileId"
    logCommand dbGet
    return
  }

  foreach line [split [read $fileId] \n] {
    # 只匹配 "instName cellName pinName" 这种违例行
    if {![regexp {^\s+(\S+)\s+(\S+)\s+(\S+)} $line -> instName cellName pinName]} {
      continue
    }
    set instName [string trim $instName]
    set pinName  [string trim $pinName]

    # instance 名里有 [ ] . 时要转义成 \name 的形式
    set escapedInstName ""
    foreach hier [split $instName /] {
      if {[regexp {\[|\]|\.} $hier]} {
        set hier "\\$hier "
      }
      append escapedInstName "$hier/"
    }
    regsub {/$} $escapedInstName {} instName

    set instPtr [dbGet -p top.insts.name $instName]
    if {$instPtr eq "" || $instPtr eq "0x0"} {
      continue
    }

    set instLoc [lindex [dbGet $instPtr.pt] 0]

    attachDiode -diodeCell $antennaCell -pin $instName $pinName -loc $instLoc
  }

  close $fileId

  refinePlace -preserveRouting true
  ecoRoute
  logCommand dbGet
}
```

## 逐段讲

### 入口参数

```tcl
proc addDiode {antennaFile antennaCell}
```

- `antennaFile`：`verifyProcessAntenna` 输出的报告
- `antennaCell`：库里的天线二极管 cell 名

### 静默 dbGet

```tcl
unlogCommand dbGet
```

`dbGet` 调用量大，全打出来会淹没 log。最后 `logCommand dbGet` 恢复。

### 解析报告

```tcl
if {![regexp {^\s+(\S+)\s+(\S+)\s+(\S+)} $line -> instName cellName pinName]} {
  continue
}
```

报告里每个违例大概是：

```text
  u_core/u_alu/U1234  INVX2  A
```

三个字段分别是 **instance、cell、pin**。不匹配的行（表头、空行、汇总）直接跳过。

### 转义 instance 名（完整拆解）

```tcl
set instName [string trim $instName]
set pinName  [string trim $pinName]

set escapedInstName ""
foreach hier [split $instName /] {
  if {[regexp {\[|\]|\.} $hier]} {
    set hier "\\$hier "
  }
  append escapedInstName "$hier/"
}
regsub {/$} $escapedInstName {} instName
```

**为什么要转义**：Innovus 里带这些字符的层次名不能直接用。

| 字符 | 问题 |
|---|---|
| `[` `]` | Tcl 里是命令替换符号，Innovus 里是总线下标 |
| `.` | dbGet 里是属性分隔符（`top.insts.name`） |

比如 `u_core/u_dpu/reg[3]/U12`，直接拿去 `dbGet top.insts.name` 查不到，必须写成：

```text
u_core/u_dpu/\reg[3] /U12
```

规则是**反斜杠开头，名字后面跟一个空格**。

**逐行拆**：

```tcl
split $instName /
```

按 `/` 把层次名拆段：

```text
u_core/u_dpu/reg[3]/U12 → {u_core} {u_dpu} {reg[3]} {U12}
```

```tcl
regexp {\[|\]|\.} $hier
```

判断这一段是否含 `[`、`]`、`.`。花括号是必需的，否则 Tcl 会先把 `[` 当命令替换。

```tcl
set hier "\\$hier "
```

命中就改写为 `\reg[3] `，**末尾空格是名字的一部分**，用来结束转义标识符。

```tcl
append escapedInstName "$hier/"
```

每段后面补 `/`，包括被转义的那段：

```text
u_core/ + u_dpu/ + \reg[3] / + U12/ = u_core/u_dpu/\reg[3] /U12/
```

```tcl
regsub {/$} $escapedInstName {} instName
```

`regsub` 的第四个参数是**变量名**，结果写回 `instName`：

```text
u_core/u_dpu/\reg[3] /U12/ → u_core/u_dpu/\reg[3] /U12
```

**完整走一遍**：

```text
输入     u_core/u_dpu/reg[3]/U12
split    u_core | u_dpu | reg[3] | U12
转义     u_core | u_dpu | \reg[3]  | U12
拼回     u_core/u_dpu/\reg[3] /U12/
去尾 /   u_core/u_dpu/\reg[3] /U12
```

**注意**：

- 空格不能省，`\reg[3]/U12` 是错的
- 只转义需要的段，普通层次名原样保留
- 如果报告里本来就是转义形式，会被二次转义
- `string trimright $escapedInstName /` 也能去尾斜杠，效果一样

### 定位 instance

```tcl
set instPtr [dbGet -p top.insts.name $instName]
if {$instPtr eq "" || $instPtr eq "0x0"} {
  continue
}

set instLoc [lindex [dbGet $instPtr.pt] 0]
```

**按名字找指针**

```tcl
dbGet -p top.insts.name $instName
```

- `top.insts`：设计里所有 instance 的集合
- `.name`：取 name 属性
- `-p`：**pattern 匹配**，不是精确字符串比较

返回的是 instance 的**指针**（`0x...`），不是名字。后面要用它查坐标。

> 这也是前面必须转义的原因：`reg[3]` 在 pattern 里会被当成字符集，匹配成 `reg3`，所以得写成 `\reg[3] `。

**判空**

```tcl
if {$instPtr eq "" || $instPtr eq "0x0"} { continue }
```

- `eq` 是字符串比较，`==` 是数值比较
- `""`：没找到
- `"0x0"`：dbGet 返回的空指针

没找到就跳过这条报告，避免拿空指针去查坐标。

**取坐标**

```tcl
set instLoc [lindex [dbGet $instPtr.pt] 0]
```

`$instPtr.pt` 返回 instance 的 origin 坐标，但格式随版本可能是 `{x y}` 或 `{{x y}}`：

```text
{{10.5 20.0}} → lindex 0 = {10.5 20.0}   ✅
{10.5 20.0}   → lindex 0 = 10.5          ❌ 只剩 x
```

如果 `attachDiode` 报 location 格式错，先 `puts [dbGet $instPtr.pt]` 确认返回结构。

### 插二极管

```tcl
attachDiode -diodeCell $antennaCell -pin $instName $pinName -loc $instLoc
```

- `-diodeCell`：用哪个二极管 cell
- `-pin $instName $pinName`：挂在哪个 instance 的哪个 pin（两个参数）
- `-loc`：用原 instance 坐标，**位置不变**，不会打乱布局

`attachDiode` 只负责建 instance、接 net，不会合法化也不会绕线，所以脚本最后还要 `refinePlace` + `ecoRoute`。

**这一段整体**：

```text
报告里的名字 → dbGet -p → instance 指针 → 判空
→ dbGet .pt → 坐标 → attachDiode → 原位多一个二极管
```

### 收尾

```tcl
refinePlace -preserveRouting true
ecoRoute
```

- `-preserveRouting true`：只合法化新插的 diode，不动已有绕线
- `ecoRoute`：把 diode 接到原来的 net 上

## 细看两行判断

### `if {[catch {open $antennaFile r} fileId]}`

`catch` 的语法：

```tcl
catch script ?resultVarName?
```

它执行一段脚本并返回整数，第二参数是**变量名**，用来接收结果。

```tcl
catch {open $antennaFile r} fileId
```

- 成功：返回 `0`，`fileId` 收到文件通道名（如 `file3`）
- 失败：返回非 0（通常是 `1`），`fileId` 收到**错误信息**

Tcl 里 0 为假、非 0 为真，所以：

```tcl
if {[catch {open $antennaFile r} fileId]} {
  # 打开失败
} else {
  # 打开成功
}
```

**坑**：错误分支里 `fileId` 是错误信息字符串，不是通道。如果后面照常执行 `close $fileId`，会对字符串做 close，再报一次错。所以错误分支要 `return`。

### `if {![regexp {^\s+(\S+)\s+(\S+)\s+(\S+)} $line -> instName cellName pinName]}`

`regexp` 的语法：

```tcl
regexp ?-options? 正则 字符串 ?匹配变量? ?捕获变量...?
```

**正则拆解**：

```text
^\s+       行首 + 至少一个空白
(\S+)      第 1 个非空白串 → instName
\s+        空白分隔
(\S+)      第 2 个非空白串 → cellName
\s+        空白分隔
(\S+)      第 3 个非空白串 → pinName
```

**为什么用花括号 `{}`**：双引号里 Tcl 会先做反斜杠替换，`\s` 会被吃掉；花括号原样把 `\s` 交给正则引擎。

**`->` 是什么**：它只是“整行匹配结果”的变量名，不是语法关键字，叫 `match`、`whole` 都行。后面三个才是捕获组。

**返回值**：

- 匹配：返回 `1`，三个变量被赋值
- 不匹配：返回 `0`，变量不变

所以：

```tcl
if {![regexp ...]} {
  continue
}
```

意思是“**这一行不符合格式，跳过，读下一行**”。报告里的表头、空行、汇总行都会走这里。

## 相对原脚本改了两处

1. **`string trimlef` → `string trim`**
   原脚本里 `string trimlef` 不是合法子命令，跑到第一行违例就会报错。

2. **open 失败后加 `return`**
   原脚本 catch 之后只打印错误，仍会继续执行到 `close $fileId`，对错误信息做 close 会再报一次错。

另外把 `regexp` 改成了捕获组，少一次 `split`，逻辑更直接。

## 坑

- **报告格式强耦合**：正则按 `inst cell pin` 三列写，换了工具版本或用了别的报告格式，要回来改正则
- **instance 查不到**：层次名、转义、大小写不一致都会导致 `dbGet` 返回空，脚本里已经跳过
- **二极管 cell 要可用**：没在 LEF/lib 里，或被 `dont_use`，`attachDiode` 会失败
- **位置非法**：原位可能压到别的 cell，`refinePlace` 会推挤，跑完要看 max move
- **插完必须验证**：
  ```text
  verifyProcessAntenna → verify_drc → verifyConnectivity
  → 重抽 SPEF → 重跑 timing
  ```
- **二极管有代价**：cap、leakage、面积都增加，优先考虑跳层、缩短长线、插 buffer，diode 是兜底手段

## 相关笔记

- [Routing 做什么](../guide/basics/routing.md) —— antenna 是常见 routing DRC 之一
- [QRC 是什么](../guide/basics/qrc.md)
- [ECO：删除 Repeater](./eco-delete-repeater.md)

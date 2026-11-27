---
title: DRC 记录模板
description: 新建 DRC case 时复制的空白模板
date: 2026-10-25
---

# DRC 记录模板

> 复制本页内容新建 `drc-<阶段>-<关键词>.md`，再把文件名加入同目录 `_meta.json`。

```markdown
---
title: DRC Case：<一句话现象>
description: <阶段> · <规则类型> · <根因一句话>
date: YYYY-MM-DD
---

# DRC Case：<一句话现象>

> 工艺：T12nm  
> 阶段：  
> 工具 / 规则：  

## 现象

报错原文、图层、坐标、截图。

## 触发条件

什么操作之后出现；是否只在某个 corner / view / domain 下出现。

## 根因

工艺规则、工具设置、数据或流程顺序，具体到哪一条。

## 修复

实际执行的命令或操作，必要时贴 Tcl。

## 验证

修完后重跑了哪些检查，结果是否干净。

## 相关笔记
```

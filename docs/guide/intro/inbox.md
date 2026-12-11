---
title: 图片暂存（待整理）
description: 暂时存放待整理的图片，后续拆分到 Placement / CTS / Routing / 时序 / 工艺等对应页面
date: 2026-11-30
---

# 图片暂存（待整理）

这里放还没归类的图片。整理时把图片挪到对应主题页，再从这页删掉。

图片统一放在 `docs/guide/intro/images/` 下，用相对路径引用。

## 待整理

![项目背景](./images/project-background.png)

![开发板接口信息](./images/dev-board.png)

![规格参数](./images/spec-sheet.png)

![典型问题（后端实现）](./images/interview-questions-pd.png)

### 图5

有个基础版的 flow，然后我跑 flow 过程中遇到 timing 问题了，我细分 group path、设置 region，还有设置 high effort flow、early clock flow，这一系列手段都是我自己加的；
包括我后面看到一些 drc，自己通过设 padding，写一些脚本自动化的去解决

修 timing 主要还是通过 DMSA 工具来修，同时还可以举个例子，工具修不掉的，你自己怎么修的

![典型问题（项目）](./images/interview-questions-project.png)

### 图6

如图区域出现 drc 问题，造成原因是在memory内部出pin导致跟memory内部出现spacing drc问题，解决方式是将除 M4 外设置 Routing Blockage。

修复drc方法: 挪cell、添加routing blockage、脚本批量修

![DRC：除 M4 外设置 Routing Blockage](./images/drc-route-blockage-except-m4.png)

![脚本案例（新增）](./images/rblk-memory-sigpin-script.png)

![群知识库目录](./images/group-knowledge-base-catalog.png)

时序库 lib 有哪些信息

![时序库 lib 有哪些信息](./images/timing-lib-info.png)

## 钉钉资料

innovus流程总结: https://alidocs.dingtalk.com/i/nodes/NkPaj7GAXdpWOPobKnYaVqwgylnomz9B?utm_scene=team_space&rnd=0.10050394852533939

![钉钉课程与图文教程](./images/dingtalk-course-catalog.png)
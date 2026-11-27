---
title: ECO 问答：从 PT 变更到 Innovus 落地
description: ECO 概念、阶段、改动内容，PT 与 Innovus 的命令对照，以及一轮 ECO 的完整闭环
date: 2026-10-29
---

# ECO 问答：从 PT 变更到 Innovus 落地

> 工艺：T12nm  
> 阶段：Post-Route → Signoff  
> 工具：PrimeTime / Innovus / StarRC

## 一、ECO 是什么

ECO 是在 starrc 后 ，PT发现 timing/drc问题，calibre发现drc/lvs问题，然后回到 PR 工具中做 ECO 修改，在重新抽取rc然后到 PT/Calibre 中验证，直到 STA、DRC、LVS全部 clean

完整闭环：

```text
StarRC 抽 SPEF → PT 发现问题 → 回 Innovus 改 → 重抽 SPEF → 再验
```

反复几轮，直到 STA、DRC、LVS 全 clean。

## 二、在什么阶段做

| 阶段 | 典型内容 | 代价 |
|---|---|---|
| 综合后 / PR 前 | 功能 ECO，改网表逻辑 | 最便宜 |
| Post-Place / Post-CTS | 换 cell、插 buffer、调 clock tree | 便宜 |
| **Post-Route → Signoff（主战场）** | 按 signoff 真实结果修 setup / hold / DRC | 中等，空间被布线吃掉 |
| Signoff 后 / 流片前 | metal-only ECO，只改金属和 via | 贵，但不重做 base layer |
| 流片后 | 改版，可能动 base layer | 极贵 |

## 三、ECO 改什么

- **网表**：换驱动 / 换 VT、插 buffer（修 hold、max_transition、max_fanout、长线）、删多余 buffer、tie cell
- **连接**：功能 ECO 才动（新增逻辑、改拓扑）
- **物理**：新 cell 放哪、局部重新绕线、补 via、修局部 DRC、clock tree bypass

不动：floorplan、macro 位置、PG 主干、已完成的绝大部分布线。

## 四、一轮 ECO 的完整动作

```text
PT:      fix_eco_timing / fix_eco_drc  →  write_changes  →  change_*.tcl
Innovus: source  →  ecoPlace  →  refinePlace  →  ecoRoute  →  verify
StarRC:  重抽 SPEF
PT:      再跑一遍，看 WNS / TNS / NVE 和各场景违例
```

## 五、PT 侧：怎么改

### 1. 自动：fix_eco_timing

| 参数 | 作用 |
|---|---|
| `-type setup \| hold` | 修 setup / hold |
| `-method size_cell` | 只换 cell（驱动、VT） |
| `-method insert_buffer` | 只插 buffer |
| `-method {size_cell insert_buffer}` | 两种手段都允许 |
| `-buffer_list {…}` | 限定可插入的 buffer 白名单 |
| `-current_library` | 只允许用当前库的 cell |
| `-setup_margin` / `-hold_margin` | 多修一点留余量，如 0.03 |
| `-path_group` / `-slack_lesser_than` | 限定只修某些 path |
| `-verbose` | 打印变更和未修复原因 |

`fix_eco_drc` 同理，用来修 max_transition / max_cap / max_fanout。

### 2. 手动：直接指定

```tcl
size_cell u_core/u_alu/add_32 BUFFD8BWP16P90CPDLVT      # 换驱动
size_cell u_core/u_alu/add_32 BUFFD4BWP16P90CPDLVT      # 换 VT
insert_buffer u_core/n123 BUFFD4BWP16P90CPDLVT          # 插 buffer
remove_buffer u_core/FE_PHC203791                       # 删过修 buffer
```

### 3. 控制“工具能用什么 cell”

```tcl
set_dont_use [get_lib_cells */DEL*]
set_dont_use [get_lib_cells */TIEH*]
set_dont_use [get_lib_cells */CK*]
```

比命令本身更影响结果：**候选池决定了它往 VT 走还是往驱动走**。

### 4. 导出

```tcl
write_changes -reset
fix_eco_timing -type setup -method size_cell -current_library -verbose
write_changes -format icc2tcl -output change_setup.tcl

write_changes -reset
fix_eco_timing -type hold -buffer_list {BUFFD1BWP40P140 BUFFD4BWP40P140} \
               -method insert_buffer -verbose -setup_margin 0.03
write_changes -format icc2tcl -output change_hold.tcl
```

**一类变更一个文件**，到 Innovus 按 `trans → setup → hold` 分步导入，出问题好回滚。

## 六、Innovus 侧：怎么落地

### 命令对照

| PT | Innovus |
|---|---|
| `size_cell` | `ecoChangeCell` |
| `insert_buffer` | `ecoAddRepeater` |
| `remove_buffer` | `ecoDeleteRepeater` |
| 自动修 | `optDesign -postRoute -setup / -hold`（口径比 PT 粗） |

### hold 插 buffer 的完整序列

```tcl
source change_hold.tcl     # PT 生成的 change 脚本

ecoPlace                   # 给新增 cell 挑合法位置
refinePlace                # legalize，微移重叠 / 越界的 cell
checkPlace                 # 确认没有 legalize 失败的

ecoRoute                   # 只 reroute ECO 相关 net
verify_drc
verifyConnectivity
```

手工插一颗（位置自己给）：

```tcl
ecoAddRepeater -net u_core/n123 -cell BUFFD4BWP16P90CPDLVT -location {120.5 88.2}
```

change 文件如果不被识别：PT 侧改 `-format def`，Innovus 用 `ecoDefIn change.def`。

## 七、常见问答

**Q：PT 里换 cell 是真的改了吗？**
只是改了 PT 内存里的时序图（虚拟网表），用来迭代算时序。落到版图必须靠 change 脚本回 Innovus。

**Q：PT 跑完 fix_eco_timing 能看出时序收敛吗？**
只能看**预估**。寄生还是旧的、没有物理位置、不管密度和 DRC、多场景会互相打架。真收敛要落地后重抽 SPEF 再验。

**Q：换大驱动和换低阈值都是 size_cell 吗？**
是，都是 `size_cell`。但物理后果不同：

| | 换低阈值 | 换大驱动 |
|---|---|---|
| 宽度 / pin | 不变 | 可能变 |
| 要重新放置 | 一般不用 | 常需要 |
| 要重新绕线 | 一般不用 | 需要 |
| 代价 | 漏电上升 | 面积、电容、动态功耗上升 |

**Q：插了 hold buffer，还要 ecoPlace / ecoRoute 吗？**
要。新 cell 没有坐标、net 没有走线，两步都省不掉。PT 的 change 脚本里 `insert_buffer` 不带位置。

**Q：ECO 里只看到 refinePlace，没有 ecoPlace，正常吗？**
正常。若这轮全是 `size_cell`、没有新增 instance，就不用 ecoPlace；另外 `setEcoMode -refinePlace true` 会让工具自动合法化。用 `checkPlace` 确认没有 unplaced / illegal 即可。

## 八、常见坑

1. **refinePlace 的 max move 超过 150**：cell 被挪太远，net length 全变，ECO 赚的 timing 全亏回去。
2. **忘了重抽 SPEF**：拿旧寄生跑新网表，数字好看但没意义。
3. **hold 过修**：PHC 插太多，用 `ecoDeleteRepeater` 清理，并检查 CRPR。
4. **只 source 不放置不绕线**：等于只改了网表，版图还是旧的。
5. **导入顺序**：setup 先、hold 后，hold 按 setup 定稿后的状态修。
6. **clock net 要走 NDR**：ECO 后确认 clock 新走线仍满足 shielding / 2w2s 要求。

## 附：找 ECO 脚本

```bash
grep -rn "fix_eco_timing\|write_changes" --include='*.tcl' .
grep -rl "ecoPlace\|refinePlace\|ecoRoute" --include='*.tcl' .
```

## 相关笔记

- [ECO 基础记录](./eco-01.md)
- [PT DMSA Hold ECO 脚本](../../../tcl/pt-dmsa-hold-eco.md)
- [Timing ECO 盯住 refinePlace 的 Max Move](../timing-eco-refineplace.md)
- [Case：Hold Buffer 过多（CRPR=0）](../hold-phc-too-many-crpr.md)
- [Case：Clock Tree ECO 做短 Launch Path](../cts-eco-shorten-launch.md)
- [Hold Time Analysis](../hold-time-analysis.md)
- [ecoDeleteRepeater](../../../tcl/eco-delete-repeater.md)

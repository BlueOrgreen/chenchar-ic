
## ECO

#### ECO 是什么?

ECO 是在 starrc 后 ，PT发现 timing/drc问题，calibre发现drc/lvs问题，然后回到 PR 工具中做 ECO 修改，在重新抽取rc然后到 PT/Calibre 中验证，直到 STA、DRC、LVS全部 clean

#### ECO 做什么？

1. 换 cell

2. 插 buffer: 修hold、修max_transition、修max_fanout、修长线

3. 


#### ECO 修hold 插 buffer 过程

```tcl
source change_hold.tcl   # PT 生成的 change 脚本
ecoPlace                 # 把 ECO 引入的那些 cell 摆到 row 上的合法位置，并尽量不动其他 cell
refinePlace         # legalize，把重叠/越界的 cell 微移
checkPlace          # 确认没有 legalize 失败的
ecoRoute            # ECO 增量绕线，只对 ECO 相关 net 重新布线，保留已完成的布线
verify_drc
verifyConnectivity
```


## pt 中修复的手段

**1. 自动的 fix_eco_timing**

先修 setup: **fix_eco_timing -type setup**

再修 drc: **fix_eco_drc**

再修 hold: **fix_eco_timing -type hold**


**2. 手动 size_cell、insert_buffer**

```tcl
# 换驱动 / 换 VT -> size_cell
size_cell u_core/u_alu/add_32 BUFFD8BWP16P90CPDLVT

# 在 net 上插入 buffer
insert_buffer u_core/n123 BUFFD4BWP16P90CPDLVT

# 删掉多余/过修的 buffer
remove_buffer u_core/FE_PHC203791
```


**3.最后都用 write_changes 导出成 change 脚本, 到innovus中source然后 ecoPlace、refinePlace、ecoRoute**


## ecoPlace 和 refinePlace

eco 里没有增加 cell而是全是 size_cell 则不需要 ecoPlace，只需要 refinePlace


**pt和innovus中eco脚本的对应关系**

PT = Innovus

size_cell = ecoChangeCell

insert_buffer = ecoAddRepeater

remove_buffer = ecoDeleteRepeater


## ECO 和 DMSA 

DMSA 是 PT 里在 多个 corner 下做 signoff 和 eco的
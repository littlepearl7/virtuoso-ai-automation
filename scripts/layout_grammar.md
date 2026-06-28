# SMIC 180nm CMOS 反相器 GDS 布局语法

> 本文档使用类似 EBNF 的语法形式化描述 `inv` 单元的 GDS 生成规则。
> 输出: `inv_v8.gds` ｜导入: `strmin -library tst -strmFile inv_v8.gds -topCell inv -view layout`

## 1. 层（Layer Terminals）

```
AA      = layer(10)   ; 有源区
GT      = layer(30)   ; 多晶硅栅
NW      = layer(14)   ; N-well
SN      = layer(40)   ; N+ 注入
SP      = layer(43)   ; P+ 注入
CT      = layer(50)   ; 接触孔
M1      = layer(61)   ; 金属 1
BORDER  = layer(127)  ; 单元边框
```

## 2. 单元顶层结构（Cell Production）

```
inv ::= nmos pmos nwell p_taps n_taps m1_routing border gt_dummy_fill
```

## 3. 器件定义（Device Productions）

### NMOS
```
nmos ::= aa(S) sn(S) gt(S) n_src_ct{2} n_drn_ct{2} n_gate_ct{1}

aa(S) ::= rect(AA)  ; 有源区，宽度为 Wn，高度为沟道长度 L
sn(S) ::= rect(SN)  ; N+ 注入，包围 AA 各侧外扩最小包围量
gt(S) ::= rect(GT)  ; 多晶硅栅，横跨 AA，两端超出最小余量
```

### PMOS
```
pmos ::= aa(P) sp(P) gt(P) p_src_ct{3} p_drn_ct{3} p_gate_ct{1}

aa(P) ::= rect(AA)  ; 有源区，宽度为 Wp（≈ 2×Wn），高度为 L
sp(P) ::= rect(SP)  ; P+ 注入，包围 AA 各侧外扩最小包围量
gt(P) ::= rect(GT)  ; 多晶硅栅，横跨 AA，与 NMOS 栅对齐
```

### 接触孔细则
```
n_src_ct{n} ::= ct_instance{n}  ; NMOS 源极 CT，等间距排列
n_drn_ct{n} ::= ct_instance{n}  ; NMOS 漏极 CT，等间距排列
n_gate_ct   ::= ct_instance    ; NMOS 栅极 CT，从有源区外引出

p_src_ct{n} ::= ct_instance{n}  ; PMOS 源极 CT，等间距排列（n=3）
p_drn_ct{n} ::= ct_instance{n}  ; PMOS 漏极 CT，对称于源极
p_gate_ct   ::= ct_instance    ; PMOS 栅极 CT，从有源区外引出

ct_instance ::= rect(CT)  ; 接触孔，固定尺寸（最小或略大于最小规则）
ct_instance{n} ::= ct_instance { ct_instance }  ; n 次重复
```

## 4. 隔离与连接结构

```
nwell ::= rect(NW)  ; N-well，覆盖 PMOS 及其 taps

p_taps  ::= p_tap{2}  ; P+ 衬底接触，对称放置于 NMOS 两侧
p_tap   ::= rect(AA) rect(SP) rect(CT) rect(M1)  ; tap 堆叠

n_taps  ::= n_tap{2}  ; N+ 衬底接触，对称放置于 PMOS 两侧
n_tap   ::= rect(AA) rect(SN) rect(CT) rect(M1)  ; tap 堆叠
```

## 5. 金属 1 布线（M1 Routing）

```
m1_routing ::= gnd_rail vdd_rail nmos_source_m1 pmos_source_m1
               output_m1 input_m1 tap_m1_ext

gnd_rail     ::= rect(M1)  ; 底部水平 rail，贯穿单元宽度
vdd_rail     ::= rect(M1)  ; 顶部水平 rail，贯穿单元宽度

nmos_source_m1 ::= rect(M1)  ; 覆盖 NMOS 源极 CT 并连接至 GND rail
pmos_source_m1 ::= rect(M1)  ; 覆盖 PMOS 源极 CT 并连接至 VDD rail

output_m1 ::= rect(M1) rect(M1) rect(M1)
            ; 连接 NMOS 漏极 CT → 中间竖线 → PMOS 漏极 CT

input_m1  ::= rect(M1) rect(M1) rect(M1) rect(M1)
            ; 左侧引入 → 竖直主干 → 分支至 NMOS 栅极 CT、PMOS 栅极 CT

tap_m1_ext ::= rect(M1) rect(M1)  ; tap 覆盖及引出至对应 rail
```

## 6. 辅助结构

```
border        ::= rect(BORDER)  ; 单元边界框

gt_dummy_fill ::= gt_fill_row{2}  ; 两行虚拟 GT，上下各一行
gt_fill_row   ::= rect(GT) { rect(GT) }  ; 等距重复悬浮 GT 条
```

## 7. 原语（Primitives）

```
rect(layer)  ::= 在指定 layer 上生成一个矩形多边形
               ; 坐标和尺寸由设计规则、器件参数和拓扑约束共同决定
```

## 8. 约束（Constraints）

布局中所有尺寸与间距必须满足：

```
constraints ::=
    ct_min_size                     ; CT 边长 ≥ 工艺最小值
    ct_min_spacing                  ; CT 间距 ≥ 工艺最小值
    ct_to_gate_spacing              ; CT 与 GT 间距 ≥ 最小值
    gate_extension_over_aa          ; GT 超出 AA 两侧 ≥ 最小值
    nwell_to_active_spacing         ; NW 与内部有源区间距 ≥ 最小值
    implant_enclosure               ; SN/SP 包围 AA 各侧 ≥ 最小值
    metal_min_width_spacing         ; M1 线宽与间距 ≥ 最小值
    well_tap_to_device_spacing      ; Tap 与器件间距 ≥ 最小值
    contact_to_gate_channel         ; 栅极 CT 需位于有源区外
    poly_density_uniformity         ; 虚拟填充满足多晶硅密度要求
```

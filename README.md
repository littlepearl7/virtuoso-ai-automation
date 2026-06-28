# virtuoso-ai-automation — AI 辅助设计工作流

> **核心定位：AI 辅助电路调参，版图绘制为实验性辅助功能。**

---

## 🎯 主要用途：电路参数调优

AI agent 通过 virtuoso-bridge-lite 桥接工具直接操控 Virtuoso，可自动完成：

- 遍历原理图中的器件实例
- 批量修改 MOS 管的沟道宽度（W）和长度（L）
- 根据仿真或设计规格迭代调整参数

这是**当前可行性最高、效率提升最明显**的应用场景。

此外，Agent 连接 Virtuoso 后不仅用来辅助设计，还可以协助检查自己难以发现的问题（连接性错误、参数异常、DRC 盲区等）。但**所有检查结果仍需人工核实**，且提问方向需要自己把握——Agent 不会主动替你排查，prompt 方向决定了检查质量。

### 调参原则

AI agent 自动调参时应遵循以下优先级：

1. **DC 优先** — 先保证直流工作点正确：`Vgs`、`Vds`、`Vth`、`Ids` 落在合理区间，所有管子工作在饱和区
2. **AC 次之** — 直流点稳定后，再优化增益、带宽、相位裕度等交流指标
3. **PVT 兜底** — 最后过一遍工艺角仿真，确保设计有余量

盲目追求 AC 指标而忽略 DC 偏置，调出来的参数实际无法工作。

### 脚本格式模板

```skill
;; ==================== 通用参数修改模板 ====================
cv = geGetEditCellView()                    ;; 当前编辑的 schematic
;; 或按库路径打开：
;; cv = dbOpenCellViewByType("libName" "cellName" "schematic" "schematic" "r")

foreach(inst cv~>instances
  when(inst~>cellName == "nmos_name"        ;; 按器件名匹配
    inst~>w = <value>u
    inst~>l = <value>u
    ;; inst~>m = 2                          ;; 并联倍数
    ;; inst~>finger = 4                     ;; 叉指数
  )
  when(inst~>cellName == "pmos_name"
    inst~>w = <value>u
    inst~>l = <value>u
  )
)
```

参数值带 `u` / `n` / `p` 单位后缀，Virtuoso 自动解析。避免用裸浮点数（如写 `0.35u` 而非 `0.35`），以防单位歧义。

## 🧪 辅助功能：版图绘制与 DRC 修复

AI agent 也可辅助生成版图脚本和修复 DRC 违例，但**目前能力有限，需要较多人工介入**：

- 可自动生成 SKILL 或 Python GDS 脚本绘制基础版图
- 可读取 DRC summary 并生成修复脚本
- 但对于复杂版图，agent 的理解和生成能力不足
- 建议将 agent 作为辅助工具，关键判断仍需人工核查

## 📁 项目结构

```
├── README.md                          # 本文件
├── SKILL.md                           # 完整工作流技术参考
├── references/
│   ├── smic180_drc_guide.md           # SMIC 180nm DRC 规则速查
│   └── vm_setup.md                    # VMware 网络配置指南
└── scripts/
    └── layout_grammar.md              # 反相器版图布局 EBNF 语法文档
```

## 📖 配套教程

实操教程见：[Agent辅助版图设计与调参.md]

## ⚠️ 注意事项

- **调参为主，版图为辅** —— 不要对 agent 的版图能力期望过高
- 所有 agent 生成的结果都需要人工核查
- 本工作流基于 SMIC 180nm 工艺库，其他工艺需相应调整

---
name: cadence-virtuoso-smic180
description: Cadence Virtuoso SMIC 180nm CMOS 设计工作流。VMware NAT + 端口转发的 VM 网络配置、virtuoso-bridge-lite Python-to-SKILL 桥接安装、原理图参数调优、CMOS 反相器版图、Calibre DRC 执行与迭代违例修复。适用于模拟与混合信号设计，涵盖 PDK 配置、版图绘制、DRC 调试和 Python 自动化。
agent_created: true
---

# Cadence Virtuoso SMIC 180nm AI 辅助设计工作流

> **核心定位：AI 辅助电路调参，版图绘制为辅助功能。**
>
> Agent 自动调参已具备较好实用性；版图自动生成和 DRC 修复仍有明显局限，需要较多人工介入。

完整的工作流，涵盖从环境搭建到 DRC 干净的版图，基于 SMIC 180nm CMOS 工艺，使用 Cadence Virtuoso IC617。

## 整体数据流

```
宿主机 (Windows)                虚拟机 (RHEL 6.7)
┌──────────────────┐           ┌──────────────────────┐
│ AI Agent 客户端   │   SSH     │ Virtuoso IC617        │
│ (WorkBuddy 等)    │ ────────→ │  ↑                   │
│     ↓             │  2222→22  │  └── SKILL 解释器     │
│  Python 脚本      │           │       ↑              │
│  (virtuoso-bridge │           │  virtuoso-bridge     │
│   -lite 客户端)   │           │  (daemon, .il 文件)   │
└──────────────────┘           └──────────────────────┘
```

AI agent 在宿主机上运行。通过 SSH 连接虚拟机，利用 virtuoso-bridge-lite 在 Virtuoso 内部启动后台进程，使 Python 脚本可以远程调用 SKILL 命令，实现对 Virtuoso 的自动化操控。

## 前置条件与环境

- **宿主机**：Windows，Python 3.13+，安装 AI agent 客户端（如 WorkBuddy）
- **虚拟机**：RHEL 6.7，装有 Cadence IC617、MMSIM15、ASSURA4、Calibre 2015
- **PDK**：SMIC 180nm `smic18mmrf` 库（OA 格式）
- **网络**：SSH 密钥或空密码访问已配置

## 工作流概览

### 阶段 1：工具安装

#### 1.1 AI Agent 客户端

在宿主机上安装 AI agent 客户端（推荐 [WorkBuddy](https://www.codebuddy.cn/work/#download-section)）。安装后登录，建议更换为性能较好的模型（如 Deepseek-V4-Pro），默认模型在专业任务上表现一般。

#### 1.2 安装 virtuoso-bridge-lite

virtuoso-bridge-lite 是 Python 与 Cadence SKILL 通信的 RPC 桥接器。它在 Virtuoso 的 CIW 中启动一个后台守护进程，监听来自 Python 端的 SKILL 命令请求。

```bash
# 在项目 Python 虚拟环境中
git clone https://github.com/Arcadia-1/virtuoso-bridge-lite.git
pip install -e ./virtuoso-bridge-lite
```

配置 `~/.virtuoso-bridge/.env`：
```
VB_REMOTE_HOST=virt-vm
VB_REMOTE_USER=IC
```

或者让 AI agent 自动完成安装。agent 会自动检测 Python 环境并执行安装流程。

### 阶段 2：虚拟机网络设置

采用 **NAT 模式 + 端口转发**，而非桥接模式。NAT 让虚拟机和宿主机组成独立子网，不受机房网络变化影响。

#### 2.1 VMware NAT 配置

| 步骤 | 操作 |
|------|------|
| 1 | VMware → 编辑 → 虚拟网络编辑器 → VMnet8 → NAT 模式 |
| 2 | NAT 设置 → 添加端口转发：宿主机 2222 → 192.168.0.200:22 |
| 3 | 子网 IP 设为 `192.168.0.0`，子网掩码 `255.255.255.0` |

端口转发的目标 IP 必须与 guest 当前 IP 一致。若 guest 使用 DHCP，先在 guest 用 `ip -4 addr show dev <接口名>` 查看租约，再核对转发规则。DHCP 地址变化后，更新转发目标或设置 DHCP 保留地址。Bridge 若直连 guest IP，则它的 `VB_REMOTE_HOST` 也必须设为当前可达地址。直连 SSH 与 NAT 端口转发是两条不同路径，不要把旧的转发 IP 当作 guest 当前 IP。

#### 2.2 Guest 网卡和 DHCP 地址

先用 `ip addr` 确认实际接口名。新版 RHEL/CentOS 常见名称为 `ens33`，旧系统可能为 `eth0`。接口存在但处于 `DOWN` 时，在 guest root 终端执行：

```bash
ip link set ens33 up
dhclient -v ens33
ip -4 addr show dev ens33
ip route
```

将示例中的 `ens33` 替换为实际接口名。`ip link set ... up` 成功时通常不打印内容。DHCP 成功后，应能看到接口的 IPv4 地址和到 VMnet8 网段的路由。若仍无地址，检查 VMware 虚拟网卡是否已连接，以及 VMnet8 DHCP 是否运行。

若要让接口在 guest 启动时自动启用，可在 `/etc/sysconfig/network-scripts/ifcfg-ens33` 中确认：

```
DEVICE=ens33
ONBOOT=yes
BOOTPROTO=dhcp
```

文件名和 `DEVICE` 都必须使用 guest 的实际接口名。不同发行版可能通过 NetworkManager 管理连接，应按该系统实际使用的网络管理器设置开机连接。

#### 2.3 虚拟机静态 IP（可选）

如需静态地址，先确认地址属于 VMnet8 子网、避开 DHCP 地址池，并使 guest 地址、NAT 转发目标和 bridge 直连地址一致。编辑与实际接口对应的配置文件，例如 `/etc/sysconfig/network-scripts/ifcfg-ens33`：

```
DEVICE=ens33
ONBOOT=yes
BOOTPROTO=static
IPADDR=192.168.0.200
NETMASK=255.255.255.0
GATEWAY=192.168.0.2
```

示例中的地址仅适用于其对应的 `192.168.0.0/24` 子网。将其用于其他 VMnet8 子网前，需替换 IP 和网关。关键字是 `NETMASK`，不要误写为 `NEWMASK`。

```bash
# 如果你是 IC 用户（非 root），用 sudo
sudo vi /etc/sysconfig/network-scripts/ifcfg-ens33
```

#### 2.4 宿主机 SSH 配置

`~/.ssh/config`：
```
Host virt-vm
    HostName 127.0.0.1
    Port 2222
    User IC
```

测试连接：`ssh virt-vm "echo connected"`

#### 2.5 空密码 SSH（机房环境适用）

若虚拟机没有设置密码，需开启空密码登录：

```bash
sudo sed -i 's/#PermitEmptyPasswords no/PermitEmptyPasswords yes/' /etc/ssh/sshd_config
sudo service sshd restart
```

> ⚠️ 个人电脑建议改用 SSH 密钥认证，更安全。

### 阶段 3：连接 Virtuoso 与桥接

#### 3.1 启动 Virtuoso

在虚拟机中启动 Virtuoso IC617（需要图形界面）。

#### 3.2 加载 Bridge 守护进程

在 CIW 中手动执行 bridge 当前版本提供的 setup 文件路径。常见路径如下，实际路径以 `virtuoso-bridge status` 的提示为准：

```skill
load("/tmp/virtuoso_bridge_IC/virtuoso_bridge/virtuoso_setup.il")
```

这一步必须手动完成，因为 Virtuoso 需要用户通过 GUI 启动，bridge 的加载是其初始化步骤。

#### 3.3 确认连接

依次检查 SSH、bridge tunnel 和 CIW daemon。`virtuoso-bridge status` 应显示 tunnel running、daemon OK。最后运行只读请求 `virtuoso-bridge eval '1 + 1'`，确认返回 `2` 且无 errors/warnings。

#### 3.4 连接故障诊断

按链路顺序检查，不要仅凭一个错误提示推断根因。

1. **Guest 网卡和 IP** — 在 guest 执行 `ip link show ens33`、`ip -4 addr show dev ens33`、`ip route`。若接口为 DOWN，先启用接口并运行 DHCP，参见 2.2。确认拿到 VMnet8 子网内地址且路由正确。
2. **Guest SSH 服务** — 执行 `systemctl status sshd` 和 `ss -lntp | grep ':22'`。旧发行版没有 `ss` 时可用 `netstat -lntp | grep ':22'`。确认 sshd 正在运行并监听 22 端口。
3. **宿主机到 Guest SSH** — 从宿主机直接连 guest 当前 IP，确认 SSH 可用后再启动 bridge。Windows 示例：

   ```powershell
   ssh -b <宿主机VMnet8接口IP> -o ConnectTimeout=5 IC@<guest-IP> "hostname; command -v python"
   ```

   若使用 NAT 转发，则测试 `ssh -p 2222 IC@127.0.0.1 "hostname"`，并确认 VMware 转发目标 IP 等于 guest 当前 IP。

4. **Bridge tunnel** — 运行 `virtuoso-bridge status` 和 `virtuoso-bridge start`。若 SSH 不通或 guest 尚无 IP，先修复网络。提示 `No Python interpreter found` 时，先验证 SSH 和 guest 中的 `command -v python`，不要直接判断为 Python 未安装。
5. **CIW daemon** — 若 tunnel running 但 daemon 显示 NO RESPONSE，在 Virtuoso CIW 加载 status 输出的 setup 文件路径。CIW 尚未加载 setup 时，SSH tunnel 可以正常运行，但 SKILL 请求无法响应。
6. **端到端验证** — daemon OK 后运行 `virtuoso-bridge eval '1 + 1'`，预期输出为 `2`。

若 Bash 显示 `>` 续行提示符，表示 shell 正等待未完成的引号或命令。按一次 `Ctrl+C` 回到正常的 shell 提示符，再输入命令本身。不要把 `[root@IC ~]#`、`>`、终端日志或命令输出一并粘贴进 shell。单独运行 `ip link set <接口名> up` 成功时通常没有输出。

### 阶段 4：原理图参数调优（核心用途）

> ✅ **这是本工作流最主要的应用场景，效率提升最明显。**

通过 SKILL 命令遍历原理图中的器件实例，批量修改参数。库通常在 `cds.lib` 中定义：

```
DEFINE libName /path/to/lib
```

#### 调参原则

AI agent 自动调参应遵循以下优先级：

1. **DC 优先** — 先保证直流工作点正确（`Vgs`、`Vds`、`Vth`、`Ids`），所有管子工作在饱和区
2. **AC 次之** — 直流点稳定后，再优化增益、带宽、相位裕度等指标
3. **PVT 兜底** — 最后过工艺角仿真，确保余量

#### 通用脚本模板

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

参数值带 `u` / `n` / `p` 单位后缀，Virtuoso 自动解析。避免裸浮点数（如 `0.35u` 而非 `0.35`），防单位歧义。

### 阶段 5：版图生成

> ⚠️ **版图自动生成能力有限，建议作为辅助手段，关键部分人工核查。**

#### 5.1 关键 SMIC 180nm 设计规则

详细 DRC 规则请参考 `references/smic180_drc_guide.md`。

反相器版图的关键规则：

| 规则 | 要求 | 说明 |
|------|------|------|
| GT_9 | NMOS L ≥ 0.35um | 3.3V NMOS 沟道长度 |
| GT_8 | PMOS L ≥ 0.30um | 建议用 0.35 保持对称 |
| GT_5 | GT 超出 AA ≥ 0.22um | 多晶硅端帽 |
| GT_6 | AA 超出 GT ≥ 0.32um | 源漏区 |
| AA_5 | N+ AA 到 NW 边缘 ≥ 0.43um | NMOS 在 N-well 外 |
| AA_6 | NW 包围 P+ AA ≥ 0.43um | PMOS 在 N-well 内 |
| CT_1 | CT = 0.22×0.22um（精确） | 接触孔尺寸 |
| CT_6_7 | CT 间距 ≥ 0.25um | 或合并 |
| BD_2a | BORDER 包围 ≥ 1.1um | 边界余量 |
| Conv_4 | 阱接触距源漏 ≤ 35um | 阱接触距离 |

#### 5.2 层号映射

从 `smic18mmrf.layermap` 验证的 GDS 编号：

```
AA=10, GT=30, NW=14, SN=40, SP=43, CT=50, M1=61, BORDER=127
```

#### 5.3 版图生成方案对比

| 方案 | 优势 | 劣势 |
|------|------|------|
| **SKILL 脚本** | 原生集成，执行快 | 语法坑多（短函数名冲突、浮点舍入） |
| **Python GDS** | Python 语法可靠，坐标精确 | 多一步 GDS→OA 导入，可能引入额外 DRC 违例 |

**推荐优先使用 SKILL 脚本**，除非遇到浮点数精度问题。

#### 5.4 SKILL 脚本约定

```skill
cv = dbOpenCellViewByType("tst" "inv" "layout" "maskLayout" "a")
foreach(sh cv~>shapes dbDeleteObject(sh))  ; 先清空

dbCreateRect(cv list("AA" "drawing") list(-500:-7700 500:-6400))  ; 整数 DBU！
dbCreateRect(cv list("GT" "drawing") list(-720:-7225 720:-6875))

dbSave(cv)
dbClose(cv)
```

⚠️ **DBU = 0.001um (1nm)**。所有坐标必须是纳米整数。微米值乘以 1000 再传入。

#### 5.5 Python GDS 生成器

`scripts/gen_inverter.py` 使用 gdstk 库生成精确整数的反相器 GDS：

```bash
python scripts/gen_inverter.py
# 输出：inv.gds
```

导入 Virtuoso：
```bash
cd /home/IC/Desktop
rm -f tst/inv/layout/layout.oa.cdslck*
strmin -library tst -strmFile /tmp/inv_v8.gds -topCell inv -view layout
```

### 阶段 6：DRC 执行与迭代修复

#### 6.1 运行 Calibre DRC

在 Virtuoso 中：**Calibre → Run nmDRC**。选择 SMIC DRC 规则文件，路径参考：

```
/home/IC/pdk/SPDK18MSE_1833_OA_CDS_V1.11_4/smic18mse_1833_1P6M_5Ia_1TMa1_MIM10_oa_cds_2019_01_15_v1.11_4/Calibre/DRC/_SMIC_CalDRC_018LGMS_1833_V1.19_REV1_0.drc_
```

具体路径因 PDK 安装位置而异，请根据实际路径选择。

#### 6.2 DRC 修复迭代流程

```
DRC 运行 → agent 读取 summary → 识别违例类别 → 生成修复脚本
→ 手动加载执行 → 重新 DRC → 循环直到清零或只剩可忽略项
```

每次 DRC 运行后：
1. agent 通过 SSH 读取违例摘要 `/home/IC/Desktop/inv.drc.summary`
2. 识别违例类别（CT_1、BD_2a、Conv_4 等）
3. 编写修复 SKILL 脚本并上传至虚拟机
4. 用户在 Virtuoso CIW 中执行：`load("/tmp/fix_drc_*.il")`
5. 用户重新运行 DRC

#### 6.3 常见违例与修复

| 违例 | 典型根因 | 修复方法 |
|------|---------|---------|
| GT_12 | GT 密度 < 14% | 添加虚拟 GT 条（宽度 ≥ 0.22um） |
| M1_7 | M1 密度 < 30% | 添加 M1 填充或加宽电源轨 |
| M2_7~MT_6 | 上层金属密度 | 无法修复，可忽略（仅用 M1） |
| BD_1, BD_2a | 缺少 BORDER 层 | 添加 BORDER 矩形 |
| CT_1 | CT 不是精确 0.22um | 用整数 DBU：220×220nm |
| CT_6_7 | CT 间距 < 0.25um | 中心距 ≥ 480nm |
| AA_9 | SN/SP 注入层重叠 | 分开阱接触与晶体管 AA |
| Conv_4/LU_4 | 阱接触距源漏太远 | 双面接触，35um 内 |
| GT_11a | 多晶硅 90° 弯曲 | 用 M1 代替多晶硅做栅极连接 |

#### 6.4 可忽略的违例

**上层金属密度违例**（M2_7、M3_7 等）因设计仅使用 M1，上层无图形导致密度不足。这些在 full chip 集成阶段会自然满足，可以忽略。

### 阶段 7：验证

DRC 干净后：
1. **LVS** — 验证版图与原理图匹配
2. **PEX** — 寄生参数提取
3. **后仿真** — 带寄生参数的电路仿真

## 常见坑（实战经验总结）

### SKILL 语法陷阱

1. **短过程名与内置函数冲突**：`R`、`Rc`、`rc` 都是保留字。用 `addRect` 或更长的名称。
2. **Lisp 风格 `(+ a b)` 无效**：SKILL 用中缀 `a + b`。
3. **不支持 `&&` / `||`**：用 `and()` / `or()`。
4. **IC617 没有 `dbCreateCellView`**：用 5 参数 `dbOpenCellViewByType(lib cell view viewType "w")`。
5. **NTAP/PTAP 不是物理层名**：用 AA + SN（N+ 接触）或 AA + SP（P+ 接触）。

### 坐标与 DBU

6. **DBU = 1nm**：所有坐标用纳米整数，微米值 × 1000。
7. **SKILL 的 `round()` 是银行家舍入**，不可靠。预计算整数 DBU 值。
8. **`bBox` 返回 `((x1 y1) (x2 y2))`**：用 `car(car(bbox))` 取 x1。

### 版图操作

9. **删除前务必确认坐标范围**，避免误删有效图形。
10. **先测脚本语法，再清空执行**——清空后脚本报错会导致版图不可恢复。

### GDS 导入

11. **导入前删除锁文件**：`rm -f tst/inv/layout/layout.oa.cdslck*`
12. **IC617 strmin 没有 `-replace`**：手动清锁。
13. **始终用 `-view layout`** 指定导入目标 view。
14. **GDS 可能引入额外违例**，优先用 SKILL 原生操作。

### DRC

15. **虚拟 GT 最小宽度 0.18um**，建议 0.22um。
16. **阱接触必须是独立 AA**，不能与晶体管 AA 重叠。
17. **SN/SP 不能重叠**，避免 AA_9 邻接扩散。
18. **M1 零宽度触发 M1_1**：检查 x2 - x1 > 0。
19. **栅极 CT 放 AA 内部**，避免 GT_11a。
20. **双侧接触**（左 + 右）显著减少 Conv_4/LU_4 违例。

### 环境

21. **`NETMASK` 不要拼错**。
22. **`cds.lib` 可能在 Desktop 目录**：`grep -r "DEFINE tst" /home/IC/`。

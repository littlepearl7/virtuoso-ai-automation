
调参部分复现的视频：[小学生也能设计模拟电路 - Agent实操](https://www.bilibili.com/video/BV1hQddBnEdx/)

> 操作中遇到任何问题，可以直接向 AI 提问，善用 AI 工具能大幅提升效率。

## 一、工具安装

### 1. 安装 WorkBuddy

从官网下载并安装 WorkBuddy（[WorkBuddy - AI Agent 办公新范式](https://www.codebuddy.cn/work/#download-section)）。安装完成后打开并登录。

默认的 auto 模型在某些场景下表现一般，建议在开始对话前更换模型。个人习惯使用 Deepseek-V4-Pro，性价比高。也可以根据偏好选择其他模型。

![](./images/Pasted image 20260627211216.png)

### 2. 安装 virtuoso-bridge-lite

这个桥接工具是实现 Python 与 Cadence SKILL 通信的关键。它的作用是在 Virtuoso 内部启动一个后台进程，让 Python 脚本可以远程调用 SKILL 命令。

与 Agent 对话即可自动完成安装。机房电脑未配置 Python 环境，可以让Agent 一并处理。

![](./images/Pasted image 20260627211321.png)

Agent 会自动执行安装流程。

## 二、网络配置

### 1. 虚拟机网络配置

在连接前，需要先配置虚拟机的网络。

选用 NAT 模式 + 端口转发，而不是桥接模式。NAT 让虚拟机和宿主机组成一个独立子网，不受机房网络变化影响。

![](./images/Pasted image 20260627211815.png)

在 VMware 右上角【编辑】菜单中找到【虚拟网络编辑器】。

若非管理员模式打开，会弹出提示，点击【更改设置】即可。

![](./images/Pasted image 20260627211927.png)

选中【VMnet8】，切换至 NAT 模式，然后点击【NAT 设置】。

![](./images/Pasted image 20260627212207.png)

点击【添加】。

![](./images/361444dd0c0b7cc2965da8c611084a66.png)

配置端口转发参数。宿主机 2222 端口映射到虚拟机 192.168.0.200 的 22 端口。

![](./images/f3bf5099bbeef7d3672fab6d3f7fbee0.png)

依次点击【确定】保存。

注意子网 IP（设为 `192.168.0.0`）和子网掩码（设为 `255.255.255.0`）也需要按图示修改。

![](./images/Pasted image 20260627212957.png)

### 2. 手动配置 IPv4

虚拟机默认没有 IPv4 地址，需要手动配置为与 NAT 端口转发规则匹配的静态 IP——保证每次重启后 IP 不变，否则转发会失效。

右键桌面选择【Open in Terminal】打开终端。

![](./images/Pasted image 20260627214717.png)

配置地址需要 root 权限。先输入第一条命令进入 root，再输入第二条命令进行配置。

```bash
[IC@IC Desktop]$ su -
[root@IC ~]# sudo vi /etc/sysconfig/network-scripts/ifcfg-eth0
```

![](./images/Pasted image 20260627213312.png)

按下 **Enter** 进入编辑器后按 **i** 键进入编辑模式，按图示内容配置。注意配置文件中第九行的关键字是 `NETMASK`，图中误写为 `NEWMASK`（之后通过命令进行修改）。

![](./images/97083db30a0ae86b3b825f80747e05eb.png)

编辑完成后按 **Esc** 退出编辑模式，输入 **`:wq`** 保存并退出。

![](./images/727d7c3b730941d9cc0cfc4c295d74bd.png)

接下来让 Agent 通过 SSH 连接虚拟机，会询问用户名和密码。用户名为 `IC`，机房的机器通常没有设置密码。由于机房电脑对所有同学开放，建议手动配置空密码登录：

```bash
[root@IC ~]# sudo sed -i 's/#PermitEmptyPasswords no/PermitEmptyPasswords yes/' /etc/ssh/sshd_config
[root@IC ~]# echo 'PermitEmptyPasswords yes' | sudo tee -a /etc/ssh/sshd_config
PermitEmptyPasswords yes
[root@IC ~]# sudo service sshd restart
Stopping sshd:    [ OK ]
Starting sshd:    [ OK ]
```

![](./images/3b6584e97a03e41628155c557f24c60f.png)

再次让 Agent 发起连接。

![](./images/Pasted image 20260627214544.png)

连接成功。

### 3. 连接 Virtuoso

先启动 Virtuoso。

![](./images/Pasted image 20260627214736.png)

然后让 Agent 启动 virtuoso-bridge daemon，建立桥接以便后续的自动化调参。

![](./images/35bbcf02048b907381516593a083c5a2.png)

Agent 会提示在 CIW 中手动输入一条命令，直接复制粘贴执行即可。之所以需要这一步，是因为 Virtuoso 必须由用户通过 GUI 启动，bridge 的加载是 Virtuoso 启动后的初始化步骤。

![](./images/fc1c5efdeceecabd9d2f310d76daa893.png)

至此所有准备工作就绪，可以开始使用 AI 辅助电路调参了。

## 三、使用 Agent 进行电路调参

### 1. 绘制原理图

首先绘制 schematic。这里以反相器为例。

![](./images/9af5b72816d28c41a1745822bd073ab2.png)

### 2. Agent 自动化调参

向 Agent 描述调参需求。Agent 会通过 bridge 向 Virtuoso 发送 SKILL 命令遍历器件、修改 W/L 参数，无需你在界面中手动操作。

![](./images/9b6ee1735dafc3b8e13608d78697831b.png)

Agent 经过分析后返回调参结果。

![](./images/5a1f2fd9db511de41f504f00dd96d405.png)

## 四、使用 Agent 绘制版图

### 1. 输入教程并初步生成版图

AI 需要先了解相关知识点才能生成更好的结果。将版图教程提供给 Agent，然后让其绘制版图。之所以要喂教程，是因为通用 AI 并不预先知道 SMIC 180nm 的层号、最小间距等工艺规则，需要你把层映射表、关键 DRC 规则作为上下文提供给它。

![](./images/Pasted image 20260627215357.png)

Agent 经过分析后生成一个脚本。这里的脚本可能是 SKILL 脚本（直接在 Virtuoso OA 数据库中创建图形），也可能是 Python GDS 脚本（生成 GDS 文件后再用 `strmin` 导入）。两种方案各有优劣，SKILL 更原生但语法容易踩坑，GDS 更精确但多一道导入步骤。

![](./images/99ad9aa73fcadfb60ac28e080b30e332 1.png)

按提示在 CIW 中执行脚本。

![](./images/100a3992d109987d8fbce1fb1fc4935b.png)

初次运行可能会报错——例如脚本中引用了不存在的函数。

![](./images/b62b0777f846fde5b9157f878f3c0df6.png)

将报错信息反馈给 Agent，它会自动修改脚本。经过若干轮迭代，可以得到一个可正常运行的脚本。初始结果可能有较多问题，后续可以通过 DRC 结果驱动 Agent 持续优化。

![](./images/db1957bcfcecee97cbfb7fff64e2c44c.png)

### 2. 运行 DRC 并迭代修改版图

点击 **Calibre → Run nmDRC**。

![](./images/0fb1faffc9d39ebb4d680109a2c95832.png)

选择 DRC 规则文件，路径位于 `/home/IC/pdk/SPDK18MSE_1833_OA_CDS_V1.11_4/smic18mse_1833_1P6M_5Ia_1TMa1_MIM10_oa_cds_2019_01_15_v1.11_4/Calibre/DRC/_SMIC_CalDRC_018LGMS_1833_V1.19_REV1_0.drc_`

![](./images/51b19054f4dd2d42d053ab2324795692 1.png)

点击 **OK**，再点击 **Run DRC**。

![](./images/f82fc7b8654067f03fb57cc2fd3aa6a1.png)

之后可以让 Agent 自动读取 DRC 结果并修改版图。Agent 的工作方式是：读 DRC summary → 识别违例类别（CT_1 尺寸不对、BD_2a 边界不够等）→ 生成修复 SKILL 脚本 → 手动加载执行 → 重新 DRC，如此循环直到违例清零。

Agent 自动修复 DRC 的过程可能较为漫长。如需提高效率，可以手动修改部分问题，或直接告诉 Agent 具体的修改策略。

最终 DRC 结果中仅剩下密度相关的报错，可以忽略。

![](./images/4ef7cd66cf9eee0ef3c2f1fef4bf7acf.png)

后续的 LVS 验证和 PEX 寄生参数提取操作与常规流程一致，此处不再赘述。

---

从当前实践来看，通用 Agent 绘制版图的能力仍比较有限，需要较多的人工介入。若希望实现更高程度的版图自动化，可以尝试专用的工具（如 anasage 插件）。但正如视频中所说，**使用 Agent 对电路进行参数调优是目前可行性较高的方案**，能够显著提升电路设计效率。当然，Agent 仍会频繁出错，不可过度依赖，需要人工核查和判断。

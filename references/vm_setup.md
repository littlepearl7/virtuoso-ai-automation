# Cadence 虚拟机网络配置指南

## VMware NAT 配置

### 步骤 1：虚拟网络编辑器
- 在 VMware 中，进入 编辑 > 虚拟网络编辑器
- 选择 VMnet8（NAT），设置子网 IP：`192.168.0.0`，子网掩码：`255.255.255.0`

### 步骤 2：NAT 端口转发
在 NAT 设置 > 端口转发中：
```
宿主机端口：2222  →  虚拟机 IP：192.168.0.200：22
```

### 步骤 3：RHEL 6.7 客户机静态 IP

编辑 `/etc/sysconfig/network-scripts/ifcfg-eth0`：
```
DEVICE=eth0
ONBOOT=yes
BOOTPROTO=static
IPADDR=192.168.0.200
NETMASK=255.255.255.0
```

编辑完成后：
```bash
sudo ifdown eth0 && sudo ifup eth0
# 或直接：sudo service network restart
```

验证：`ip addr show eth0` 应显示 `inet 192.168.0.200/24`

### 步骤 4：SSH 空密码访问

编辑 `/etc/ssh/sshd_config`：
```
PermitEmptyPasswords yes
```

重启 SSH：
```bash
sudo service sshd restart
```

### 步骤 5：宿主机 SSH 配置

添加到 `~/.ssh/config`：
```
Host virt-vm
    HostName 127.0.0.1
    Port 2222
    User IC
```

测试连接：
```bash
ssh virt-vm "echo connected"
```

## 虚拟机上的重要路径

| 路径 | 说明 |
|------|------|
| `/opt/Cadence/IC617` | Virtuoso 安装目录 |
| `/home/IC/Desktop/tst` | 用户库（tst） |
| `/home/IC/Desktop/cds.lib` | 库定义文件 |
| `/home/IC/Desktop/_SMIC_CalDRC_018LGMS_1833_V1.19_REV1_0.drc_` | DRC 规则文件 |
| `/home/IC/pdk/SPDK18MSE_1833_OA_CDS_V1.11_4/.../smic18mmrf/` | SMIC 180nm PDK |
| `/home/IC/Desktop/tst/inv/layout/` | 反相器版图 cellview |

# 步骤2：操作系统配置

## 概述
配置操作系统以满足Nexus平台的运行要求，包括内核参数调优、系统服务配置等。

## 内核参数优化

### 创建内核参数配置文件
```bash
cat > /etc/sysctl.d/99-nexus.conf << EOF
# 网络优化
net.core.somaxconn = 32768
net.core.netdev_max_backlog = 5000
net.core.rmem_default = 262144
net.core.rmem_max = 16777216
net.core.wmem_default = 262144
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 65536 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_slow_start_after_idle = 0

# 文件系统优化
fs.file-max = 2097152
fs.inotify.max_user_instances = 8192
fs.inotify.max_user_watches = 524288

# 虚拟内存优化
vm.max_map_count = 262144
vm.swappiness = 1
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# 进程优化
kernel.pid_max = 4194304
kernel.threads-max = 4194304
EOF

# 应用配置
sysctl -p /etc/sysctl.d/99-nexus.conf
```

## 系统限制配置

### 配置用户限制
```bash
cat > /etc/security/limits.d/99-nexus.conf << EOF
# 文件描述符限制
* soft nofile 1048576
* hard nofile 1048576
root soft nofile 1048576
root hard nofile 1048576

# 进程数限制
* soft nproc 1048576
* hard nproc 1048576
root soft nproc 1048576
root hard nproc 1048576

# 内存锁定限制
* soft memlock unlimited
* hard memlock unlimited
root soft memlock unlimited
root hard memlock unlimited
EOF
```

### 配置systemd限制
```bash
mkdir -p /etc/systemd/system.conf.d
cat > /etc/systemd/system.conf.d/nexus.conf << EOF
[Manager]
DefaultLimitNOFILE=1048576
DefaultLimitNPROC=1048576
DefaultLimitMEMLOCK=infinity
EOF

# 重新加载systemd配置
systemctl daemon-reload
```

## 防火墙配置

### Ubuntu/Debian系统
```bash
# 禁用ufw防火墙（如果启用）
ufw disable

# 或者配置必要的端口
ufw allow 22/tcp
ufw allow 6443/tcp
ufw allow 2379:2380/tcp
ufw allow 10250/tcp
ufw allow 30000:32767/tcp
ufw enable
```

### CentOS/RHEL系统
```bash
# 禁用firewalld（推荐）
systemctl stop firewalld
systemctl disable firewalld

# 或者配置必要的端口
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=2379-2380/tcp
firewall-cmd --permanent --add-port=10250/tcp
firewall-cmd --permanent --add-port=30000-32767/tcp
firewall-cmd --reload
```

## SELinux配置

### 禁用SELinux（推荐）
```bash
# 临时禁用
setenforce 0

# 永久禁用
sed -i 's/^SELINUX=enforcing$/SELINUX=disabled/' /etc/selinux/config
```

## 时间同步配置

### 安装和配置NTP
```bash
# Ubuntu/Debian
apt-get install -y ntp ntpdate

# CentOS/RHEL
yum install -y ntp ntpdate

# 配置NTP服务器
cat > /etc/ntp.conf << EOF
driftfile /var/lib/ntp/ntp.drift
restrict default kod nomodify notrap nopeer noquery
restrict -6 default kod nomodify notrap nopeer noquery
restrict 127.0.0.1
restrict -6 ::1

# 使用阿里云NTP服务器
server ntp1.aliyun.com iburst
server ntp2.aliyun.com iburst
server ntp3.aliyun.com iburst
server ntp4.aliyun.com iburst

includefile /etc/ntp/crypto/pw
keys /etc/ntp/keys
EOF

# 启动NTP服务
systemctl enable ntp
systemctl start ntp
```

## 交换分区配置

### 禁用交换分区（Kubernetes要求）
```bash
# 临时禁用
swapoff -a

# 永久禁用
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 验证
free -h
```

## 模块加载配置

### 加载必要的内核模块
```bash
cat > /etc/modules-load.d/nexus.conf << EOF
overlay
br_netfilter
ip_vs
ip_vs_rr
ip_vs_wrr
ip_vs_sh
nf_conntrack
EOF

# 立即加载模块
modprobe overlay
modprobe br_netfilter
modprobe ip_vs
modprobe ip_vs_rr
modprobe ip_vs_wrr
modprobe ip_vs_sh
modprobe nf_conntrack
```

## 验证配置

### 检查内核参数
```bash
sysctl net.core.somaxconn
sysctl vm.max_map_count
sysctl fs.file-max
```

### 检查系统限制
```bash
ulimit -n
ulimit -u
```

### 检查模块加载
```bash
lsmod | grep -E "overlay|br_netfilter|ip_vs"
```

### 检查时间同步
```bash
ntpq -p
timedatectl status
```

## 重启系统
```bash
# 重启系统以确保所有配置生效
reboot
```

## 下一步
完成操作系统配置后，继续执行[步骤3：Docker安装配置](step-03-docker-installation.md)。
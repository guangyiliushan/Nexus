# 步骤5：网络和存储准备

## 概述
配置网络和存储环境，为Nexus平台的部署做好基础设施准备。

## 网络配置

### 网络规划
```bash
# 定义网络段
CLUSTER_CIDR="10.244.0.0/16"      # Pod网络段
SERVICE_CIDR="10.96.0.0/12"       # Service网络段
NODE_CIDR="192.168.1.0/24"        # 节点网络段
```

### 配置网络桥接
```bash
# 确保br_netfilter模块已加载
modprobe br_netfilter

# 配置网络桥接参数
cat > /etc/sysctl.d/k8s.conf << EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# 应用配置
sysctl --system
```

### 配置DNS解析
```bash
# 配置本地DNS解析
cat >> /etc/hosts << EOF
# Nexus Cluster Nodes
192.168.1.10    nexus-master-01
192.168.1.11    nexus-master-02
192.168.1.12    nexus-master-03
192.168.1.20    nexus-worker-01
192.168.1.21    nexus-worker-02
192.168.1.22    nexus-worker-03
192.168.1.30    nexus-storage-01
192.168.1.31    nexus-storage-02
192.168.1.32    nexus-storage-03

# Nexus Services
192.168.1.100   nexus-api.local
192.168.1.101   nexus-ui.local
192.168.1.102   harbor.nexus.local
EOF
```

### 配置网络接口
```bash
# 检查网络接口
ip addr show

# 配置网络接口（示例：Ubuntu/Debian）
cat > /etc/netplan/01-nexus.yaml << EOF
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.10/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 114.114.114.114
    eth1:
      dhcp4: false
      addresses:
        - 10.0.1.10/24
EOF

# 应用网络配置
netplan apply
```

## 存储配置

### 磁盘分区规划
```bash
# 检查磁盘信息
lsblk
fdisk -l

# 系统盘分区建议
# /boot     - 1GB
# /         - 50GB
# /var/lib/docker - 200GB
# /var/lib/kubelet - 100GB
# /opt/nexus - 100GB

# 数据盘分区建议（根据实际情况调整）
# /data/hadoop - 2TB+
# /data/ceph - 5TB+
# /data/logs - 500GB
```

### 创建存储目录
```bash
# 创建Nexus相关目录
mkdir -p /opt/nexus/{data,logs,config,backup}
mkdir -p /data/{hadoop,ceph,logs,temp}
mkdir -p /var/lib/nexus/{etcd,registry}

# 设置目录权限
chown -R root:root /opt/nexus
chown -R root:root /data
chown -R root:root /var/lib/nexus
chmod -R 755 /opt/nexus
chmod -R 755 /data
chmod -R 755 /var/lib/nexus
```

### 配置LVM存储（可选）
```bash
# 创建物理卷
pvcreate /dev/sdb /dev/sdc /dev/sdd

# 创建卷组
vgcreate nexus-vg /dev/sdb /dev/sdc /dev/sdd

# 创建逻辑卷
lvcreate -L 2T -n hadoop-lv nexus-vg
lvcreate -L 5T -n ceph-lv nexus-vg
lvcreate -L 500G -n logs-lv nexus-vg

# 格式化文件系统
mkfs.ext4 /dev/nexus-vg/hadoop-lv
mkfs.ext4 /dev/nexus-vg/ceph-lv
mkfs.ext4 /dev/nexus-vg/logs-lv

# 挂载文件系统
echo '/dev/nexus-vg/hadoop-lv /data/hadoop ext4 defaults 0 2' >> /etc/fstab
echo '/dev/nexus-vg/ceph-lv /data/ceph ext4 defaults 0 2' >> /etc/fstab
echo '/dev/nexus-vg/logs-lv /data/logs ext4 defaults 0 2' >> /etc/fstab

mount -a
```

### 配置NFS共享存储（可选）
```bash
# 安装NFS服务器（在存储节点）
# Ubuntu/Debian
apt-get install -y nfs-kernel-server

# CentOS/RHEL
yum install -y nfs-utils

# 配置NFS导出
cat > /etc/exports << EOF
/data/shared 192.168.1.0/24(rw,sync,no_root_squash,no_subtree_check)
/opt/nexus/shared 192.168.1.0/24(rw,sync,no_root_squash,no_subtree_check)
EOF

# 创建共享目录
mkdir -p /data/shared /opt/nexus/shared

# 启动NFS服务
systemctl enable nfs-server
systemctl start nfs-server
exportfs -ra

# 在客户端挂载NFS
# Ubuntu/Debian
apt-get install -y nfs-common

# CentOS/RHEL
yum install -y nfs-utils

# 挂载NFS共享
mkdir -p /mnt/nexus-shared
echo '192.168.1.30:/data/shared /mnt/nexus-shared nfs defaults 0 0' >> /etc/fstab
mount -a
```

## 负载均衡配置

### 安装HAProxy（主节点负载均衡）
```bash
# Ubuntu/Debian
apt-get install -y haproxy

# CentOS/RHEL
yum install -y haproxy

# 配置HAProxy
cat > /etc/haproxy/haproxy.cfg << EOF
global
    log stdout local0
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon

defaults
    mode http
    log global
    option httplog
    option dontlognull
    option log-health-checks
    option forwardfor except 127.0.0.0/8
    option redispatch
    retries 3
    timeout http-request 10s
    timeout queue 20s
    timeout connect 10s
    timeout client 20s
    timeout server 20s
    timeout http-keep-alive 10s
    timeout check 10s

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    mode tcp
    default_backend k8s-api-backend

backend k8s-api-backend
    mode tcp
    balance roundrobin
    server nexus-master-01 192.168.1.10:6443 check
    server nexus-master-02 192.168.1.11:6443 check
    server nexus-master-03 192.168.1.12:6443 check

# Nexus API Gateway
frontend nexus-api
    bind *:8080
    default_backend nexus-api-backend

backend nexus-api-backend
    balance roundrobin
    server nexus-worker-01 192.168.1.20:30080 check
    server nexus-worker-02 192.168.1.21:30080 check
    server nexus-worker-03 192.168.1.22:30080 check

# HAProxy Stats
frontend stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 30s
    stats admin if TRUE
EOF

# 启动HAProxy
systemctl enable haproxy
systemctl start haproxy
```

### 配置Keepalived（高可用）
```bash
# 安装Keepalived
# Ubuntu/Debian
apt-get install -y keepalived

# CentOS/RHEL
yum install -y keepalived

# 配置Keepalived（主节点）
cat > /etc/keepalived/keepalived.conf << EOF
vrrp_script chk_haproxy {
    script "/bin/curl -f http://localhost:8404/stats || exit 1"
    interval 2
    weight -2
    fall 3
    rise 2
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass nexus123
    }
    virtual_ipaddress {
        192.168.1.100/24
    }
    track_script {
        chk_haproxy
    }
}
EOF

# 启动Keepalived
systemctl enable keepalived
systemctl start keepalived
```

## SSL证书准备

### 生成自签名证书
```bash
# 创建证书目录
mkdir -p /etc/nexus/ssl

# 生成CA私钥
openssl genrsa -out /etc/nexus/ssl/ca-key.pem 4096

# 生成CA证书
openssl req -new -x509 -days 3650 -key /etc/nexus/ssl/ca-key.pem -out /etc/nexus/ssl/ca.pem -subj "/C=CN/ST=Beijing/L=Beijing/O=Nexus/OU=IT/CN=Nexus-CA"

# 生成服务器私钥
openssl genrsa -out /etc/nexus/ssl/server-key.pem 4096

# 生成服务器证书请求
openssl req -new -key /etc/nexus/ssl/server-key.pem -out /etc/nexus/ssl/server.csr -subj "/C=CN/ST=Beijing/L=Beijing/O=Nexus/OU=IT/CN=nexus-api.local"

# 创建扩展配置
cat > /etc/nexus/ssl/server-ext.cnf << EOF
subjectAltName = @alt_names

[alt_names]
DNS.1 = nexus-api.local
DNS.2 = nexus-ui.local
DNS.3 = harbor.nexus.local
DNS.4 = localhost
IP.1 = 192.168.1.100
IP.2 = 127.0.0.1
EOF

# 生成服务器证书
openssl x509 -req -days 365 -in /etc/nexus/ssl/server.csr -CA /etc/nexus/ssl/ca.pem -CAkey /etc/nexus/ssl/ca-key.pem -CAcreateserial -out /etc/nexus/ssl/server.pem -extensions v3_req -extfile /etc/nexus/ssl/server-ext.cnf

# 设置证书权限
chmod 600 /etc/nexus/ssl/*-key.pem
chmod 644 /etc/nexus/ssl/*.pem
```

## 验证配置

### 网络连通性测试
```bash
# 测试节点间连通性
for ip in 192.168.1.{10..12} 192.168.1.{20..22} 192.168.1.{30..32}; do
    ping -c 3 $ip
done

# 测试DNS解析
nslookup nexus-api.local
nslookup harbor.nexus.local

# 测试端口连通性
telnet 192.168.1.10 6443
telnet 192.168.1.100 8080
```

### 存储测试
```bash
# 测试磁盘性能
dd if=/dev/zero of=/data/test bs=1M count=1024
rm -f /data/test

# 测试NFS挂载
ls -la /mnt/nexus-shared
touch /mnt/nexus-shared/test
rm -f /mnt/nexus-shared/test
```

### 负载均衡测试
```bash
# 测试HAProxy状态
curl http://192.168.1.100:8404/stats

# 测试VIP
ping -c 3 192.168.1.100
```

### SSL证书验证
```bash
# 验证证书
openssl x509 -in /etc/nexus/ssl/server.pem -text -noout

# 测试SSL连接
openssl s_client -connect nexus-api.local:8443 -CAfile /etc/nexus/ssl/ca.pem
```

## 性能调优

### 网络性能优化
```bash
# 调整网络缓冲区
echo 'net.core.rmem_max = 134217728' >> /etc/sysctl.conf
echo 'net.core.wmem_max = 134217728' >> /etc/sysctl.conf
echo 'net.ipv4.tcp_rmem = 4096 87380 134217728' >> /etc/sysctl.conf
echo 'net.ipv4.tcp_wmem = 4096 65536 134217728' >> /etc/sysctl.conf

sysctl -p
```

### 存储性能优化
```bash
# 调整I/O调度器
echo mq-deadline > /sys/block/sda/queue/scheduler

# 永久配置
echo 'ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/scheduler}="mq-deadline"' > /etc/udev/rules.d/60-scheduler.rules
```

## 下一步
完成网络和存储准备后，继续执行[阶段2：基础设施部署](../02-infrastructure-deployment/step-01-kubernetes-cluster-init.md)。
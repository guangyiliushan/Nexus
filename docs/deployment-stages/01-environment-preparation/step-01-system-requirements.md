# 步骤1：系统需求检查

## 概述
在部署Nexus大数据操作系统平台之前，需要确保所有节点满足最低系统要求。

## 硬件要求

### 主节点（Master Node）
- **CPU**: 最少8核，推荐16核以上
- **内存**: 最少32GB，推荐64GB以上
- **存储**: 最少500GB SSD，推荐1TB NVMe SSD
- **网络**: 万兆网卡，推荐双网卡冗余

### 工作节点（Worker Node）
- **CPU**: 最少16核，推荐32核以上
- **内存**: 最少64GB，推荐128GB以上
- **存储**: 最少2TB SSD，推荐多块NVMe SSD
- **网络**: 万兆网卡，推荐双网卡冗余

### 存储节点（Storage Node）
- **CPU**: 最少8核
- **内存**: 最少32GB
- **存储**: 最少10TB HDD + 500GB SSD缓存
- **网络**: 万兆网卡，推荐双网卡冗余

## 软件要求

### 操作系统
- **支持的发行版**:
  - Ubuntu 20.04 LTS / 22.04 LTS
  - CentOS 7.9 / 8.x
  - Red Hat Enterprise Linux 8.x
- **内核版本**: 4.15+

### 基础软件包
```bash
# Ubuntu/Debian
apt-get update
apt-get install -y curl wget git vim htop iotop

# CentOS/RHEL
yum update -y
yum install -y curl wget git vim htop iotop
```

## 网络要求

### 端口规划
- **Kubernetes API**: 6443
- **etcd**: 2379-2380
- **Kubelet**: 10250
- **NodePort范围**: 30000-32767
- **Nexus管理端口**: 8080, 8443
- **Hadoop端口**: 8020, 9000, 50070
- **Ceph端口**: 6789, 6800-7300

### 网络配置
```bash
# 检查网络连通性
ping -c 3 <目标节点IP>

# 检查端口可用性
netstat -tuln | grep <端口号>
```

## 验证检查清单

### 系统信息检查
```bash
# 检查CPU信息
lscpu

# 检查内存信息
free -h

# 检查磁盘信息
lsblk
df -h

# 检查网络接口
ip addr show
```

### 性能基准测试
```bash
# CPU性能测试
sysbench cpu --cpu-max-prime=20000 run

# 内存性能测试
sysbench memory --memory-total-size=10G run

# 磁盘性能测试
sysbench fileio --file-total-size=10G prepare
sysbench fileio --file-total-size=10G --file-test-mode=rndrw run
sysbench fileio --file-total-size=10G cleanup
```

## 下一步
完成系统需求检查后，继续执行[步骤2：操作系统配置](step-02-os-configuration.md)。
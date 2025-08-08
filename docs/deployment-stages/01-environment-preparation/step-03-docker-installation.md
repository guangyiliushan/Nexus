# 步骤3：Docker安装配置

## 概述
安装和配置Docker容器运行时，为Kubernetes集群提供容器运行环境。

## Docker安装

### Ubuntu/Debian系统
```bash
# 更新包索引
apt-get update

# 安装必要的包
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# 添加Docker官方GPG密钥
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 添加Docker仓库
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null

# 更新包索引
apt-get update

# 安装Docker CE
apt-get install -y docker-ce docker-ce-cli containerd.io

# 或者使用阿里云镜像（国内推荐）
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://mirrors.aliyun.com/docker-ce/linux/ubuntu \
  $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
apt-get update
apt-get install -y docker-ce=5:20.10.* docker-ce-cli=5:20.10.* containerd.io
```

### CentOS/RHEL系统
```bash
# 安装必要的包
yum install -y yum-utils device-mapper-persistent-data lvm2

# 添加Docker仓库
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# 或者使用阿里云镜像（国内推荐）
yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

# 安装Docker CE
yum install -y docker-ce-20.10.* docker-ce-cli-20.10.* containerd.io

# 启动Docker服务
systemctl enable docker
systemctl start docker
```

## Docker配置优化

### 创建Docker配置文件
```bash
mkdir -p /etc/docker

cat > /etc/docker/daemon.json << EOF
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ],
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com"
  ],
  "insecure-registries": [
    "harbor.nexus.local:5000"
  ],
  "data-root": "/var/lib/docker",
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 5,
  "default-ulimits": {
    "memlock": {
      "Hard": -1,
      "Name": "memlock",
      "Soft": -1
    },
    "nofile": {
      "Hard": 65536,
      "Name": "nofile",
      "Soft": 65536
    }
  }
}
EOF
```

### 重启Docker服务
```bash
systemctl daemon-reload
systemctl restart docker
systemctl enable docker
```

## 用户权限配置

### 将用户添加到docker组
```bash
# 创建docker组（如果不存在）
groupadd docker

# 将当前用户添加到docker组
usermod -aG docker $USER

# 将nexus用户添加到docker组（如果存在）
usermod -aG docker nexus

# 重新登录或使用newgrp激活组权限
newgrp docker
```

## containerd配置

### 生成默认配置
```bash
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
```

### 修改containerd配置
```bash
# 修改SystemdCgroup为true
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# 配置镜像加速器
cat >> /etc/containerd/config.toml << EOF

[plugins."io.containerd.grpc.v1.cri".registry]
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
    [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
      endpoint = ["https://docker.mirrors.ustc.edu.cn", "https://hub-mirror.c.163.com"]
    [plugins."io.containerd.grpc.v1.cri".registry.mirrors."k8s.gcr.io"]
      endpoint = ["https://registry.aliyuncs.com/k8sxio"]
    [plugins."io.containerd.grpc.v1.cri".registry.mirrors."gcr.io"]
      endpoint = ["https://gcr.mirrors.ustc.edu.cn"]
EOF

# 重启containerd服务
systemctl restart containerd
systemctl enable containerd
```

## Docker Compose安装

### 安装Docker Compose
```bash
# 下载Docker Compose
curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 或者使用国内镜像
curl -L "https://get.daocloud.io/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 添加执行权限
chmod +x /usr/local/bin/docker-compose

# 创建软链接
ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

## 验证安装

### 检查Docker版本
```bash
docker --version
docker-compose --version
containerd --version
```

### 检查Docker服务状态
```bash
systemctl status docker
systemctl status containerd
```

### 测试Docker运行
```bash
# 运行hello-world容器
docker run hello-world

# 检查Docker信息
docker info

# 检查Docker镜像
docker images
```

### 检查containerd运行
```bash
# 检查containerd命名空间
ctr namespace list

# 检查containerd镜像
ctr images list
```

## 性能调优

### Docker存储驱动优化
```bash
# 检查当前存储驱动
docker info | grep "Storage Driver"

# 如果使用devicemapper，建议切换到overlay2
# 已在daemon.json中配置
```

### 容器资源限制
```bash
# 创建systemd配置目录
mkdir -p /etc/systemd/system/docker.service.d

# 配置Docker服务资源限制
cat > /etc/systemd/system/docker.service.d/override.conf << EOF
[Service]
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
TasksMax=1048576
EOF

systemctl daemon-reload
systemctl restart docker
```

## 故障排查

### 常见问题检查
```bash
# 检查Docker日志
journalctl -u docker.service -f

# 检查containerd日志
journalctl -u containerd.service -f

# 检查Docker磁盘使用
docker system df

# 清理Docker资源
docker system prune -a
```

## 下一步
完成Docker安装配置后，继续执行[步骤4：Kubernetes工具安装](step-04-kubernetes-tools.md)。
# 步骤4：Kubernetes工具安装

## 概述
安装Kubernetes相关工具，包括kubeadm、kubelet、kubectl等，为集群部署做准备。

## 添加Kubernetes仓库

### Ubuntu/Debian系统
```bash
# 更新包索引
apt-get update

# 安装必要的包
apt-get install -y apt-transport-https ca-certificates curl

# 添加Kubernetes GPG密钥
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -

# 或者使用阿里云镜像（国内推荐）
curl -fsSL https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add -

# 添加Kubernetes仓库
cat > /etc/apt/sources.list.d/kubernetes.list << EOF
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

# 或者使用阿里云镜像
cat > /etc/apt/sources.list.d/kubernetes.list << EOF
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
EOF

# 更新包索引
apt-get update
```

### CentOS/RHEL系统
```bash
# 添加Kubernetes仓库
cat > /etc/yum.repos.d/kubernetes.repo << EOF
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF

# 或者使用阿里云镜像（国内推荐）
cat > /etc/yum.repos.d/kubernetes.repo << EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```

## 安装Kubernetes工具

### 指定版本安装（推荐）
```bash
# 定义Kubernetes版本
KUBE_VERSION="1.25.4"

# Ubuntu/Debian
apt-get install -y kubelet=${KUBE_VERSION}-00 kubeadm=${KUBE_VERSION}-00 kubectl=${KUBE_VERSION}-00
apt-mark hold kubelet kubeadm kubectl

# CentOS/RHEL
yum install -y kubelet-${KUBE_VERSION} kubeadm-${KUBE_VERSION} kubectl-${KUBE_VERSION}
yum versionlock kubelet kubeadm kubectl
```

### 最新版本安装
```bash
# Ubuntu/Debian
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl

# CentOS/RHEL
yum install -y kubelet kubeadm kubectl
```

## kubelet配置

### 配置kubelet启动参数
```bash
# 创建kubelet配置目录
mkdir -p /etc/systemd/system/kubelet.service.d

# 创建kubelet配置文件
cat > /etc/systemd/system/kubelet.service.d/10-kubeadm.conf << EOF
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf"
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
Environment="KUBELET_SYSTEM_PODS_ARGS=--pod-manifest-path=/etc/kubernetes/manifests --allow-privileged=true"
Environment="KUBELET_NETWORK_ARGS=--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"
Environment="KUBELET_DNS_ARGS=--cluster-dns=10.96.0.10 --cluster-domain=cluster.local"
Environment="KUBELET_AUTHZ_ARGS=--authorization-mode=Webhook --client-ca-file=/etc/kubernetes/pki/ca.crt"
Environment="KUBELET_CADVISOR_ARGS=--cadvisor-port=0"
Environment="KUBELET_CERTIFICATE_ARGS=--rotate-certificates=true --cert-dir=/var/lib/kubelet/pki"
Environment="KUBELET_EXTRA_ARGS=--node-labels=nexus.io/node-type=worker"
ExecStart=
ExecStart=/usr/bin/kubelet \$KUBELET_KUBECONFIG_ARGS \$KUBELET_CONFIG_ARGS \$KUBELET_SYSTEM_PODS_ARGS \$KUBELET_NETWORK_ARGS \$KUBELET_DNS_ARGS \$KUBELET_AUTHZ_ARGS \$KUBELET_CADVISOR_ARGS \$KUBELET_CERTIFICATE_ARGS \$KUBELET_EXTRA_ARGS
EOF
```

### 启用kubelet服务
```bash
systemctl daemon-reload
systemctl enable kubelet
# 注意：此时不要启动kubelet，等待kubeadm init后自动启动
```

## 安装CNI插件

### 下载CNI插件
```bash
# 创建CNI目录
mkdir -p /opt/cni/bin

# 下载CNI插件
CNI_VERSION="v1.1.1"
curl -L "https://github.com/containernetworking/plugins/releases/download/${CNI_VERSION}/cni-plugins-linux-amd64-${CNI_VERSION}.tgz" | tar -C /opt/cni/bin -xz

# 或者使用国内镜像
curl -L "https://github.com/containernetworking/plugins/releases/download/${CNI_VERSION}/cni-plugins-linux-amd64-${CNI_VERSION}.tgz" | tar -C /opt/cni/bin -xz
```

## 安装crictl工具

### 下载和安装crictl
```bash
# 下载crictl
CRICTL_VERSION="v1.25.0"
curl -L "https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION}/crictl-${CRICTL_VERSION}-linux-amd64.tar.gz" | tar -C /usr/local/bin -xz

# 配置crictl
cat > /etc/crictl.yaml << EOF
runtime-endpoint: unix:///var/run/containerd/containerd.sock
image-endpoint: unix:///var/run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

## 安装Helm包管理器

### 下载和安装Helm
```bash
# 下载Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 或者手动下载
HELM_VERSION="v3.10.2"
curl -L "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz" | tar -xz
mv linux-amd64/helm /usr/local/bin/helm
rm -rf linux-amd64

# 添加常用Helm仓库
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

## 配置kubectl自动补全

### Bash自动补全
```bash
# 安装bash-completion
# Ubuntu/Debian
apt-get install -y bash-completion

# CentOS/RHEL
yum install -y bash-completion

# 配置kubectl自动补全
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc

# 立即生效
source ~/.bashrc
```

### Zsh自动补全
```bash
# 配置kubectl自动补全
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
echo 'alias k=kubectl' >> ~/.zshrc
echo 'complete -F __start_kubectl k' >> ~/.zshrc

# 立即生效
source ~/.zshrc
```

## 验证安装

### 检查工具版本
```bash
kubeadm version
kubelet --version
kubectl version --client
crictl --version
helm version
```

### 检查服务状态
```bash
systemctl status kubelet
systemctl status containerd
```

### 检查CNI插件
```bash
ls -la /opt/cni/bin/
```

### 测试crictl
```bash
crictl info
crictl images
```

## 镜像预拉取

### 查看所需镜像
```bash
kubeadm config images list --kubernetes-version=${KUBE_VERSION}
```

### 预拉取镜像（可选）
```bash
# 拉取Kubernetes核心镜像
kubeadm config images pull --kubernetes-version=${KUBE_VERSION}

# 或者使用阿里云镜像
kubeadm config images pull --kubernetes-version=${KUBE_VERSION} --image-repository=registry.aliyuncs.com/google_containers
```

## 故障排查

### 常见问题检查
```bash
# 检查kubelet日志
journalctl -u kubelet -f

# 检查kubeadm配置
kubeadm config print init-defaults

# 检查系统资源
free -h
df -h
```

### 清理安装（如需重新安装）
```bash
# 重置kubeadm
kubeadm reset -f

# 清理iptables规则
iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X

# 清理网络接口
ip link delete cni0
ip link delete flannel.1
```

## 下一步
完成Kubernetes工具安装后，继续执行[步骤5：网络和存储准备](step-05-network-storage-preparation.md)。
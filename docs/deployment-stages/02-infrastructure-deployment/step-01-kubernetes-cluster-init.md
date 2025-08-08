# 步骤1：Kubernetes集群初始化

## 概述
初始化Kubernetes集群，创建第一个主节点，为后续节点加入做准备。

## 集群初始化配置

### 创建kubeadm配置文件
```bash
# 创建配置目录
mkdir -p /etc/kubernetes/kubeadm

# 创建集群初始化配置
cat > /etc/kubernetes/kubeadm/kubeadm-config.yaml << EOF
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 192.168.1.10
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
  kubeletExtraArgs:
    node-labels: "nexus.io/node-type=master"
    max-pods: "110"
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.25.4
clusterName: nexus-cluster
controlPlaneEndpoint: "192.168.1.100:6443"
networking:
  serviceSubnet: "10.96.0.0/12"
  podSubnet: "10.244.0.0/16"
  dnsDomain: "cluster.local"
apiServer:
  advertiseAddress: 192.168.1.10
  bindPort: 6443
  extraArgs:
    authorization-mode: "Node,RBAC"
    enable-admission-plugins: "NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,NodeRestriction,ResourceQuota"
    audit-log-maxage: "30"
    audit-log-maxbackup: "3"
    audit-log-maxsize: "100"
    audit-log-path: "/var/log/audit.log"
    service-cluster-ip-range: "10.96.0.0/12"
  extraVolumes:
  - name: "audit-log"
    hostPath: "/var/log/audit.log"
    mountPath: "/var/log/audit.log"
    pathType: FileOrCreate
  certSANs:
  - "192.168.1.100"
  - "192.168.1.10"
  - "192.168.1.11"
  - "192.168.1.12"
  - "nexus-api.local"
  - "localhost"
  - "127.0.0.1"
controllerManager:
  extraArgs:
    bind-address: "0.0.0.0"
    cluster-cidr: "10.244.0.0/16"
    service-cluster-ip-range: "10.96.0.0/12"
scheduler:
  extraArgs:
    bind-address: "0.0.0.0"
etcd:
  local:
    dataDir: "/var/lib/etcd"
    extraArgs:
      listen-metrics-urls: "http://0.0.0.0:2381"
imageRepository: "registry.aliyuncs.com/google_containers"
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
clusterDNS:
- "10.96.0.10"
clusterDomain: "cluster.local"
containerLogMaxFiles: 5
containerLogMaxSize: "10Mi"
maxPods: 110
---
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
bindAddress: "0.0.0.0"
clusterCIDR: "10.244.0.0/16"
mode: "ipvs"
ipvs:
  scheduler: "rr"
EOF
```

## 预拉取镜像

### 拉取Kubernetes核心镜像
```bash
# 查看所需镜像
kubeadm config images list --config=/etc/kubernetes/kubeadm/kubeadm-config.yaml

# 预拉取镜像
kubeadm config images pull --config=/etc/kubernetes/kubeadm/kubeadm-config.yaml

# 验证镜像
docker images | grep -E "(kube|etcd|pause|coredns)"
```

## 初始化集群

### 执行集群初始化
```bash
# 初始化集群
kubeadm init --config=/etc/kubernetes/kubeadm/kubeadm-config.yaml --upload-certs

# 保存输出信息，包含：
# - kubeconfig配置命令
# - 主节点加入命令
# - 工作节点加入命令
```

### 配置kubectl
```bash
# 为root用户配置kubectl
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# 为普通用户配置kubectl（如果存在）
mkdir -p /home/nexus/.kube
cp -i /etc/kubernetes/admin.conf /home/nexus/.kube/config
chown nexus:nexus /home/nexus/.kube/config
```

### 验证集群状态
```bash
# 检查节点状态
kubectl get nodes -o wide

# 检查系统Pod状态
kubectl get pods -n kube-system

# 检查集群信息
kubectl cluster-info

# 检查组件状态
kubectl get componentstatuses
```

## 安装网络插件

### 安装Flannel网络插件
```bash
# 下载Flannel配置
curl -O https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# 修改网络配置（如果需要）
sed -i 's|10.244.0.0/16|10.244.0.0/16|g' kube-flannel.yml

# 应用Flannel配置
kubectl apply -f kube-flannel.yml

# 验证Flannel Pod状态
kubectl get pods -n kube-flannel-system
```

### 或者安装Calico网络插件（可选）
```bash
# 下载Calico配置
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.24.5/manifests/tigera-operator.yaml
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.24.5/manifests/custom-resources.yaml

# 修改Pod网络配置
sed -i 's|192.168.0.0/16|10.244.0.0/16|g' custom-resources.yaml

# 应用Calico配置
kubectl create -f tigera-operator.yaml
kubectl create -f custom-resources.yaml

# 验证Calico Pod状态
kubectl get pods -n calico-system
```

## 配置集群RBAC

### 创建Nexus命名空间
```bash
# 创建命名空间
kubectl create namespace nexus-system
kubectl create namespace nexus-monitoring
kubectl create namespace nexus-storage
kubectl create namespace nexus-compute

# 标记命名空间
kubectl label namespace nexus-system nexus.io/component=core
kubectl label namespace nexus-monitoring nexus.io/component=monitoring
kubectl label namespace nexus-storage nexus.io/component=storage
kubectl label namespace nexus-compute nexus.io/component=compute
```

### 创建服务账户和RBAC
```bash
cat > /tmp/nexus-rbac.yaml << EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-admin
  namespace: nexus-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-admin
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: nexus-admin
subjects:
- kind: ServiceAccount
  name: nexus-admin
  namespace: nexus-system
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-operator
  namespace: nexus-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-operator
rules:
- apiGroups: ["apps", "extensions"]
  resources: ["deployments", "replicasets", "daemonsets", "statefulsets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "secrets", "persistentvolumes", "persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-operator
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: nexus-operator
subjects:
- kind: ServiceAccount
  name: nexus-operator
  namespace: nexus-system
EOF

kubectl apply -f /tmp/nexus-rbac.yaml
```

## 配置etcd备份

### 创建etcd备份脚本
```bash
mkdir -p /opt/nexus/scripts

cat > /opt/nexus/scripts/etcd-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/etcd"
DATE=$(date +%Y%m%d_%H%M%S)
ETCDCTL_API=3

# 创建备份目录
mkdir -p ${BACKUP_DIR}

# 执行备份
etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save ${BACKUP_DIR}/etcd-snapshot-${DATE}.db

# 验证备份
etcdctl --write-out=table snapshot status ${BACKUP_DIR}/etcd-snapshot-${DATE}.db

# 清理旧备份（保留7天）
find ${BACKUP_DIR} -name "etcd-snapshot-*.db" -mtime +7 -delete

echo "etcd backup completed: ${BACKUP_DIR}/etcd-snapshot-${DATE}.db"
EOF

chmod +x /opt/nexus/scripts/etcd-backup.sh
```

### 配置定时备份
```bash
# 添加cron任务
cat > /tmp/etcd-backup-cron << EOF
# etcd backup every 6 hours
0 */6 * * * /opt/nexus/scripts/etcd-backup.sh >> /var/log/etcd-backup.log 2>&1
EOF

crontab /tmp/etcd-backup-cron
```

## 集群健康检查

### 创建健康检查脚本
```bash
cat > /opt/nexus/scripts/cluster-health-check.sh << 'EOF'
#!/bin/bash

echo "=== Kubernetes Cluster Health Check ==="
echo "Date: $(date)"
echo

# 检查节点状态
echo "=== Node Status ==="
kubectl get nodes -o wide

echo
echo "=== System Pods Status ==="
kubectl get pods -n kube-system

echo
echo "=== Cluster Info ==="
kubectl cluster-info

echo
echo "=== Component Status ==="
kubectl get componentstatuses

echo
echo "=== etcd Health ==="
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health

echo
echo "=== API Server Health ==="
curl -k https://127.0.0.1:6443/healthz

echo
echo "=== Resource Usage ==="
kubectl top nodes 2>/dev/null || echo "Metrics server not available"

echo
echo "=== Cluster Events ==="
kubectl get events --sort-by=.metadata.creationTimestamp | tail -10
EOF

chmod +x /opt/nexus/scripts/cluster-health-check.sh
```

## 故障排查

### 常见问题检查
```bash
# 检查kubelet日志
journalctl -u kubelet -f

# 检查容器运行时
crictl ps -a
crictl pods

# 检查网络连通性
kubectl exec -it <pod-name> -- ping 8.8.8.8

# 检查DNS解析
kubectl exec -it <pod-name> -- nslookup kubernetes.default.svc.cluster.local
```

### 重置集群（如果需要）
```bash
# 重置kubeadm
kubeadm reset -f

# 清理网络配置
iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X
ip link delete cni0 2>/dev/null || true
ip link delete flannel.1 2>/dev/null || true

# 清理目录
rm -rf /etc/kubernetes/
rm -rf /var/lib/etcd/
rm -rf /var/lib/kubelet/
rm -rf /etc/cni/net.d/
```

## 验证集群

### 部署测试应用
```bash
# 创建测试部署
kubectl create deployment nginx-test --image=nginx:1.20
kubectl expose deployment nginx-test --port=80 --type=NodePort

# 检查部署状态
kubectl get deployment nginx-test
kubectl get pods -l app=nginx-test
kubectl get service nginx-test

# 测试访问
NODE_PORT=$(kubectl get service nginx-test -o jsonpath='{.spec.ports[0].nodePort}')
curl http://192.168.1.10:$NODE_PORT

# 清理测试资源
kubectl delete deployment nginx-test
kubectl delete service nginx-test
```

## 下一步
完成Kubernetes集群初始化后，继续执行[步骤2：添加主节点](step-02-add-master-nodes.md)。
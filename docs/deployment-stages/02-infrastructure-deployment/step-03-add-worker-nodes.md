# 步骤3：添加工作节点

## 概述
向Kubernetes集群添加工作节点，为运行应用程序工作负载提供计算资源。

## 准备工作

### 在工作节点上执行环境准备
```bash
# 确保已完成阶段1的所有步骤
# - 系统需求检查
# - 操作系统配置  
# - Docker安装配置
# - Kubernetes工具安装
# - 网络和存储准备

# 验证环境
systemctl status docker
systemctl status containerd
kubeadm version
kubectl version --client
```

### 获取工作节点加入命令
```bash
# 在任一主节点上执行
kubeadm token create --print-join-command

# 示例输出：
# kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
#   --discovery-token-ca-cert-hash sha256:1234567890abcdef...
```

## 添加第一个工作节点

### 在第一个工作节点（192.168.1.20）上执行
```bash
# 使用获取的加入命令
kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
  --discovery-token-ca-cert-hash sha256:1234567890abcdef...

# 等待节点加入完成
echo "Worker node joining cluster..."
```

### 在主节点上验证工作节点
```bash
# 检查节点状态
kubectl get nodes -o wide

# 检查节点详细信息
kubectl describe node nexus-worker-01

# 检查kubelet日志（如果有问题）
kubectl logs -n kube-system -l k8s-app=kubelet
```

## 添加更多工作节点

### 批量添加工作节点脚本
```bash
# 在主节点上创建批量添加脚本
cat > /opt/nexus/scripts/add-worker-nodes.sh << 'EOF'
#!/bin/bash

# 工作节点列表
WORKER_NODES=(
    "192.168.1.20:nexus-worker-01"
    "192.168.1.21:nexus-worker-02" 
    "192.168.1.22:nexus-worker-03"
)

# 获取加入命令
JOIN_CMD=$(kubeadm token create --print-join-command)

echo "Generated join command: $JOIN_CMD"

# 在每个工作节点上执行加入命令
for node in "${WORKER_NODES[@]}"; do
    IFS=':' read -r ip hostname <<< "$node"
    echo "Adding worker node: $hostname ($ip)"
    
    ssh root@$ip "
        echo 'Joining cluster...'
        $JOIN_CMD
        echo 'Node $hostname joined successfully'
    "
    
    # 等待节点就绪
    echo "Waiting for node $hostname to be ready..."
    kubectl wait --for=condition=Ready node/$hostname --timeout=300s
    
    echo "Node $hostname is ready"
    echo "---"
done

echo "All worker nodes added successfully!"
kubectl get nodes -o wide
EOF

chmod +x /opt/nexus/scripts/add-worker-nodes.sh
```

### 手动添加每个工作节点
```bash
# 第二个工作节点（192.168.1.21）
kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
  --discovery-token-ca-cert-hash sha256:1234567890abcdef...

# 第三个工作节点（192.168.1.22）
kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
  --discovery-token-ca-cert-hash sha256:1234567890abcdef...
```

## 配置工作节点

### 设置节点标签
```bash
# 为工作节点添加角色标签
kubectl label node nexus-worker-01 node-role.kubernetes.io/worker=
kubectl label node nexus-worker-02 node-role.kubernetes.io/worker=
kubectl label node nexus-worker-03 node-role.kubernetes.io/worker=

# 添加Nexus特定标签
kubectl label node nexus-worker-01 nexus.io/node-type=worker nexus.io/zone=zone-a nexus.io/workload-type=compute
kubectl label node nexus-worker-02 nexus.io/node-type=worker nexus.io/zone=zone-b nexus.io/workload-type=compute
kubectl label node nexus-worker-03 nexus.io/node-type=worker nexus.io/zone=zone-c nexus.io/workload-type=compute

# 添加硬件特性标签（根据实际硬件配置）
kubectl label node nexus-worker-01 nexus.io/cpu-type=intel nexus.io/memory-size=large nexus.io/storage-type=ssd
kubectl label node nexus-worker-02 nexus.io/cpu-type=intel nexus.io/memory-size=large nexus.io/storage-type=ssd
kubectl label node nexus-worker-03 nexus.io/cpu-type=intel nexus.io/memory-size=large nexus.io/storage-type=ssd
```

### 配置节点资源限制
```bash
# 创建资源配置
cat > /tmp/worker-node-config.yaml << EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: worker-node-config
  namespace: kube-system
data:
  kubelet-config.yaml: |
    apiVersion: kubelet.config.k8s.io/v1beta1
    kind: KubeletConfiguration
    maxPods: 110
    podPidsLimit: 4096
    systemReserved:
      cpu: "1000m"
      memory: "2Gi"
      ephemeral-storage: "10Gi"
    kubeReserved:
      cpu: "1000m"
      memory: "2Gi"
      ephemeral-storage: "10Gi"
    evictionHard:
      memory.available: "1Gi"
      nodefs.available: "10%"
      imagefs.available: "10%"
    evictionSoft:
      memory.available: "2Gi"
      nodefs.available: "15%"
      imagefs.available: "15%"
    evictionSoftGracePeriod:
      memory.available: "2m"
      nodefs.available: "2m"
      imagefs.available: "2m"
EOF

kubectl apply -f /tmp/worker-node-config.yaml
```

## 部署节点监控

### 安装Node Exporter
```bash
cat > /tmp/node-exporter.yaml << EOF
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: kube-system
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true
      nodeSelector:
        nexus.io/node-type: worker
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.5.0
        args:
        - --path.procfs=/host/proc
        - --path.sysfs=/host/sys
        - --path.rootfs=/host/root
        - --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)
        ports:
        - containerPort: 9100
          hostPort: 9100
          name: metrics
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
        - name: root
          mountPath: /host/root
          readOnly: true
        resources:
          limits:
            cpu: 200m
            memory: 200Mi
          requests:
            cpu: 100m
            memory: 100Mi
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
      - name: root
        hostPath:
          path: /
      tolerations:
      - operator: Exists
        effect: NoSchedule
---
apiVersion: v1
kind: Service
metadata:
  name: node-exporter
  namespace: kube-system
  labels:
    app: node-exporter
spec:
  type: ClusterIP
  ports:
  - port: 9100
    targetPort: 9100
    name: metrics
  selector:
    app: node-exporter
EOF

kubectl apply -f /tmp/node-exporter.yaml
```

## 测试工作节点

### 部署测试工作负载
```bash
# 创建测试部署
cat > /tmp/worker-test.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-test
  namespace: default
spec:
  replicas: 6
  selector:
    matchLabels:
      app: worker-test
  template:
    metadata:
      labels:
        app: worker-test
    spec:
      nodeSelector:
        nexus.io/node-type: worker
      containers:
      - name: nginx
        image: nginx:1.20
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: worker-test-service
  namespace: default
spec:
  selector:
    app: worker-test
  ports:
  - port: 80
    targetPort: 80
  type: NodePort
EOF

kubectl apply -f /tmp/worker-test.yaml
```

### 验证Pod分布
```bash
# 检查Pod分布情况
kubectl get pods -o wide -l app=worker-test

# 检查服务状态
kubectl get service worker-test-service

# 测试服务访问
NODE_PORT=$(kubectl get service worker-test-service -o jsonpath='{.spec.ports[0].nodePort}')
for node in 192.168.1.20 192.168.1.21 192.168.1.22; do
    echo "Testing $node:$NODE_PORT"
    curl -s http://$node:$NODE_PORT | grep "Welcome to nginx"
done
```

## 配置工作节点存储

### 配置本地存储
```bash
# 在每个工作节点上创建本地存储目录
for node in nexus-worker-01 nexus-worker-02 nexus-worker-03; do
    ssh root@$node "
        mkdir -p /opt/nexus/local-storage/{pv1,pv2,pv3}
        chmod 755 /opt/nexus/local-storage/*
    "
done

# 创建本地存储类
cat > /tmp/local-storage-class.yaml << EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nexus-local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nexus-local-pv-01
spec:
  capacity:
    storage: 100Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: nexus-local-storage
  local:
    path: /opt/nexus/local-storage/pv1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - nexus-worker-01
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nexus-local-pv-02
spec:
  capacity:
    storage: 100Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: nexus-local-storage
  local:
    path: /opt/nexus/local-storage/pv2
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - nexus-worker-02
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nexus-local-pv-03
spec:
  capacity:
    storage: 100Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: nexus-local-storage
  local:
    path: /opt/nexus/local-storage/pv3
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - nexus-worker-03
EOF

kubectl apply -f /tmp/local-storage-class.yaml
```

## 工作节点优化

### 性能调优
```bash
# 在每个工作节点上执行性能调优
for node in nexus-worker-01 nexus-worker-02 nexus-worker-03; do
    ssh root@$node "
        # CPU调优
        echo 'performance' > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
        
        # 内存调优
        echo 1 > /proc/sys/vm/drop_caches
        
        # 网络调优
        echo 32768 > /proc/sys/net/core/rps_sock_flow_entries
        echo 32768 > /proc/sys/net/core/netdev_max_backlog
        
        # 磁盘I/O调优
        echo mq-deadline > /sys/block/sda/queue/scheduler
        echo 256 > /sys/block/sda/queue/nr_requests
    "
done
```

### 配置资源监控
```bash
# 创建工作节点资源监控脚本
cat > /opt/nexus/scripts/worker-node-monitor.sh << 'EOF'
#!/bin/bash

echo "=== Worker Nodes Resource Monitor ==="
echo "Date: $(date)"
echo

# 检查工作节点状态
echo "=== Worker Nodes Status ==="
kubectl get nodes -l nexus.io/node-type=worker -o wide

echo
echo "=== Worker Nodes Resource Usage ==="
kubectl top nodes -l nexus.io/node-type=worker 2>/dev/null || echo "Metrics server not available"

echo
echo "=== Pods on Worker Nodes ==="
kubectl get pods --all-namespaces -o wide --field-selector spec.nodeName!=nexus-master-01,spec.nodeName!=nexus-master-02,spec.nodeName!=nexus-master-03

echo
echo "=== Node Capacity and Allocatable ==="
for node in nexus-worker-01 nexus-worker-02 nexus-worker-03; do
    echo "Node: $node"
    kubectl describe node $node | grep -A 10 "Capacity:\|Allocatable:"
    echo "---"
done
EOF

chmod +x /opt/nexus/scripts/worker-node-monitor.sh
```

## 故障排查

### 常见问题及解决方案

#### 1. 工作节点加入失败
```bash
# 检查token有效性
kubeadm token list

# 检查网络连通性
ping 192.168.1.100

# 检查防火墙设置
iptables -L

# 重新生成加入命令
kubeadm token create --print-join-command
```

#### 2. Pod无法调度到工作节点
```bash
# 检查节点状态
kubectl describe node nexus-worker-01

# 检查节点污点
kubectl get nodes -o json | jq '.items[].spec.taints'

# 检查资源限制
kubectl describe node nexus-worker-01 | grep -A 10 "Allocated resources"
```

#### 3. 网络连接问题
```bash
# 检查CNI插件状态
kubectl get pods -n kube-flannel-system

# 检查网络接口
ip addr show

# 重启网络服务
systemctl restart networking
```

### 节点维护操作
```bash
# 安全驱逐节点上的Pod
kubectl drain nexus-worker-01 --ignore-daemonsets --delete-emptydir-data

# 标记节点为不可调度
kubectl cordon nexus-worker-01

# 恢复节点调度
kubectl uncordon nexus-worker-01

# 从集群中移除节点
kubectl delete node nexus-worker-01
```

## 验证工作节点集群

### 最终验证检查清单
```bash
# 1. 检查所有节点状态
kubectl get nodes -o wide

# 2. 检查节点标签
kubectl get nodes --show-labels

# 3. 检查Pod分布
kubectl get pods --all-namespaces -o wide

# 4. 检查资源使用情况
kubectl top nodes

# 5. 测试工作负载调度
kubectl run test-pod --image=nginx --restart=Never
kubectl get pod test-pod -o wide
kubectl delete pod test-pod

# 6. 检查存储
kubectl get pv
kubectl get storageclass

# 7. 检查监控
kubectl get pods -n kube-system -l app=node-exporter
```

### 清理测试资源
```bash
# 清理测试部署
kubectl delete -f /tmp/worker-test.yaml
```

## 下一步
完成工作节点添加后，继续执行[步骤4：存储集群部署](step-04-storage-cluster-deployment.md)。
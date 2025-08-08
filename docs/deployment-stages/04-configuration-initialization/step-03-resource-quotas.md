# 步骤3：资源配额配置

## 概述
配置Kubernetes资源配额和限制范围，确保Nexus平台各组件合理使用集群资源，防止资源争抢和系统过载。

## 资源管理架构

### 资源分层管理
```
Nexus资源管理分层
├── 集群级别 (Cluster Level)
│   ├── 节点资源总量
│   └── 集群资源预留
├── 命名空间级别 (Namespace Level)
│   ├── ResourceQuota (资源配额)
│   └── LimitRange (限制范围)
├── 工作负载级别 (Workload Level)
│   ├── Requests (资源请求)
│   └── Limits (资源限制)
└── Pod级别 (Pod Level)
    ├── 容器资源限制
    └── 初始化容器限制
```

### 资源配额策略
```
资源配额原则
├── 按环境分配 (Environment-based)
│   ├── 生产环境：60%集群资源
│   ├── 测试环境：25%集群资源
│   └── 开发环境：15%集群资源
├── 按组件分配 (Component-based)
│   ├── 核心服务：40%命名空间资源
│   ├── 基础设施：35%命名空间资源
│   └── 应用服务：25%命名空间资源
├── 按优先级分配 (Priority-based)
│   ├── 关键服务：保证资源
│   ├── 重要服务：弹性资源
│   └── 一般服务：共享资源
└── 动态调整 (Dynamic Adjustment)
    ├── 基于负载自动扩缩容
    └── 基于时间段资源调度
```

## 集群资源规划

### 集群资源总览
```bash
# 查看集群资源总量
kubectl describe nodes | grep -A 5 "Capacity:"
kubectl top nodes

# 计算可分配资源
cat > /opt/nexus/scripts/cluster-resource-summary.sh << 'EOF'
#!/bin/bash

echo "=== Nexus集群资源总览 ==="
echo "Date: $(date)"
echo

# 获取节点资源信息
echo "=== 节点资源统计 ==="
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu,MEMORY:.status.capacity.memory,STORAGE:.status.capacity.ephemeral-storage

# 计算总资源
TOTAL_CPU=$(kubectl get nodes -o jsonpath='{.items[*].status.capacity.cpu}' | tr ' ' '\n' | awk '{sum += $1} END {print sum}')
TOTAL_MEMORY=$(kubectl get nodes -o jsonpath='{.items[*].status.capacity.memory}' | tr ' ' '\n' | sed 's/Ki$//' | awk '{sum += $1} END {printf "%.0fGi\n", sum/1024/1024}')

echo "集群总CPU: ${TOTAL_CPU} cores"
echo "集群总内存: ${TOTAL_MEMORY}"

# 计算已分配资源
echo "=== 资源分配统计 ==="
kubectl describe nodes | grep -A 5 "Allocated resources:" | grep -E "(cpu|memory)" | awk '{print $1, $2, $3}'

echo "=== 命名空间资源使用 ==="
kubectl top pods --all-namespaces | awk 'NR>1 {cpu[$1]+=$3; mem[$1]+=$4} END {for(ns in cpu) printf "%-20s CPU: %s, Memory: %s\n", ns, cpu[ns], mem[ns]}'

echo "=== 集群资源总览完成 ==="
EOF

chmod +x /opt/nexus/scripts/cluster-resource-summary.sh
```

### 资源预留配置
```bash
# 为系统组件预留资源
cat > /tmp/system-resource-reservation.yaml << EOF
# 系统资源预留配置
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexus-resource-reservation
  namespace: kube-system
data:
  # 为kubelet预留资源
  kubelet-reserved: |
    cpu: 200m
    memory: 512Mi
    ephemeral-storage: 10Gi
  
  # 为系统进程预留资源
  system-reserved: |
    cpu: 200m
    memory: 512Mi
    ephemeral-storage: 10Gi
  
  # 驱逐阈值
  eviction-hard: |
    memory.available: 1Gi
    nodefs.available: 10%
    imagefs.available: 15%
  
  # 驱逐软阈值
  eviction-soft: |
    memory.available: 1.5Gi
    nodefs.available: 15%
    imagefs.available: 20%
  
  # 驱逐软阈值宽限期
  eviction-soft-grace-period: |
    memory.available: 2m
    nodefs.available: 2m
    imagefs.available: 2m
EOF

kubectl apply -f /tmp/system-resource-reservation.yaml
```

## 核心系统资源配额

### Nexus系统命名空间资源配额
```bash
cat > /tmp/nexus-system-quota.yaml << EOF
# Nexus系统命名空间资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-system-quota
  namespace: nexus-system
spec:
  hard:
    # 计算资源配额
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.cpu: "16"
    limits.memory: 32Gi
    
    # 存储资源配额
    requests.storage: 500Gi
    persistentvolumeclaims: "20"
    
    # 对象数量配额
    pods: "50"
    services: "20"
    secrets: "30"
    configmaps: "30"
    
    # 网络资源配额
    services.nodeports: "5"
    services.loadbalancers: "3"
    
    # 扩展资源配额
    count/deployments.apps: "15"
    count/statefulsets.apps: "10"
    count/jobs.batch: "20"
---
# Nexus系统限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-system-limits
  namespace: nexus-system
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 200m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 256Mi
    max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 100Gi
    min:
      storage: 1Gi
EOF

kubectl apply -f /tmp/nexus-system-quota.yaml
```

### 监控系统资源配额
```bash
cat > /tmp/nexus-monitoring-quota.yaml << EOF
# 监控系统资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-monitoring-quota
  namespace: nexus-monitoring
spec:
  hard:
    # 计算资源配额
    requests.cpu: "6"
    requests.memory: 12Gi
    limits.cpu: "12"
    limits.memory: 24Gi
    
    # 存储资源配额
    requests.storage: 1Ti
    persistentvolumeclaims: "15"
    
    # 对象数量配额
    pods: "30"
    services: "15"
    secrets: "20"
    configmaps: "25"
    
    # 扩展资源配额
    count/deployments.apps: "10"
    count/statefulsets.apps: "5"
    count/servicemonitors.monitoring.coreos.com: "50"
    count/prometheusrules.monitoring.coreos.com: "20"
---
# 监控系统限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-monitoring-limits
  namespace: nexus-monitoring
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "8"
      memory: 16Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 500m
      memory: 1Gi
    defaultRequest:
      cpu: 200m
      memory: 512Mi
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 500Gi
    min:
      storage: 10Gi
EOF

kubectl apply -f /tmp/nexus-monitoring-quota.yaml
```

### 日志系统资源配额
```bash
cat > /tmp/nexus-logging-quota.yaml << EOF
# 日志系统资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-logging-quota
  namespace: nexus-logging
spec:
  hard:
    # 计算资源配额
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    
    # 存储资源配额
    requests.storage: 3Ti
    persistentvolumeclaims: "20"
    
    # 对象数量配额
    pods: "40"
    services: "10"
    secrets: "15"
    configmaps: "20"
    
    # 扩展资源配额
    count/deployments.apps: "8"
    count/statefulsets.apps: "6"
    count/daemonsets.apps: "3"
---
# 日志系统限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-logging-limits
  namespace: nexus-logging
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "8"
      memory: 16Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 1000m
      memory: 2Gi
    defaultRequest:
      cpu: 500m
      memory: 1Gi
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 1Ti
    min:
      storage: 50Gi
EOF

kubectl apply -f /tmp/nexus-logging-quota.yaml
```

### Harbor镜像仓库资源配额
```bash
cat > /tmp/harbor-system-quota.yaml << EOF
# Harbor系统资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: harbor-system-quota
  namespace: harbor-system
spec:
  hard:
    # 计算资源配额
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    
    # 存储资源配额
    requests.storage: 2Ti
    persistentvolumeclaims: "10"
    
    # 对象数量配额
    pods: "25"
    services: "10"
    secrets: "15"
    configmaps: "15"
    
    # 扩展资源配额
    count/deployments.apps: "8"
    count/statefulsets.apps: "3"
---
# Harbor系统限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: harbor-system-limits
  namespace: harbor-system
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 500m
      memory: 1Gi
    defaultRequest:
      cpu: 200m
      memory: 512Mi
    max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 1Ti
    min:
      storage: 50Gi
EOF

kubectl apply -f /tmp/harbor-system-quota.yaml
```

## 环境级别资源配额

### 开发环境资源配额
```bash
cat > /tmp/nexus-dev-quota.yaml << EOF
# 开发环境资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-dev-quota
  namespace: nexus-dev
spec:
  hard:
    # 计算资源配额（相对宽松）
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    
    # 存储资源配额
    requests.storage: 200Gi
    persistentvolumeclaims: "20"
    
    # 对象数量配额
    pods: "50"
    services: "20"
    secrets: "30"
    configmaps: "30"
    
    # 网络资源配额
    services.nodeports: "10"
    
    # 扩展资源配额
    count/deployments.apps: "20"
    count/jobs.batch: "30"
---
# 开发环境限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-dev-limits
  namespace: nexus-dev
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 200m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 256Mi
    max:
      cpu: "1"
      memory: 2Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 50Gi
    min:
      storage: 1Gi
EOF

# 创建开发环境命名空间并应用配额
kubectl create namespace nexus-dev --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace nexus-dev nexus.io/environment=dev
kubectl apply -f /tmp/nexus-dev-quota.yaml
```

### 测试环境资源配额
```bash
cat > /tmp/nexus-test-quota.yaml << EOF
# 测试环境资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-test-quota
  namespace: nexus-test
spec:
  hard:
    # 计算资源配额（中等限制）
    requests.cpu: "6"
    requests.memory: 12Gi
    limits.cpu: "12"
    limits.memory: 24Gi
    
    # 存储资源配额
    requests.storage: 500Gi
    persistentvolumeclaims: "15"
    
    # 对象数量配额
    pods: "40"
    services: "15"
    secrets: "25"
    configmaps: "25"
    
    # 网络资源配额
    services.nodeports: "5"
    
    # 扩展资源配额
    count/deployments.apps: "15"
    count/jobs.batch: "20"
---
# 测试环境限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-test-limits
  namespace: nexus-test
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 300m
      memory: 768Mi
    defaultRequest:
      cpu: 150m
      memory: 384Mi
    max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 10m
      memory: 64Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 100Gi
    min:
      storage: 5Gi
EOF

# 创建测试环境命名空间并应用配额
kubectl create namespace nexus-test --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace nexus-test nexus.io/environment=test
kubectl apply -f /tmp/nexus-test-quota.yaml
```

### 生产环境资源配额
```bash
cat > /tmp/nexus-prod-quota.yaml << EOF
# 生产环境资源配额
apiVersion: v1
kind: ResourceQuota
metadata:
  name: nexus-prod-quota
  namespace: nexus-prod
spec:
  hard:
    # 计算资源配额（严格限制）
    requests.cpu: "16"
    requests.memory: 32Gi
    limits.cpu: "32"
    limits.memory: 64Gi
    
    # 存储资源配额
    requests.storage: 2Ti
    persistentvolumeclaims: "30"
    
    # 对象数量配额
    pods: "100"
    services: "30"
    secrets: "50"
    configmaps: "50"
    
    # 网络资源配额
    services.nodeports: "3"
    services.loadbalancers: "5"
    
    # 扩展资源配额
    count/deployments.apps: "25"
    count/statefulsets.apps: "10"
    count/jobs.batch: "15"
---
# 生产环境限制范围
apiVersion: v1
kind: LimitRange
metadata:
  name: nexus-prod-limits
  namespace: nexus-prod
spec:
  limits:
  # Pod级别限制
  - type: Pod
    max:
      cpu: "8"
      memory: 16Gi
    min:
      cpu: 50m
      memory: 128Mi
  
  # 容器级别限制
  - type: Container
    default:
      cpu: 500m
      memory: 1Gi
    defaultRequest:
      cpu: 250m
      memory: 512Mi
    max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 50m
      memory: 128Mi
  
  # PVC限制
  - type: PersistentVolumeClaim
    max:
      storage: 500Gi
    min:
      storage: 10Gi
EOF

# 创建生产环境命名空间并应用配额
kubectl create namespace nexus-prod --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace nexus-prod nexus.io/environment=prod
kubectl apply -f /tmp/nexus-prod-quota.yaml
```

## 优先级类配置

### 创建Pod优先级类
```bash
cat > /tmp/nexus-priority-classes.yaml << EOF
# 关键系统服务优先级类
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: nexus-system-critical
value: 1000000
globalDefault: false
description: "Nexus关键系统服务优先级类"
---
# 重要基础设施服务优先级类
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: nexus-infrastructure-high
value: 100000
globalDefault: false
description: "Nexus重要基础设施服务优先级类"
---
# 普通应用服务优先级类
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: nexus-application-normal
value: 1000
globalDefault: true
description: "Nexus普通应用服务优先级类"
---
# 批处理任务优先级类
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: nexus-batch-low
value: 100
globalDefault: false
description: "Nexus批处理任务优先级类"
---
# 开发测试优先级类
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: nexus-dev-test-low
value: 10
globalDefault: false
description: "Nexus开发测试优先级类"
EOF

kubectl apply -f /tmp/nexus-priority-classes.yaml
```

### 为关键服务配置优先级
```bash
# 更新关键服务的优先级类
cat > /tmp/update-critical-services-priority.yaml << EOF
# 更新Nexus API服务优先级
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexus-api
  namespace: nexus-system
spec:
  template:
    spec:
      priorityClassName: nexus-system-critical
---
# 更新Prometheus优先级
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: prometheus-prometheus-stack-kube-prom-prometheus
  namespace: nexus-monitoring
spec:
  template:
    spec:
      priorityClassName: nexus-infrastructure-high
---
# 更新Elasticsearch优先级
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nexus-elasticsearch-master
  namespace: nexus-logging
spec:
  template:
    spec:
      priorityClassName: nexus-infrastructure-high
EOF

# 注意：实际部署时需要根据具体的Deployment/StatefulSet名称进行调整
# kubectl patch deployment nexus-api -n nexus-system -p '{"spec":{"template":{"spec":{"priorityClassName":"nexus-system-critical"}}}}'
```

## 资源监控和告警

### 创建资源配额监控规则
```bash
cat > /tmp/nexus-resource-quota-monitoring.yaml << EOF
# 资源配额监控规则
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexus-resource-quota-monitoring
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  groups:
  - name: nexus.resource-quota
    rules:
    - alert: NexusResourceQuotaExceeded
      expr: kube_resourcequota{resource="requests.cpu"} / kube_resourcequota{resource="limits.cpu"} > 0.9
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Nexus命名空间{{ $labels.namespace }}资源配额即将耗尽"
        description: "命名空间{{ $labels.namespace }}的CPU配额使用率超过90%"
    
    - alert: NexusMemoryQuotaExceeded
      expr: kube_resourcequota{resource="requests.memory"} / kube_resourcequota{resource="limits.memory"} > 0.9
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Nexus命名空间{{ $labels.namespace }}内存配额即将耗尽"
        description: "命名空间{{ $labels.namespace }}的内存配额使用率超过90%"
    
    - alert: NexusStorageQuotaExceeded
      expr: kube_resourcequota{resource="requests.storage"} / kube_resourcequota{resource="limits.storage"} > 0.85
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "Nexus命名空间{{ $labels.namespace }}存储配额即将耗尽"
        description: "命名空间{{ $labels.namespace }}的存储配额使用率超过85%"
    
    - alert: NexusPodCountExceeded
      expr: kube_resourcequota{resource="count/pods"} / kube_resourcequota{resource="hard.count/pods"} > 0.8
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Nexus命名空间{{ $labels.namespace }}Pod数量接近限制"
        description: "命名空间{{ $labels.namespace }}的Pod数量使用率超过80%"
    
    - alert: NexusNodeResourcePressure
      expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 0.9
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "节点{{ $labels.instance }}内存压力过高"
        description: "节点{{ $labels.instance }}内存使用率超过90%，可能影响Pod调度"
    
    - alert: NexusNodeDiskPressure
      expr: (1 - (node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"})) > 0.85
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "节点{{ $labels.instance }}磁盘空间不足"
        description: "节点{{ $labels.instance }}磁盘使用率超过85%"
EOF

kubectl apply -f /tmp/nexus-resource-quota-monitoring.yaml
```

## 资源配额管理工具

### 创建资源配额查看脚本
```bash
cat > /opt/nexus/scripts/resource-quota-status.sh << 'EOF'
#!/bin/bash

echo "=== Nexus资源配额状态 ==="
echo "Date: $(date)"
echo

# 显示所有命名空间的资源配额
echo "=== 命名空间资源配额概览 ==="
kubectl get resourcequotas --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,CPU-REQUESTS:.status.used.requests\.cpu,CPU-LIMITS:.status.used.limits\.cpu,MEMORY-REQUESTS:.status.used.requests\.memory,MEMORY-LIMITS:.status.used.limits\.memory

echo
echo "=== 详细资源配额状态 ==="

# 遍历所有有ResourceQuota的命名空间
for ns in $(kubectl get resourcequotas --all-namespaces -o jsonpath='{.items[*].metadata.namespace}' | tr ' ' '\n' | sort -u); do
    echo "--- 命名空间: $ns ---"
    kubectl describe resourcequota -n $ns
    echo
done

# 显示限制范围
echo "=== 限制范围概览 ==="
kubectl get limitranges --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,TYPE:.spec.limits[0].type,DEFAULT-CPU:.spec.limits[0].default.cpu,DEFAULT-MEMORY:.spec.limits[0].default.memory

echo "=== 资源配额状态查看完成 ==="
EOF

chmod +x /opt/nexus/scripts/resource-quota-status.sh
```

### 创建资源使用分析脚本
```bash
cat > /opt/nexus/scripts/resource-usage-analysis.sh << 'EOF'
#!/bin/bash

echo "=== Nexus资源使用分析 ==="
echo "Date: $(date)"
echo

# 分析集群整体资源使用
echo "=== 集群资源使用分析 ==="
kubectl top nodes
echo

# 分析各命名空间资源使用
echo "=== 命名空间资源使用排行 ==="
kubectl top pods --all-namespaces | awk 'NR>1 {cpu[$1]+=$3; mem[$1]+=$4} END {for(ns in cpu) printf "%-20s CPU: %s, Memory: %s\n", ns, cpu[ns], mem[ns]}' | sort -k3 -nr

echo

# 分析资源配额使用率
echo "=== 资源配额使用率分析 ==="
for ns in nexus-system nexus-monitoring nexus-logging harbor-system nexus-dev nexus-test nexus-prod; do
    if kubectl get namespace $ns >/dev/null 2>&1; then
        echo "--- 命名空间: $ns ---"
        
        # 获取CPU配额和使用量
        CPU_QUOTA=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].spec.hard.requests\.cpu}' 2>/dev/null)
        CPU_USED=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].status.used.requests\.cpu}' 2>/dev/null)
        
        # 获取内存配额和使用量
        MEM_QUOTA=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].spec.hard.requests\.memory}' 2>/dev/null)
        MEM_USED=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].status.used.requests\.memory}' 2>/dev/null)
        
        if [ -n "$CPU_QUOTA" ] && [ -n "$CPU_USED" ]; then
            echo "CPU配额: $CPU_QUOTA, 已使用: $CPU_USED"
        fi
        
        if [ -n "$MEM_QUOTA" ] && [ -n "$MEM_USED" ]; then
            echo "内存配额: $MEM_QUOTA, 已使用: $MEM_USED"
        fi
        
        # 获取Pod数量配额和使用量
        POD_QUOTA=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].spec.hard.pods}' 2>/dev/null)
        POD_USED=$(kubectl get resourcequota -n $ns -o jsonpath='{.items[0].status.used.pods}' 2>/dev/null)
        
        if [ -n "$POD_QUOTA" ] && [ -n "$POD_USED" ]; then
            echo "Pod配额: $POD_QUOTA, 已使用: $POD_USED"
        fi
        
        echo
    fi
done

echo "=== 资源使用分析完成 ==="
EOF

chmod +x /opt/nexus/scripts/resource-usage-analysis.sh
```

### 创建资源配额调整脚本
```bash
cat > /opt/nexus/scripts/adjust-resource-quota.sh << 'EOF'
#!/bin/bash

if [ $# -ne 4 ]; then
    echo "用法: $0 <命名空间> <资源类型> <配额值> <操作类型>"
    echo "示例: $0 nexus-dev requests.cpu 6 increase"
    echo "资源类型: requests.cpu, requests.memory, limits.cpu, limits.memory, requests.storage"
    echo "操作类型: increase, decrease, set"
    exit 1
fi

NAMESPACE=$1
RESOURCE_TYPE=$2
QUOTA_VALUE=$3
OPERATION=$4

echo "=== 调整资源配额 ==="
echo "命名空间: $NAMESPACE"
echo "资源类型: $RESOURCE_TYPE"
echo "配额值: $QUOTA_VALUE"
echo "操作类型: $OPERATION"
echo

# 检查命名空间是否存在
if ! kubectl get namespace $NAMESPACE >/dev/null 2>&1; then
    echo "错误: 命名空间 $NAMESPACE 不存在"
    exit 1
fi

# 检查ResourceQuota是否存在
QUOTA_NAME=$(kubectl get resourcequota -n $NAMESPACE -o jsonpath='{.items[0].metadata.name}' 2>/dev/null)
if [ -z "$QUOTA_NAME" ]; then
    echo "错误: 命名空间 $NAMESPACE 没有ResourceQuota"
    exit 1
fi

# 获取当前配额值
CURRENT_VALUE=$(kubectl get resourcequota $QUOTA_NAME -n $NAMESPACE -o jsonpath="{.spec.hard.$RESOURCE_TYPE}" 2>/dev/null)
echo "当前配额值: $CURRENT_VALUE"

# 确认操作
read -p "确认要执行此操作吗？(y/N): " confirm
if [ "$confirm" != "y" ] && [ "$confirm" != "Y" ]; then
    echo "操作已取消"
    exit 0
fi

# 执行配额调整
kubectl patch resourcequota $QUOTA_NAME -n $NAMESPACE --type='merge' -p="{\"spec\":{\"hard\":{\"$RESOURCE_TYPE\":\"$QUOTA_VALUE\"}}}"

if [ $? -eq 0 ]; then
    echo "✓ 资源配额调整成功"
    echo "新配额值: $QUOTA_VALUE"
else
    echo "✗ 资源配额调整失败"
    exit 1
fi

# 显示调整后的配额状态
echo
echo "=== 调整后的配额状态 ==="
kubectl describe resourcequota $QUOTA_NAME -n $NAMESPACE
EOF

chmod +x /opt/nexus/scripts/adjust-resource-quota.sh
```

## 自动扩缩容配置

### 水平Pod自动扩缩容(HPA)
```bash
cat > /tmp/nexus-hpa-configs.yaml << EOF
# Nexus API服务HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nexus-api-hpa
  namespace: nexus-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nexus-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
      - type: Pods
        value: 2
        periodSeconds: 60
      selectPolicy: Max
---
# Nexus UI服务HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nexus-ui-hpa
  namespace: nexus-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nexus-ui
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70
---
# Harbor Core服务HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: harbor-core-hpa
  namespace: harbor-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: harbor-core
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
EOF

kubectl apply -f /tmp/nexus-hpa-configs.yaml
```

### 垂直Pod自动扩缩容(VPA)
```bash
cat > /tmp/nexus-vpa-configs.yaml << EOF
# Nexus API服务VPA
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nexus-api-vpa
  namespace: nexus-system
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nexus-api
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: nexus-api
      minAllowed:
        cpu: 100m
        memory: 256Mi
      maxAllowed:
        cpu: "2"
        memory: 4Gi
      controlledResources: ["cpu", "memory"]
---
# Prometheus VPA
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: prometheus-vpa
  namespace: nexus-monitoring
spec:
  targetRef:
    apiVersion: apps/v1
    kind: StatefulSet
    name: prometheus-prometheus-stack-kube-prom-prometheus
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: prometheus
      minAllowed:
        cpu: 500m
        memory: 2Gi
      maxAllowed:
        cpu: "4"
        memory: 16Gi
      controlledResources: ["cpu", "memory"]
---
# Elasticsearch VPA
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: elasticsearch-vpa
  namespace: nexus-logging
spec:
  targetRef:
    apiVersion: apps/v1
    kind: StatefulSet
    name: nexus-elasticsearch-master
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: elasticsearch
      minAllowed:
        cpu: 1000m
        memory: 2Gi
      maxAllowed:
        cpu: "4"
        memory: 8Gi
      controlledResources: ["cpu", "memory"]
EOF

# 注意：需要先安装VPA组件
# kubectl apply -f /tmp/nexus-vpa-configs.yaml
```

## 资源配额验证和测试

### 创建资源配额验证脚本
```bash
cat > /opt/nexus/scripts/resource-quota-validation.sh << 'EOF'
#!/bin/bash

echo "=== Nexus资源配额配置验证 ==="
echo "Date: $(date)"
echo

# 1. 检查所有命名空间的ResourceQuota
echo "=== 检查ResourceQuota配置 ==="
EXPECTED_NAMESPACES=("nexus-system" "nexus-monitoring" "nexus-logging" "harbor-system" "nexus-dev" "nexus-test" "nexus-prod")

for ns in "${EXPECTED_NAMESPACES[@]}"; do
    if kubectl get namespace $ns >/dev/null 2>&1; then
        quota_count=$(kubectl get resourcequota -n $ns --no-headers 2>/dev/null | wc -l)
        if [ $quota_count -gt 0 ]; then
            echo "✓ $ns 有ResourceQuota配置"
        else
            echo "✗ $ns 缺少ResourceQuota配置"
        fi
    else
        echo "⚠ $ns 命名空间不存在"
    fi
done

echo

# 2. 检查LimitRange配置
echo "=== 检查LimitRange配置 ==="
for ns in "${EXPECTED_NAMESPACES[@]}"; do
    if kubectl get namespace $ns >/dev/null 2>&1; then
        limit_count=$(kubectl get limitrange -n $ns --no-headers 2>/dev/null | wc -l)
        if [ $limit_count -gt 0 ]; then
            echo "✓ $ns 有LimitRange配置"
        else
            echo "✗ $ns 缺少LimitRange配置"
        fi
    fi
done

echo

# 3. 检查优先级类配置
echo "=== 检查优先级类配置 ==="
EXPECTED_PRIORITY_CLASSES=("nexus-system-critical" "nexus-infrastructure-high" "nexus-application-normal" "nexus-batch-low" "nexus-dev-test-low")

for pc in "${EXPECTED_PRIORITY_CLASSES[@]}"; do
    if kubectl get priorityclass $pc >/dev/null 2>&1; then
        echo "✓ 优先级类 $pc 存在"
    else
        echo "✗ 优先级类 $pc 不存在"
    fi
done

echo

# 4. 检查HPA配置
echo "=== 检查HPA配置 ==="
EXPECTED_HPAS=("nexus-system:nexus-api-hpa" "nexus-system:nexus-ui-hpa" "harbor-system:harbor-core-hpa")

for hpa_info in "${EXPECTED_HPAS[@]}"; do
    ns=$(echo $hpa_info | cut -d: -f1)
    hpa=$(echo $hpa_info | cut -d: -f2)
    
    if kubectl get hpa $hpa -n $ns >/dev/null 2>&1; then
        echo "✓ $ns/$hpa HPA配置存在"
    else
        echo "✗ $ns/$hpa HPA配置不存在"
    fi
done

echo

# 5. 测试资源配额限制
echo "=== 测试资源配额限制 ==="
echo "创建测试Pod验证资源限制..."

# 创建超出限制的测试Pod
cat > /tmp/test-resource-limit.yaml << EOF
apiVersion: v1
kind: Pod
metadata:
  name: resource-limit-test
  namespace: nexus-dev
spec:
  containers:
  - name: test-container
    image: busybox
    command: ["sleep", "60"]
    resources:
      requests:
        cpu: "10"  # 超出限制
        memory: 20Gi  # 超出限制
      limits:
        cpu: "10"
        memory: 20Gi
  restartPolicy: Never
EOF

# 尝试创建Pod（应该失败）
if kubectl apply -f /tmp/test-resource-limit.yaml 2>/dev/null; then
    echo "✗ 资源配额限制未生效（Pod创建成功）"
    kubectl delete pod resource-limit-test -n nexus-dev --ignore-not-found=true
else
    echo "✓ 资源配额限制正常工作（Pod创建被拒绝）"
fi

# 清理测试文件
rm -f /tmp/test-resource-limit.yaml

echo

# 6. 检查资源使用情况
echo "=== 检查资源使用情况 ==="
for ns in "${EXPECTED_NAMESPACES[@]}"; do
    if kubectl get namespace $ns >/dev/null 2>&1 && kubectl get resourcequota -n $ns >/dev/null 2>&1; then
        echo "--- 命名空间: $ns ---"
        kubectl get resourcequota -n $ns -o custom-columns=NAME:.metadata.name,CPU-USED:.status.used.requests\.cpu,CPU-HARD:.spec.hard.requests\.cpu,MEMORY-USED:.status.used.requests\.memory,MEMORY-HARD:.spec.hard.requests\.memory --no-headers
    fi
done

echo "=== 资源配额配置验证完成 ==="
EOF

chmod +x /opt/nexus/scripts/resource-quota-validation.sh

# 执行验证
/opt/nexus/scripts/resource-quota-validation.sh
```

## 资源配额备份和恢复

### 创建资源配额备份脚本
```bash
cat > /opt/nexus/scripts/resource-quota-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/resource-quotas"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p ${BACKUP_DIR}

echo "=== 开始资源配额备份 ==="
echo "备份时间: $(date)"
echo "备份目录: ${BACKUP_DIR}"

# 备份所有ResourceQuota
echo "备份ResourceQuota..."
kubectl get resourcequotas --all-namespaces -o yaml > ${BACKUP_DIR}/resourcequotas-${DATE}.yaml

# 备份所有LimitRange
echo "备份LimitRange..."
kubectl get limitranges --all-namespaces -o yaml > ${BACKUP_DIR}/limitranges-${DATE}.yaml

# 备份优先级类
echo "备份PriorityClass..."
kubectl get priorityclasses -o yaml > ${BACKUP_DIR}/priorityclasses-${DATE}.yaml

# 备份HPA配置
echo "备份HPA..."
kubectl get hpa --all-namespaces -o yaml > ${BACKUP_DIR}/hpa-${DATE}.yaml

# 备份VPA配置（如果存在）
if kubectl get crd verticalpodautoscalers.autoscaling.k8s.io >/dev/null 2>&1; then
    echo "备份VPA..."
    kubectl get vpa --all-namespaces -o yaml > ${BACKUP_DIR}/vpa-${DATE}.yaml
fi

# 创建备份清单
cat > ${BACKUP_DIR}/backup-manifest-${DATE}.txt << EOF
Nexus资源配额备份清单
备份时间: $(date)
备份文件:
- resourcequotas-${DATE}.yaml: 所有ResourceQuota配置
- limitranges-${DATE}.yaml: 所有LimitRange配置
- priorityclasses-${DATE}.yaml: 所有PriorityClass配置
- hpa-${DATE}.yaml: 所有HPA配置
- vpa-${DATE}.yaml: 所有VPA配置（如果存在）

备份统计:
ResourceQuota数量: $(kubectl get resourcequotas --all-namespaces --no-headers | wc -l)
LimitRange数量: $(kubectl get limitranges --all-namespaces --no-headers | wc -l)
PriorityClass数量: $(kubectl get priorityclasses --no-headers | wc -l)
HPA数量: $(kubectl get hpa --all-namespaces --no-headers | wc -l)
EOF

# 清理旧备份（保留30天）
find ${BACKUP_DIR} -name "*-$(date -d '30 days ago' +%Y%m%d)*" -delete 2>/dev/null

echo "=== 资源配额备份完成 ==="
echo "备份文件保存在: ${BACKUP_DIR}"
echo "备份清单: ${BACKUP_DIR}/backup-manifest-${DATE}.txt"
EOF

chmod +x /opt/nexus/scripts/resource-quota-backup.sh

# 配置定时备份
cat > /tmp/resource-quota-backup-cron << EOF
# Resource quota backup every day at 1:00 AM
0 1 * * * /opt/nexus/scripts/resource-quota-backup.sh >> /var/log/resource-quota-backup.log 2>&1
EOF

crontab /tmp/resource-quota-backup-cron
```

## 资源配额最佳实践

### 创建资源配额最佳实践文档
```bash
cat > /tmp/nexus-resource-quota-best-practices.md << 'EOF'
# Nexus平台资源配额最佳实践

## 资源配额设计原则

### 1. 分层管理原则
- **集群级别**：预留系统资源，防止资源耗尽
- **命名空间级别**：按环境和用途分配资源
- **工作负载级别**：设置合理的requests和limits
- **容器级别**：精确控制单个容器资源使用

### 2. 环境差异化原则
- **生产环境**：严格的资源限制，保证稳定性
- **测试环境**：中等限制，平衡性能和成本
- **开发环境**：相对宽松，便于开发调试

### 3. 动态调整原则
- **监控驱动**：基于实际使用情况调整配额
- **弹性扩缩**：配置HPA/VPA实现自动调整
- **预留缓冲**：为突发负载预留资源空间

## 资源配额配置建议

### CPU资源配置
```yaml
# 推荐的CPU配置比例
requests.cpu: limits.cpu = 1:2  # 为突发负载预留空间
```

### 内存资源配置
```yaml
# 推荐的内存配置比例
requests.memory: limits.memory = 1:1.5  # 内存不可压缩，比例相对保守
```

### 存储资源配置
```yaml
# 推荐的存储配置策略
- 数据存储：使用高性能存储类
- 日志存储：使用标准存储类
- 临时存储：使用本地存储
```

## 监控和告警配置

### 关键指标监控
- 资源配额使用率
- Pod调度失败率
- 节点资源压力
- 存储空间使用率

### 告警阈值设置
- CPU配额使用率 > 80%：警告
- 内存配额使用率 > 85%：警告
- 存储配额使用率 > 90%：严重
- Pod调度失败：立即告警

## 故障排查指南

### 常见问题
1. **Pod无法调度**：检查资源配额和节点资源
2. **应用性能下降**：检查资源限制是否过低
3. **资源浪费**：检查资源请求是否过高
4. **配额冲突**：检查多个配额策略的冲突

### 排查步骤
1. 查看资源配额状态
2. 检查Pod资源使用情况
3. 分析节点资源分配
4. 调整配额配置
5. 验证调整效果
EOF

cp /tmp/nexus-resource-quota-best-practices.md /opt/nexus/docs/
```

## 下一步
完成资源配额配置后，继续执行[步骤4：系统初始化](step-04-system-initialization.md)。

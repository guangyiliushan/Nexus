# Nexus 运维指南

本文档提供 Nexus 大数据操作系统平台在生产环境中的运维指导，包括部署、监控、备份、故障处理等关键运维操作。

## 🚀 生产环境部署

### 环境规划

#### 硬件要求

**最小配置**:
- **控制节点**: 3台，每台 8核CPU + 32GB内存 + 500GB SSD
- **计算节点**: 6台，每台 16核CPU + 64GB内存 + 2TB SSD + 4TB HDD
- **存储节点**: 6台，每台 8核CPU + 32GB内存 + 500GB SSD + 8TB HDD
- **网络**: 万兆以太网，建议双网卡绑定

**推荐配置**:
- **控制节点**: 3台，每台 16核CPU + 64GB内存 + 1TB NVMe SSD
- **计算节点**: 12台，每台 32核CPU + 128GB内存 + 4TB NVMe SSD + 8TB HDD
- **存储节点**: 12台，每台 16核CPU + 64GB内存 + 1TB NVMe SSD + 16TB HDD
- **网络**: 25G/40G 以太网，双网卡绑定 + InfiniBand (可选)

#### 网络规划

```
┌─────────────────────────────────────────────────────────────┐
│                    网络拓扑图                                │
├─────────────────────────────────────────────────────────────┤
│  管理网络 (192.168.1.0/24)  │  业务网络 (10.0.0.0/16)      │
├─────────────────────────────────────────────────────────────┤
│  存储网络 (172.16.0.0/16)   │  备份网络 (192.168.100.0/24) │
└─────────────────────────────────────────────────────────────┘
```

**网络配置建议**:
- **管理网络**: 用于 SSH、监控、日志收集
- **业务网络**: 用于应用服务通信、API 访问
- **存储网络**: 用于 HDFS、Ceph 数据传输
- **备份网络**: 用于数据备份和恢复

### Kubernetes 集群部署

#### 1. 准备工作

```bash
# 在所有节点上执行
# 关闭防火墙和 SELinux
systemctl stop firewalld
systemctl disable firewalld
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# 配置内核参数
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system

# 安装容器运行时 (containerd)
curl -fsSL https://download.docker.com/linux/centos/docker-ce.repo -o /etc/yum.repos.d/docker-ce.repo
yum install -y containerd.io
systemctl enable containerd
systemctl start containerd

# 配置 containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd
```

#### 2. 安装 Kubernetes

```bash
# 添加 Kubernetes 仓库
cat <<EOF | tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF

# 安装 kubelet、kubeadm、kubectl
yum install -y kubelet-1.28.0 kubeadm-1.28.0 kubectl-1.28.0 --disableexcludes=kubernetes
systemctl enable kubelet
```

#### 3. 初始化集群

```bash
# 在第一个控制节点上执行
kubeadm init --control-plane-endpoint="nexus-k8s-lb:6443" \
  --upload-certs \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12

# 配置 kubectl
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# 安装网络插件 (Flannel)
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

#### 4. 添加其他控制节点

```bash
# 在其他控制节点上执行 (使用 kubeadm init 输出的命令)
kubeadm join nexus-k8s-lb:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane --certificate-key <certificate-key>
```

#### 5. 添加工作节点

```bash
# 在工作节点上执行
kubeadm join nexus-k8s-lb:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

### Nexus 平台部署

#### 1. 创建命名空间

```bash
kubectl create namespace nexus-system
kubectl create namespace nexus-monitoring
kubectl create namespace nexus-storage
```

#### 2. 部署存储系统

**部署 Ceph 集群**:
```bash
# 使用 Rook Operator 部署 Ceph
kubectl apply -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/common.yaml
kubectl apply -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/operator.yaml

# 等待 Operator 就绪
kubectl -n rook-ceph get pods

# 部署 Ceph 集群
cat <<EOF | kubectl apply -f -
apiVersion: ceph.rook.io/v1
kind: CephCluster
metadata:
  name: rook-ceph
  namespace: rook-ceph
spec:
  cephVersion:
    image: quay.io/ceph/ceph:v17.2.6
  dataDirHostPath: /var/lib/rook
  mon:
    count: 3
    allowMultiplePerNode: false
  mgr:
    count: 2
  dashboard:
    enabled: true
  storage:
    useAllNodes: true
    useAllDevices: true
EOF
```

#### 3. 部署监控系统

```bash
# 使用 Helm 部署 Prometheus Stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace nexus-monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set grafana.persistence.enabled=true \
  --set grafana.persistence.size=20Gi
```

#### 4. 部署 Nexus 核心组件

```bash
# 使用 Helm 部署 Nexus
helm repo add nexus https://charts.nexus.io
helm repo update

# 创建配置文件
cat <<EOF > nexus-values.yaml
global:
  storageClass: "rook-ceph-block"
  
scheduler:
  replicas: 3
  resources:
    requests:
      cpu: "2000m"
      memory: "4Gi"
    limits:
      cpu: "4000m"
      memory: "8Gi"

monitor:
  replicas: 2
  resources:
    requests:
      cpu: "1000m"
      memory: "2Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"

console:
  replicas: 2
  ingress:
    enabled: true
    host: "nexus.company.com"
    tls:
      enabled: true

database:
  type: "postgresql"
  host: "postgres.nexus-system.svc.cluster.local"
  port: 5432
  database: "nexus"
  username: "nexus"
  password: "secure-password"

redis:
  host: "redis.nexus-system.svc.cluster.local"
  port: 6379
EOF

# 部署 Nexus
helm install nexus nexus/nexus \
  --namespace nexus-system \
  --values nexus-values.yaml
```

## 📊 监控和告警

### 监控指标配置

#### 1. Prometheus 配置

```yaml
# prometheus-config.yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "nexus-rules.yml"

scrape_configs:
  - job_name: 'nexus-scheduler'
    static_configs:
      - targets: ['nexus-scheduler:8080']
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'nexus-monitor'
    static_configs:
      - targets: ['nexus-monitor:8080']
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'hadoop-namenode'
    static_configs:
      - targets: ['hadoop-namenode:9870']
    metrics_path: '/jmx'
    scrape_interval: 30s

  - job_name: 'hadoop-datanode'
    static_configs:
      - targets: ['hadoop-datanode:9864']
    metrics_path: '/jmx'
    scrape_interval: 30s
```

#### 2. 告警规则配置

```yaml
# nexus-rules.yml
groups:
- name: nexus-cluster
  rules:
  - alert: NexusServiceDown
    expr: up{job=~"nexus-.*"} == 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Nexus 服务 {{ $labels.job }} 已停止"
      description: "服务 {{ $labels.job }} 在实例 {{ $labels.instance }} 上已停止超过 5 分钟"

  - alert: HighCPUUsage
    expr: (100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)) > 80
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "节点 {{ $labels.instance }} CPU 使用率过高"
      description: "节点 {{ $labels.instance }} CPU 使用率为 {{ $value }}%，持续时间超过 10 分钟"

  - alert: HighMemoryUsage
    expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "节点 {{ $labels.instance }} 内存使用率过高"
      description: "节点 {{ $labels.instance }} 内存使用率为 {{ $value }}%，持续时间超过 10 分钟"

  - alert: DiskSpaceLow
    expr: (1 - (node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"})) * 100 > 85
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "节点 {{ $labels.instance }} 磁盘空间不足"
      description: "节点 {{ $labels.instance }} 挂载点 {{ $labels.mountpoint }} 磁盘使用率为 {{ $value }}%"

- name: nexus-jobs
  rules:
  - alert: JobFailureRateHigh
    expr: (rate(nexus_jobs_failed_total[5m]) / rate(nexus_jobs_total[5m])) * 100 > 10
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "任务失败率过高"
      description: "过去 5 分钟内任务失败率为 {{ $value }}%，超过 10% 阈值"

  - alert: JobQueueTooLong
    expr: nexus_jobs_queued > 100
    for: 15m
    labels:
      severity: warning
    annotations:
      summary: "任务队列过长"
      description: "当前排队任务数量为 {{ $value }}，超过 100 个任务"

- name: hadoop-cluster
  rules:
  - alert: HDFSCapacityHigh
    expr: (hadoop_namenode_capacityused / hadoop_namenode_capacitytotal) * 100 > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "HDFS 存储使用率过高"
      description: "HDFS 存储使用率为 {{ $value }}%，超过 80% 阈值"

  - alert: HDFSDataNodeDown
    expr: hadoop_namenode_numdeaddatanodes > 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "HDFS DataNode 节点故障"
      description: "有 {{ $value }} 个 DataNode 节点处于故障状态"
```

### Grafana 仪表板

#### 1. 集群概览仪表板

```json
{
  "dashboard": {
    "title": "Nexus 集群概览",
    "panels": [
      {
        "title": "集群状态",
        "type": "stat",
        "targets": [
          {
            "expr": "count(up{job=~\"nexus-.*\"} == 1)",
            "legendFormat": "运行中服务"
          },
          {
            "expr": "count(up{job=~\"nexus-.*\"} == 0)",
            "legendFormat": "故障服务"
          }
        ]
      },
      {
        "title": "CPU 使用率",
        "type": "graph",
        "targets": [
          {
            "expr": "100 - (avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "集群平均 CPU 使用率"
          }
        ]
      },
      {
        "title": "内存使用率",
        "type": "graph",
        "targets": [
          {
            "expr": "(1 - (avg(node_memory_MemAvailable_bytes) / avg(node_memory_MemTotal_bytes))) * 100",
            "legendFormat": "集群平均内存使用率"
          }
        ]
      },
      {
        "title": "任务统计",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(nexus_jobs_total[5m])",
            "legendFormat": "任务提交速率"
          },
          {
            "expr": "rate(nexus_jobs_completed_total[5m])",
            "legendFormat": "任务完成速率"
          },
          {
            "expr": "rate(nexus_jobs_failed_total[5m])",
            "legendFormat": "任务失败速率"
          }
        ]
      }
    ]
  }
}
```

## 🔄 备份和恢复

### 数据备份策略

#### 1. 数据库备份

```bash
#!/bin/bash
# backup-database.sh

BACKUP_DIR="/backup/database"
DATE=$(date +%Y%m%d_%H%M%S)
DB_HOST="postgres.nexus-system.svc.cluster.local"
DB_NAME="nexus"
DB_USER="nexus"

# 创建备份目录
mkdir -p $BACKUP_DIR

# 执行数据库备份
kubectl exec -n nexus-system postgres-0 -- pg_dump \
  -h $DB_HOST -U $DB_USER -d $DB_NAME \
  --no-password --clean --if-exists \
  > $BACKUP_DIR/nexus_db_$DATE.sql

# 压缩备份文件
gzip $BACKUP_DIR/nexus_db_$DATE.sql

# 删除 7 天前的备份
find $BACKUP_DIR -name "nexus_db_*.sql.gz" -mtime +7 -delete

echo "数据库备份完成: nexus_db_$DATE.sql.gz"
```

#### 2. 配置备份

```bash
#!/bin/bash
# backup-config.sh

BACKUP_DIR="/backup/config"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份 Kubernetes 配置
kubectl get all -n nexus-system -o yaml > $BACKUP_DIR/k8s_resources_$DATE.yaml
kubectl get configmaps -n nexus-system -o yaml > $BACKUP_DIR/configmaps_$DATE.yaml
kubectl get secrets -n nexus-system -o yaml > $BACKUP_DIR/secrets_$DATE.yaml

# 备份 Helm 配置
helm get values nexus -n nexus-system > $BACKUP_DIR/helm_values_$DATE.yaml

# 压缩备份文件
tar -czf $BACKUP_DIR/config_backup_$DATE.tar.gz $BACKUP_DIR/*_$DATE.yaml

# 删除临时文件
rm $BACKUP_DIR/*_$DATE.yaml

echo "配置备份完成: config_backup_$DATE.tar.gz"
```

#### 3. HDFS 数据备份

```bash
#!/bin/bash
# backup-hdfs.sh

BACKUP_DIR="/backup/hdfs"
DATE=$(date +%Y%m%d_%H%M%S)
HDFS_BACKUP_PATH="/backup/hdfs_$DATE"

# 创建备份目录
mkdir -p $BACKUP_DIR

# 执行 HDFS 备份
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode enter
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -saveNamespace

# 复制 NameNode 元数据
kubectl cp nexus-system/hadoop-namenode-0:/hadoop/dfs/name $BACKUP_DIR/namenode_$DATE

# 退出安全模式
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode leave

# 压缩备份
tar -czf $BACKUP_DIR/hdfs_metadata_$DATE.tar.gz -C $BACKUP_DIR namenode_$DATE

# 清理临时文件
rm -rf $BACKUP_DIR/namenode_$DATE

echo "HDFS 元数据备份完成: hdfs_metadata_$DATE.tar.gz"
```

### 自动备份配置

```yaml
# backup-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nexus-backup
  namespace: nexus-system
spec:
  schedule: "0 2 * * *"  # 每天凌晨 2 点执行
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: nexus/backup-tools:latest
            command:
            - /bin/bash
            - -c
            - |
              # 执行数据库备份
              /scripts/backup-database.sh
              
              # 执行配置备份
              /scripts/backup-config.sh
              
              # 执行 HDFS 备份
              /scripts/backup-hdfs.sh
              
              # 上传到对象存储
              aws s3 sync /backup s3://nexus-backup/$(date +%Y/%m/%d)/
            volumeMounts:
            - name: backup-scripts
              mountPath: /scripts
            - name: backup-storage
              mountPath: /backup
          volumes:
          - name: backup-scripts
            configMap:
              name: backup-scripts
              defaultMode: 0755
          - name: backup-storage
            persistentVolumeClaim:
              claimName: backup-pvc
          restartPolicy: OnFailure
```

### 数据恢复流程

#### 1. 数据库恢复

```bash
#!/bin/bash
# restore-database.sh

BACKUP_FILE=$1
DB_HOST="postgres.nexus-system.svc.cluster.local"
DB_NAME="nexus"
DB_USER="nexus"

if [ -z "$BACKUP_FILE" ]; then
    echo "用法: $0 <backup_file.sql.gz>"
    exit 1
fi

# 解压备份文件
gunzip -c $BACKUP_FILE > /tmp/restore.sql

# 停止 Nexus 服务
kubectl scale deployment -n nexus-system --replicas=0 \
  nexus-scheduler nexus-monitor nexus-console

# 恢复数据库
kubectl exec -i -n nexus-system postgres-0 -- psql \
  -h $DB_HOST -U $DB_USER -d $DB_NAME < /tmp/restore.sql

# 重启 Nexus 服务
kubectl scale deployment -n nexus-system --replicas=3 \
  nexus-scheduler nexus-monitor nexus-console

# 清理临时文件
rm /tmp/restore.sql

echo "数据库恢复完成"
```

#### 2. 配置恢复

```bash
#!/bin/bash
# restore-config.sh

BACKUP_FILE=$1

if [ -z "$BACKUP_FILE" ]; then
    echo "用法: $0 <config_backup.tar.gz>"
    exit 1
fi

# 解压备份文件
tar -xzf $BACKUP_FILE -C /tmp/

# 恢复 Kubernetes 资源
kubectl apply -f /tmp/k8s_resources_*.yaml
kubectl apply -f /tmp/configmaps_*.yaml
kubectl apply -f /tmp/secrets_*.yaml

# 清理临时文件
rm -rf /tmp/k8s_resources_*.yaml /tmp/configmaps_*.yaml /tmp/secrets_*.yaml

echo "配置恢复完成"
```

## 🔧 日常维护

### 系统健康检查

#### 1. 自动健康检查脚本

```bash
#!/bin/bash
# health-check.sh

echo "=== Nexus 系统健康检查 ==="
echo "检查时间: $(date)"
echo

# 检查 Kubernetes 集群状态
echo "1. Kubernetes 集群状态:"
kubectl get nodes
echo

# 检查 Nexus 服务状态
echo "2. Nexus 服务状态:"
kubectl get pods -n nexus-system
echo

# 检查资源使用情况
echo "3. 资源使用情况:"
kubectl top nodes
echo

# 检查存储状态
echo "4. 存储状态:"
kubectl get pv,pvc -n nexus-system
echo

# 检查 HDFS 状态
echo "5. HDFS 状态:"
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -report
echo

# 检查数据库连接
echo "6. 数据库连接:"
kubectl exec -n nexus-system postgres-0 -- pg_isready
echo

# 检查告警状态
echo "7. 当前告警:"
curl -s http://alertmanager.nexus-monitoring.svc.cluster.local:9093/api/v1/alerts | jq '.data[] | select(.status.state == "active")'
echo

echo "=== 健康检查完成 ==="
```

### 性能优化

#### 1. JVM 调优

```yaml
# hadoop-namenode-jvm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hadoop-namenode-jvm-config
  namespace: nexus-system
data:
  hadoop-env.sh: |
    export HADOOP_NAMENODE_OPTS="
      -Xms8g -Xmx8g
      -XX:+UseG1GC
      -XX:G1HeapRegionSize=32m
      -XX:+UseG1MixedGCCountTarget=8
      -XX:+UseStringDeduplication
      -XX:+PrintGCDetails
      -XX:+PrintGCTimeStamps
      -XX:+PrintGCApplicationStoppedTime
      -Xloggc:/var/log/hadoop/gc-namenode.log
      -XX:+UseGCLogFileRotation
      -XX:NumberOfGCLogFiles=10
      -XX:GCLogFileSize=10M
    "
```

#### 2. 数据库优化

```sql
-- postgresql-optimization.sql

-- 调整连接池大小
ALTER SYSTEM SET max_connections = 200;
ALTER SYSTEM SET shared_buffers = '4GB';
ALTER SYSTEM SET effective_cache_size = '12GB';
ALTER SYSTEM SET work_mem = '256MB';
ALTER SYSTEM SET maintenance_work_mem = '1GB';

-- 优化检查点
ALTER SYSTEM SET checkpoint_completion_target = 0.9;
ALTER SYSTEM SET wal_buffers = '64MB';
ALTER SYSTEM SET default_statistics_target = 100;

-- 启用查询计划缓存
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';

-- 重新加载配置
SELECT pg_reload_conf();
```

### 日志管理

#### 1. 日志收集配置

```yaml
# fluentd-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
  namespace: nexus-system
data:
  fluent.conf: |
    <source>
      @type tail
      path /var/log/containers/nexus-*.log
      pos_file /var/log/fluentd-nexus.log.pos
      tag nexus.*
      format json
      time_key time
      time_format %Y-%m-%dT%H:%M:%S.%NZ
    </source>
    
    <filter nexus.**>
      @type parser
      key_name log
      reserve_data true
      <parse>
        @type json
      </parse>
    </filter>
    
    <match nexus.**>
      @type elasticsearch
      host elasticsearch.nexus-monitoring.svc.cluster.local
      port 9200
      index_name nexus-logs
      type_name _doc
      <buffer>
        @type file
        path /var/log/fluentd-buffers/nexus.buffer
        flush_mode interval
        flush_interval 10s
        chunk_limit_size 10M
        queue_limit_length 32
        retry_max_interval 30
        retry_forever true
      </buffer>
    </match>
```

#### 2. 日志轮转配置

```bash
# /etc/logrotate.d/nexus
/var/log/nexus/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 644 nexus nexus
    postrotate
        systemctl reload nexus-scheduler
        systemctl reload nexus-monitor
    endscript
}
```

## 🚨 故障处理

### 常见故障处理流程

#### 1. 服务无响应

```bash
# 检查服务状态
kubectl get pods -n nexus-system | grep nexus-scheduler

# 查看服务日志
kubectl logs -n nexus-system deployment/nexus-scheduler --tail=100

# 检查资源使用
kubectl top pods -n nexus-system

# 重启服务
kubectl rollout restart deployment/nexus-scheduler -n nexus-system
```

#### 2. 数据库连接问题

```bash
# 检查数据库状态
kubectl exec -n nexus-system postgres-0 -- pg_isready

# 查看数据库日志
kubectl logs -n nexus-system postgres-0 --tail=100

# 检查连接数
kubectl exec -n nexus-system postgres-0 -- psql -c "SELECT count(*) FROM pg_stat_activity;"

# 重启数据库
kubectl delete pod -n nexus-system postgres-0
```

#### 3. HDFS 故障处理

```bash
# 检查 HDFS 状态
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -report

# 进入安全模式
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode enter

# 检查文件系统
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs fsck /

# 修复文件系统
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs fsck / -delete-corrupted

# 退出安全模式
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode leave
```

### 应急响应预案

#### 1. 服务完全不可用

```bash
#!/bin/bash
# emergency-recovery.sh

echo "开始应急恢复流程..."

# 1. 检查集群状态
kubectl get nodes
kubectl get pods -n nexus-system

# 2. 恢复核心服务
kubectl scale deployment -n nexus-system nexus-scheduler --replicas=1
kubectl scale deployment -n nexus-system nexus-monitor --replicas=1
kubectl scale deployment -n nexus-system nexus-console --replicas=1

# 3. 等待服务就绪
kubectl wait --for=condition=available --timeout=300s deployment/nexus-scheduler -n nexus-system
kubectl wait --for=condition=available --timeout=300s deployment/nexus-monitor -n nexus-system
kubectl wait --for=condition=available --timeout=300s deployment/nexus-console -n nexus-system

# 4. 检查服务健康状态
curl -f http://nexus-scheduler.nexus-system.svc.cluster.local:8080/health
curl -f http://nexus-monitor.nexus-system.svc.cluster.local:8080/health
curl -f http://nexus-console.nexus-system.svc.cluster.local:8080/health

# 5. 逐步扩容
kubectl scale deployment -n nexus-system nexus-scheduler --replicas=3
kubectl scale deployment -n nexus-system nexus-monitor --replicas=2
kubectl scale deployment -n nexus-system nexus-console --replicas=2

echo "应急恢复完成"
```

#### 2. 数据丢失应急处理

```bash
#!/bin/bash
# data-recovery.sh

echo "开始数据恢复流程..."

# 1. 停止所有服务
kubectl scale deployment -n nexus-system --replicas=0 --all

# 2. 从最新备份恢复数据库
LATEST_DB_BACKUP=$(ls -t /backup/database/nexus_db_*.sql.gz | head -1)
./restore-database.sh $LATEST_DB_BACKUP

# 3. 恢复配置
LATEST_CONFIG_BACKUP=$(ls -t /backup/config/config_backup_*.tar.gz | head -1)
./restore-config.sh $LATEST_CONFIG_BACKUP

# 4. 恢复 HDFS 元数据
LATEST_HDFS_BACKUP=$(ls -t /backup/hdfs/hdfs_metadata_*.tar.gz | head -1)
tar -xzf $LATEST_HDFS_BACKUP -C /tmp/
kubectl cp /tmp/namenode_* nexus-system/hadoop-namenode-0:/hadoop/dfs/name/

# 5. 重启服务
kubectl scale deployment -n nexus-system nexus-scheduler --replicas=3
kubectl scale deployment -n nexus-system nexus-monitor --replicas=2
kubectl scale deployment -n nexus-system nexus-console --replicas=2

echo "数据恢复完成"
```

## 📈 容量规划

### 资源使用预测

#### 1. 历史数据分析

```sql
-- 查询过去 30 天的资源使用趋势
SELECT 
    DATE(created_at) as date,
    COUNT(*) as job_count,
    AVG(cpu_allocated) as avg_cpu,
    AVG(memory_allocated) as avg_memory,
    SUM(execution_time) as total_execution_time
FROM jobs 
WHERE created_at >= NOW() - INTERVAL '30 days'
GROUP BY DATE(created_at)
ORDER BY date;

-- 查询用户资源使用排行
SELECT 
    user_id,
    COUNT(*) as job_count,
    SUM(cpu_allocated * execution_time) as cpu_hours,
    SUM(memory_allocated * execution_time) as memory_gb_hours
FROM jobs 
WHERE created_at >= NOW() - INTERVAL '7 days'
GROUP BY user_id
ORDER BY cpu_hours DESC
LIMIT 10;
```

#### 2. 容量规划建议

```bash
#!/bin/bash
# capacity-planning.sh

echo "=== Nexus 容量规划报告 ==="
echo "生成时间: $(date)"
echo

# 当前集群资源统计
echo "1. 当前集群资源:"
kubectl describe nodes | grep -A 5 "Allocated resources"
echo

# 过去 7 天资源使用统计
echo "2. 过去 7 天资源使用统计:"
kubectl exec -n nexus-monitoring prometheus-0 -- \
  promtool query instant 'avg_over_time(cluster_cpu_usage_percent[7d])'
kubectl exec -n nexus-monitoring prometheus-0 -- \
  promtool query instant 'avg_over_time(cluster_memory_usage_percent[7d])'
echo

# 任务队列长度趋势
echo "3. 任务队列长度趋势:"
kubectl exec -n nexus-monitoring prometheus-0 -- \
  promtool query instant 'max_over_time(nexus_jobs_queued[7d])'
echo

# 扩容建议
CURRENT_NODES=$(kubectl get nodes --no-headers | wc -l)
AVG_CPU_USAGE=$(kubectl exec -n nexus-monitoring prometheus-0 -- \
  promtool query instant 'avg_over_time(cluster_cpu_usage_percent[7d])' | \
  grep -o '[0-9.]*' | head -1)

if (( $(echo "$AVG_CPU_USAGE > 70" | bc -l) )); then
    RECOMMENDED_NODES=$((CURRENT_NODES + 2))
    echo "4. 扩容建议: 建议增加 2 个节点 (当前: $CURRENT_NODES, 建议: $RECOMMENDED_NODES)"
else
    echo "4. 扩容建议: 当前资源充足，暂不需要扩容"
fi
echo

echo "=== 容量规划报告完成 ==="
```

### 自动扩缩容配置

#### 1. HPA 配置

```yaml
# nexus-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nexus-scheduler-hpa
  namespace: nexus-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nexus-scheduler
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
  - type: Pods
    pods:
      metric:
        name: nexus_jobs_queued
      target:
        type: AverageValue
        averageValue: "10"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

#### 2. VPA 配置

```yaml
# nexus-vpa.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nexus-scheduler-vpa
  namespace: nexus-system
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nexus-scheduler
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: nexus-scheduler
      minAllowed:
        cpu: 1000m
        memory: 2Gi
      maxAllowed:
        cpu: 8000m
        memory: 16Gi
      controlledResources: ["cpu", "memory"]
```

## 🔐 安全加固

### 网络安全

#### 1. 网络策略配置

```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nexus-network-policy
  namespace: nexus-system
spec:
  podSelector:
    matchLabels:
      app: nexus
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 8080
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
    ports:
    - protocol: TCP
      port: 5432  # PostgreSQL
    - protocol: TCP
      port: 6379  # Redis
  - to: []
    ports:
    - protocol: TCP
      port: 53   # DNS
    - protocol: UDP
      port: 53   # DNS
    - protocol: TCP
      port: 443  # HTTPS
```

#### 2. Pod Security Policy

```yaml
# pod-security-policy.yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: nexus-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
```

### 访问控制

#### 1. RBAC 配置

```yaml
# rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: nexus-system
  name: nexus-operator
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-operator-binding
  namespace: nexus-system
subjects:
- kind: ServiceAccount
  name: nexus-operator
  namespace: nexus-system
roleRef:
  kind: Role
  name: nexus-operator
  apiGroup: rbac.authorization.k8s.io
```

### 证书管理

#### 1. 自动证书更新

```yaml
# cert-manager.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexus-tls
  namespace: nexus-system
spec:
  secretName: nexus-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - nexus.company.com
  - api.nexus.company.com
```

## 📋 运维检查清单

### 日常检查 (每日)

- [ ] 检查所有服务 Pod 状态
- [ ] 查看系统资源使用情况
- [ ] 检查任务队列长度
- [ ] 查看错误日志和告警
- [ ] 验证备份任务执行状态
- [ ] 检查磁盘空间使用情况

### 周度检查 (每周)

- [ ] 分析性能指标趋势
- [ ] 检查数据库性能
- [ ] 清理过期日志文件
- [ ] 更新安全补丁
- [ ] 验证备份恢复流程
- [ ] 检查证书有效期

### 月度检查 (每月)

- [ ] 容量规划评估
- [ ] 安全审计检查
- [ ] 灾难恢复演练
- [ ] 性能基准测试
- [ ] 文档更新维护
- [ ] 用户权限审查

### 季度检查 (每季度)

- [ ] 系统架构评估
- [ ] 技术栈升级规划
- [ ] 成本优化分析
- [ ] 业务连续性测试
- [ ] 团队培训计划
- [ ] 运维流程优化

## 📞 联系支持

### 技术支持渠道

- **紧急故障**: 7x24 小时热线 400-xxx-xxxx
- **技术咨询**: support@nexus.io
- **在线文档**: https://docs.nexus.io
- **社区论坛**: https://community.nexus.io
- **GitHub Issues**: https://github.com/your-org/nexus/issues

### 升级支持流程

1. **L1 支持**: 基础问题处理，响应时间 < 4 小时
2. **L2 支持**: 复杂技术问题，响应时间 < 8 小时  
3. **L3 支持**: 架构级问题，响应时间 < 24 小时

---

**注意**: 本运维指南基于 Nexus v1.0 版本编写，请根据实际部署环境调整相关配置。定期更新运维文档以确保与系统版本保持同步。

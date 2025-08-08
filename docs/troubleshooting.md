# Nexus 故障排查指南

本文档提供 Nexus 大数据操作系统平台常见问题的诊断和解决方案，帮助用户快速定位和修复系统故障。

## 🔍 故障诊断流程

### 基本诊断步骤

1. **收集基本信息**
   - 故障现象描述
   - 发生时间和频率
   - 影响范围
   - 最近的变更操作

2. **检查系统状态**
   - 服务运行状态
   - 资源使用情况
   - 网络连通性
   - 存储可用性

3. **查看日志信息**
   - 应用程序日志
   - 系统日志
   - Kubernetes 事件
   - 监控告警

4. **分析根本原因**
   - 时间线分析
   - 关联性分析
   - 性能指标分析

## 🚨 常见问题及解决方案

### 1. 服务启动失败

#### 问题现象
- Pod 状态为 `CrashLoopBackOff` 或 `Error`
- 服务无法正常启动
- 健康检查失败

#### 诊断步骤

```bash
# 1. 检查 Pod 状态
kubectl get pods -n nexus-system

# 2. 查看 Pod 详细信息
kubectl describe pod <pod-name> -n nexus-system

# 3. 查看容器日志
kubectl logs <pod-name> -n nexus-system --previous

# 4. 检查资源限制
kubectl top pods -n nexus-system
```

#### 常见原因及解决方案

**原因 1: 资源不足**
```bash
# 检查节点资源
kubectl describe nodes

# 解决方案：增加节点资源或调整资源请求
kubectl patch deployment nexus-scheduler -n nexus-system -p '{"spec":{"template":{"spec":{"containers":[{"name":"scheduler","resources":{"requests":{"memory":"2Gi","cpu":"1000m"}}}]}}}}'
```

**原因 2: 配置错误**
```bash
# 检查配置映射
kubectl get configmaps -n nexus-system
kubectl describe configmap nexus-config -n nexus-system

# 解决方案：修正配置
kubectl edit configmap nexus-config -n nexus-system
```

**原因 3: 镜像拉取失败**
```bash
# 检查镜像拉取状态
kubectl describe pod <pod-name> -n nexus-system | grep -A 10 "Events:"

# 解决方案：检查镜像仓库访问权限
kubectl create secret docker-registry nexus-registry-secret \
  --docker-server=your-registry.com \
  --docker-username=your-username \
  --docker-password=your-password \
  -n nexus-system
```

### 2. 任务提交失败

#### 问题现象
- 任务提交后立即失败
- 任务长时间处于 Pending 状态
- 任务调度器无响应

#### 诊断步骤

```bash
# 1. 检查调度器状态
kubectl get pods -n nexus-system -l app=nexus-scheduler

# 2. 查看调度器日志
kubectl logs -n nexus-system deployment/nexus-scheduler --tail=100

# 3. 检查集群资源
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/v1/clusters/cluster-001/health

# 4. 查看任务详情
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/v1/jobs/job-12345
```

#### 常见原因及解决方案

**原因 1: 集群资源不足**
```bash
# 检查集群资源使用情况
kubectl top nodes
kubectl describe nodes | grep -A 5 "Allocated resources"

# 解决方案：扩容集群或清理无用资源
kubectl scale deployment nexus-datanode -n nexus-system --replicas=8
```

**原因 2: 权限不足**
```bash
# 检查用户权限
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/v1/auth/me

# 解决方案：分配适当权限
curl -X PUT -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  http://localhost:8080/api/v1/auth/users/user-001 \
  -d '{"role": "developer"}'
```

**原因 3: 镜像不存在**
```bash
# 检查镜像是否存在
docker pull nexus/spark:3.4.0

# 解决方案：使用正确的镜像地址
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  http://localhost:8080/api/v1/jobs/job-12345 \
  -d '{"image": "nexus/spark:3.4.0-fixed"}'
```

### 3. 集群连接问题

#### 问题现象
- 无法连接到集群
- 集群状态显示为 Error
- 节点心跳丢失

#### 诊断步骤

```bash
# 1. 检查网络连通性
ping <cluster-node-ip>
telnet <cluster-node-ip> <port>

# 2. 检查防火墙设置
sudo iptables -L
sudo firewall-cmd --list-all

# 3. 检查 DNS 解析
nslookup <cluster-hostname>
dig <cluster-hostname>

# 4. 检查服务端口
netstat -tlnp | grep <port>
ss -tlnp | grep <port>
```

#### 常见原因及解决方案

**原因 1: 网络配置错误**
```bash
# 检查网络配置
kubectl get svc -n nexus-system
kubectl describe svc nexus-gateway -n nexus-system

# 解决方案：修正服务配置
kubectl patch svc nexus-gateway -n nexus-system -p '{"spec":{"type":"LoadBalancer"}}'
```

**原因 2: 证书过期**
```bash
# 检查证书有效期
openssl x509 -in /path/to/cert.pem -text -noout | grep "Not After"

# 解决方案：更新证书
kubectl create secret tls nexus-tls-secret \
  --cert=path/to/tls.crt \
  --key=path/to/tls.key \
  -n nexus-system
```

### 4. 存储问题

#### 问题现象
- HDFS 无法访问
- 数据写入失败
- 存储空间不足

#### 诊断步骤

```bash
# 1. 检查 HDFS 状态
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -report

# 2. 检查存储卷状态
kubectl get pv,pvc -n nexus-system

# 3. 检查磁盘使用情况
kubectl exec -n nexus-system hadoop-datanode-0 -- df -h

# 4. 检查 HDFS 文件系统
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs fsck /
```

#### 常见原因及解决方案

**原因 1: NameNode 处于安全模式**
```bash
# 检查安全模式状态
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode get

# 解决方案：手动退出安全模式
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -safemode leave
```

**原因 2: DataNode 磁盘空间不足**
```bash
# 检查磁盘使用情况
kubectl exec -n nexus-system hadoop-datanode-0 -- df -h

# 解决方案：清理临时文件或扩容存储
kubectl exec -n nexus-system hadoop-datanode-0 -- find /tmp -type f -atime +7 -delete
```

**原因 3: 存储卷挂载失败**
```bash
# 检查存储卷状态
kubectl describe pvc hadoop-datanode-pvc-0 -n nexus-system

# 解决方案：重新创建存储卷
kubectl delete pvc hadoop-datanode-pvc-0 -n nexus-system
kubectl apply -f hadoop-datanode-pvc.yaml
```

### 5. 性能问题

#### 问题现象
- 任务执行缓慢
- 系统响应延迟
- 资源利用率低

#### 诊断步骤

```bash
# 1. 检查系统负载
kubectl top nodes
kubectl top pods -n nexus-system

# 2. 查看性能指标
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8080/api/v1/monitoring/metrics/instant?query=cpu_usage_percent"

# 3. 分析任务执行情况
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/v1/jobs/job-12345/metrics

# 4. 检查网络延迟
kubectl exec -n nexus-system nexus-scheduler-0 -- ping hadoop-namenode-0
```

#### 常见原因及解决方案

**原因 1: 资源配置不当**
```bash
# 检查资源配置
kubectl describe deployment nexus-scheduler -n nexus-system

# 解决方案：调整资源配置
kubectl patch deployment nexus-scheduler -n nexus-system -p '{"spec":{"template":{"spec":{"containers":[{"name":"scheduler","resources":{"limits":{"memory":"8Gi","cpu":"4000m"}}}]}}}}'
```

**原因 2: JVM 参数不优化**
```bash
# 检查 JVM 参数
kubectl exec -n nexus-system hadoop-namenode-0 -- jps -v

# 解决方案：优化 JVM 参数
kubectl patch configmap hadoop-config -n nexus-system --patch '{"data":{"hadoop-env.sh":"export HADOOP_NAMENODE_OPTS=\"-Xms4g -Xmx8g -XX:+UseG1GC\""}}'
```

### 6. 监控告警问题

#### 问题现象
- 告警不触发
- 监控数据缺失
- Grafana 无法访问

#### 诊断步骤

```bash
# 1. 检查 Prometheus 状态
kubectl get pods -n nexus-monitoring -l app=prometheus

# 2. 检查告警规则
curl http://prometheus:9090/api/v1/rules

# 3. 检查 AlertManager 状态
curl http://alertmanager:9093/api/v1/status

# 4. 检查 Grafana 连接
kubectl port-forward -n nexus-monitoring svc/grafana 3000:3000
```

#### 常见原因及解决方案

**原因 1: Prometheus 配置错误**
```bash
# 检查 Prometheus 配置
kubectl get configmap prometheus-config -n nexus-monitoring -o yaml

# 解决方案：修正配置并重启
kubectl edit configmap prometheus-config -n nexus-monitoring
kubectl rollout restart deployment prometheus -n nexus-monitoring
```

**原因 2: 告警规则语法错误**
```bash
# 验证告警规则
promtool check rules /path/to/rules.yml

# 解决方案：修正规则语法
kubectl edit configmap alert-rules -n nexus-monitoring
```

## 🛠️ 诊断工具和脚本

### 系统健康检查脚本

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

# 检查网络连通性
echo "5. 网络连通性:"
kubectl exec -n nexus-system nexus-scheduler-0 -- ping -c 3 hadoop-namenode-0
echo

# 检查服务端点
echo "6. 服务端点:"
kubectl get endpoints -n nexus-system
echo

echo "=== 健康检查完成 ==="
```

### 日志收集脚本

```bash
#!/bin/bash
# collect-logs.sh

LOG_DIR="/tmp/nexus-logs-$(date +%Y%m%d-%H%M%S)"
mkdir -p $LOG_DIR

echo "收集 Nexus 系统日志到: $LOG_DIR"

# 收集 Pod 日志
echo "收集 Pod 日志..."
for pod in $(kubectl get pods -n nexus-system -o name); do
    pod_name=$(basename $pod)
    kubectl logs $pod -n nexus-system > $LOG_DIR/${pod_name}.log 2>&1
    kubectl logs $pod -n nexus-system --previous > $LOG_DIR/${pod_name}-previous.log 2>&1
done

# 收集系统事件
echo "收集系统事件..."
kubectl get events -n nexus-system --sort-by='.lastTimestamp' > $LOG_DIR/events.log

# 收集资源状态
echo "收集资源状态..."
kubectl describe pods -n nexus-system > $LOG_DIR/pods-describe.log
kubectl describe services -n nexus-system > $LOG_DIR/services-describe.log
kubectl describe configmaps -n nexus-system > $LOG_DIR/configmaps-describe.log

# 收集节点信息
echo "收集节点信息..."
kubectl describe nodes > $LOG_DIR/nodes-describe.log
kubectl top nodes > $LOG_DIR/nodes-top.log

# 打包日志
echo "打包日志文件..."
tar -czf ${LOG_DIR}.tar.gz -C /tmp $(basename $LOG_DIR)
echo "日志收集完成: ${LOG_DIR}.tar.gz"
```

### 性能分析脚本

```bash
#!/bin/bash
# performance-analysis.sh

echo "=== Nexus 性能分析 ==="

# CPU 使用率分析
echo "1. CPU 使用率 Top 10:"
kubectl top pods -n nexus-system --sort-by=cpu | head -11

# 内存使用率分析
echo "2. 内存使用率 Top 10:"
kubectl top pods -n nexus-system --sort-by=memory | head -11

# 网络连接分析
echo "3. 网络连接分析:"
kubectl exec -n nexus-system nexus-scheduler-0 -- netstat -an | grep ESTABLISHED | wc -l

# 磁盘 I/O 分析
echo "4. 磁盘使用情况:"
kubectl exec -n nexus-system hadoop-namenode-0 -- df -h

# JVM 堆内存分析
echo "5. JVM 堆内存使用:"
kubectl exec -n nexus-system hadoop-namenode-0 -- jstat -gc $(kubectl exec -n nexus-system hadoop-namenode-0 -- jps | grep NameNode | awk '{print $1}')

echo "=== 性能分析完成 ==="
```

## 📞 获取帮助

### 自助诊断

1. **查看文档**: 首先查阅相关文档和 FAQ
2. **搜索问题**: 在 GitHub Issues 中搜索类似问题
3. **检查日志**: 收集和分析相关日志信息
4. **社区求助**: 在社区论坛发布问题

### 联系支持

#### 紧急故障 (7x24)
- **热线电话**: 400-xxx-xxxx
- **紧急邮箱**: emergency@nexus.io
- **在线客服**: https://support.nexus.io

#### 技术咨询
- **技术支持**: support@nexus.io
- **社区论坛**: https://community.nexus.io
- **GitHub Issues**: https://github.com/your-org/nexus/issues

#### 提交问题时请包含

1. **环境信息**:
   - Nexus 版本
   - Kubernetes 版本
   - 操作系统版本
   - 硬件配置

2. **问题描述**:
   - 详细的问题现象
   - 复现步骤
   - 预期结果 vs 实际结果

3. **日志信息**:
   - 相关错误日志
   - 系统事件
   - 配置文件

4. **诊断信息**:
   - 健康检查结果
   - 资源使用情况
   - 网络连通性测试

## 🔧 预防性维护

### 定期检查清单

#### 每日检查
- [ ] 检查所有服务 Pod 状态
- [ ] 查看系统资源使用情况
- [ ] 检查任务队列长度
- [ ] 查看错误日志和告警
- [ ] 验证备份任务执行状态

#### 每周检查
- [ ] 分析性能指标趋势
- [ ] 检查数据库性能
- [ ] 清理过期日志文件
- [ ] 更新安全补丁
- [ ] 验证备份恢复流程

#### 每月检查
- [ ] 容量规划评估
- [ ] 安全审计检查
- [ ] 灾难恢复演练
- [ ] 性能基准测试
- [ ] 文档更新维护

### 监控告警配置

#### 关键指标告警

```yaml
# 关键告警规则
groups:
- name: nexus-critical
  rules:
  - alert: ServiceDown
    expr: up{job=~"nexus-.*"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Nexus 服务 {{ $labels.job }} 已停止"

  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "错误率过高: {{ $value }}"

  - alert: DiskSpaceCritical
    expr: (1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100 > 90
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "磁盘空间严重不足: {{ $value }}%"
```

#### 告警通知配置

```yaml
# AlertManager 配置
route:
  group_by: ['alertname', 'cluster']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'web.hook'
  routes:
  - match:
      severity: critical
    receiver: 'critical-alerts'

receivers:
- name: 'web.hook'
  webhook_configs:
  - url: 'http://webhook.example.com/alerts'

- name: 'critical-alerts'
  email_configs:
  - to: 'admin@company.com'
    subject: '[CRITICAL] Nexus 告警'
  webhook_configs:
  - url: 'http://webhook.example.com/critical'
```

### 自动化运维脚本

#### 自动重启异常服务

```bash
#!/bin/bash
# auto-restart-failed-pods.sh

NAMESPACE="nexus-system"
MAX_RESTARTS=5

# 获取失败的 Pod
failed_pods=$(kubectl get pods -n $NAMESPACE --field-selector=status.phase=Failed -o name)

for pod in $failed_pods; do
    pod_name=$(basename $pod)
    restart_count=$(kubectl get $pod -n $NAMESPACE -o jsonpath='{.status.containerStatuses[0].restartCount}')
    
    if [ "$restart_count" -lt "$MAX_RESTARTS" ]; then
        echo "重启失败的 Pod: $pod_name"
        kubectl delete $pod -n $NAMESPACE
        
        # 记录重启事件
        echo "$(date): 自动重启 Pod $pod_name (重启次数: $restart_count)" >> /var/log/nexus-auto-restart.log
    else
        echo "Pod $pod_name 重启次数过多，需要人工干预"
        # 发送告警通知
        curl -X POST http://webhook.example.com/alerts \
          -H "Content-Type: application/json" \
          -d "{\"message\": \"Pod $pod_name 重启次数过多，需要人工干预\"}"
    fi
done
```

#### 自动清理资源

```bash
#!/bin/bash
# auto-cleanup.sh

NAMESPACE="nexus-system"
RETENTION_DAYS=7

echo "开始自动清理过期资源..."

# 清理已完成的任务 Pod
echo "清理已完成的任务 Pod..."
kubectl delete pods -n $NAMESPACE --field-selector=status.phase=Succeeded

# 清理失败的任务 Pod (超过保留期限)
echo "清理过期的失败任务 Pod..."
kubectl get pods -n $NAMESPACE --field-selector=status.phase=Failed -o json | \
  jq -r ".items[] | select(.metadata.creationTimestamp | fromdateiso8601 < (now - ($RETENTION_DAYS * 86400))) | .metadata.name" | \
  xargs -r kubectl delete pod -n $NAMESPACE

# 清理过期的日志文件
echo "清理过期的日志文件..."
find /var/log/nexus -name "*.log" -mtime +$RETENTION_DAYS -delete

# 清理临时文件
echo "清理临时文件..."
kubectl exec -n $NAMESPACE hadoop-namenode-0 -- find /tmp -type f -atime +$RETENTION_DAYS -delete

echo "自动清理完成"
```

## 📊 故障统计和分析

### 常见故障统计

根据历史数据统计，以下是最常见的故障类型：

| 故障类型 | 占比 | 平均修复时间 | 主要原因 |
|----------|------|--------------|----------|
| 服务启动失败 | 35% | 15分钟 | 资源不足、配置错误 |
| 任务执行失败 | 25% | 30分钟 | 镜像问题、权限不足 |
| 网络连接问题 | 20% | 45分钟 | 防火墙、DNS配置 |
| 存储问题 | 15% | 60分钟 | 磁盘空间、权限问题 |
| 性能问题 | 5% | 120分钟 | 资源配置、JVM调优 |

### 故障趋势分析

```bash
#!/bin/bash
# fault-analysis.sh

echo "=== Nexus 故障趋势分析 ==="

# 分析最近 30 天的故障
echo "1. 最近 30 天故障统计:"
kubectl get events -n nexus-system --field-selector type=Warning \
  --sort-by='.firstTimestamp' | \
  awk '{print $1}' | sort | uniq -c | sort -nr | head -10

# 分析故障高发时段
echo "2. 故障高发时段分析:"
kubectl get events -n nexus-system --field-selector type=Warning -o json | \
  jq -r '.items[].firstTimestamp' | \
  cut -d'T' -f2 | cut -d':' -f1 | sort | uniq -c | sort -nr

# 分析故障影响的组件
echo "3. 故障影响组件排行:"
kubectl get events -n nexus-system --field-selector type=Warning -o json | \
  jq -r '.items[].involvedObject.name' | sort | uniq -c | sort -nr | head -10

echo "=== 分析完成 ==="
```

## 🎯 性能优化建议

### 系统级优化

#### 1. Kubernetes 集群优化

```yaml
# kubelet 配置优化
apiVersion: v1
kind: ConfigMap
metadata:
  name: kubelet-config
data:
  config.yaml: |
    maxPods: 250
    podsPerCore: 10
    evictionHard:
      memory.available: "200Mi"
      nodefs.available: "10%"
    evictionSoft:
      memory.available: "500Mi"
      nodefs.available: "15%"
    evictionSoftGracePeriod:
      memory.available: "1m30s"
      nodefs.available: "1m30s"
```

#### 2. 容器资源优化

```yaml
# 资源配置建议
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexus-scheduler
spec:
  template:
    spec:
      containers:
      - name: scheduler
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        # JVM 优化参数
        env:
        - name: JAVA_OPTS
          value: "-Xms2g -Xmx4g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
```

### 应用级优化

#### 1. 数据库优化

```sql
-- PostgreSQL 优化配置
-- shared_buffers = 25% of RAM
ALTER SYSTEM SET shared_buffers = '4GB';

-- effective_cache_size = 75% of RAM
ALTER SYSTEM SET effective_cache_size = '12GB';

-- work_mem for complex queries
ALTER SYSTEM SET work_mem = '256MB';

-- maintenance_work_mem for maintenance operations
ALTER SYSTEM SET maintenance_work_mem = '1GB';

-- checkpoint settings
ALTER SYSTEM SET checkpoint_completion_target = 0.9;
ALTER SYSTEM SET wal_buffers = '64MB';

-- connection settings
ALTER SYSTEM SET max_connections = 200;

-- reload configuration
SELECT pg_reload_conf();
```

#### 2. 缓存优化

```yaml
# Redis 配置优化
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
data:
  redis.conf: |
    # 内存优化
    maxmemory 8gb
    maxmemory-policy allkeys-lru
    
    # 持久化优化
    save 900 1
    save 300 10
    save 60 10000
    
    # 网络优化
    tcp-keepalive 300
    timeout 0
    
    # 性能优化
    hash-max-ziplist-entries 512
    hash-max-ziplist-value 64
    list-max-ziplist-size -2
    set-max-intset-entries 512
```

## 🔄 灾难恢复

### 备份策略

#### 1. 数据备份

```bash
#!/bin/bash
# backup-strategy.sh

BACKUP_DIR="/backup/nexus"
DATE=$(date +%Y%m%d_%H%M%S)

# 数据库备份
echo "执行数据库备份..."
kubectl exec -n nexus-system postgres-0 -- pg_dump nexus | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# 配置备份
echo "执行配置备份..."
kubectl get all -n nexus-system -o yaml > $BACKUP_DIR/k8s_resources_$DATE.yaml

# HDFS 元数据备份
echo "执行 HDFS 元数据备份..."
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -saveNamespace
kubectl cp nexus-system/hadoop-namenode-0:/hadoop/dfs/name $BACKUP_DIR/hdfs_metadata_$DATE

# 上传到对象存储
echo "上传备份到对象存储..."
aws s3 sync $BACKUP_DIR s3://nexus-backup/$(date +%Y/%m/%d)/

echo "备份完成"
```

#### 2. 恢复流程

```bash
#!/bin/bash
# disaster-recovery.sh

BACKUP_DATE=$1
BACKUP_DIR="/backup/nexus"

if [ -z "$BACKUP_DATE" ]; then
    echo "用法: $0 <backup_date>"
    echo "示例: $0 20240115_143000"
    exit 1
fi

echo "开始灾难恢复流程..."

# 1. 停止所有服务
echo "停止所有服务..."
kubectl scale deployment -n nexus-system --replicas=0 --all

# 2. 恢复数据库
echo "恢复数据库..."
gunzip -c $BACKUP_DIR/db_$BACKUP_DATE.sql.gz | \
  kubectl exec -i -n nexus-system postgres-0 -- psql nexus

# 3. 恢复配置
echo "恢复配置..."
kubectl apply -f $BACKUP_DIR/k8s_resources_$BACKUP_DATE.yaml

# 4. 恢复 HDFS 元数据
echo "恢复 HDFS 元数据..."
kubectl cp $BACKUP_DIR/hdfs_metadata_$BACKUP_DATE nexus-system/hadoop-namenode-0:/hadoop/dfs/name

# 5. 重启服务
echo "重启服务..."
kubectl scale deployment -n nexus-system nexus-scheduler --replicas=3
kubectl scale deployment -n nexus-system nexus-monitor --replicas=2
kubectl scale deployment -n nexus-system nexus-console --replicas=2

# 6. 验证恢复
echo "验证恢复状态..."
sleep 60
kubectl get pods -n nexus-system
curl -f http://nexus-console.nexus-system.svc.cluster.local/health

echo "灾难恢复完成"
```

### 高可用部署

#### 1. 多区域部署

```yaml
# 跨区域部署配置
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexus-scheduler
spec:
  replicas: 3
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: nexus-scheduler
            topologyKey: topology.kubernetes.io/zone
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: node-type
                operator: In
                values: ["compute"]
```

#### 2. 数据库高可用

```yaml
# PostgreSQL 主从配置
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-cluster
spec:
  instances: 3
  primaryUpdateStrategy: unsupervised
  
  postgresql:
    parameters:
      max_connections: "200"
      shared_buffers: "256MB"
      effective_cache_size: "1GB"
      
  bootstrap:
    initdb:
      database: nexus
      owner: nexus
      secret:
        name: postgres-credentials
        
  storage:
    size: 100Gi
    storageClass: fast-ssd
```

## 📋 故障处理检查清单

### 紧急故障处理

- [ ] 确认故障范围和影响
- [ ] 通知相关人员
- [ ] 收集初步诊断信息
- [ ] 执行紧急修复措施
- [ ] 验证修复效果
- [ ] 记录故障处理过程
- [ ] 进行根因分析
- [ ] 制定预防措施

### 故障后续处理

- [ ] 完善监控告警
- [ ] 更新运维文档
- [ ] 优化系统配置
- [ ] 加强预防性维护
- [ ] 团队经验分享
- [ ] 改进应急流程

---

**注意**: 
1. 故障处理时要保持冷静，按照既定流程操作
2. 重要操作前要做好备份，避免二次故障
3. 及时记录故障处理过程，便于后续分析
4. 定期进行故障演练，提高应急响应能力
5. 持续优化监控告警，提前发现潜在问题

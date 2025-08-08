# 步骤2：监控系统部署

## 概述
部署基于Prometheus和Grafana的监控系统，为Nexus平台提供全面的监控、告警和可视化服务。

## 准备工作

### 创建监控命名空间
```bash
kubectl create namespace nexus-monitoring
kubectl label namespace nexus-monitoring nexus.io/component=monitoring
```

### 准备存储
```bash
# 创建监控系统存储PVC
cat > /tmp/monitoring-storage.yaml << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: prometheus-data-pvc
  namespace: nexus-monitoring
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 200Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: grafana-data-pvc
  namespace: nexus-monitoring
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: alertmanager-data-pvc
  namespace: nexus-monitoring
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: nexus-ceph-rbd
EOF

kubectl apply -f /tmp/monitoring-storage.yaml
```

## 安装Prometheus Operator

### 添加Prometheus Helm仓库
```bash
# 添加Prometheus社区Helm仓库
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# 查看可用版本
helm search repo prometheus-community/kube-prometheus-stack --versions
```

### 创建Prometheus配置文件
```bash
cat > /tmp/prometheus-values.yaml << EOF
# Prometheus Operator配置
prometheusOperator:
  enabled: true
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi
  nodeSelector:
    nexus.io/node-type: worker

# Prometheus配置
prometheus:
  enabled: true
  prometheusSpec:
    replicas: 2
    retention: 30d
    retentionSize: 180GB
    resources:
      requests:
        cpu: 500m
        memory: 2Gi
      limits:
        cpu: 2000m
        memory: 8Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: nexus-ceph-rbd
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 200Gi
    nodeSelector:
      nexus.io/node-type: worker
    podAntiAffinity: hard
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    additionalScrapeConfigs:
    - job_name: 'nexus-components'
      static_configs:
      - targets:
        - 'harbor-core-metrics.harbor-system:8001'
        - 'harbor-registry-metrics.harbor-system:8001'
      scrape_interval: 30s
      metrics_path: /metrics
    - job_name: 'ceph-exporter'
      static_configs:
      - targets:
        - 'ceph-exporter.rook-ceph:9128'
      scrape_interval: 30s
      metrics_path: /metrics

# Grafana配置
grafana:
  enabled: true
  replicas: 2
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 1Gi
  persistence:
    enabled: true
    storageClassName: nexus-ceph-rbd
    size: 50Gi
  adminPassword: "Nexus123!"
  nodeSelector:
    nexus.io/node-type: worker
  service:
    type: NodePort
    nodePort: 30300
  grafana.ini:
    server:
      root_url: "https://grafana.nexus.local:30300"
    security:
      admin_user: admin
      admin_password: "Nexus123!"
    auth:
      disable_login_form: false
    users:
      allow_sign_up: false
      auto_assign_org: true
      auto_assign_org_role: Viewer
    smtp:
      enabled: true
      host: "smtp.nexus.local:587"
      user: "grafana@nexus.local"
      password: "smtp_password"
      from_address: "grafana@nexus.local"
      from_name: "Nexus Grafana"
  dashboardProviders:
    dashboardproviders.yaml:
      apiVersion: 1
      providers:
      - name: 'nexus-dashboards'
        orgId: 1
        folder: 'Nexus'
        type: file
        disableDeletion: false
        editable: true
        options:
          path: /var/lib/grafana/dashboards/nexus
  dashboards:
    nexus-dashboards:
      nexus-cluster-overview:
        gnetId: 7249
        revision: 1
        datasource: Prometheus
      nexus-node-exporter:
        gnetId: 1860
        revision: 27
        datasource: Prometheus
      nexus-kubernetes-cluster:
        gnetId: 6417
        revision: 1
        datasource: Prometheus

# AlertManager配置
alertmanager:
  enabled: true
  alertmanagerSpec:
    replicas: 2
    retention: 120h
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 512Mi
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: nexus-ceph-rbd
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi
    nodeSelector:
      nexus.io/node-type: worker
    podAntiAffinity: hard
  config:
    global:
      smtp_smarthost: 'smtp.nexus.local:587'
      smtp_from: 'alertmanager@nexus.local'
      smtp_auth_username: 'alertmanager@nexus.local'
      smtp_auth_password: 'smtp_password'
    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 1h
      receiver: 'nexus-alerts'
      routes:
      - match:
          severity: critical
        receiver: 'nexus-critical'
      - match:
          severity: warning
        receiver: 'nexus-warning'
    receivers:
    - name: 'nexus-alerts'
      email_configs:
      - to: 'admin@nexus.local'
        subject: '[Nexus] {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          Alert: {{ .Annotations.summary }}
          Description: {{ .Annotations.description }}
          {{ end }}
    - name: 'nexus-critical'
      email_configs:
      - to: 'admin@nexus.local,ops@nexus.local'
        subject: '[Nexus CRITICAL] {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          Critical Alert: {{ .Annotations.summary }}
          Description: {{ .Annotations.description }}
          Severity: {{ .Labels.severity }}
          {{ end }}
    - name: 'nexus-warning'
      email_configs:
      - to: 'ops@nexus.local'
        subject: '[Nexus WARNING] {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          Warning: {{ .Annotations.summary }}
          Description: {{ .Annotations.description }}
          {{ end }}

# Node Exporter配置
nodeExporter:
  enabled: true
  serviceMonitor:
    enabled: true

# kube-state-metrics配置
kubeStateMetrics:
  enabled: true

# 其他组件配置
kubeApiServer:
  enabled: true
kubelet:
  enabled: true
kubeControllerManager:
  enabled: true
coreDns:
  enabled: true
kubeEtcd:
  enabled: true
kubeScheduler:
  enabled: true
kubeProxy:
  enabled: true

# 全局配置
global:
  rbac:
    create: true
    pspEnabled: false
  imageRegistry: "harbor.nexus.local:30443/nexus"
EOF
```

### 部署Prometheus Stack
```bash
# 安装Prometheus Stack
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace nexus-monitoring \
  --values /tmp/prometheus-values.yaml \
  --version 45.7.1

# 检查部署状态
kubectl get pods -n nexus-monitoring
kubectl get services -n nexus-monitoring
kubectl get pvc -n nexus-monitoring
```

## 配置自定义监控

### 创建Nexus组件监控
```bash
# 创建Nexus平台自定义监控规则
cat > /tmp/nexus-monitoring-rules.yaml << EOF
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexus-platform-rules
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  groups:
  - name: nexus.platform
    rules:
    - alert: NexusNodeDown
      expr: up{job="node-exporter"} == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Nexus节点 {{ \$labels.instance }} 离线"
        description: "节点 {{ \$labels.instance }} 已经离线超过5分钟"
    
    - alert: NexusHighCPUUsage
      expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "Nexus节点 {{ \$labels.instance }} CPU使用率过高"
        description: "节点 {{ \$labels.instance }} CPU使用率超过80%，当前值: {{ \$value }}%"
    
    - alert: NexusHighMemoryUsage
      expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "Nexus节点 {{ \$labels.instance }} 内存使用率过高"
        description: "节点 {{ \$labels.instance }} 内存使用率超过85%，当前值: {{ \$value }}%"
    
    - alert: NexusDiskSpaceUsage
      expr: (1 - (node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"})) * 100 > 90
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Nexus节点 {{ \$labels.instance }} 磁盘空间不足"
        description: "节点 {{ \$labels.instance }} 磁盘 {{ \$labels.mountpoint }} 使用率超过90%，当前值: {{ \$value }}%"
    
    - alert: NexusPodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Nexus Pod {{ \$labels.namespace }}/{{ \$labels.pod }} 频繁重启"
        description: "Pod {{ \$labels.namespace }}/{{ \$labels.pod }} 在过去15分钟内重启了 {{ \$value }} 次"
    
    - alert: NexusKubernetesNodeNotReady
      expr: kube_node_status_condition{condition="Ready",status="true"} == 0
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "Kubernetes节点 {{ \$labels.node }} 未就绪"
        description: "节点 {{ \$labels.node }} 已经未就绪超过10分钟"
    
    - alert: NexusCephClusterHealth
      expr: ceph_health_status != 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Ceph集群健康状态异常"
        description: "Ceph集群健康状态不是HEALTH_OK，当前状态码: {{ \$value }}"
    
    - alert: NexusHarborDown
      expr: up{job="harbor-core"} == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Harbor服务离线"
        description: "Harbor核心服务已经离线超过5分钟"

  - name: nexus.storage
    rules:
    - alert: NexusCephOSDDown
      expr: ceph_osd_up == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Ceph OSD {{ \$labels.osd }} 离线"
        description: "OSD {{ \$labels.osd }} 已经离线超过5分钟"
    
    - alert: NexusCephPGDegraded
      expr: ceph_pg_degraded > 0
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "Ceph存在降级的PG"
        description: "当前有 {{ \$value }} 个PG处于降级状态"
    
    - alert: NexusPVCPending
      expr: kube_persistentvolumeclaim_status_phase{phase="Pending"} == 1
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "PVC {{ \$labels.namespace }}/{{ \$labels.persistentvolumeclaim }} 处于Pending状态"
        description: "PVC已经处于Pending状态超过10分钟"
EOF

kubectl apply -f /tmp/nexus-monitoring-rules.yaml
```

### 创建ServiceMonitor
```bash
# 为Nexus组件创建ServiceMonitor
cat > /tmp/nexus-servicemonitors.yaml << EOF
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nexus-harbor-metrics
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  namespaceSelector:
    matchNames:
    - harbor-system
  selector:
    matchLabels:
      app: harbor
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nexus-ceph-metrics
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  namespaceSelector:
    matchNames:
    - rook-ceph
  selector:
    matchLabels:
      app: ceph-exporter
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nexus-kubernetes-metrics
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  namespaceSelector:
    matchNames:
    - kube-system
  selector:
    matchLabels:
      k8s-app: kubelet
  endpoints:
  - port: https-metrics
    path: /metrics
    interval: 30s
    scheme: https
    tlsConfig:
      insecureSkipVerify: true
EOF

kubectl apply -f /tmp/nexus-servicemonitors.yaml
```

## 配置Grafana仪表板

### 等待Grafana就绪
```bash
# 等待Grafana Pod就绪
kubectl wait --for=condition=Ready pod -l app.kubernetes.io/name=grafana -n nexus-monitoring --timeout=600s

# 获取Grafana访问信息
GRAFANA_PORT=$(kubectl get service prometheus-stack-grafana -n nexus-monitoring -o jsonpath='{.spec.ports[0].nodePort}')
echo "Grafana Web UI: http://grafana.nexus.local:$GRAFANA_PORT"
echo "Username: admin"
echo "Password: Nexus123!"
```

### 创建自定义仪表板
```bash
# 创建Nexus平台概览仪表板
cat > /tmp/nexus-dashboard.json << 'EOF'
{
  "dashboard": {
    "id": null,
    "title": "Nexus Platform Overview",
    "tags": ["nexus", "platform"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "集群节点状态",
        "type": "stat",
        "targets": [
          {
            "expr": "kube_node_status_condition{condition=\"Ready\",status=\"true\"}",
            "legendFormat": "就绪节点"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": {
              "mode": "thresholds"
            },
            "thresholds": {
              "steps": [
                {"color": "red", "value": 0},
                {"color": "green", "value": 1}
              ]
            }
          }
        },
        "gridPos": {"h": 8, "w": 12, "x": 0, "y": 0}
      },
      {
        "id": 2,
        "title": "CPU使用率",
        "type": "graph",
        "targets": [
          {
            "expr": "100 - (avg by(instance) (irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "{{instance}}"
          }
        ],
        "yAxes": [
          {"unit": "percent", "max": 100, "min": 0}
        ],
        "gridPos": {"h": 8, "w": 12, "x": 12, "y": 0}
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "30s"
  }
}
EOF

# 通过API导入仪表板
GRAFANA_URL="http://grafana.nexus.local:$GRAFANA_PORT"
curl -X POST "$GRAFANA_URL/api/dashboards/db" \
  -H "Content-Type: application/json" \
  -u "admin:Nexus123!" \
  -d @/tmp/nexus-dashboard.json
```

### 配置数据源
```bash
# 配置Prometheus数据源
cat > /tmp/prometheus-datasource.json << EOF
{
  "name": "Prometheus",
  "type": "prometheus",
  "url": "http://prometheus-stack-kube-prom-prometheus:9090",
  "access": "proxy",
  "isDefault": true,
  "basicAuth": false
}
EOF

curl -X POST "$GRAFANA_URL/api/datasources" \
  -H "Content-Type: application/json" \
  -u "admin:Nexus123!" \
  -d @/tmp/prometheus-datasource.json
```

## 配置告警通知

### 配置邮件通知
```bash
# 创建邮件通知渠道
cat > /tmp/email-notification.json << EOF
{
  "name": "nexus-email-alerts",
  "type": "email",
  "settings": {
    "addresses": "admin@nexus.local;ops@nexus.local",
    "subject": "[Nexus Alert] {{ .GroupLabels.alertname }}",
    "body": "{{ range .Alerts }}Alert: {{ .Annotations.summary }}\nDescription: {{ .Annotations.description }}\n{{ end }}"
  }
}
EOF

curl -X POST "$GRAFANA_URL/api/alert-notifications" \
  -H "Content-Type: application/json" \
  -u "admin:Nexus123!" \
  -d @/tmp/email-notification.json
```

### 配置Webhook通知
```bash
# 创建Webhook通知渠道
cat > /tmp/webhook-notification.json << EOF
{
  "name": "nexus-webhook-alerts",
  "type": "webhook",
  "settings": {
    "url": "http://nexus-api.nexus-system:8080/api/v1/alerts/webhook",
    "httpMethod": "POST",
    "username": "",
    "password": ""
  }
}
EOF

curl -X POST "$GRAFANA_URL/api/alert-notifications" \
  -H "Content-Type: application/json" \
  -u "admin:Nexus123!" \
  -d @/tmp/webhook-notification.json
```

## 部署额外监控组件

### 部署Blackbox Exporter
```bash
# 创建Blackbox Exporter配置
cat > /tmp/blackbox-exporter.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-exporter
  namespace: nexus-monitoring
  labels:
    app: blackbox-exporter
spec:
  replicas: 1
  selector:
    matchLabels:
      app: blackbox-exporter
  template:
    metadata:
      labels:
        app: blackbox-exporter
    spec:
      containers:
      - name: blackbox-exporter
        image: prom/blackbox-exporter:v0.23.0
        ports:
        - containerPort: 9115
          name: http
        volumeMounts:
        - name: config
          mountPath: /etc/blackbox_exporter
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: config
        configMap:
          name: blackbox-exporter-config
      nodeSelector:
        nexus.io/node-type: worker
---
apiVersion: v1
kind: Service
metadata:
  name: blackbox-exporter
  namespace: nexus-monitoring
  labels:
    app: blackbox-exporter
spec:
  ports:
  - port: 9115
    targetPort: 9115
    name: http
  selector:
    app: blackbox-exporter
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: blackbox-exporter-config
  namespace: nexus-monitoring
data:
  blackbox.yml: |
    modules:
      http_2xx:
        prober: http
        timeout: 5s
        http:
          valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
          valid_status_codes: []
          method: GET
          follow_redirects: true
          preferred_ip_protocol: "ip4"
      tcp_connect:
        prober: tcp
        timeout: 5s
      icmp:
        prober: icmp
        timeout: 5s
        icmp:
          preferred_ip_protocol: "ip4"
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: blackbox-exporter
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  selector:
    matchLabels:
      app: blackbox-exporter
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
EOF

kubectl apply -f /tmp/blackbox-exporter.yaml
```

### 部署DCGM Exporter（GPU监控）
```bash
# 如果集群中有GPU节点，部署DCGM Exporter
cat > /tmp/dcgm-exporter.yaml << EOF
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: dcgm-exporter
  namespace: nexus-monitoring
  labels:
    app: dcgm-exporter
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  template:
    metadata:
      labels:
        app: dcgm-exporter
    spec:
      hostNetwork: true
      hostPID: true
      nodeSelector:
        accelerator: nvidia
      tolerations:
      - operator: Exists
        effect: NoSchedule
      containers:
      - name: dcgm-exporter
        image: nvcr.io/nvidia/k8s/dcgm-exporter:3.1.7-3.1.4-ubuntu20.04
        ports:
        - containerPort: 9400
          name: metrics
        securityContext:
          privileged: true
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
---
apiVersion: v1
kind: Service
metadata:
  name: dcgm-exporter
  namespace: nexus-monitoring
  labels:
    app: dcgm-exporter
spec:
  ports:
  - port: 9400
    targetPort: 9400
    name: metrics
  selector:
    app: dcgm-exporter
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcgm-exporter
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
EOF

# 仅在有GPU节点时应用
# kubectl apply -f /tmp/dcgm-exporter.yaml
```

## 配置监控备份

### 创建监控数据备份脚本
```bash
cat > /opt/nexus/scripts/monitoring-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/monitoring"
DATE=$(date +%Y%m%d_%H%M%S)
MONITORING_NAMESPACE="nexus-monitoring"

# 创建备份目录
mkdir -p ${BACKUP_DIR}

# 备份Prometheus配置
kubectl get prometheusrules -n ${MONITORING_NAMESPACE} -o yaml > ${BACKUP_DIR}/prometheus-rules-${DATE}.yaml
kubectl get servicemonitors -n ${MONITORING_NAMESPACE} -o yaml > ${BACKUP_DIR}/service-monitors-${DATE}.yaml
kubectl get configmaps -n ${MONITORING_NAMESPACE} -o yaml > ${BACKUP_DIR}/configmaps-${DATE}.yaml

# 备份Grafana仪表板
GRAFANA_POD=$(kubectl get pods -n ${MONITORING_NAMESPACE} -l app.kubernetes.io/name=grafana -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n ${MONITORING_NAMESPACE} ${GRAFANA_POD} -- sqlite3 /var/lib/grafana/grafana.db .dump > ${BACKUP_DIR}/grafana-db-${DATE}.sql

# 备份AlertManager配置
kubectl get secrets -n ${MONITORING_NAMESPACE} alertmanager-prometheus-stack-kube-prom-alertmanager -o yaml > ${BACKUP_DIR}/alertmanager-config-${DATE}.yaml

# 清理旧备份（保留7天）
find ${BACKUP_DIR} -name "*-${DATE%_*}*" -mtime +7 -delete

echo "Monitoring backup completed: ${BACKUP_DIR}/*-${DATE}.*"
EOF

chmod +x /opt/nexus/scripts/monitoring-backup.sh

# 配置定时备份
cat > /tmp/monitoring-backup-cron << EOF
# Monitoring backup every day at 4:00 AM
0 4 * * * /opt/nexus/scripts/monitoring-backup.sh >> /var/log/monitoring-backup.log 2>&1
EOF

crontab /tmp/monitoring-backup-cron
```

## 性能优化

### Prometheus性能调优
```bash
# 更新Prometheus配置以提高性能
cat > /tmp/prometheus-performance-values.yaml << EOF
prometheus:
  prometheusSpec:
    # 增加资源限制
    resources:
      requests:
        cpu: 1000m
        memory: 4Gi
      limits:
        cpu: 4000m
        memory: 16Gi
    
    # 优化存储配置
    retention: 15d
    retentionSize: 100GB
    
    # 优化查询性能
    query:
      maxConcurrency: 20
      timeout: 2m
    
    # 启用WAL压缩
    walCompression: true
    
    # 配置远程写入（可选）
    remoteWrite:
    - url: "http://thanos-receive:19291/api/v1/receive"
      queueConfig:
        capacity: 10000
        maxSamplesPerSend: 5000
        batchSendDeadline: 5s
EOF

# 升级Prometheus配置
helm upgrade prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace nexus-monitoring \
  --values /tmp/prometheus-values.yaml \
  --values /tmp/prometheus-performance-values.yaml
```

## 故障排查

### 常见问题及解决方案

#### 1. Prometheus Pod无法启动
```bash
# 检查Pod状态
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=prometheus

# 检查日志
kubectl logs -n nexus-monitoring -l app.kubernetes.io/name=prometheus

# 检查存储
kubectl get pvc -n nexus-monitoring
kubectl describe pvc prometheus-data-pvc -n nexus-monitoring
```

#### 2. Grafana无法访问
```bash
# 检查Grafana服务
kubectl get service prometheus-stack-grafana -n nexus-monitoring

# 检查Pod状态
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=grafana

# 重置Grafana密码
kubectl exec -n nexus-monitoring -it <grafana-pod> -- grafana-cli admin reset-admin-password Nexus123!
```

#### 3. 告警不工作
```bash
# 检查AlertManager状态
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=alertmanager

# 检查告警规则
kubectl get prometheusrules -n nexus-monitoring

# 测试告警
curl -X POST http://localhost:9093/api/v1/alerts \
  -H "Content-Type: application/json" \
  -d '[{"labels":{"alertname":"TestAlert","severity":"warning"}}]'
```

#### 4. 监控数据缺失
```bash
# 检查ServiceMonitor
kubectl get servicemonitors -n nexus-monitoring

# 检查目标发现
kubectl port-forward -n nexus-monitoring svc/prometheus-stack-kube-prom-prometheus 9090:9090 &
# 访问 http://localhost:9090/targets

# 检查网络连通性
kubectl exec -n nexus-monitoring -it <prometheus-pod> -- wget -qO- http://node-exporter:9100/metrics
```

## 验证监控系统

### 最终验证检查清单
```bash
# 1. 检查所有监控组件状态
kubectl get pods -n nexus-monitoring

# 2. 检查服务状态
kubectl get services -n nexus-monitoring

# 3. 检查存储状态
kubectl get pvc -n nexus-monitoring

# 4. 测试Prometheus访问
kubectl port-forward -n nexus-monitoring svc/prometheus-stack-kube-prom-prometheus 9090:9090 &
curl http://localhost:9090/api/v1/query?query=up

# 5. 测试Grafana访问
GRAFANA_PORT=$(kubectl get service prometheus-stack-grafana -n nexus-monitoring -o jsonpath='{.spec.ports[0].nodePort}')
curl -u admin:Nexus123! http://grafana.nexus.local:$GRAFANA_PORT/api/health

# 6. 检查告警规则
kubectl get prometheusrules -n nexus-monitoring

# 7. 检查ServiceMonitor
kubectl get servicemonitors -n nexus-monitoring

# 8. 测试告警功能
# 模拟高CPU使用率告警
stress --cpu 4 --timeout 600s &
```

### 监控系统健康检查
```bash
# 创建监控系统健康检查脚本
cat > /opt/nexus/scripts/monitoring-health-check.sh << 'EOF'
#!/bin/bash

echo "=== Nexus Monitoring System Health Check ==="
echo "Date: $(date)"
echo

# 检查Prometheus状态
echo "=== Prometheus Status ==="
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=prometheus

# 检查Grafana状态
echo "=== Grafana Status ==="
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=grafana

# 检查AlertManager状态
echo "=== AlertManager Status ==="
kubectl get pods -n nexus-monitoring -l app.kubernetes.io/name=alertmanager

# 检查监控目标
echo "=== Monitoring Targets ==="
kubectl get servicemonitors -n nexus-monitoring

# 检查告警规则
echo "=== Alert Rules ==="
kubectl get prometheusrules -n nexus-monitoring

# 检查存储使用情况
echo "=== Storage Usage ==="
kubectl get pvc -n nexus-monitoring

echo "=== Health Check Completed ==="
EOF

chmod +x /opt/nexus/scripts/monitoring-health-check.sh
```

## 下一步
完成监控系统部署后，继续执行[步骤3：日志系统部署](step-03-logging-system.md)。

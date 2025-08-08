# 步骤1：容器镜像仓库部署

## 概述
部署Harbor企业级容器镜像仓库，为Nexus平台提供私有镜像存储和管理服务。

## 准备工作

### 创建Harbor命名空间
```bash
kubectl create namespace harbor-system
kubectl label namespace harbor-system nexus.io/component=registry
```

### 准备存储
```bash
# 创建Harbor存储PVC
cat > /tmp/harbor-storage.yaml << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: harbor-registry-pvc
  namespace: harbor-system
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: harbor-database-pvc
  namespace: harbor-system
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: harbor-redis-pvc
  namespace: harbor-system
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: harbor-trivy-pvc
  namespace: harbor-system
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
  storageClassName: nexus-ceph-rbd
EOF

kubectl apply -f /tmp/harbor-storage.yaml
```

## 安装Harbor

### 添加Harbor Helm仓库
```bash
# 添加Harbor官方Helm仓库
helm repo add harbor https://helm.goharbor.io
helm repo update

# 查看可用版本
helm search repo harbor/harbor --versions
```

### 创建Harbor配置文件
```bash
cat > /tmp/harbor-values.yaml << EOF
# Harbor配置
expose:
  type: nodePort
  tls:
    enabled: true
    certSource: secret
    secret:
      secretName: harbor-tls
      notarySecretName: harbor-tls
  nodePort:
    name: harbor
    ports:
      https:
        port: 443
        nodePort: 30443
      notary:
        port: 4443
        nodePort: 30444

# 外部访问URL
externalURL: https://harbor.nexus.local:30443

# 持久化存储配置
persistence:
  enabled: true
  resourcePolicy: "keep"
  persistentVolumeClaim:
    registry:
      existingClaim: "harbor-registry-pvc"
      storageClass: ""
      subPath: "registry"
      accessMode: ReadWriteOnce
      size: 500Gi
    database:
      existingClaim: "harbor-database-pvc"
      storageClass: ""
      subPath: "database"
      accessMode: ReadWriteOnce
      size: 100Gi
    redis:
      existingClaim: "harbor-redis-pvc"
      storageClass: ""
      subPath: "redis"
      accessMode: ReadWriteOnce
      size: 10Gi
    trivy:
      existingClaim: "harbor-trivy-pvc"
      storageClass: ""
      subPath: "trivy"
      accessMode: ReadWriteOnce
      size: 50Gi

# 管理员密码
harborAdminPassword: "Nexus123!"

# 数据库配置
database:
  type: internal
  internal:
    password: "changeit"
    shmSizeLimit: 512Mi
    livenessProbe:
      timeoutSeconds: 1
    readinessProbe:
      timeoutSeconds: 1

# Redis配置
redis:
  type: internal
  internal:
    password: "changeit"

# 核心服务配置
core:
  replicas: 2
  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 512Mi
      cpu: 500m

# 任务服务配置
jobservice:
  replicas: 2
  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 512Mi
      cpu: 500m

# Registry配置
registry:
  replicas: 2
  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 512Mi
      cpu: 500m

# Portal配置
portal:
  replicas: 2
  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 512Mi
      cpu: 500m

# Trivy漏洞扫描
trivy:
  enabled: true
  replicas: 1
  resources:
    requests:
      cpu: 200m
      memory: 512Mi
    limits:
      cpu: 1000m
      memory: 1Gi

# Notary配置
notary:
  enabled: true
  server:
    replicas: 1
    resources:
      requests:
        memory: 256Mi
        cpu: 100m
      limits:
        memory: 512Mi
        cpu: 500m
  signer:
    replicas: 1
    resources:
      requests:
        memory: 256Mi
        cpu: 100m
      limits:
        memory: 512Mi
        cpu: 500m

# 指标收集
metrics:
  enabled: true
  core:
    path: /metrics
    port: 8001
  registry:
    path: /metrics
    port: 8001
  jobservice:
    path: /metrics
    port: 8001

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# 容忍度
tolerations: []

# 亲和性
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values:
            - harbor
        topologyKey: kubernetes.io/hostname
EOF
```

### 创建TLS证书
```bash
# 使用之前创建的证书或创建新的证书
kubectl create secret tls harbor-tls \
  --cert=/etc/nexus/ssl/server.pem \
  --key=/etc/nexus/ssl/server-key.pem \
  -n harbor-system

# 或者创建自签名证书
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /tmp/harbor-tls.key \
  -out /tmp/harbor-tls.crt \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=Nexus/OU=IT/CN=harbor.nexus.local"

kubectl create secret tls harbor-tls \
  --cert=/tmp/harbor-tls.crt \
  --key=/tmp/harbor-tls.key \
  -n harbor-system
```

### 部署Harbor
```bash
# 安装Harbor
helm install harbor harbor/harbor \
  --namespace harbor-system \
  --values /tmp/harbor-values.yaml \
  --version 1.11.0

# 检查部署状态
kubectl get pods -n harbor-system
kubectl get services -n harbor-system
kubectl get pvc -n harbor-system
```

## 配置Harbor

### 等待服务就绪
```bash
# 等待所有Pod就绪
kubectl wait --for=condition=Ready pod -l app=harbor -n harbor-system --timeout=600s

# 检查服务状态
kubectl get pods -n harbor-system -o wide
```

### 访问Harbor Web界面
```bash
# 获取NodePort端口
HARBOR_PORT=$(kubectl get service harbor-portal -n harbor-system -o jsonpath='{.spec.ports[0].nodePort}')
echo "Harbor Web UI: https://harbor.nexus.local:$HARBOR_PORT"
echo "Username: admin"
echo "Password: Nexus123!"

# 或者通过端口转发访问
kubectl port-forward -n harbor-system service/harbor-portal 8080:80 &
echo "Harbor Web UI: http://localhost:8080"
```

### 配置Harbor项目
```bash
# 使用Harbor API创建项目
HARBOR_URL="https://harbor.nexus.local:30443"
HARBOR_USER="admin"
HARBOR_PASS="Nexus123!"

# 创建nexus项目
curl -k -X POST "$HARBOR_URL/api/v2.0/projects" \
  -H "Content-Type: application/json" \
  -u "$HARBOR_USER:$HARBOR_PASS" \
  -d '{
    "project_name": "nexus",
    "public": false,
    "metadata": {
      "auto_scan": "true",
      "severity": "low",
      "reuse_sys_cve_allowlist": "true"
    }
  }'

# 创建hadoop项目
curl -k -X POST "$HARBOR_URL/api/v2.0/projects" \
  -H "Content-Type: application/json" \
  -u "$HARBOR_USER:$HARBOR_PASS" \
  -d '{
    "project_name": "hadoop",
    "public": false,
    "metadata": {
      "auto_scan": "true",
      "severity": "low",
      "reuse_sys_cve_allowlist": "true"
    }
  }'

# 创建ceph项目
curl -k -X POST "$HARBOR_URL/api/v2.0/projects" \
  -H "Content-Type: application/json" \
  -u "$HARBOR_USER:$HARBOR_PASS" \
  -d '{
    "project_name": "ceph",
    "public": false,
    "metadata": {
      "auto_scan": "true",
      "severity": "low",
      "reuse_sys_cve_allowlist": "true"
    }
  }'
```

## 配置Docker客户端

### 配置Docker信任Harbor证书
```bash
# 在所有节点上配置Docker信任Harbor证书
for node in nexus-master-01 nexus-master-02 nexus-master-03 nexus-worker-01 nexus-worker-02 nexus-worker-03; do
    ssh root@$node "
        # 创建证书目录
        mkdir -p /etc/docker/certs.d/harbor.nexus.local:30443
        
        # 复制证书
        scp root@nexus-master-01:/etc/nexus/ssl/ca.pem /etc/docker/certs.d/harbor.nexus.local:30443/ca.crt
        
        # 重启Docker服务
        systemctl restart docker
    "
done
```

### 配置containerd信任Harbor证书
```bash
# 在所有节点上配置containerd
for node in nexus-master-01 nexus-master-02 nexus-master-03 nexus-worker-01 nexus-worker-02 nexus-worker-03; do
    ssh root@$node "
        # 创建证书目录
        mkdir -p /etc/containerd/certs.d/harbor.nexus.local:30443
        
        # 创建hosts.toml配置
        cat > /etc/containerd/certs.d/harbor.nexus.local:30443/hosts.toml << EOF
server = \"https://harbor.nexus.local:30443\"

[host.\"https://harbor.nexus.local:30443\"]
  capabilities = [\"pull\", \"resolve\", \"push\"]
  ca = \"/etc/docker/certs.d/harbor.nexus.local:30443/ca.crt\"
EOF
        
        # 重启containerd服务
        systemctl restart containerd
    "
done
```

## 测试Harbor功能

### 登录Harbor
```bash
# 使用Docker登录
docker login harbor.nexus.local:30443 -u admin -p Nexus123!

# 使用crictl登录
crictl login harbor.nexus.local:30443 -u admin -p Nexus123!
```

### 推送测试镜像
```bash
# 拉取测试镜像
docker pull nginx:1.20

# 标记镜像
docker tag nginx:1.20 harbor.nexus.local:30443/nexus/nginx:1.20

# 推送镜像
docker push harbor.nexus.local:30443/nexus/nginx:1.20

# 验证镜像
curl -k -u admin:Nexus123! "https://harbor.nexus.local:30443/api/v2.0/projects/nexus/repositories"
```

### 测试镜像拉取
```bash
# 删除本地镜像
docker rmi harbor.nexus.local:30443/nexus/nginx:1.20

# 从Harbor拉取镜像
docker pull harbor.nexus.local:30443/nexus/nginx:1.20

# 在Kubernetes中使用Harbor镜像
cat > /tmp/test-harbor-pod.yaml << EOF
apiVersion: v1
kind: Pod
metadata:
  name: test-harbor-nginx
  namespace: default
spec:
  containers:
  - name: nginx
    image: harbor.nexus.local:30443/nexus/nginx:1.20
    ports:
    - containerPort: 80
  imagePullSecrets:
  - name: harbor-secret
EOF

# 创建镜像拉取密钥
kubectl create secret docker-registry harbor-secret \
  --docker-server=harbor.nexus.local:30443 \
  --docker-username=admin \
  --docker-password=Nexus123! \
  --docker-email=admin@nexus.local

kubectl apply -f /tmp/test-harbor-pod.yaml
kubectl get pod test-harbor-nginx
```

## 配置Harbor高可用

### 配置Harbor数据库备份
```bash
# 创建数据库备份脚本
cat > /opt/nexus/scripts/harbor-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/harbor"
DATE=$(date +%Y%m%d_%H%M%S)
HARBOR_NAMESPACE="harbor-system"

# 创建备份目录
mkdir -p ${BACKUP_DIR}

# 获取数据库Pod名称
DB_POD=$(kubectl get pods -n ${HARBOR_NAMESPACE} -l component=database -o jsonpath='{.items[0].metadata.name}')

# 备份数据库
kubectl exec -n ${HARBOR_NAMESPACE} ${DB_POD} -- pg_dumpall -U postgres > ${BACKUP_DIR}/harbor-db-${DATE}.sql

# 备份Harbor配置
kubectl get configmap -n ${HARBOR_NAMESPACE} -o yaml > ${BACKUP_DIR}/harbor-configmap-${DATE}.yaml
kubectl get secret -n ${HARBOR_NAMESPACE} -o yaml > ${BACKUP_DIR}/harbor-secrets-${DATE}.yaml

# 清理旧备份（保留7天）
find ${BACKUP_DIR} -name "harbor-*" -mtime +7 -delete

echo "Harbor backup completed: ${BACKUP_DIR}/harbor-*-${DATE}.*"
EOF

chmod +x /opt/nexus/scripts/harbor-backup.sh

# 配置定时备份
cat > /tmp/harbor-backup-cron << EOF
# Harbor backup every day at 3:00 AM
0 3 * * * /opt/nexus/scripts/harbor-backup.sh >> /var/log/harbor-backup.log 2>&1
EOF

crontab /tmp/harbor-backup-cron
```

### 配置Harbor监控
```bash
# 创建Harbor监控配置
cat > /tmp/harbor-servicemonitor.yaml << EOF
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: harbor-metrics
  namespace: harbor-system
  labels:
    app: harbor
spec:
  selector:
    matchLabels:
      app: harbor
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
    scrapeTimeout: 10s
---
apiVersion: v1
kind: Service
metadata:
  name: harbor-core-metrics
  namespace: harbor-system
  labels:
    app: harbor
    component: core
spec:
  ports:
  - port: 8001
    targetPort: 8001
    name: metrics
  selector:
    app: harbor
    component: core
---
apiVersion: v1
kind: Service
metadata:
  name: harbor-registry-metrics
  namespace: harbor-system
  labels:
    app: harbor
    component: registry
spec:
  ports:
  - port: 8001
    targetPort: 8001
    name: metrics
  selector:
    app: harbor
    component: registry
EOF

kubectl apply -f /tmp/harbor-servicemonitor.yaml
```

## 故障排查

### 常见问题及解决方案

#### 1. Harbor Pod无法启动
```bash
# 检查Pod状态
kubectl get pods -n harbor-system
kubectl describe pod <pod-name> -n harbor-system

# 检查日志
kubectl logs <pod-name> -n harbor-system

# 检查存储
kubectl get pvc -n harbor-system
kubectl describe pvc <pvc-name> -n harbor-system
```

#### 2. 无法推送/拉取镜像
```bash
# 检查证书配置
ls -la /etc/docker/certs.d/harbor.nexus.local:30443/

# 测试网络连通性
telnet harbor.nexus.local 30443

# 检查Docker配置
docker info | grep -A 10 "Insecure Registries"
```

#### 3. 数据库连接问题
```bash
# 检查数据库Pod
kubectl get pods -n harbor-system -l component=database

# 检查数据库日志
kubectl logs -n harbor-system -l component=database

# 测试数据库连接
kubectl exec -n harbor-system <database-pod> -- psql -U postgres -c "SELECT version();"
```

### Harbor维护操作
```bash
# 停止Harbor服务
helm uninstall harbor -n harbor-system

# 升级Harbor
helm upgrade harbor harbor/harbor \
  --namespace harbor-system \
  --values /tmp/harbor-values.yaml

# 重启Harbor服务
kubectl rollout restart deployment -n harbor-system
```

## 验证Harbor部署

### 最终验证检查清单
```bash
# 1. 检查所有Pod状态
kubectl get pods -n harbor-system

# 2. 检查服务状态
kubectl get services -n harbor-system

# 3. 检查存储状态
kubectl get pvc -n harbor-system

# 4. 测试Web界面访问
curl -k https://harbor.nexus.local:30443

# 5. 测试镜像推送拉取
docker login harbor.nexus.local:30443 -u admin -p Nexus123!
docker push harbor.nexus.local:30443/nexus/nginx:1.20
docker pull harbor.nexus.local:30443/nexus/nginx:1.20

# 6. 检查项目创建
curl -k -u admin:Nexus123! "https://harbor.nexus.local:30443/api/v2.0/projects"

# 7. 测试Kubernetes集成
kubectl get pod test-harbor-nginx
```

### 清理测试资源
```bash
# 清理测试Pod
kubectl delete pod test-harbor-nginx
kubectl delete secret harbor-secret
```

## 性能优化

### Harbor性能调优
```bash
# 更新Harbor配置以提高性能
cat > /tmp/harbor-performance-values.yaml << EOF
# 增加副本数
core:
  replicas: 3
jobservice:
  replicas: 3
registry:
  replicas: 3
portal:
  replicas: 2

# 增加资源限制
core:
  resources:
    requests:
      memory: 512Mi
      cpu: 200m
    limits:
      memory: 1Gi
      cpu: 1000m

registry:
  resources:
    requests:
      memory: 512Mi
      cpu: 200m
    limits:
      memory: 1Gi
      cpu: 1000m

# 启用Redis集群
redis:
  type: external
  external:
    addr: "redis-cluster:6379"
    password: "changeit"
EOF

# 升级Harbor配置
helm upgrade harbor harbor/harbor \
  --namespace harbor-system \
  --values /tmp/harbor-values.yaml \
  --values /tmp/harbor-performance-values.yaml
```

## 下一步
完成容器镜像仓库部署后，继续执行[步骤2：监控系统部署](step-02-monitoring-system.md)。
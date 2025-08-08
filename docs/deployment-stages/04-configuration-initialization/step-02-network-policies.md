# 步骤2：网络策略配置

## 概述
配置Kubernetes网络策略，实现网络层面的安全隔离和访问控制，确保Nexus平台各组件间的网络通信安全。

## 网络安全架构

### 网络分层模型
```
Nexus网络安全分层
├── 外部访问层 (External Access)
│   ├── Istio Ingress Gateway
│   └── NodePort Services
├── 服务网格层 (Service Mesh)
│   ├── Istio Sidecar代理
│   └── mTLS通信
├── 应用层 (Application Layer)
│   ├── Nexus核心服务
│   └── 业务应用服务
├── 基础设施层 (Infrastructure)
│   ├── 监控系统 (Prometheus/Grafana)
│   ├── 日志系统 (ELK Stack)
│   └── 存储系统 (Ceph)
└── 系统层 (System Layer)
    ├── Kubernetes系统组件
    └── 节点级别服务
```

### 网络隔离策略
```
网络隔离原则
├── 默认拒绝 (Default Deny)
│   ├── 所有Pod间通信默认被阻止
│   └── 只允许明确授权的通信
├── 最小权限 (Least Privilege)
│   ├── 只开放必要的端口和协议
│   └── 限制通信方向和范围
├── 分层防护 (Defense in Depth)
│   ├── 多层网络安全控制
│   └── 纵深防御策略
└── 动态适应 (Dynamic Adaptation)
    ├── 基于标签的动态策略
    └── 自动化策略更新
```

## 基础网络策略配置

### 默认拒绝策略
```bash
cat > /tmp/nexus-default-deny-policies.yaml << EOF
# 系统命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: nexus-system
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# 监控命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: nexus-monitoring
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# 日志命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: nexus-logging
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Harbor命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: harbor-system
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Istio系统命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: istio-system
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Rook Ceph命名空间默认拒绝策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: rook-ceph
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
EOF

kubectl apply -f /tmp/nexus-default-deny-policies.yaml
```

### 系统基础通信策略
```bash
cat > /tmp/nexus-system-base-policies.yaml << EOF
# 允许DNS解析
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: nexus-system
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
---
# 允许访问Kubernetes API服务器
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-k8s-api
  namespace: nexus-system
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 6443
---
# 允许健康检查和指标收集
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-health-metrics
  namespace: nexus-system
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
    - protocol: TCP
      port: 15020
EOF

kubectl apply -f /tmp/nexus-system-base-policies.yaml
```

## Nexus核心服务网络策略

### Nexus API服务网络策略
```bash
cat > /tmp/nexus-api-network-policy.yaml << EOF
# Nexus API服务网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nexus-api-policy
  namespace: nexus-system
spec:
  podSelector:
    matchLabels:
      app: nexus-api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Istio Gateway的流量
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 8080
  # 允许来自同命名空间其他服务的流量
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
    ports:
    - protocol: TCP
      port: 8080
  # 允许健康检查
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
  egress:
  # 允许访问数据库
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
      podSelector:
        matchLabels:
          app: nexus-database
    ports:
    - protocol: TCP
      port: 5432
  # 允许访问Redis
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
      podSelector:
        matchLabels:
          app: nexus-redis
    ports:
    - protocol: TCP
      port: 6379
  # 允许访问Harbor
  - to:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
    ports:
    - protocol: TCP
      port: 80
    - protocol: TCP
      port: 443
  # 允许DNS和K8s API
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 6443
EOF

kubectl apply -f /tmp/nexus-api-network-policy.yaml
```

### Nexus UI服务网络策略
```bash
cat > /tmp/nexus-ui-network-policy.yaml << EOF
# Nexus UI服务网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nexus-ui-policy
  namespace: nexus-system
spec:
  podSelector:
    matchLabels:
      app: nexus-ui
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Istio Gateway的流量
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 80
  # 允许健康检查
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 80
  egress:
  # 允许访问Nexus API
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-system
      podSelector:
        matchLabels:
          app: nexus-api
    ports:
    - protocol: TCP
      port: 8080
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/nexus-ui-network-policy.yaml
```

## 监控系统网络策略

### Prometheus网络策略
```bash
cat > /tmp/prometheus-network-policy.yaml << EOF
# Prometheus网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: prometheus-policy
  namespace: nexus-monitoring
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: prometheus
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Grafana的查询
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
      podSelector:
        matchLabels:
          app.kubernetes.io/name: grafana
    ports:
    - protocol: TCP
      port: 9090
  # 允许来自AlertManager的查询
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
      podSelector:
        matchLabels:
          app.kubernetes.io/name: alertmanager
    ports:
    - protocol: TCP
      port: 9090
  # 允许来自Istio Gateway的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 9090
  egress:
  # 允许抓取所有命名空间的指标
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
    - protocol: TCP
      port: 9100
    - protocol: TCP
      port: 9115
    - protocol: TCP
      port: 15020
  # 允许访问Kubernetes API
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 6443
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/prometheus-network-policy.yaml
```

### Grafana网络策略
```bash
cat > /tmp/grafana-network-policy.yaml << EOF
# Grafana网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: grafana-policy
  namespace: nexus-monitoring
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: grafana
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Istio Gateway的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 3000
  egress:
  # 允许访问Prometheus
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
      podSelector:
        matchLabels:
          app.kubernetes.io/name: prometheus
    ports:
    - protocol: TCP
      port: 9090
  # 允许访问外部数据源
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 80
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  # 允许SMTP邮件发送
  - to: []
    ports:
    - protocol: TCP
      port: 587
    - protocol: TCP
      port: 25
EOF

kubectl apply -f /tmp/grafana-network-policy.yaml
```

## 日志系统网络策略

### Elasticsearch网络策略
```bash
cat > /tmp/elasticsearch-network-policy.yaml << EOF
# Elasticsearch网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: elasticsearch-policy
  namespace: nexus-logging
spec:
  podSelector:
    matchLabels:
      app: elasticsearch-master
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Kibana的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: kibana
    ports:
    - protocol: TCP
      port: 9200
  # 允许来自Logstash的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: logstash
    ports:
    - protocol: TCP
      port: 9200
  # 允许集群内部通信
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-master
    ports:
    - protocol: TCP
      port: 9200
    - protocol: TCP
      port: 9300
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-data
    ports:
    - protocol: TCP
      port: 9200
    - protocol: TCP
      port: 9300
  # 允许监控访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 9200
  egress:
  # 允许集群内部通信
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-master
    ports:
    - protocol: TCP
      port: 9200
    - protocol: TCP
      port: 9300
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-data
    ports:
    - protocol: TCP
      port: 9200
    - protocol: TCP
      port: 9300
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/elasticsearch-network-policy.yaml
```

### Logstash网络策略
```bash
cat > /tmp/logstash-network-policy.yaml << EOF
# Logstash网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: logstash-policy
  namespace: nexus-logging
spec:
  podSelector:
    matchLabels:
      app: logstash
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Filebeat的日志数据
  - from:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          app: filebeat
    ports:
    - protocol: TCP
      port: 5044
  # 允许HTTP输入
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 8080
  egress:
  # 允许向Elasticsearch发送数据
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-master
    ports:
    - protocol: TCP
      port: 9200
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/logstash-network-policy.yaml
```

### Kibana网络策略
```bash
cat > /tmp/kibana-network-policy.yaml << EOF
# Kibana网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: kibana-policy
  namespace: nexus-logging
spec:
  podSelector:
    matchLabels:
      app: kibana
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Istio Gateway的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 5601
  egress:
  # 允许访问Elasticsearch
  - to:
    - namespaceSelector:
        matchLabels:
          name: nexus-logging
      podSelector:
        matchLabels:
          app: elasticsearch-master
    ports:
    - protocol: TCP
      port: 9200
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/kibana-network-policy.yaml
```

## Harbor镜像仓库网络策略

### Harbor核心服务网络策略
```bash
cat > /tmp/harbor-network-policy.yaml << EOF
# Harbor Portal网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: harbor-portal-policy
  namespace: harbor-system
spec:
  podSelector:
    matchLabels:
      app: harbor
      component: portal
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Istio Gateway的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 8080
  egress:
  # 允许访问Harbor Core
  - to:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: core
    ports:
    - protocol: TCP
      port: 8080
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
---
# Harbor Core网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: harbor-core-policy
  namespace: harbor-system
spec:
  podSelector:
    matchLabels:
      app: harbor
      component: core
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Portal的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: portal
    ports:
    - protocol: TCP
      port: 8080
  # 允许来自Registry的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: registry
    ports:
    - protocol: TCP
      port: 8080
  # 允许来自JobService的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: jobservice
    ports:
    - protocol: TCP
      port: 8080
  # 允许监控访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 8001
  egress:
  # 允许访问数据库
  - to:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: database
    ports:
    - protocol: TCP
      port: 5432
  # 允许访问Redis
  - to:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: redis
    ports:
    - protocol: TCP
      port: 6379
  # 允许访问Registry
  - to:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: registry
    ports:
    - protocol: TCP
      port: 5000
  # 允许DNS解析和外部API
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
    - protocol: TCP
      port: 443
---
# Harbor Registry网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: harbor-registry-policy
  namespace: harbor-system
spec:
  podSelector:
    matchLabels:
      app: harbor
      component: registry
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自Core的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: harbor-system
      podSelector:
        matchLabels:
          app: harbor
          component: core
    ports:
    - protocol: TCP
      port: 5000
  # 允许来自外部Docker客户端的访问（通过Istio）
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istio-ingressgateway
    ports:
    - protocol: TCP
      port: 5000
  # 允许监控访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: nexus-monitoring
    ports:
    - protocol: TCP
      port: 8001
  egress:
  # 允许访问存储后端
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 80
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/harbor-network-policy.yaml
```

## Istio服务网格网络策略

### Istio Gateway网络策略
```bash
cat > /tmp/istio-gateway-network-policy.yaml << EOF
# Istio Ingress Gateway网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: istio-ingressgateway-policy
  namespace: istio-system
spec:
  podSelector:
    matchLabels:
      app: istio-ingressgateway
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自外部的所有流量
  - from: []
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 8443
    - protocol: TCP
      port: 31400
    - protocol: TCP
      port: 15021
  egress:
  # 允许访问所有后端服务
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 80
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 5601
    - protocol: TCP
      port: 3000
    - protocol: TCP
      port: 9090
  # 允许访问Pilot进行配置同步
  - to:
    - namespaceSelector:
        matchLabels:
          name: istio-system
      podSelector:
        matchLabels:
          app: istiod
    ports:
    - protocol: TCP
      port: 15010
    - protocol: TCP
      port: 15011
    - protocol: TCP
      port: 15014
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
---
# Istio Pilot网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: istiod-policy
  namespace: istio-system
spec:
  podSelector:
    matchLabels:
      app: istiod
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自所有Sidecar的连接
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 15010
    - protocol: TCP
      port: 15011
    - protocol: TCP
      port: 15014
  # 允许Webhook访问
  - from: []
    ports:
    - protocol: TCP
      port: 15017
  egress:
  # 允许访问Kubernetes API
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 6443
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/istio-gateway-network-policy.yaml
```

## 存储系统网络策略

### Ceph存储网络策略
```bash
cat > /tmp/ceph-network-policy.yaml << EOF
# Ceph Monitor网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ceph-mon-policy
  namespace: rook-ceph
spec:
  podSelector:
    matchLabels:
      app: rook-ceph-mon
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自其他Ceph组件的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: rook-ceph
    ports:
    - protocol: TCP
      port: 6789
    - protocol: TCP
      port: 3300
  # 允许来自客户端的访问
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 6789
  egress:
  # 允许访问其他Ceph组件
  - to:
    - namespaceSelector:
        matchLabels:
          name: rook-ceph
    ports:
    - protocol: TCP
      port: 6789
    - protocol: TCP
      port: 6800
    - protocol: TCP
      port: 6801
    - protocol: TCP
      port: 6802
    - protocol: TCP
      port: 6803
    - protocol: TCP
      port: 6804
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
---
# Ceph OSD网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ceph-osd-policy
  namespace: rook-ceph
spec:
  podSelector:
    matchLabels:
      app: rook-ceph-osd
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # 允许来自其他Ceph组件的访问
  - from:
    - namespaceSelector:
        matchLabels:
          name: rook-ceph
    ports:
    - protocol: TCP
      port: 6800
    - protocol: TCP
      port: 6801
    - protocol: TCP
      port: 6802
    - protocol: TCP
      port: 6803
    - protocol: TCP
      port: 6804
  # 允许来自客户端的访问
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 6800
    - protocol: TCP
      port: 6801
    - protocol: TCP
      port: 6802
    - protocol: TCP
      port: 6803
    - protocol: TCP
      port: 6804
  egress:
  # 允许访问Monitor
  - to:
    - namespaceSelector:
        matchLabels:
          name: rook-ceph
      podSelector:
        matchLabels:
          app: rook-ceph-mon
    ports:
    - protocol: TCP
      port: 6789
  # 允许访问其他OSD
  - to:
    - namespaceSelector:
        matchLabels:
          name: rook-ceph
      podSelector:
        matchLabels:
          app: rook-ceph-osd
    ports:
    - protocol: TCP
      port: 6800
    - protocol: TCP
      port: 6801
    - protocol: TCP
      port: 6802
    - protocol: TCP
      port: 6803
    - protocol: TCP
      port: 6804
  # 允许DNS解析
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

kubectl apply -f /tmp/ceph-network-policy.yaml
```

## 网络策略验证和测试

### 创建网络策略测试脚本
```bash
cat > /opt/nexus/scripts/network-policy-test.sh << 'EOF'
#!/bin/bash

echo "=== Nexus网络策略测试 ==="
echo "Date: $(date)"
echo

# 测试Pod间连通性
test_connectivity() {
    local source_ns=$1
    local source_pod=$2
    local target_ns=$3
    local target_service=$4
    local target_port=$5
    local expected=$6
    
    echo "测试: $source_ns/$source_pod -> $target_ns/$target_service:$target_port"
    
    if kubectl exec -n $source_ns $source_pod -- timeout 5 nc -zv $target_service.$target_ns.svc.cluster.local $target_port >/dev/null 2>&1; then
        result="SUCCESS"
    else
        result="FAILED"
    fi
    
    if [ "$result" = "$expected" ]; then
        echo "✓ $result (符合预期)"
    else
        echo "✗ $result (不符合预期，期望: $expected)"
    fi
    echo
}

# 创建测试Pod
create_test_pod() {
    local namespace=$1
    local pod_name="network-test-pod"
    
    kubectl run $pod_name -n $namespace --image=busybox --restart=Never --rm -i --tty=false -- sleep 3600 >/dev/null 2>&1 &
    sleep 10
    echo $pod_name
}

# 执行连通性测试
echo "=== 执行网络策略连通性测试 ==="
nexus_pod=$(create_test_pod nexus-system)
test_connectivity nexus-system $nexus_pod nexus-system nexus-api 8080 SUCCESS
test_connectivity nexus-system $nexus_pod harbor-system harbor-core 8080 SUCCESS

# 清理测试Pod
kubectl delete pod network-test-pod -n nexus-system --ignore-not-found=true

echo "=== 网络策略测试完成 ==="
EOF

chmod +x /opt/nexus/scripts/network-policy-test.sh
```

### 网络策略验证脚本
```bash
cat > /opt/nexus/scripts/network-policy-validation.sh << 'EOF'
#!/bin/bash

echo "=== Nexus网络策略配置验证 ==="
echo "Date: $(date)"
echo

# 检查默认拒绝策略
echo "=== 检查默认拒绝策略 ==="
NAMESPACES=("nexus-system" "nexus-monitoring" "nexus-logging" "harbor-system" "istio-system" "rook-ceph")
for ns in "${NAMESPACES[@]}"; do
    if kubectl get networkpolicy default-deny-all -n $ns >/dev/null 2>&1; then
        echo "✓ $ns 有默认拒绝策略"
    else
        echo "✗ $ns 缺少默认拒绝策略"
    fi
done

# 检查关键服务网络策略
echo "=== 检查关键服务网络策略 ==="
CRITICAL_POLICIES=(
    "nexus-system:nexus-api-policy"
    "nexus-monitoring:prometheus-policy"
    "nexus-monitoring:grafana-policy"
    "nexus-logging:elasticsearch-policy"
    "harbor-system:harbor-core-policy"
    "istio-system:istio-ingressgateway-policy"
)

for policy_info in "${CRITICAL_POLICIES[@]}"; do
    ns=$(echo $policy_info | cut -d: -f1)
    policy=$(echo $policy_info | cut -d: -f2)
    
    if kubectl get networkpolicy $policy -n $ns >/dev/null 2>&1; then
        echo "✓ $ns/$policy 存在"
    else
        echo "✗ $ns/$policy 不存在"
    fi
done

echo "=== 网络策略配置验证完成 ==="
EOF

chmod +x /opt/nexus/scripts/network-policy-validation.sh

# 执行验证
/opt/nexus/scripts/network-policy-validation.sh
```

## 网络策略备份和恢复

### 创建网络策略备份脚本
```bash
cat > /opt/nexus/scripts/network-policy-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/network-policies"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p ${BACKUP_DIR}

echo "=== 开始网络策略备份 ==="
echo "备份时间: $(date)"

# 备份所有网络策略
kubectl get networkpolicies --all-namespaces -o yaml > ${BACKUP_DIR}/all-networkpolicies-${DATE}.yaml

# 按命名空间备份
for ns in nexus-system nexus-monitoring nexus-logging harbor-system istio-system rook-ceph; do
    if kubectl get namespace $ns >/dev/null 2>&1; then
        kubectl get networkpolicies -n $ns -o yaml > ${BACKUP_DIR}/networkpolicies-${ns}-${DATE}.yaml
    fi
done

echo "=== 网络策略备份完成 ==="
EOF

chmod +x /opt/nexus/scripts/network-policy-backup.sh
```

## 下一步
完成网络策略配置后，继续执行[步骤3：资源配额配置](step-03-resource-quotas.md)。

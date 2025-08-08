# 步骤4：API网关部署

## 概述
部署基于Istio的服务网格和API网关，为Nexus平台提供统一的流量管理、安全策略和可观测性服务。

## 准备工作

### 创建Istio命名空间
```bash
kubectl create namespace istio-system
kubectl label namespace istio-system nexus.io/component=gateway
```

### 下载Istio
```bash
# 下载Istio
ISTIO_VERSION="1.17.1"
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=${ISTIO_VERSION} sh -

# 或者使用国内镜像
# curl -L https://github.com/istio/istio/releases/download/${ISTIO_VERSION}/istio-${ISTIO_VERSION}-linux-amd64.tar.gz | tar -xz

cd istio-${ISTIO_VERSION}
export PATH=$PWD/bin:$PATH

# 验证安装
istioctl version --remote=false
```

## 安装Istio

### 预检查集群
```bash
# 检查集群是否满足Istio要求
istioctl x precheck

# 分析集群配置
istioctl analyze
```

### 创建Istio配置文件
```bash
cat > /tmp/istio-config.yaml << EOF
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: nexus-istio
  namespace: istio-system
spec:
  # 全局配置
  values:
    global:
      meshID: nexus-mesh
      multiCluster:
        clusterName: nexus-cluster
      network: nexus-network
      # 镜像配置
      hub: docker.io/istio
      tag: 1.17.1
      # 代理配置
      proxy:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        # 日志级别
        logLevel: warning
        # 并发连接数
        concurrency: 2
      # 试点配置
      pilot:
        resources:
          requests:
            cpu: 500m
            memory: 2048Mi
          limits:
            cpu: 1000m
            memory: 4096Mi
        # 环境变量
        env:
          PILOT_TRACE_SAMPLING: 1.0
          PILOT_ENABLE_WORKLOAD_ENTRY_AUTOREGISTRATION: true
          PILOT_ENABLE_CROSS_CLUSTER_WORKLOAD_ENTRY: true
  
  # 组件配置
  components:
    # Pilot配置
    pilot:
      k8s:
        resources:
          requests:
            cpu: 500m
            memory: 2048Mi
          limits:
            cpu: 1000m
            memory: 4096Mi
        nodeSelector:
          nexus.io/node-type: worker
        tolerations: []
        affinity:
          podAntiAffinity:
            preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: istiod
                topologyKey: kubernetes.io/hostname
        env:
        - name: PILOT_TRACE_SAMPLING
          value: "1.0"
        - name: PILOT_ENABLE_WORKLOAD_ENTRY_AUTOREGISTRATION
          value: "true"
    
    # Ingress Gateway配置
    ingressGateways:
    - name: istio-ingressgateway
      enabled: true
      k8s:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1024Mi
        service:
          type: NodePort
          ports:
          - port: 15021
            targetPort: 15021
            name: status-port
            protocol: TCP
          - port: 80
            targetPort: 8080
            name: http2
            protocol: TCP
            nodePort: 30080
          - port: 443
            targetPort: 8443
            name: https
            protocol: TCP
            nodePort: 30443
          - port: 31400
            targetPort: 31400
            name: tcp
            protocol: TCP
            nodePort: 31400
          - port: 15443
            targetPort: 15443
            name: tls
            protocol: TCP
            nodePort: 30444
        nodeSelector:
          nexus.io/node-type: worker
        tolerations: []
        affinity:
          podAntiAffinity:
            preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: istio-ingressgateway
                topologyKey: kubernetes.io/hostname
        hpaSpec:
          maxReplicas: 5
          minReplicas: 2
          scaleTargetRef:
            apiVersion: apps/v1
            kind: Deployment
            name: istio-ingressgateway
          metrics:
          - type: Resource
            resource:
              name: cpu
              targetAverageUtilization: 80
    
    # Egress Gateway配置
    egressGateways:
    - name: istio-egressgateway
      enabled: true
      k8s:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1024Mi
        nodeSelector:
          nexus.io/node-type: worker
        tolerations: []
        hpaSpec:
          maxReplicas: 3
          minReplicas: 1
          scaleTargetRef:
            apiVersion: apps/v1
            kind: Deployment
            name: istio-egressgateway
          metrics:
          - type: Resource
            resource:
              name: cpu
              targetAverageUtilization: 80

  # 网格配置
  meshConfig:
    # 访问日志配置
    accessLogFile: /dev/stdout
    accessLogFormat: |
      [%START_TIME%] "%REQ(:METHOD)% %REQ(X-ENVOY-ORIGINAL-PATH?:PATH)% %PROTOCOL%"
      %RESPONSE_CODE% %RESPONSE_FLAGS% %BYTES_RECEIVED% %BYTES_SENT%
      %DURATION% %RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)% "%REQ(X-FORWARDED-FOR)%"
      "%REQ(USER-AGENT)%" "%REQ(X-REQUEST-ID)%" "%REQ(:AUTHORITY)%" "%UPSTREAM_HOST%"
      %UPSTREAM_CLUSTER% %UPSTREAM_LOCAL_ADDRESS% %DOWNSTREAM_LOCAL_ADDRESS%
      %DOWNSTREAM_REMOTE_ADDRESS% %REQUESTED_SERVER_NAME% %ROUTE_NAME%
    
    # 默认配置
    defaultConfig:
      # 代理统计配置
      proxyStatsMatcher:
        inclusionRegexps:
        - ".*outlier_detection.*"
        - ".*circuit_breakers.*"
        - ".*upstream_rq_retry.*"
        - ".*upstream_rq_pending.*"
        - ".*_cx_.*"
        exclusionRegexps:
        - ".*osconfig.*"
    
    # 扩展提供者
    extensionProviders:
    - name: prometheus
      prometheus:
        configOverride:
          metric_relabeling_configs:
          - source_labels: [__name__]
            regex: 'istio_.*'
            target_label: __tmp_istio_metric
          - source_labels: [__tmp_istio_metric, __name__]
            regex: '(.*);(.*)'
            target_label: __name__
            replacement: '${2}'
    
    # 遥测配置
    defaultProviders:
      metrics:
      - prometheus
      tracing:
      - jaeger
      accessLogging:
      - envoy
EOF
```

### 安装Istio
```bash
# 使用配置文件安装Istio
istioctl install -f /tmp/istio-config.yaml -y

# 验证安装
kubectl get pods -n istio-system
kubectl get services -n istio-system

# 检查Istio状态
istioctl proxy-status
```

## 配置服务网格

### 启用自动注入
```bash
# 为Nexus命名空间启用Sidecar自动注入
kubectl label namespace nexus-system istio-injection=enabled
kubectl label namespace nexus-monitoring istio-injection=enabled
kubectl label namespace nexus-logging istio-injection=enabled
kubectl label namespace harbor-system istio-injection=enabled

# 验证标签
kubectl get namespace -L istio-injection
```

### 创建网关配置
```bash
cat > /tmp/nexus-gateway.yaml << EOF
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: nexus-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  # HTTP配置
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "nexus-api.local"
    - "nexus-ui.local"
    - "grafana.nexus.local"
    - "kibana.nexus.local"
    - "harbor.nexus.local"
    tls:
      httpsRedirect: true
  # HTTPS配置
  - port:
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "nexus-api.local"
    - "nexus-ui.local"
    - "grafana.nexus.local"
    - "kibana.nexus.local"
    - "harbor.nexus.local"
    tls:
      mode: SIMPLE
      credentialName: nexus-tls-secret
---
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: nexus-tcp-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  # TCP服务配置
  - port:
      number: 31400
      name: tcp-harbor
      protocol: TCP
    hosts:
    - "*"
EOF

kubectl apply -f /tmp/nexus-gateway.yaml
```

### 创建虚拟服务
```bash
cat > /tmp/nexus-virtualservices.yaml << EOF
# Nexus API虚拟服务
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: nexus-api-vs
  namespace: istio-system
spec:
  hosts:
  - "nexus-api.local"
  gateways:
  - nexus-gateway
  http:
  - match:
    - uri:
        prefix: "/api/v1/"
    route:
    - destination:
        host: nexus-api.nexus-system.svc.cluster.local
        port:
          number: 8080
    timeout: 30s
    retries:
      attempts: 3
      perTryTimeout: 10s
  - match:
    - uri:
        prefix: "/"
    route:
    - destination:
        host: nexus-ui.nexus-system.svc.cluster.local
        port:
          number: 80
---
# Grafana虚拟服务
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: grafana-vs
  namespace: istio-system
spec:
  hosts:
  - "grafana.nexus.local"
  gateways:
  - nexus-gateway
  http:
  - match:
    - uri:
        prefix: "/"
    route:
    - destination:
        host: prometheus-stack-grafana.nexus-monitoring.svc.cluster.local
        port:
          number: 80
    timeout: 60s
---
# Kibana虚拟服务
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: kibana-vs
  namespace: istio-system
spec:
  hosts:
  - "kibana.nexus.local"
  gateways:
  - nexus-gateway
  http:
  - match:
    - uri:
        prefix: "/"
    route:
    - destination:
        host: kibana-kibana.nexus-logging.svc.cluster.local
        port:
          number: 5601
    timeout: 60s
---
# Harbor虚拟服务
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: harbor-vs
  namespace: istio-system
spec:
  hosts:
  - "harbor.nexus.local"
  gateways:
  - nexus-gateway
  http:
  - match:
    - uri:
        prefix: "/"
    route:
    - destination:
        host: harbor-portal.harbor-system.svc.cluster.local
        port:
          number: 80
    timeout: 60s
EOF

kubectl apply -f /tmp/nexus-virtualservices.yaml
```

## 配置TLS证书

### 创建TLS证书Secret
```bash
# 使用之前创建的证书创建Secret
kubectl create secret tls nexus-tls-secret \
  --cert=/etc/nexus/ssl/server.pem \
  --key=/etc/nexus/ssl/server-key.pem \
  -n istio-system

# 或者创建自签名证书
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /tmp/nexus-tls.key \
  -out /tmp/nexus-tls.crt \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=Nexus/OU=IT/CN=*.nexus.local" \
  -addext "subjectAltName=DNS:nexus-api.local,DNS:nexus-ui.local,DNS:grafana.nexus.local,DNS:kibana.nexus.local,DNS:harbor.nexus.local"

kubectl create secret tls nexus-tls-secret \
  --cert=/tmp/nexus-tls.crt \
  --key=/tmp/nexus-tls.key \
  -n istio-system
```

## 配置流量策略

### 创建目标规则
```bash
cat > /tmp/nexus-destinationrules.yaml << EOF
# Nexus API目标规则
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: nexus-api-dr
  namespace: nexus-system
spec:
  host: nexus-api.nexus-system.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 10
        maxRetries: 3
        consecutiveGatewayErrors: 5
        interval: 30s
        baseEjectionTime: 30s
        maxEjectionPercent: 50
    loadBalancer:
      simple: LEAST_CONN
    outlierDetection:
      consecutiveGatewayErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 50
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
# Grafana目标规则
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: grafana-dr
  namespace: nexus-monitoring
spec:
  host: prometheus-stack-grafana.nexus-monitoring.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 50
      http:
        http1MaxPendingRequests: 25
        http2MaxRequests: 50
        maxRequestsPerConnection: 5
        maxRetries: 3
    loadBalancer:
      simple: ROUND_ROBIN
---
# Harbor目标规则
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: harbor-dr
  namespace: harbor-system
spec:
  host: harbor-portal.harbor-system.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 10
        maxRetries: 3
    loadBalancer:
      simple: LEAST_CONN
EOF

kubectl apply -f /tmp/nexus-destinationrules.yaml
```

### 创建服务入口
```bash
cat > /tmp/nexus-serviceentries.yaml << EOF
# 外部API服务入口
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external-api-se
  namespace: istio-system
spec:
  hosts:
  - api.github.com
  - registry-1.docker.io
  - auth.docker.io
  - production.cloudflare.docker.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
---
# 外部监控服务入口
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external-monitoring-se
  namespace: istio-system
spec:
  hosts:
  - prometheus.io
  - grafana.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
EOF

kubectl apply -f /tmp/nexus-serviceentries.yaml
```

## 配置安全策略

### 创建认证策略
```bash
cat > /tmp/nexus-authpolicies.yaml << EOF
# 全局认证策略
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: PERMISSIVE
---
# Nexus系统严格mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: nexus-system-mtls
  namespace: nexus-system
spec:
  mtls:
    mode: STRICT
---
# 监控系统宽松mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: monitoring-mtls
  namespace: nexus-monitoring
spec:
  mtls:
    mode: PERMISSIVE
EOF

kubectl apply -f /tmp/nexus-authpolicies.yaml
```

### 创建授权策略
```bash
cat > /tmp/nexus-authzpolicies.yaml << EOF
# Nexus API授权策略
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: nexus-api-authz
  namespace: nexus-system
spec:
  selector:
    matchLabels:
      app: nexus-api
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
  - to:
    - operation:
        methods: ["GET", "POST", "PUT", "DELETE"]
        paths: ["/api/v1/*"]
  - when:
    - key: source.ip
      notValues: ["192.168.0.0/16"]
---
# Grafana访问授权
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: grafana-authz
  namespace: nexus-monitoring
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: grafana
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
  - to:
    - operation:
        methods: ["GET", "POST"]
---
# Harbor访问授权
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: harbor-authz
  namespace: harbor-system
spec:
  selector:
    matchLabels:
      app: harbor
      component: portal
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
  - to:
    - operation:
        methods: ["GET", "POST", "PUT", "DELETE", "HEAD"]
EOF

kubectl apply -f /tmp/nexus-authzpolicies.yaml
```

## 配置可观测性

### 安装Jaeger
```bash
# 创建Jaeger配置
cat > /tmp/jaeger.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: istio-system
  labels:
    app: jaeger
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
      - name: jaeger
        image: jaegertracing/all-in-one:1.42
        args:
        - --memory.max-traces=50000
        - --query.base-path=/jaeger
        ports:
        - containerPort: 16686
          name: http-query
        - containerPort: 14268
          name: http-collector
        - containerPort: 14250
          name: grpc-collector
        - containerPort: 6831
          name: jaeger-thrift
        - containerPort: 6832
          name: jaeger-binary
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 1Gi
        env:
        - name: COLLECTOR_ZIPKIN_HOST_PORT
          value: ":9411"
        - name: MEMORY_MAX_TRACES
          value: "50000"
        - name: QUERY_BASE_PATH
          value: "/jaeger"
      nodeSelector:
        nexus.io/node-type: worker
---
apiVersion: v1
kind: Service
metadata:
  name: jaeger-collector
  namespace: istio-system
  labels:
    app: jaeger
spec:
  ports:
  - name: jaeger-collector-http
    port: 14268
    targetPort: 14268
  - name: jaeger-collector-grpc
    port: 14250
    targetPort: 14250
  selector:
    app: jaeger
---
apiVersion: v1
kind: Service
metadata:
  name: jaeger-query
  namespace: istio-system
  labels:
    app: jaeger
spec:
  ports:
  - name: query-http
    port: 16686
    targetPort: 16686
  selector:
    app: jaeger
---
apiVersion: v1
kind: Service
metadata:
  name: tracing
  namespace: istio-system
  labels:
    app: jaeger
spec:
  ports:
  - name: http-query
    port: 80
    targetPort: 16686
  selector:
    app: jaeger
---
apiVersion: v1
kind: Service
metadata:
  name: zipkin
  namespace: istio-system
  labels:
    app: jaeger
spec:
  ports:
  - name: http-zipkin
    port: 9411
    targetPort: 9411
  selector:
    app: jaeger
EOF

kubectl apply -f /tmp/jaeger.yaml
```

### 配置遥测
```bash
cat > /tmp/nexus-telemetry.yaml << EOF
# 访问日志遥测
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: access-logging
  namespace: istio-system
spec:
  accessLogging:
  - providers:
    - name: envoy
  - providers:
    - name: otel
---
# 指标遥测
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: metrics
  namespace: istio-system
spec:
  metrics:
  - providers:
    - name: prometheus
  - overrides:
    - match:
        metric: ALL_METRICS
      tagOverrides:
        destination_service_name:
          value: "%{DESTINATION_SERVICE_NAME | 'unknown'}"
        destination_service_namespace:
          value: "%{DESTINATION_SERVICE_NAMESPACE | 'unknown'}"
---
# 链路追踪遥测
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: tracing
  namespace: istio-system
spec:
  tracing:
  - providers:
    - name: jaeger
  - customTags:
      http.url:
        header:
          name: ":path"
      http.method:
        header:
          name: ":method"
      user.name:
        header:
          name: "x-user-name"
EOF

kubectl apply -f /tmp/nexus-telemetry.yaml
```

## 配置流量管理

### 创建流量分割
```bash
cat > /tmp/nexus-trafficsplit.yaml << EOF
# Nexus API流量分割（金丝雀部署）
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: nexus-api-canary-vs
  namespace: nexus-system
spec:
  hosts:
  - nexus-api.nexus-system.svc.cluster.local
  http:
  - match:
    - headers:
        canary:
          exact: "true"
    route:
    - destination:
        host: nexus-api.nexus-system.svc.cluster.local
        subset: v2
      weight: 100
  - route:
    - destination:
        host: nexus-api.nexus-system.svc.cluster.local
        subset: v1
      weight: 90
    - destination:
        host: nexus-api.nexus-system.svc.cluster.local
        subset: v2
      weight: 10
    fault:
      delay:
        percentage:
          value: 0.1
        fixedDelay: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s
EOF

# kubectl apply -f /tmp/nexus-trafficsplit.yaml
```

### 创建断路器
```bash
cat > /tmp/nexus-circuitbreaker.yaml << EOF
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: nexus-api-circuit-breaker
  namespace: nexus-system
spec:
  host: nexus-api.nexus-system.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 10
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveGatewayErrors: 3
      consecutive5xxErrors: 3
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 50
EOF

kubectl apply -f /tmp/nexus-circuitbreaker.yaml
```

## 验证和测试

### 验证Istio安装
```bash
# 检查Istio组件状态
kubectl get pods -n istio-system
kubectl get services -n istio-system

# 检查网关配置
kubectl get gateway -n istio-system
kubectl get virtualservice -n istio-system

# 检查代理配置
istioctl proxy-config cluster istio-ingressgateway-xxx -n istio-system
istioctl proxy-config listener istio-ingressgateway-xxx -n istio-system
```

### 测试流量路由
```bash
# 获取Ingress Gateway外部IP
INGRESS_HOST=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')
SECURE_INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="https")].port}')

# 如果使用NodePort
INGRESS_HOST=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="ExternalIP")].address}')
INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
SECURE_INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}')

# 测试HTTP访问（应该重定向到HTTPS）
curl -I -H "Host: nexus-api.local" http://$INGRESS_HOST:$INGRESS_PORT/

# 测试HTTPS访问
curl -k -I -H "Host: nexus-api.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/

# 测试Grafana访问
curl -k -I -H "Host: grafana.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/

# 测试Harbor访问
curl -k -I -H "Host: harbor.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/
```

### 测试安全策略
```bash
# 测试mTLS连接
istioctl authn tls-check nexus-api.nexus-system.svc.cluster.local

# 检查授权策略
istioctl proxy-config rbac istio-ingressgateway-xxx -n istio-system

# 测试访问控制
curl -k -H "Host: nexus-api.local" -H "Authorization: Bearer invalid-token" \
  https://$INGRESS_HOST:$SECURE_INGRESS_PORT/api/v1/health
```

## 监控和故障排查

### 配置Istio监控
```bash
# 检查Istio指标
kubectl exec -n istio-system $(kubectl get pods -n istio-system -l app=istiod -o jsonpath='{.items[0].metadata.name}') -- \
  curl -s localhost:15014/stats/prometheus | grep istio

# 访问Jaeger UI
kubectl port-forward -n istio-system svc/jaeger-query 16686:16686 &
echo "Jaeger UI: http://localhost:16686"

# 检查服务网格拓扑
istioctl proxy-config cluster $(kubectl get pods -n nexus-system -l app=nexus-api -o jsonpath='{.items[0].metadata.name}') -n nexus-system
```

### 故障排查工具
```bash
# 创建Istio故障排查脚本
cat > /opt/nexus/scripts/istio-troubleshoot.sh << 'EOF'
#!/bin/bash

echo "=== Istio Troubleshooting ==="
echo "Date: $(date)"
echo

# 检查Istio组件状态
echo "=== Istio Components Status ==="
kubectl get pods -n istio-system

# 检查代理状态
echo "=== Proxy Status ==="
istioctl proxy-status

# 检查配置同步
echo "=== Configuration Sync ==="
istioctl proxy-config cluster $(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}') -n istio-system

# 检查证书状态
echo "=== Certificate Status ==="
istioctl proxy-config secret $(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}') -n istio-system

# 检查路由配置
echo "=== Route Configuration ==="
istioctl proxy-config route $(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}') -n istio-system

# 检查监听器配置
echo "=== Listener Configuration ==="
istioctl proxy-config listener $(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}') -n istio-system

echo "=== Troubleshooting Completed ==="
EOF

chmod +x /opt/nexus/scripts/istio-troubleshoot.sh
```

### 常见问题及解决方案

#### 1. Ingress Gateway无法访问
```bash
# 检查Gateway配置
kubectl get gateway -n istio-system -o yaml

# 检查VirtualService配置
kubectl get virtualservice -n istio-system -o yaml

# 检查服务端点
kubectl get endpoints -n istio-system istio-ingressgateway

# 检查防火墙规则
iptables -L | grep 30080
iptables -L | grep 30443
```

#### 2. mTLS连接失败
```bash
# 检查认证策略
kubectl get peerauthentication --all-namespaces

# 检查证书配置
istioctl authn tls-check nexus-api.nexus-system.svc.cluster.local

# 重启相关Pod
kubectl rollout restart deployment nexus-api -n nexus-system
```

#### 3. 流量路由不正确
```bash
# 检查目标规则
kubectl get destinationrule --all-namespaces

# 检查服务发现
istioctl proxy-config endpoints $(kubectl get pods -n nexus-system -l app=nexus-api -o jsonpath='{.items[0].metadata.name}') -n nexus-system

# 验证负载均衡
for i in {1..10}; do curl -k -H "Host: nexus-api.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/api/v1/health; done
```

## 性能优化

### Istio性能调优
```bash
# 更新Istio配置以提高性能
cat > /tmp/istio-performance-config.yaml << EOF
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: nexus-istio-performance
  namespace: istio-system
spec:
  values:
    global:
      proxy:
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        # 性能优化配置
        concurrency: 4
        # 禁用不必要的功能
        holdApplicationUntilProxyStarts: true
    pilot:
      env:
        # 减少配置推送延迟
        PILOT_PUSH_THROTTLE: 100
        PILOT_MAX_REQUESTS_PER_SECOND: 25
        # 启用EDS缓存
        PILOT_ENABLE_EDS_DEBOUNCE: true
        PILOT_DEBOUNCE_AFTER: 100ms
        PILOT_DEBOUNCE_MAX: 10s
  
  components:
    pilot:
      k8s:
        resources:
          requests:
            cpu: 1000m
            memory: 4Gi
          limits:
            cpu: 2000m
            memory: 8Gi
        env:
        - name: PILOT_PUSH_THROTTLE
          value: "100"
        - name: PILOT_MAX_REQUESTS_PER_SECOND
          value: "25"
    
    ingressGateways:
    - name: istio-ingressgateway
      k8s:
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 2000m
            memory: 2Gi
        hpaSpec:
          maxReplicas: 10
          minReplicas: 3
          metrics:
          - type: Resource
            resource:
              name: cpu
              targetAverageUtilization: 60
          - type: Resource
            resource:
              name: memory
              targetAverageUtilization: 70
EOF

# 应用性能优化配置
istioctl install -f /tmp/istio-performance-config.yaml -y
```

### 网关性能监控
```bash
# 创建网关性能监控脚本
cat > /opt/nexus/scripts/gateway-performance-monitor.sh << 'EOF'
#!/bin/bash

echo "=== Gateway Performance Monitor ==="
echo "Date: $(date)"
echo

# 检查Ingress Gateway资源使用
echo "=== Ingress Gateway Resource Usage ==="
kubectl top pods -n istio-system -l app=istio-ingressgateway

# 检查连接数统计
echo "=== Connection Statistics ==="
GATEWAY_POD=$(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n istio-system $GATEWAY_POD -- \
  curl -s localhost:15000/stats | grep -E "(downstream_cx_|upstream_cx_|http)"

# 检查请求延迟
echo "=== Request Latency ==="
kubectl exec -n istio-system $GATEWAY_POD -- \
  curl -s localhost:15000/stats | grep -E "histogram.*_bucket"

# 检查错误率
echo "=== Error Rate ==="
kubectl exec -n istio-system $GATEWAY_POD -- \
  curl -s localhost:15000/stats | grep -E "(5xx|4xx|timeout)"

echo "=== Performance Monitor Completed ==="
EOF

chmod +x /opt/nexus/scripts/gateway-performance-monitor.sh
```

## 安全加固

### 配置网络策略
```bash
cat > /tmp/istio-network-policies.yaml << EOF
# Istio系统网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: istio-system-netpol
  namespace: istio-system
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: istio-system
    - namespaceSelector:
        matchLabels:
          istio-injection: enabled
  - from: []
    ports:
    - protocol: TCP
      port: 15010
    - protocol: TCP
      port: 15011
    - protocol: TCP
      port: 15014
  egress:
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
---
# Ingress Gateway网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: istio-ingressgateway-netpol
  namespace: istio-system
spec:
  podSelector:
    matchLabels:
      app: istio-ingressgateway
  policyTypes:
  - Ingress
  - Egress
  ingress:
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
  - to:
    - namespaceSelector:
        matchLabels:
          istio-injection: enabled
  - to: []
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
EOF

kubectl apply -f /tmp/istio-network-policies.yaml
```

### 配置Pod安全策略
```bash
cat > /tmp/istio-pod-security.yaml << EOF
# Istio Pod安全策略
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: istio-system-psp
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
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: istio-system-psp-user
rules:
- apiGroups: ['policy']
  resources: ['podsecuritypolicies']
  verbs: ['use']
  resourceNames:
  - istio-system-psp
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: istio-system-psp-binding
roleRef:
  kind: ClusterRole
  name: istio-system-psp-user
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: ServiceAccount
  name: istio-ingressgateway-service-account
  namespace: istio-system
- kind: ServiceAccount
  name: istiod-service-account
  namespace: istio-system
EOF

# kubectl apply -f /tmp/istio-pod-security.yaml
```

## 备份和恢复

### 创建Istio配置备份脚本
```bash
cat > /opt/nexus/scripts/istio-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/istio"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p ${BACKUP_DIR}

# 备份Istio配置
kubectl get istiooperator -n istio-system -o yaml > ${BACKUP_DIR}/istio-operator-${DATE}.yaml
kubectl get gateway --all-namespaces -o yaml > ${BACKUP_DIR}/gateways-${DATE}.yaml
kubectl get virtualservice --all-namespaces -o yaml > ${BACKUP_DIR}/virtualservices-${DATE}.yaml
kubectl get destinationrule --all-namespaces -o yaml > ${BACKUP_DIR}/destinationrules-${DATE}.yaml
kubectl get serviceentry --all-namespaces -o yaml > ${BACKUP_DIR}/serviceentries-${DATE}.yaml
kubectl get peerauthentication --all-namespaces -o yaml > ${BACKUP_DIR}/peerauthentications-${DATE}.yaml
kubectl get authorizationpolicy --all-namespaces -o yaml > ${BACKUP_DIR}/authorizationpolicies-${DATE}.yaml
kubectl get telemetry --all-namespaces -o yaml > ${BACKUP_DIR}/telemetry-${DATE}.yaml

# 备份证书
kubectl get secrets -n istio-system nexus-tls-secret -o yaml > ${BACKUP_DIR}/tls-secrets-${DATE}.yaml

# 备份Istio系统配置
kubectl get configmaps -n istio-system -o yaml > ${BACKUP_DIR}/istio-configmaps-${DATE}.yaml

# 清理旧备份（保留7天）
find ${BACKUP_DIR} -name "*-${DATE%_*}*" -mtime +7 -delete

echo "Istio backup completed: ${BACKUP_DIR}/*-${DATE}.*"
EOF

chmod +x /opt/nexus/scripts/istio-backup.sh

# 配置定时备份
cat > /tmp/istio-backup-cron << EOF
# Istio backup every day at 6:00 AM
0 6 * * * /opt/nexus/scripts/istio-backup.sh >> /var/log/istio-backup.log 2>&1
EOF

crontab /tmp/istio-backup-cron
```

## 验证API网关部署

### 最终验证检查清单
```bash
# 1. 检查Istio组件状态
kubectl get pods -n istio-system

# 2. 检查服务状态
kubectl get services -n istio-system

# 3. 检查网关配置
kubectl get gateway -n istio-system
kubectl get virtualservice -n istio-system

# 4. 检查安全策略
kubectl get peerauthentication --all-namespaces
kubectl get authorizationpolicy --all-namespaces

# 5. 测试外部访问
INGRESS_HOST=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="ExternalIP")].address}')
SECURE_INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}')

curl -k -I -H "Host: nexus-api.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/
curl -k -I -H "Host: grafana.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/
curl -k -I -H "Host: kibana.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/
curl -k -I -H "Host: harbor.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/

# 6. 检查代理状态
istioctl proxy-status

# 7. 检查配置同步
istioctl analyze

# 8. 测试mTLS
istioctl authn tls-check nexus-api.nexus-system.svc.cluster.local

# 9. 检查遥测数据
kubectl port-forward -n istio-system svc/jaeger-query 16686:16686 &
echo "Jaeger UI: http://localhost:16686"
```

### API网关健康检查
```bash
# 创建API网关健康检查脚本
cat > /opt/nexus/scripts/gateway-health-check.sh << 'EOF'
#!/bin/bash

echo "=== Nexus API Gateway Health Check ==="
echo "Date: $(date)"
echo

# 检查Istio组件健康状态
echo "=== Istio Components Health ==="
kubectl get pods -n istio-system -o wide

# 检查代理同步状态
echo "=== Proxy Sync Status ==="
istioctl proxy-status

# 检查配置验证
echo "=== Configuration Analysis ==="
istioctl analyze

# 检查网关连通性
echo "=== Gateway Connectivity ==="
INGRESS_HOST=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="ExternalIP")].address}')
SECURE_INGRESS_PORT=$(kubectl get service istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}')

echo "Testing Nexus API..."
curl -k -s -o /dev/null -w "%{http_code}" -H "Host: nexus-api.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/ || echo "FAILED"

echo "Testing Grafana..."
curl -k -s -o /dev/null -w "%{http_code}" -H "Host: grafana.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/ || echo "FAILED"

echo "Testing Kibana..."
curl -k -s -o /dev/null -w "%{http_code}" -H "Host: kibana.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/ || echo "FAILED"

echo "Testing Harbor..."
curl -k -s -o /dev/null -w "%{http_code}" -H "Host: harbor.nexus.local" https://$INGRESS_HOST:$SECURE_INGRESS_PORT/ || echo "FAILED"

# 检查证书状态
echo "=== Certificate Status ==="
istioctl proxy-config secret $(kubectl get pods -n istio-system -l app=istio-ingressgateway -o jsonpath='{.items[0].metadata.name}') -n istio-system

echo "=== Health Check Completed ==="
EOF

chmod +x /opt/nexus/scripts/gateway-health-check.sh
```

## 下一步
完成API网关部署后，继续执行[阶段4：配置和初始化](../04-configuration-initialization/step-01-rbac-configuration.md)。

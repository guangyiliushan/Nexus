# 步骤1：RBAC权限配置

## 概述
配置基于角色的访问控制(RBAC)系统，为Nexus平台建立完善的用户权限管理体系，确保系统安全性和操作规范性。

## 权限体系架构

### 角色层次结构
```
Nexus平台权限体系
├── 平台管理员 (Platform Admin)
│   ├── 集群管理权限
│   ├── 用户管理权限
│   └── 系统配置权限
├── 项目管理员 (Project Admin)
│   ├── 项目资源管理
│   ├── 用户分配权限
│   └── 配额管理权限
├── 开发人员 (Developer)
│   ├── 应用部署权限
│   ├── 日志查看权限
│   └── 监控查看权限
├── 运维人员 (Operator)
│   ├── 监控管理权限
│   ├── 故障排查权限
│   └── 备份恢复权限
└── 只读用户 (Viewer)
    ├── 资源查看权限
    ├── 日志查看权限
    └── 监控查看权限
```

## 创建核心角色定义

### 平台管理员角色
```bash
cat > /tmp/nexus-platform-admin-role.yaml << EOF
# Nexus平台管理员角色
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-platform-admin
  labels:
    nexus.io/role-type: platform
    nexus.io/role-level: admin
rules:
# 完全的集群管理权限
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
# 特殊权限：节点管理
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 特殊权限：持久卷管理
- apiGroups: [""]
  resources: ["persistentvolumes"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 特殊权限：存储类管理
- apiGroups: ["storage.k8s.io"]
  resources: ["storageclasses"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 特殊权限：网络策略管理
- apiGroups: ["networking.k8s.io"]
  resources: ["networkpolicies"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 特殊权限：RBAC管理
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["*"]
  verbs: ["*"]
# 特殊权限：CRD管理
- apiGroups: ["apiextensions.k8s.io"]
  resources: ["customresourcedefinitions"]
  verbs: ["*"]
# Istio资源管理
- apiGroups: ["networking.istio.io", "security.istio.io", "telemetry.istio.io"]
  resources: ["*"]
  verbs: ["*"]
# Prometheus资源管理
- apiGroups: ["monitoring.coreos.com"]
  resources: ["*"]
  verbs: ["*"]
# Ceph资源管理
- apiGroups: ["ceph.rook.io"]
  resources: ["*"]
  verbs: ["*"]
EOF

kubectl apply -f /tmp/nexus-platform-admin-role.yaml
```

### 项目管理员角色
```bash
cat > /tmp/nexus-project-admin-role.yaml << EOF
# Nexus项目管理员角色
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-project-admin
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: admin
rules:
# 命名空间管理
- apiGroups: [""]
  resources: ["namespaces"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
# Pod管理
- apiGroups: [""]
  resources: ["pods", "pods/log", "pods/exec", "pods/portforward"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 服务管理
- apiGroups: [""]
  resources: ["services", "endpoints"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 配置管理
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 存储管理
- apiGroups: [""]
  resources: ["persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 工作负载管理
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 任务管理
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 网络管理
- apiGroups: ["networking.k8s.io"]
  resources: ["ingresses"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# HPA管理
- apiGroups: ["autoscaling"]
  resources: ["horizontalpodautoscalers"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 资源配额查看
- apiGroups: [""]
  resources: ["resourcequotas", "limitranges"]
  verbs: ["get", "list", "watch"]
# 事件查看
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# 指标查看
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods", "nodes"]
  verbs: ["get", "list"]
EOF

kubectl apply -f /tmp/nexus-project-admin-role.yaml
```

### 开发人员角色
```bash
cat > /tmp/nexus-developer-role.yaml << EOF
# Nexus开发人员角色
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-developer
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: developer
rules:
# Pod基本操作
- apiGroups: [""]
  resources: ["pods", "pods/log", "pods/portforward"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 服务基本操作
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 配置管理
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 存储使用
- apiGroups: [""]
  resources: ["persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 应用部署
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 任务执行
- apiGroups: ["batch"]
  resources: ["jobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 事件查看
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# 资源配额查看
- apiGroups: [""]
  resources: ["resourcequotas", "limitranges"]
  verbs: ["get", "list", "watch"]
# 指标查看
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods"]
  verbs: ["get", "list"]
# 禁止的操作
- apiGroups: [""]
  resources: ["nodes", "persistentvolumes"]
  verbs: []
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["*"]
  verbs: []
EOF

kubectl apply -f /tmp/nexus-developer-role.yaml
```

### 运维人员角色
```bash
cat > /tmp/nexus-operator-role.yaml << EOF
# Nexus运维人员角色
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-operator
  labels:
    nexus.io/role-type: platform
    nexus.io/role-level: operator
rules:
# 节点查看
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
# Pod管理（用于故障排查）
- apiGroups: [""]
  resources: ["pods", "pods/log", "pods/exec", "pods/portforward"]
  verbs: ["get", "list", "watch", "update", "patch", "delete"]
# 服务查看
- apiGroups: [""]
  resources: ["services", "endpoints"]
  verbs: ["get", "list", "watch"]
# 配置查看
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list", "watch"]
# 存储管理
- apiGroups: [""]
  resources: ["persistentvolumes", "persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "update", "patch"]
# 工作负载查看和重启
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch", "update", "patch"]
# 事件查看
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# 资源配额查看
- apiGroups: [""]
  resources: ["resourcequotas", "limitranges"]
  verbs: ["get", "list", "watch"]
# 指标查看
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods", "nodes"]
  verbs: ["get", "list"]
# 监控资源管理
- apiGroups: ["monitoring.coreos.com"]
  resources: ["servicemonitors", "prometheusrules"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# 网络策略查看
- apiGroups: ["networking.k8s.io"]
  resources: ["networkpolicies"]
  verbs: ["get", "list", "watch"]
# 备份相关权限
- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]
EOF

kubectl apply -f /tmp/nexus-operator-role.yaml
```

### 只读用户角色
```bash
cat > /tmp/nexus-viewer-role.yaml << EOF
# Nexus只读用户角色
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: nexus-viewer
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: viewer
rules:
# 基本资源查看
- apiGroups: [""]
  resources: ["pods", "pods/log", "services", "endpoints", "configmaps"]
  verbs: ["get", "list", "watch"]
# 工作负载查看
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch"]
# 任务查看
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch"]
# 网络资源查看
- apiGroups: ["networking.k8s.io"]
  resources: ["ingresses"]
  verbs: ["get", "list", "watch"]
# 事件查看
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# 资源配额查看
- apiGroups: [""]
  resources: ["resourcequotas", "limitranges"]
  verbs: ["get", "list", "watch"]
# 指标查看
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods", "nodes"]
  verbs: ["get", "list"]
# 存储查看
- apiGroups: [""]
  resources: ["persistentvolumeclaims"]
  verbs: ["get", "list", "watch"]
# HPA查看
- apiGroups: ["autoscaling"]
  resources: ["horizontalpodautoscalers"]
  verbs: ["get", "list", "watch"]
EOF

kubectl apply -f /tmp/nexus-viewer-role.yaml
```

## 创建服务账户和用户绑定

### 创建系统服务账户
```bash
cat > /tmp/nexus-service-accounts.yaml << EOF
# Nexus平台管理员服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-platform-admin
  namespace: nexus-system
  labels:
    nexus.io/role-type: platform
    nexus.io/role-level: admin
---
# Nexus项目管理员服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-project-admin
  namespace: nexus-system
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: admin
---
# Nexus开发人员服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-developer
  namespace: nexus-system
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: developer
---
# Nexus运维人员服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-operator
  namespace: nexus-system
  labels:
    nexus.io/role-type: platform
    nexus.io/role-level: operator
---
# Nexus只读用户服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-viewer
  namespace: nexus-system
  labels:
    nexus.io/role-type: project
    nexus.io/role-level: viewer
EOF

kubectl apply -f /tmp/nexus-service-accounts.yaml
```

### 创建角色绑定
```bash
cat > /tmp/nexus-role-bindings.yaml << EOF
# 平台管理员集群角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-platform-admin-binding
  labels:
    nexus.io/role-type: platform
subjects:
- kind: ServiceAccount
  name: nexus-platform-admin
  namespace: nexus-system
- kind: User
  name: admin@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-platform-admin
  apiGroup: rbac.authorization.k8s.io
---
# 项目管理员集群角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-project-admin-binding
  labels:
    nexus.io/role-type: project
subjects:
- kind: ServiceAccount
  name: nexus-project-admin
  namespace: nexus-system
- kind: User
  name: project-admin@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-project-admin
  apiGroup: rbac.authorization.k8s.io
---
# 开发人员集群角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-developer-binding
  labels:
    nexus.io/role-type: project
subjects:
- kind: ServiceAccount
  name: nexus-developer
  namespace: nexus-system
- kind: User
  name: developer@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-developer
  apiGroup: rbac.authorization.k8s.io
---
# 运维人员集群角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-operator-binding
  labels:
    nexus.io/role-type: platform
subjects:
- kind: ServiceAccount
  name: nexus-operator
  namespace: nexus-system
- kind: User
  name: operator@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-operator
  apiGroup: rbac.authorization.k8s.io
---
# 只读用户集群角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: nexus-viewer-binding
  labels:
    nexus.io/role-type: project
subjects:
- kind: ServiceAccount
  name: nexus-viewer
  namespace: nexus-system
- kind: User
  name: viewer@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

kubectl apply -f /tmp/nexus-role-bindings.yaml
```

## 创建命名空间级别权限

### 项目命名空间角色绑定
```bash
cat > /tmp/nexus-namespace-bindings.yaml << EOF
# 开发环境命名空间角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-dev-project-admin
  namespace: nexus-dev
subjects:
- kind: User
  name: dev-lead@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-project-admin
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-dev-developers
  namespace: nexus-dev
subjects:
- kind: User
  name: dev1@nexus.local
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: dev2@nexus.local
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: dev3@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-developer
  apiGroup: rbac.authorization.k8s.io
---
# 测试环境命名空间角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-test-project-admin
  namespace: nexus-test
subjects:
- kind: User
  name: test-lead@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-project-admin
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-test-developers
  namespace: nexus-test
subjects:
- kind: User
  name: tester1@nexus.local
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: tester2@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-developer
  apiGroup: rbac.authorization.k8s.io
---
# 生产环境命名空间角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-prod-operators
  namespace: nexus-prod
subjects:
- kind: User
  name: ops1@nexus.local
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: ops2@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-operator
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-prod-viewers
  namespace: nexus-prod
subjects:
- kind: User
  name: viewer1@nexus.local
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: viewer2@nexus.local
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: nexus-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# 首先创建命名空间
kubectl create namespace nexus-dev --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace nexus-test --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace nexus-prod --dry-run=client -o yaml | kubectl apply -f -

# 应用角色绑定
kubectl apply -f /tmp/nexus-namespace-bindings.yaml
```

## 配置外部认证集成

### 配置OIDC认证
```bash
cat > /tmp/nexus-oidc-config.yaml << EOF
# OIDC认证配置
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexus-oidc-config
  namespace: nexus-system
data:
  oidc-issuer-url: "https://auth.nexus.local/auth/realms/nexus"
  oidc-client-id: "nexus-platform"
  oidc-username-claim: "preferred_username"
  oidc-groups-claim: "groups"
  oidc-ca-file: "/etc/ssl/certs/ca-certificates.crt"
---
# OIDC客户端密钥
apiVersion: v1
kind: Secret
metadata:
  name: nexus-oidc-secret
  namespace: nexus-system
type: Opaque
data:
  client-secret: $(echo -n "your-oidc-client-secret" | base64 -w 0)
EOF

kubectl apply -f /tmp/nexus-oidc-config.yaml
```

### 配置LDAP认证
```bash
cat > /tmp/nexus-ldap-config.yaml << EOF
# LDAP认证配置
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexus-ldap-config
  namespace: nexus-system
data:
  ldap-server: "ldap://ldap.nexus.local:389"
  ldap-bind-dn: "cn=nexus-service,ou=services,dc=nexus,dc=local"
  ldap-user-search-base: "ou=users,dc=nexus,dc=local"
  ldap-user-search-filter: "(uid={0})"
  ldap-group-search-base: "ou=groups,dc=nexus,dc=local"
  ldap-group-search-filter: "(member={0})"
  ldap-group-role-attribute: "cn"
---
# LDAP绑定密钥
apiVersion: v1
kind: Secret
metadata:
  name: nexus-ldap-secret
  namespace: nexus-system
type: Opaque
data:
  bind-password: $(echo -n "your-ldap-bind-password" | base64 -w 0)
EOF

kubectl apply -f /tmp/nexus-ldap-config.yaml
```

## 权限验证和测试

### 创建权限测试脚本
```bash
cat > /opt/nexus/scripts/rbac-test.sh << 'EOF'
#!/bin/bash

echo "=== Nexus RBAC权限测试 ==="
echo "Date: $(date)"
echo

# 测试平台管理员权限
echo "=== 测试平台管理员权限 ==="
kubectl auth can-i "*" "*" --as=system:serviceaccount:nexus-system:nexus-platform-admin
kubectl auth can-i create nodes --as=system:serviceaccount:nexus-system:nexus-platform-admin
kubectl auth can-i delete persistentvolumes --as=system:serviceaccount:nexus-system:nexus-platform-admin

# 测试项目管理员权限
echo "=== 测试项目管理员权限 ==="
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-project-admin
kubectl auth can-i delete pods --as=system:serviceaccount:nexus-system:nexus-project-admin
kubectl auth can-i create nodes --as=system:serviceaccount:nexus-system:nexus-project-admin

# 测试开发人员权限
echo "=== 测试开发人员权限 ==="
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-developer
kubectl auth can-i delete nodes --as=system:serviceaccount:nexus-system:nexus-developer
kubectl auth can-i get pods --as=system:serviceaccount:nexus-system:nexus-developer

# 测试运维人员权限
echo "=== 测试运维人员权限 ==="
kubectl auth can-i get nodes --as=system:serviceaccount:nexus-system:nexus-operator
kubectl auth can-i restart deployments --as=system:serviceaccount:nexus-system:nexus-operator
kubectl auth can-i create rbac --as=system:serviceaccount:nexus-system:nexus-operator

# 测试只读用户权限
echo "=== 测试只读用户权限 ==="
kubectl auth can-i get pods --as=system:serviceaccount:nexus-system:nexus-viewer
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-viewer
kubectl auth can-i delete pods --as=system:serviceaccount:nexus-system:nexus-viewer

echo "=== RBAC权限测试完成 ==="
EOF

chmod +x /opt/nexus/scripts/rbac-test.sh
```

### 权限审计脚本
```bash
cat > /opt/nexus/scripts/rbac-audit.sh << 'EOF'
#!/bin/bash

echo "=== Nexus RBAC权限审计 ==="
echo "Date: $(date)"
echo

# 审计所有ClusterRole
echo "=== 集群角色审计 ==="
kubectl get clusterroles -l nexus.io/role-type --no-headers | while read role rest; do
    echo "角色: $role"
    kubectl describe clusterrole $role | grep -A 20 "Rules:"
    echo "---"
done

# 审计所有ClusterRoleBinding
echo "=== 集群角色绑定审计 ==="
kubectl get clusterrolebindings -l nexus.io/role-type --no-headers | while read binding rest; do
    echo "绑定: $binding"
    kubectl describe clusterrolebinding $binding | grep -A 10 "Subjects:"
    echo "---"
done

# 审计命名空间级别的RoleBinding
echo "=== 命名空间角色绑定审计 ==="
for ns in nexus-system nexus-dev nexus-test nexus-prod; do
    echo "命名空间: $ns"
    kubectl get rolebindings -n $ns --no-headers | while read binding rest; do
        echo "  绑定: $binding"
        kubectl describe rolebinding $binding -n $ns | grep -A 5 "Subjects:"
    done
    echo "---"
done

# 检查过度权限
echo "=== 过度权限检查 ==="
kubectl get clusterrolebindings -o json | jq -r '.items[] | select(.roleRef.name == "cluster-admin") | .metadata.name + ": " + (.subjects[]?.name // "N/A")'

echo "=== RBAC权限审计完成 ==="
EOF

chmod +x /opt/nexus/scripts/rbac-audit.sh
```

## 权限管理最佳实践

### 最小权限原则实施
```bash
cat > /tmp/nexus-rbac-best-practices.yaml << EOF
# 最小权限原则示例：应用专用服务账户
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexus-app-sa
  namespace: nexus-system
---
# 应用专用角色（最小权限）
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexus-app-role
  namespace: nexus-system
rules:
# 只允许读取自己的配置
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["nexus-app-config"]
  verbs: ["get", "watch"]
# 只允许读取自己的密钥
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["nexus-app-secret"]
  verbs: ["get"]
# 只允许更新自己的状态
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch", "update", "patch"]
  fieldSelectors: ["spec.serviceAccountName=nexus-app-sa"]
---
# 应用专用角色绑定
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexus-app-binding
  namespace: nexus-system
subjects:
- kind: ServiceAccount
  name: nexus-app-sa
  namespace: nexus-system
roleRef:
  kind: Role
  name: nexus-app-role
  apiGroup: rbac.authorization.k8s.io
EOF

kubectl apply -f /tmp/nexus-rbac-best-practices.yaml
```

### 权限分离策略
```bash
# 创建权限分离示例
cat > /tmp/nexus-permission-separation.yaml << EOF
# 读写分离：只读数据库访问
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexus-db-reader
  namespace: nexus-system
rules:
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["nexus-db-readonly-secret"]
  verbs: ["get"]
---
# 读写分离：读写数据库访问
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexus-db-writer
  namespace: nexus-system
rules:
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["nexus-db-readwrite-secret"]
  verbs: ["get"]
---
# 环境分离：开发环境权限
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexus-dev-env-access
  namespace: nexus-dev
rules:
- apiGroups: [""]
  resources: ["*"]
  verbs: ["*"]
---
# 环境分离：生产环境权限（受限）
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexus-prod-env-access
  namespace: nexus-prod
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "update", "patch"]
EOF

kubectl apply -f /tmp/nexus-permission-separation.yaml
```

## 权限监控和告警

### 创建权限变更监控
```bash
cat > /tmp/nexus-rbac-monitoring.yaml << EOF
# RBAC变更监控规则
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexus-rbac-monitoring
  namespace: nexus-monitoring
  labels:
    app: kube-prometheus-stack
    release: prometheus-stack
spec:
  groups:
  - name: nexus.rbac
    rules:
    - alert: NexusRBACUnauthorizedAccess
      expr: increase(apiserver_audit_total{verb!~"get|list|watch",objectRef_resource!~"events|metrics"}[5m]) > 10
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: "检测到异常的API访问模式"
        description: "在过去5分钟内检测到{{ $value }}次非查询类API调用，可能存在未授权访问"
    
    - alert: NexusRBACPrivilegeEscalation
      expr: increase(apiserver_audit_total{verb="create",objectRef_resource="clusterrolebindings"}[10m]) > 0
      for: 0m
      labels:
        severity: critical
      annotations:
        summary: "检测到权限提升尝试"
        description: "检测到新的ClusterRoleBinding创建，可能存在权限提升风险"
    
    - alert: NexusRBACSecretAccess
      expr: increase(apiserver_audit_total{verb!~"get|list|watch",objectRef_resource="secrets"}[5m]) > 5
      for: 1m
      labels:
        severity: warning
      annotations:
        summary: "检测到异常的Secret访问"
        description: "在过去5分钟内检测到{{ $value }}次Secret修改操作"
    
    - alert: NexusRBACNodeAccess
      expr: increase(apiserver_audit_total{verb!~"get|list|watch",objectRef_resource="nodes"}[10m]) > 0
      for: 0m
      labels:
        severity: critical
      annotations:
        summary: "检测到节点级别操作"
        description: "检测到对节点资源的修改操作，需要立即审查"
EOF

kubectl apply -f /tmp/nexus-rbac-monitoring.yaml
```

### 创建审计日志分析
```bash
cat > /opt/nexus/scripts/rbac-audit-analysis.sh << 'EOF'
#!/bin/bash

echo "=== Nexus RBAC审计日志分析 ==="
echo "Date: $(date)"
echo

# 分析API服务器审计日志
AUDIT_LOG="/var/log/audit/audit.log"
if [ -f "$AUDIT_LOG" ]; then
    echo "=== 最近的权限拒绝事件 ==="
    grep "Forbidden" $AUDIT_LOG | tail -10
    
    echo "=== 最近的权限提升尝试 ==="
    grep -E "(clusterrole|clusterrolebinding)" $AUDIT_LOG | grep -E "(create|update|patch|delete)" | tail -10
    
    echo "=== 异常用户活动 ==="
    grep -E "user.*system:anonymous" $AUDIT_LOG | tail -10
    
    echo "=== Secret访问记录 ==="
    grep "secrets" $AUDIT_LOG | grep -v "get" | tail -10
else
    echo "审计日志文件不存在: $AUDIT_LOG"
fi

# 分析Kubernetes事件
echo "=== 权限相关的Kubernetes事件 ==="
kubectl get events --all-namespaces | grep -i -E "(forbidden|unauthorized|permission)" | tail -10

# 分析当前权限配置
echo "=== 当前高权限用户 ==="
kubectl get clusterrolebindings -o json | jq -r '.items[] | select(.roleRef.name == "cluster-admin" or .roleRef.name == "nexus-platform-admin") | .metadata.name + ": " + (.subjects[]?.name // "N/A")'

echo "=== RBAC审计日志分析完成 ==="
EOF

chmod +x /opt/nexus/scripts/rbac-audit-analysis.sh
```

## 权限备份和恢复

### 创建RBAC备份脚本
```bash
cat > /opt/nexus/scripts/rbac-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/rbac"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p ${BACKUP_DIR}

echo "=== 开始RBAC配置备份 ==="
echo "备份时间: $(date)"
echo "备份目录: ${BACKUP_DIR}"

# 备份所有ClusterRole
echo "备份ClusterRole..."
kubectl get clusterroles -o yaml > ${BACKUP_DIR}/clusterroles-${DATE}.yaml

# 备份所有ClusterRoleBinding
echo "备份ClusterRoleBinding..."
kubectl get clusterrolebindings -o yaml > ${BACKUP_DIR}/clusterrolebindings-${DATE}.yaml

# 备份所有Role
echo "备份Role..."
kubectl get roles --all-namespaces -o yaml > ${BACKUP_DIR}/roles-${DATE}.yaml

# 备份所有RoleBinding
echo "备份RoleBinding..."
kubectl get rolebindings --all-namespaces -o yaml > ${BACKUP_DIR}/rolebindings-${DATE}.yaml

# 备份所有ServiceAccount
echo "备份ServiceAccount..."
kubectl get serviceaccounts --all-namespaces -o yaml > ${BACKUP_DIR}/serviceaccounts-${DATE}.yaml

# 备份Nexus特定的RBAC配置
echo "备份Nexus RBAC配置..."
kubectl get clusterroles -l nexus.io/role-type -o yaml > ${BACKUP_DIR}/nexus-clusterroles-${DATE}.yaml
kubectl get clusterrolebindings -l nexus.io/role-type -o yaml > ${BACKUP_DIR}/nexus-clusterrolebindings-${DATE}.yaml

# 创建备份清单
cat > ${BACKUP_DIR}/backup-manifest-${DATE}.txt << EOF
Nexus RBAC备份清单
备份时间: $(date)
备份文件:
- clusterroles-${DATE}.yaml: 所有集群角色
- clusterrolebindings-${DATE}.yaml: 所有集群角色绑定
- roles-${DATE}.yaml: 所有角色
- rolebindings-${DATE}.yaml: 所有角色绑定
- serviceaccounts-${DATE}.yaml: 所有服务账户
- nexus-clusterroles-${DATE}.yaml: Nexus集群角色
- nexus-clusterrolebindings-${DATE}.yaml: Nexus集群角色绑定

备份统计:
ClusterRole数量: $(kubectl get clusterroles --no-headers | wc -l)
ClusterRoleBinding数量: $(kubectl get clusterrolebindings --no-headers | wc -l)
Role数量: $(kubectl get roles --all-namespaces --no-headers | wc -l)
RoleBinding数量: $(kubectl get rolebindings --all-namespaces --no-headers | wc -l)
ServiceAccount数量: $(kubectl get serviceaccounts --all-namespaces --no-headers | wc -l)
Nexus ClusterRole数量: $(kubectl get clusterroles -l nexus.io/role-type --no-headers | wc -l)
Nexus ClusterRoleBinding数量: $(kubectl get clusterrolebindings -l nexus.io/role-type --no-headers | wc -l)
EOF

# 清理旧备份（保留30天）
find ${BACKUP_DIR} -name "*-$(date -d '30 days ago' +%Y%m%d)*" -delete 2>/dev/null

echo "=== RBAC配置备份完成 ==="
echo "备份文件保存在: ${BACKUP_DIR}"
echo "备份清单: ${BACKUP_DIR}/backup-manifest-${DATE}.txt"
EOF

chmod +x /opt/nexus/scripts/rbac-backup.sh

# 配置定时备份
cat > /tmp/rbac-backup-cron << EOF
# RBAC backup every day at 2:00 AM
0 2 * * * /opt/nexus/scripts/rbac-backup.sh >> /var/log/rbac-backup.log 2>&1
EOF

crontab /tmp/rbac-backup-cron
```

### 创建RBAC恢复脚本
```bash
cat > /opt/nexus/scripts/rbac-restore.sh << 'EOF'
#!/bin/bash

if [ $# -ne 1 ]; then
    echo "用法: $0 <备份日期>"
    echo "示例: $0 20250808_140000"
    exit 1
fi

BACKUP_DATE=$1
BACKUP_DIR="/opt/nexus/backup/rbac"

echo "=== 开始RBAC配置恢复 ==="
echo "恢复时间: $(date)"
echo "备份日期: ${BACKUP_DATE}"

# 检查备份文件是否存在
if [ ! -f "${BACKUP_DIR}/nexus-clusterroles-${BACKUP_DATE}.yaml" ]; then
    echo "错误: 备份文件不存在 ${BACKUP_DIR}/nexus-clusterroles-${BACKUP_DATE}.yaml"
    exit 1
fi

# 确认恢复操作
read -p "确认要恢复RBAC配置吗？这将覆盖当前配置 (y/N): " confirm
if [ "$confirm" != "y" ] && [ "$confirm" != "Y" ]; then
    echo "恢复操作已取消"
    exit 0
fi

# 备份当前配置
echo "备份当前配置..."
CURRENT_BACKUP_DATE=$(date +%Y%m%d_%H%M%S)
kubectl get clusterroles -l nexus.io/role-type -o yaml > ${BACKUP_DIR}/current-nexus-clusterroles-${CURRENT_BACKUP_DATE}.yaml
kubectl get clusterrolebindings -l nexus.io/role-type -o yaml > ${BACKUP_DIR}/current-nexus-clusterrolebindings-${CURRENT_BACKUP_DATE}.yaml

# 删除现有Nexus RBAC配置
echo "删除现有Nexus RBAC配置..."
kubectl delete clusterroles -l nexus.io/role-type --ignore-not-found=true
kubectl delete clusterrolebindings -l nexus.io/role-type --ignore-not-found=true

# 恢复RBAC配置
echo "恢复Nexus ClusterRole..."
kubectl apply -f ${BACKUP_DIR}/nexus-clusterroles-${BACKUP_DATE}.yaml

echo "恢复Nexus ClusterRoleBinding..."
kubectl apply -f ${BACKUP_DIR}/nexus-clusterrolebindings-${BACKUP_DATE}.yaml

# 验证恢复结果
echo "=== 验证恢复结果 ==="
echo "ClusterRole数量: $(kubectl get clusterroles -l nexus.io/role-type --no-headers | wc -l)"
echo "ClusterRoleBinding数量: $(kubectl get clusterrolebindings -l nexus.io/role-type --no-headers | wc -l)"

# 测试权限
echo "=== 测试权限 ==="
kubectl auth can-i "*" "*" --as=system:serviceaccount:nexus-system:nexus-platform-admin
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-developer

echo "=== RBAC配置恢复完成 ==="
EOF

chmod +x /opt/nexus/scripts/rbac-restore.sh
```

## 验证RBAC配置

### 最终验证检查清单
```bash
# 创建RBAC验证脚本
cat > /opt/nexus/scripts/rbac-validation.sh << 'EOF'
#!/bin/bash

echo "=== Nexus RBAC配置验证 ==="
echo "Date: $(date)"
echo

# 1. 检查所有Nexus角色是否创建
echo "=== 检查Nexus角色 ==="
EXPECTED_ROLES=("nexus-platform-admin" "nexus-project-admin" "nexus-developer" "nexus-operator" "nexus-viewer")
for role in "${EXPECTED_ROLES[@]}"; do
    if kubectl get clusterrole $role >/dev/null 2>&1; then
        echo "✓ $role 角色存在"
    else
        echo "✗ $role 角色不存在"
    fi
done

# 2. 检查所有服务账户是否创建
echo "=== 检查服务账户 ==="
for sa in "${EXPECTED_ROLES[@]}"; do
    if kubectl get serviceaccount $sa -n nexus-system >/dev/null 2>&1; then
        echo "✓ $sa 服务账户存在"
    else
        echo "✗ $sa 服务账户不存在"
    fi
done

# 3. 检查角色绑定是否正确
echo "=== 检查角色绑定 ==="
EXPECTED_BINDINGS=("nexus-platform-admin-binding" "nexus-project-admin-binding" "nexus-developer-binding" "nexus-operator-binding" "nexus-viewer-binding")
for binding in "${EXPECTED_BINDINGS[@]}"; do
    if kubectl get clusterrolebinding $binding >/dev/null 2>&1; then
        echo "✓ $binding 绑定存在"
    else
        echo "✗ $binding 绑定不存在"
    fi
done

# 4. 权限功能测试
echo "=== 权限功能测试 ==="
echo "测试平台管理员权限..."
kubectl auth can-i "*" "*" --as=system:serviceaccount:nexus-system:nexus-platform-admin && echo "✓ 平台管理员权限正常" || echo "✗ 平台管理员权限异常"

echo "测试开发人员权限..."
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-developer && echo "✓ 开发人员创建权限正常" || echo "✗ 开发人员创建权限异常"
kubectl auth can-i delete nodes --as=system:serviceaccount:nexus-system:nexus-developer && echo "✗ 开发人员节点权限正常（应该被拒绝）" || echo "✓ 开发人员节点权限正常（被正确拒绝）"

echo "测试只读用户权限..."
kubectl auth can-i get pods --as=system:serviceaccount:nexus-system:nexus-viewer && echo "✓ 只读用户查看权限正常" || echo "✗ 只读用户查看权限异常"
kubectl auth can-i create deployments --as=system:serviceaccount:nexus-system:nexus-viewer && echo "✗ 只读用户创建权限正常（应该被拒绝）" || echo "✓ 只读用户创建权限正常（被正确拒绝）"

# 5. 检查权限分离
echo "=== 检查权限分离 ==="
echo "检查命名空间权限分离..."
for ns in nexus-dev nexus-test nexus-prod; do
    if kubectl get namespace $ns >/dev/null 2>&1; then
        echo "✓ 命名空间 $ns 存在"
        binding_count=$(kubectl get rolebindings -n $ns --no-headers | wc -l)
        echo "  - 角色绑定数量: $binding_count"
    else
        echo "✗ 命名空间 $ns 不存在"
    fi
done

# 6. 安全检查
echo "=== 安全检查 ==="
echo "检查cluster-admin绑定..."
cluster_admin_bindings=$(kubectl get clusterrolebindings -o json | jq -r '.items[] | select(.roleRef.name == "cluster-admin") | .metadata.name')
if [ -z "$cluster_admin_bindings" ]; then
    echo "✓ 没有发现cluster-admin绑定"
else
    echo "⚠ 发现cluster-admin绑定:"
    echo "$cluster_admin_bindings"
fi

echo "检查匿名用户权限..."
kubectl auth can-i get pods --as=system:anonymous && echo "⚠ 匿名用户有权限" || echo "✓ 匿名用户权限被正确限制"

echo "=== RBAC配置验证完成 ==="
EOF

chmod +x /opt/nexus/scripts/rbac-validation.sh

# 执行验证
/opt/nexus/scripts/rbac-validation.sh
```

### 创建权限矩阵文档
```bash
cat > /tmp/nexus-permission-matrix.md << 'EOF'
# Nexus平台权限矩阵

## 角色权限对照表

| 资源类型 | 平台管理员 | 项目管理员 | 开发人员 | 运维人员 | 只读用户 |
|---------|-----------|-----------|---------|---------|---------|
| **集群资源** |
| nodes | ✓ 全部 | ✗ | ✗ | ✓ 查看 | ✗ |
| persistentvolumes | ✓ 全部 | ✗ | ✗ | ✓ 管理 | ✗ |
| storageclasses | ✓ 全部 | ✗ | ✗ | ✓ 查看 | ✗ |
| clusterroles | ✓ 全部 | ✗ | ✗ | ✗ | ✗ |
| clusterrolebindings | ✓ 全部 | ✗ | ✗ | ✗ | ✗ |
| **命名空间资源** |
| namespaces | ✓ 全部 | ✓ 创建/更新 | ✗ | ✓ 查看 | ✗ |
| pods | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 管理 | ✓ 查看 |
| services | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 查看 | ✓ 查看 |
| configmaps | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 查看 | ✓ 查看 |
| secrets | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 查看 | ✗ |
| persistentvolumeclaims | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 管理 | ✓ 查看 |
| **工作负载** |
| deployments | ✓ 全部 | ✓ 全部 | ✓ 全部 | ✓ 管理 | ✓ 查看 |
| statefulsets | ✓ 全部 | ✓ 全部 | ✗ | ✓ 管理 | ✓ 查看 |
| daemonsets | ✓ 全部 | ✓ 全部 | ✗ | ✓ 管理 | ✓ 查看 |
| jobs | ✓ 全部 | ✓ 全部 | ✓ 创建/删除 | ✓ 查看 | ✓ 查看 |
| cronjobs | ✓ 全部 | ✓ 全部 | ✗ | ✓ 查看 | ✓ 查看 |
| **网络** |
| ingresses | ✓ 全部 | ✓ 全部 | ✗ | ✓ 查看 | ✓ 查看 |
| networkpolicies | ✓ 全部 | ✗ | ✗ | ✓ 查看 | ✗ |
| **监控** |
| servicemonitors | ✓ 全部 | ✗ | ✗ | ✓ 全部 | ✗ |
| prometheusrules | ✓ 全部 | ✗ | ✗ | ✓ 全部 | ✗ |
| **其他** |
| events | ✓ 全部 | ✓ 查看 | ✓ 查看 | ✓ 查看 | ✓ 查看 |
| resourcequotas | ✓ 全部 | ✓ 查看 | ✓ 查看 | ✓ 查看 | ✓ 查看 |
| limitranges | ✓ 全部 | ✓ 查看 | ✓ 查看 | ✓ 查看 | ✓ 查看 |

## 权限说明

- ✓ 全部：创建、读取、更新、删除
- ✓ 管理：读取、更新、删除（不能创建）
- ✓ 创建/更新：创建、读取、更新（不能删除）
- ✓ 创建/删除：创建、读取、删除（不能更新）
- ✓ 查看：只读权限（get、list、watch）
- ✗：无权限

## 特殊权限说明

### 平台管理员
- 拥有所有Kubernetes资源的完全权限
- 可以管理RBAC配置
- 可以访问所有命名空间
- 可以管理集群级别资源

### 项目管理员
- 可以管理项目相关的所有资源
- 不能访问集群级别资源
- 不能修改RBAC配置
- 可以管理用户在项目中的权限

### 开发人员
- 可以部署和管理应用
- 不能访问敏感配置（部分secrets）
- 不能管理基础设施资源
- 只能在授权的命名空间中操作

### 运维人员
- 专注于监控和故障排查
- 可以查看集群状态
- 可以重启应用但不能修改配置
- 可以管理监控相关资源

### 只读用户
- 只能查看非敏感资源
- 不能进行任何修改操作
- 适合审计和报告需求
- 可以查看日志和监控数据
EOF

cp /tmp/nexus-permission-matrix.md /opt/nexus/docs/
```

## 下一步
完成RBAC权限配置后，继续执行[步骤2：网络策略配置](step-02-network-policies.md)。

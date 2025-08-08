# Nexus 架构设计文档

本文档详细介绍 Nexus 大数据操作系统平台的整体架构设计、核心组件和技术选型。

## 🏗️ 整体架构

### 架构概览

Nexus 采用分层微服务架构，从下到上分为：

```
┌─────────────────────────────────────────────────────────────┐
│                    用户界面层 (UI Layer)                     │
├─────────────────────────────────────────────────────────────┤
│                    API 网关层 (Gateway Layer)               │
├─────────────────────────────────────────────────────────────┤
│                    业务服务层 (Service Layer)               │
├─────────────────────────────────────────────────────────────┤
│                    编排层 (Orchestration Layer)             │
├─────────────────────────────────────────────────────────────┤
│                    基础设施层 (Infrastructure Layer)         │
└─────────────────────────────────────────────────────────────┘
```

### 核心设计原则

1. **微服务架构**: 服务解耦，独立部署和扩展
2. **云原生设计**: 基于 Kubernetes 的容器化部署
3. **弹性伸缩**: 根据负载自动调整资源
4. **高可用性**: 多副本部署，故障自动恢复
5. **安全优先**: 端到端加密，RBAC 权限控制

## 🔧 核心组件架构

### 1. 用户界面层

```
┌─────────────────────────────────────────────────────────────┐
│  Web 控制台  │  移动端 App  │  CLI 工具  │  第三方集成      │
├─────────────────────────────────────────────────────────────┤
│  React + TypeScript + Ant Design                           │
│  实时数据展示 | 任务管理 | 集群监控 | 告警处理              │
└─────────────────────────────────────────────────────────────┘
```

**技术栈**:
- **前端框架**: React 18 + TypeScript
- **UI 组件库**: Ant Design Pro
- **状态管理**: Redux Toolkit + RTK Query
- **图表库**: Apache ECharts
- **实时通信**: WebSocket + Server-Sent Events

### 2. API 网关层

```
┌─────────────────────────────────────────────────────────────┐
│                    Nexus Gateway                            │
├─────────────────────────────────────────────────────────────┤
│  路由管理  │  负载均衡  │  限流熔断  │  认证授权  │  监控日志  │
├─────────────────────────────────────────────────────────────┤
│  Kong Gateway + Go 自定义插件                               │
└─────────────────────────────────────────────────────────────┘
```

**核心功能**:
- **统一入口**: 所有外部请求的唯一入口
- **服务发现**: 自动发现后端服务实例
- **负载均衡**: 支持多种负载均衡算法
- **安全防护**: JWT 认证、API 限流、CORS 处理
- **监控追踪**: 请求链路追踪和性能监控

### 3. 业务服务层

#### 3.1 调度服务 (Scheduler Service)

```go
// 核心调度器接口
type Scheduler interface {
    // 提交任务
    SubmitJob(ctx context.Context, job *Job) (*JobStatus, error)
    
    // 取消任务
    CancelJob(ctx context.Context, jobID string) error
    
    // 获取任务状态
    GetJobStatus(ctx context.Context, jobID string) (*JobStatus, error)
    
    // 资源调度
    ScheduleResources(ctx context.Context, request *ResourceRequest) (*ResourceAllocation, error)
}
```

**DRF 算法实现**:
```go
// DRF (Dominant Resource Fairness) 调度算法
type DRFScheduler struct {
    clusters    map[string]*Cluster
    users       map[string]*User
    resources   *ResourcePool
    allocations map[string]*Allocation
}

func (d *DRFScheduler) Schedule(jobs []*Job) []*Allocation {
    // 1. 计算每个用户的主导资源
    dominantShares := d.calculateDominantShares()
    
    // 2. 按主导资源份额排序
    sortedUsers := d.sortUsersByDominantShare(dominantShares)
    
    // 3. 为用户分配资源
    allocations := make([]*Allocation, 0)
    for _, user := range sortedUsers {
        allocation := d.allocateResourcesForUser(user)
        if allocation != nil {
            allocations = append(allocations, allocation)
        }
    }
    
    return allocations
}
```

#### 3.2 监控服务 (Monitor Service)

```
┌─────────────────────────────────────────────────────────────┐
│                    监控服务架构                              │
├─────────────────────────────────────────────────────────────┤
│  Prometheus  │  Grafana  │  AlertManager  │  Jaeger        │
├─────────────────────────────────────────────────────────────┤
│  指标收集    │  可视化   │  告警处理      │  链路追踪       │
└─────────────────────────────────────────────────────────────┘
```

**监控指标体系**:
```yaml
# 集群级别指标
cluster_metrics:
  - cluster_nodes_total
  - cluster_cpu_usage_percent
  - cluster_memory_usage_percent
  - cluster_storage_usage_percent
  - cluster_network_io_bytes

# 服务级别指标
service_metrics:
  - service_request_duration_seconds
  - service_request_total
  - service_error_rate
  - service_availability_percent

# 任务级别指标
job_metrics:
  - job_execution_duration_seconds
  - job_queue_wait_time_seconds
  - job_success_rate
  - job_resource_utilization
```

#### 3.3 部署服务 (Deployer Service)

```go
// 集群部署接口
type ClusterDeployer interface {
    // 部署 Hadoop 集群
    DeployHadoop(ctx context.Context, config *HadoopConfig) (*DeploymentStatus, error)
    
    // 部署 Ceph 集群
    DeployCeph(ctx context.Context, config *CephConfig) (*DeploymentStatus, error)
    
    // 扩缩容集群
    ScaleCluster(ctx context.Context, clusterID string, replicas int32) error
    
    // 升级集群
    UpgradeCluster(ctx context.Context, clusterID string, version string) error
}
```

**部署流程**:
```mermaid
graph TD
    A[接收部署请求] --> B[验证配置参数]
    B --> C[生成 Kubernetes 资源]
    C --> D[创建命名空间]
    D --> E[部署存储卷]
    E --> F[部署配置映射]
    F --> G[部署服务组件]
    G --> H[健康检查]
    H --> I{部署成功?}
    I -->|是| J[返回成功状态]
    I -->|否| K[回滚操作]
    K --> L[返回错误信息]
```

### 4. 编排层 (Kubernetes)

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes 集群                          │
├─────────────────────────────────────────────────────────────┤
│  Pod 管理  │  服务发现  │  配置管理  │  存储编排  │  网络管理  │
├─────────────────────────────────────────────────────────────┤
│  自定义资源定义 (CRD) + Operator 模式                        │
└─────────────────────────────────────────────────────────────┘
```

**自定义资源定义**:
```yaml
# Hadoop 集群 CRD
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: hadoopclusters.bigdata.nexus.io
spec:
  group: bigdata.nexus.io
  versions:
  - name: v1
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              namenode:
                type: object
                properties:
                  replicas:
                    type: integer
                    minimum: 1
                  resources:
                    type: object
              datanode:
                type: object
                properties:
                  replicas:
                    type: integer
                    minimum: 1
                  resources:
                    type: object
```

### 5. 基础设施层

#### 5.1 存储系统

```
┌─────────────────────────────────────────────────────────────┐
│                    分布式存储架构                            │
├─────────────────────────────────────────────────────────────┤
│    HDFS 集群    │    Ceph 集群    │    对象存储 (S3)        │
├─────────────────────────────────────────────────────────────┤
│  结构化数据存储  │  块存储/文件存储 │  非结构化数据存储        │
└─────────────────────────────────────────────────────────────┘
```

**存储配置示例**:
```yaml
# HDFS 配置
hdfs:
  namenode:
    replicas: 2
    storage: "100Gi"
    storageClass: "fast-ssd"
  datanode:
    replicas: 6
    storage: "1Ti"
    storageClass: "standard-hdd"
  replication: 3

# Ceph 配置
ceph:
  mon:
    replicas: 3
  osd:
    replicas: 6
    storage: "2Ti"
  mds:
    replicas: 2
  pools:
    - name: "nexus-data"
      size: 3
      type: "replicated"
```

#### 5.2 计算引擎

```
┌─────────────────────────────────────────────────────────────┐
│                    多计算引擎支持                            │
├─────────────────────────────────────────────────────────────┤
│  Apache Spark  │  Apache Flink  │  MapReduce  │  Presto    │
├─────────────────────────────────────────────────────────────┤
│    流处理      │    实时计算    │   批处理    │  交互查询   │
└─────────────────────────────────────────────────────────────┘
```

## 🔐 安全架构

### 认证授权体系

```
┌─────────────────────────────────────────────────────────────┐
│                    安全架构图                                │
├─────────────────────────────────────────────────────────────┤
│  用户认证  │  服务认证  │  权限控制  │  审计日志  │  数据加密  │
├─────────────────────────────────────────────────────────────┤
│    OIDC    │    mTLS    │   RBAC    │   审计    │  端到端   │
└─────────────────────────────────────────────────────────────┘
```

**RBAC 权限模型**:
```yaml
# 角色定义
roles:
  - name: "cluster-admin"
    permissions:
      - "cluster:*"
      - "job:*"
      - "user:*"
  
  - name: "developer"
    permissions:
      - "job:create"
      - "job:read"
      - "job:update"
      - "cluster:read"
  
  - name: "viewer"
    permissions:
      - "cluster:read"
      - "job:read"

# 用户角色绑定
roleBindings:
  - user: "admin@company.com"
    role: "cluster-admin"
  - user: "dev@company.com"
    role: "developer"
```

## 📊 性能优化

### 1. 资源调度优化

**多级调度策略**:
```go
type MultiLevelScheduler struct {
    // 第一级：集群级调度
    clusterScheduler ClusterScheduler
    
    // 第二级：节点级调度
    nodeScheduler NodeScheduler
    
    // 第三级：任务级调度
    taskScheduler TaskScheduler
}

func (m *MultiLevelScheduler) Schedule(job *Job) (*Allocation, error) {
    // 1. 选择最优集群
    cluster := m.clusterScheduler.SelectCluster(job)
    
    // 2. 选择最优节点
    nodes := m.nodeScheduler.SelectNodes(cluster, job)
    
    // 3. 分配具体任务
    allocation := m.taskScheduler.AllocateTasks(nodes, job)
    
    return allocation, nil
}
```

### 2. 缓存策略

```go
// 多级缓存架构
type CacheManager struct {
    // L1: 内存缓存 (Redis)
    memoryCache Cache
    
    // L2: 分布式缓存 (Redis Cluster)
    distributedCache Cache
    
    // L3: 持久化缓存 (数据库)
    persistentCache Cache
}
```

### 3. 数据库优化

```sql
-- 分区表设计
CREATE TABLE job_history (
    id BIGINT PRIMARY KEY,
    job_id VARCHAR(64) NOT NULL,
    status VARCHAR(32) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
) PARTITION BY RANGE (created_at) (
    PARTITION p202401 VALUES LESS THAN ('2024-02-01'),
    PARTITION p202402 VALUES LESS THAN ('2024-03-01'),
    -- ...
);

-- 索引优化
CREATE INDEX idx_job_history_status_time ON job_history(status, created_at);
CREATE INDEX idx_job_history_job_id ON job_history(job_id);
```

## 🔄 高可用设计

### 1. 服务高可用

```yaml
# 服务部署配置
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexus-scheduler
spec:
  replicas: 3  # 多副本部署
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    spec:
      affinity:
        podAntiAffinity:  # 反亲和性，避免单点故障
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: nexus-scheduler
            topologyKey: kubernetes.io/hostname
```

### 2. 数据高可用

```yaml
# 数据库主从配置
database:
  master:
    host: "postgres-master"
    replicas: 1
  slaves:
    hosts: 
      - "postgres-slave-1"
      - "postgres-slave-2"
    replicas: 2
  backup:
    schedule: "0 2 * * *"  # 每天凌晨2点备份
    retention: "30d"
```

## 🚀 扩展性设计

### 1. 水平扩展

```go
// 自动扩缩容控制器
type AutoScaler struct {
    metrics    MetricsCollector
    scheduler  Scheduler
    kubeClient kubernetes.Interface
}

func (a *AutoScaler) Scale(ctx context.Context) error {
    // 1. 收集指标
    metrics := a.metrics.Collect()
    
    // 2. 计算所需副本数
    desiredReplicas := a.calculateDesiredReplicas(metrics)
    
    // 3. 执行扩缩容
    return a.scaleDeployment(ctx, desiredReplicas)
}
```

### 2. 插件化架构

```go
// 插件接口定义
type Plugin interface {
    Name() string
    Version() string
    Initialize(config map[string]interface{}) error
    Execute(ctx context.Context, input interface{}) (interface{}, error)
    Cleanup() error
}

// 插件管理器
type PluginManager struct {
    plugins map[string]Plugin
    loader  PluginLoader
}
```

## 📈 监控告警

### 告警规则配置

```yaml
# Prometheus 告警规则
groups:
- name: nexus-cluster
  rules:
  - alert: ClusterNodeDown
    expr: up{job="kubernetes-nodes"} == 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "集群节点 {{ $labels.instance }} 已下线"
      
  - alert: HighCPUUsage
    expr: (100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)) > 80
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "节点 {{ $labels.instance }} CPU 使用率过高"
```

## 🔧 技术选型总结

| 层级 | 组件 | 技术选型 | 理由 |
|------|------|----------|------|
| 前端 | UI框架 | React + TypeScript | 生态丰富，类型安全 |
| 前端 | 组件库 | Ant Design Pro | 企业级组件，开箱即用 |
| 后端 | 开发语言 | Go | 高性能，并发友好 |
| 后端 | Web框架 | Gin | 轻量级，性能优秀 |
| 数据库 | 关系型 | PostgreSQL | 功能强大，扩展性好 |
| 数据库 | 缓存 | Redis | 高性能内存数据库 |
| 消息队列 | MQ | Apache Kafka | 高吞吐量，持久化 |
| 编排 | 容器编排 | Kubernetes | 云原生标准 |
| 监控 | 指标收集 | Prometheus | 云原生监控标准 |
| 监控 | 可视化 | Grafana | 强大的图表能力 |
| 存储 | 分布式文件 | HDFS | 大数据生态标准 |
| 存储 | 对象存储 | Ceph | 统一存储解决方案 |

这个架构设计确保了 Nexus 平台的高性能、高可用性和可扩展性，能够满足企业级大数据处理的各种需求。
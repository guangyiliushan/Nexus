# 集群管理 API

本文档描述 Nexus 平台的集群管理相关 API 接口，包括 Hadoop、Ceph、Spark 等大数据集群的创建、配置、监控和管理。

## 基础信息

- **Base URL**: `/api/v1/clusters`
- **认证方式**: JWT Bearer Token
- **内容类型**: `application/json`
- **权限要求**: 大部分接口需要 `cluster:read` 或更高权限

## 🏗️ 集群基础管理

### 获取集群列表

**接口地址**: `GET /clusters`

**权限要求**: `cluster:read`

**查询参数**:
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20，最大 100
- `type` (string): 集群类型筛选 (hadoop, ceph, spark, flink)
- `status` (string): 集群状态筛选 (creating, running, stopped, error, scaling)
- `search` (string): 搜索关键词 (集群名称)
- `sort` (string): 排序字段 (name, created_at, updated_at)
- `order` (string): 排序方向 (asc, desc)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 15,
    "page": 1,
    "size": 20,
    "clusters": [
      {
        "id": "cluster-001",
        "name": "生产环境Hadoop集群",
        "type": "hadoop",
        "version": "3.3.4",
        "status": "running",
        "health": "healthy",
        "nodes": 12,
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-15T10:30:00Z",
        "creator": "admin",
        "resources": {
          "cpu_cores": 240,
          "memory_gb": 960,
          "storage_tb": 100,
          "cpu_usage_percent": 45.2,
          "memory_usage_percent": 58.7,
          "storage_usage_percent": 32.1
        },
        "tags": ["production", "critical"]
      }
    ]
  }
}
```

### 获取集群详情

**接口地址**: `GET /clusters/{cluster_id}`

**权限要求**: `cluster:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "cluster-001",
    "name": "生产环境Hadoop集群",
    "type": "hadoop",
    "version": "3.3.4",
    "status": "running",
    "health": "healthy",
    "description": "用于生产环境的大数据处理",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "creator": "admin",
    "config": {
      "namenode": {
        "replicas": 2,
        "resources": {
          "cpu": "4000m",
          "memory": "8Gi",
          "storage": "100Gi"
        },
        "high_availability": true
      },
      "datanode": {
        "replicas": 6,
        "resources": {
          "cpu": "2000m",
          "memory": "4Gi",
          "storage": "1Ti"
        }
      },
      "replication_factor": 3,
      "block_size": "128MB"
    },
    "nodes": [
      {
        "id": "node-001",
        "name": "namenode-0",
        "role": "namenode",
        "status": "running",
        "health": "healthy",
        "ip": "10.0.1.10",
        "hostname": "hadoop-namenode-0",
        "resources": {
          "cpu_cores": 4,
          "memory_gb": 8,
          "storage_gb": 100,
          "cpu_usage_percent": 45.2,
          "memory_usage_percent": 60.1,
          "disk_usage_percent": 30.5
        },
        "uptime": "15d 10h 30m",
        "last_heartbeat": "2024-01-15T10:30:00Z"
      }
    ],
    "metrics": {
      "total_resources": {
        "cpu_cores": 240,
        "memory_gb": 960,
        "storage_tb": 100
      },
      "usage": {
        "cpu_usage_percent": 45.2,
        "memory_usage_percent": 58.7,
        "storage_usage_percent": 32.1,
        "network_io_mbps": 125.6
      },
      "performance": {
        "jobs_running": 25,
        "jobs_queued": 8,
        "throughput_mbps": 850.3,
        "avg_response_time_ms": 120
      }
    },
    "tags": ["production", "critical"]
  }
}
```

### 创建集群

**接口地址**: `POST /clusters`

**权限要求**: `cluster:create`

**请求参数**:
```json
{
  "name": "string",          // 集群名称，必填，3-64字符
  "type": "string",          // 集群类型，必填 (hadoop, ceph, spark, flink)
  "version": "string",       // 版本号，必填
  "description": "string",   // 描述，可选
  "config": {                // 集群配置，必填
    // Hadoop 集群配置示例
    "namenode": {
      "replicas": 2,
      "resources": {
        "cpu": "4000m",
        "memory": "8Gi",
        "storage": "100Gi"
      },
      "high_availability": true
    },
    "datanode": {
      "replicas": 6,
      "resources": {
        "cpu": "2000m",
        "memory": "4Gi",
        "storage": "1Ti"
      }
    },
    "replication_factor": 3,
    "block_size": "128MB"
  },
  "tags": ["string"],        // 标签，可选
  "auto_scaling": {          // 自动扩缩容配置，可选
    "enabled": true,
    "min_nodes": 3,
    "max_nodes": 20,
    "cpu_threshold": 80,
    "memory_threshold": 85
  }
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "集群创建成功",
  "data": {
    "cluster_id": "cluster-002",
    "deployment_id": "deploy-12345",
    "status": "creating",
    "estimated_time": "15m",
    "progress": 0
  }
}
```

### 更新集群配置

**接口地址**: `PUT /clusters/{cluster_id}`

**权限要求**: `cluster:update`

**请求参数**:
```json
{
  "name": "string",          // 集群名称，可选
  "description": "string",   // 描述，可选
  "config": {                // 配置更新，可选
    "replication_factor": 3,
    "block_size": "256MB"
  },
  "tags": ["string"],        // 标签，可选
  "auto_scaling": {          // 自动扩缩容配置，可选
    "enabled": true,
    "min_nodes": 5,
    "max_nodes": 30,
    "cpu_threshold": 75,
    "memory_threshold": 80
  }
}
```

### 删除集群

**接口地址**: `DELETE /clusters/{cluster_id}`

**权限要求**: `cluster:delete`

**查询参数**:
- `force` (boolean): 强制删除，默认 false
- `backup` (boolean): 删除前备份，默认 true

**响应示例**:
```json
{
  "code": 200,
  "message": "集群删除成功",
  "data": {
    "backup_id": "backup-12345",
    "cleanup_jobs": ["cleanup-001", "cleanup-002"]
  }
}
```

## ⚡ 集群操作管理

### 启动集群

**接口地址**: `POST /clusters/{cluster_id}/start`

**权限要求**: `cluster:update`

**响应示例**:
```json
{
  "code": 200,
  "message": "集群启动中",
  "data": {
    "operation_id": "op-12345",
    "estimated_time": "5m"
  }
}
```

### 停止集群

**接口地址**: `POST /clusters/{cluster_id}/stop`

**权限要求**: `cluster:update`

**请求参数**:
```json
{
  "graceful": true,          // 优雅停止，默认 true
  "timeout": 300             // 超时时间（秒），默认 300
}
```

### 重启集群

**接口地址**: `POST /clusters/{cluster_id}/restart`

**权限要求**: `cluster:update`

**请求参数**:
```json
{
  "rolling": true,           // 滚动重启，默认 true
  "batch_size": 1            // 批次大小，默认 1
}
```

### 扩缩容集群

**接口地址**: `POST /clusters/{cluster_id}/scale`

**权限要求**: `cluster:scale`

**请求参数**:
```json
{
  "component": "string",     // 组件名称，必填 (namenode, datanode, etc.)
  "replicas": 8,             // 目标副本数，必填
  "strategy": "string"       // 扩缩容策略，可选 (rolling, recreate)
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "扩缩容操作已启动",
  "data": {
    "operation_id": "scale-12345",
    "current_replicas": 6,
    "target_replicas": 8,
    "estimated_time": "10m"
  }
}
```

### 升级集群

**接口地址**: `POST /clusters/{cluster_id}/upgrade`

**权限要求**: `cluster:update`

**请求参数**:
```json
{
  "version": "string",       // 目标版本，必填
  "strategy": "string",      // 升级策略，可选 (rolling, blue_green)
  "backup": true,            // 升级前备份，默认 true
  "rollback_on_failure": true // 失败时回滚，默认 true
}
```

## 📊 集群监控

### 获取集群指标

**接
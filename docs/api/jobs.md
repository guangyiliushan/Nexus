# 任务管理 API

本文档描述 Nexus 平台的任务管理相关 API 接口，包括任务提交、监控、取消和管理等功能。

## 基础信息

- **Base URL**: `/api/v1/jobs`
- **认证方式**: JWT Bearer Token
- **内容类型**: `application/json`
- **权限要求**: 大部分接口需要 `job:read` 或更高权限

## 📋 任务基础管理

### 提交任务

**接口地址**: `POST /jobs`

**权限要求**: `job:create`

**请求参数**:
```json
{
  "name": "string",          // 任务名称，必填，3-64字符
  "type": "string",          // 任务类型，必填 (mapreduce, spark, flink, custom)
  "cluster_id": "string",    // 集群ID，必填
  "image": "string",         // 容器镜像，必填
  "command": ["string"],     // 执行命令，必填
  "args": ["string"],        // 命令参数，可选
  "description": "string",   // 任务描述，可选
  "priority": "string",      // 优先级，可选 (low, normal, high, critical)
  "timeout": "string",       // 超时时间，可选，如 "1h", "30m"
  "retry_policy": {          // 重试策略，可选
    "max_retries": 3,
    "backoff_limit": "exponential",
    "initial_delay": "30s"
  },
  "resources": {             // 资源需求，必填
    "cpu": "string",         // CPU需求，如 "1000m"
    "memory": "string",      // 内存需求，如 "2Gi"
    "gpu": "string",         // GPU需求，可选，如 "1"
    "instances": 1,          // 实例数量，默认 1
    "storage": "string"      // 存储需求，可选，如 "10Gi"
  },
  "config": {                // 任务配置，可选
    "mapreduce.job.reduces": "2",
    "spark.executor.memory": "2g",
    "custom.param": "value"
  },
  "env": {                   // 环境变量，可选
    "HADOOP_CONF_DIR": "/etc/hadoop/conf",
    "SPARK_HOME": "/opt/spark"
  },
  "volumes": [               // 数据卷挂载，可选
    {
      "name": "input-data",
      "mount_path": "/data/input",
      "source": "hdfs://namenode:9000/user/data/input"
    }
  ],
  "dependencies": ["string"], // 依赖任务ID列表，可选
  "schedule": {              // 调度配置，可选
    "type": "cron",          // 调度类型 (once, cron, interval)
    "expression": "0 2 * * *", // Cron表达式
    "timezone": "Asia/Shanghai"
  },
  "notifications": {         // 通知配置，可选
    "on_success": ["email:admin@company.com"],
    "on_failure": ["email:admin@company.com", "webhook:http://webhook.url"]
  },
  "tags": ["string"]         // 标签，可选
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "任务提交成功",
  "data": {
    "job_id": "job-12345",
    "name": "WordCount示例任务",
    "status": "pending",
    "queue_position": 3,
    "estimated_start_time": "2024-01-15T11:00:00Z",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### 获取任务列表

**接口地址**: `GET /jobs`

**权限要求**: `job:read`

**查询参数**:
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20，最大 100
- `status` (string): 任务状态筛选 (pending, running, completed, failed, cancelled)
- `type` (string): 任务类型筛选 (mapreduce, spark, flink, custom)
- `cluster_id` (string): 集群ID筛选
- `user_id` (string): 用户ID筛选
- `priority` (string): 优先级筛选 (low, normal, high, critical)
- `search` (string): 搜索关键词 (任务名称)
- `start_time` (string): 开始时间筛选，ISO 8601 格式
- `end_time` (string): 结束时间筛选，ISO 8601 格式
- `sort` (string): 排序字段 (created_at, started_at, priority)
- `order` (string): 排序方向 (asc, desc)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 150,
    "page": 1,
    "size": 20,
    "jobs": [
      {
        "id": "job-12345",
        "name": "WordCount示例任务",
        "type": "mapreduce",
        "status": "running",
        "progress": 65.5,
        "cluster_id": "cluster-001",
        "cluster_name": "生产环境Hadoop集群",
        "user_id": "user-001",
        "username": "admin",
        "priority": "normal",
        "created_at": "2024-01-15T10:00:00Z",
        "started_at": "2024-01-15T10:05:00Z",
        "estimated_completion": "2024-01-15T11:30:00Z",
        "resources": {
          "cpu_allocated": "2000m",
          "memory_allocated": "4Gi",
          "instances": 4,
          "cpu_usage_percent": 85.2,
          "memory_usage_percent": 70.1
        },
        "tags": ["production", "etl"]
      }
    ]
  }
}
```

### 获取任务详情

**接口地址**: `GET /jobs/{job_id}`

**权限要求**: `job:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "job-12345",
    "name": "WordCount示例任务",
    "type": "mapreduce",
    "status": "running",
    "progress": 65.5,
    "cluster_id": "cluster-001",
    "cluster_name": "生产环境Hadoop集群",
    "user_id": "user-001",
    "username": "admin",
    "priority": "normal",
    "description": "统计文本文件中单词出现频率",
    "image": "nexus/hadoop-examples:3.3.4",
    "command": ["hadoop", "jar", "examples.jar", "wordcount", "/input", "/output"],
    "created_at": "2024-01-15T10:00:00Z",
    "started_at": "2024-01-15T10:05:00Z",
    "estimated_completion": "2024-01-15T11:30:00Z",
    "timeout": "2h",
    "retry_policy": {
      "max_retries": 3,
      "current_retry": 0,
      "backoff_limit": "exponential"
    },
    "resources": {
      "requested": {
        "cpu": "2000m",
        "memory": "4Gi",
        "instances": 4
      },
      "allocated": {
        "cpu": "2000m",
        "memory": "4Gi",
        "instances": 4
      },
      "usage": {
        "cpu_usage_percent": 85.2,
        "memory_usage_percent": 70.1,
        "network_io_mbps": 45.6
      }
    },
    "config": {
      "mapreduce.job.reduces": "2",
      "mapreduce.map.memory.mb": "2048"
    },
    "env": {
      "HADOOP_CONF_DIR": "/etc/hadoop/conf"
    },
    "volumes": [
      {
        "name": "input-data",
        "mount_path": "/data/input",
        "source": "hdfs://namenode:9000/user/data/input"
      }
    ],
    "tasks": [
      {
        "id": "task-001",
        "name": "map-task-1",
        "type": "map",
        "status": "completed",
        "progress": 100,
        "node_id": "node-003",
        "started_at": "2024-01-15T10:05:00Z",
        "completed_at": "2024-01-15T10:25:00Z"
      },
      {
        "id": "task-002",
        "name": "reduce-task-1",
        "type": "reduce",
        "status": "running",
        "progress": 45,
        "node_id": "node-005",
        "started_at": "2024-01-15T10:25:00Z"
      }
    ],
    "metrics": {
      "input_bytes": 1073741824,
      "output_bytes": 536870912,
      "records_processed": 1000000,
      "execution_time_seconds": 1500
    },
    "logs": {
      "stdout_url": "/api/v1/jobs/job-12345/logs/stdout",
      "stderr_url": "/api/v1/jobs/job-12345/logs/stderr",
      "driver_url": "/api/v1/jobs/job-12345/logs/driver"
    },
    "events": [
      {
        "type": "info",
        "message": "任务已提交到队列",
        "timestamp": "2024-01-15T10:00:00Z"
      },
      {
        "type": "info",
        "message": "任务开始执行",
        "timestamp": "2024-01-15T10:05:00Z"
      }
    ],
    "tags": ["production", "etl"]
  }
}
```

### 更新任务

**接口地址**: `PUT /jobs/{job_id}`

**权限要求**: `job:update`

**请求参数**:
```json
{
  "name": "string",          // 任务名称，可选
  "description": "string",   // 任务描述，可选
  "priority": "string",      // 优先级，可选
  "tags": ["string"]         // 标签，可选
}
```

### 取消任务

**接口地址**: `DELETE /jobs/{job_id}`

**权限要求**: `job:delete`

**查询参数**:
- `force` (boolean): 强制取消，默认 false
- `reason` (string): 取消原因，可选

**响应示例**:
```json
{
  "code": 200,
  "message": "任务取消成功",
  "data": {
    "job_id": "job-12345",
    "status": "cancelling",
    "estimated_cleanup_time": "30s"
  }
}
```

## 📊 任务监控

### 获取任务状态

**接口地址**: `GET /jobs/{job_id}/status`

**权限要求**: `job:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "job_id": "job-12345",
    "status": "running",
    "progress": 65.5,
    "phase": "reduce",
    "started_at": "2024-01-15T10:05:00Z",
    "estimated_completion": "2024-01-15T11:30:00Z",
    "last_updated": "2024-01-15T10:30:00Z"
  }
}
```

### 获取任务指标

**接口地址**: `GET /jobs/{job_id}/metrics`

**权限要求**: `job:read`

**查询参数**:
- `start` (string): 开始时间，ISO 8601 格式
- `end` (string): 结束时间，ISO 8601 格式
- `step` (string): 时间间隔 (1m, 5m, 1h)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "job_id": "job-12345",
    "time_range": {
      "start": "2024-01-15T10:00:00Z",
      "end": "2024-01-15T11:00:00Z",
      "step": "5m"
    },
    "metrics": {
      "cpu_usage": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 75.2},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 85.1}
      ],
      "memory_usage": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 68.7},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 70.3}
      ],
      "progress": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 0},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 15.5}
      ],
      "throughput": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 1000},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 1200}
      ]
    },
    "summary": {
      "avg_cpu_usage": 80.2,
      "avg_memory_usage": 69.5,
      "peak_cpu_usage": 95.1,
      "peak_memory_usage": 85.2,
      "total_input_bytes": 1073741824,
      "total_output_bytes": 536870912
    }
  }
}
```

### 获取任务日志

**接口地址**: `GET /jobs/{job_id}/logs/{log_type}`

**权限要求**: `job:read`

**路径参数**:
- `log_type`: 日志类型 (stdout, stderr, driver, executor)

**查询参数**:
- `lines` (int): 返回行数，默认 100，最大 10000
- `follow` (boolean): 实时跟踪，默认 false
- `since` (string): 开始时间，ISO 8601 格式
- `tail` (boolean): 从末尾开始，默认 false

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "job_id": "job-12345",
    "log_type": "stdout",
    "lines": 50,
    "logs": [
      {
        "timestamp": "2024-01-15T10:05:00Z",
        "level": "INFO",
        "message": "Starting WordCount job",
        "source": "driver"
      },
      {
        "timestamp": "2024-01-15T10:05:30Z",
        "level": "INFO",
        "message": "Map phase started with 4 mappers",
        "source": "driver"
      }
    ],
    "has_more": true,
    "next_token": "token-12345"
  }
}
```

### 下载任务日志

**接口地址**: `GET /jobs/{job_id}/logs/{log_type}/download`

**权限要求**: `job:read`

**响应**: 直接返回日志文件内容，Content-Type 为 `text/plain`

## 🔄 任务操作

### 重启任务

**接口地址**: `POST /jobs/{job_id}/restart`

**权限要求**: `job:update`

**请求参数**:
```json
{
  "from_checkpoint": true,   // 从检查点重启，可选
  "reset_retry_count": false // 重置重试次数，可选
}
```

### 暂停任务

**接口地址**: `POST /jobs/{job_id}/pause`

**权限要求**: `job:update`

**响应示例**:
```json
{
  "code": 200,
  "message": "任务暂停成功",
  "data": {
    "job_id": "job-12345",
    "status": "paused",
    "paused_at": "2024-01-15T10:30:00Z"
  }
}
```

### 恢复任务

**接口地址**: `POST /jobs/{job_id}/resume`

**权限要求**: `job:update`

**响应示例**:
```json
{
  "code": 200,
  "message": "任务恢复成功",
  "data": {
    "job_id": "job-12345",
    "status": "running",
    "resumed_at": "2024-01-15T10:35:00Z"
  }
}
```

### 设置任务优先级

**接口地址**: `PUT /jobs/{job_id}/priority`

**权限要求**: `job:update`

**请求参数**:
```json
{
  "priority": "string"       // 优先级 (low, normal, high, critical)
}
```

## 📋 批量操作

### 批量提交任务

**接口地址**: `POST /jobs/batch`

**权限要求**: `job:create`

**请求参数**:
```json
{
  "jobs": [
    {
      "name": "批量任务1",
      "type": "spark",
      "cluster_id": "cluster-001",
      "image": "nexus/spark:3.4.0",
      "command": ["spark-submit", "app1.py"],
      "resources": {
        "cpu": "1000m",
        "memory": "2Gi"
      }
    },
    {
      "name": "批量任务2",
      "type": "spark",
      "cluster_id": "cluster-001",
      "image": "nexus/spark:3.4.0",
      "command": ["spark-submit", "app2.py"],
      "resources": {
        "cpu": "1000m",
        "memory": "2Gi"
      }
    }
  ],
  "batch_config": {
    "max_concurrent": 5,       // 最大并发数，可选
    "fail_fast": false,        // 快速失败，可选
    "dependency_mode": "none"  // 依赖模式 (none, sequential, parallel)
  }
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "批量任务提交成功",
  "data": {
    "batch_id": "batch-12345",
    "total_jobs": 2,
    "submitted_jobs": [
      {
        "job_id": "job-12346",
        "name": "批量任务1",
        "status": "pending"
      },
      {
        "job_id": "job-12347",
        "name": "批量任务2",
        "status": "pending"
      }
    ],
    "failed_jobs": []
  }
}
```

### 批量取消任务

**接口地址**: `DELETE /jobs/batch`

**权限要求**: `job:delete`

**请求参数**:
```json
{
  "job_ids": ["string"],     // 任务ID列表，必填
  "force": false,            // 强制取消，可选
  "reason": "string"         // 取消原因，可选
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "批量取消成功",
  "data": {
    "total_jobs": 5,
    "cancelled_jobs": 4,
    "failed_cancellations": 1,
    "results": [
      {
        "job_id": "job-001",
        "status": "cancelled",
        "message": "取消成功"
      },
      {
        "job_id": "job-002",
        "status": "error",
        "message": "任务已完成，无法取消"
      }
    ]
  }
}
```

### 批量更新任务优先级

**接口地址**: `PUT /jobs/batch/priority`

**权限要求**: `job:update`

**请求参数**:
```json
{
  "job_ids": ["string"],     // 任务ID列表，必填
  "priority": "string"       // 新优先级，必填
}
```

## 📊 任务统计

### 获取任务统计信息

**接口地址**: `GET /jobs/stats`

**权限要求**: `job:read`

**查询参数**:
- `period` (string): 统计周期 (1d, 7d, 30d)
- `group_by` (string): 分组字段 (status, type, user, cluster)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "period": "7d",
    "total_jobs": 1250,
    "summary": {
      "pending": 25,
      "running": 45,
      "completed": 1050,
      "failed": 100,
      "cancelled": 30
    },
    "success_rate": 84.0,
    "avg_execution_time": "25m",
    "total_cpu_hours": 15600,
    "total_memory_gb_hours": 62400,
    "breakdown": {
      "by_type": {
        "mapreduce": 450,
        "spark": 600,
        "flink": 150,
        "custom": 50
      },
      "by_user": {
        "user-001": 400,
        "user-002": 350,
        "user-003": 300,
        "others": 200
      },
      "by_cluster": {
        "cluster-001": 800,
        "cluster-002": 300,
        "cluster-003": 150
      }
    },
    "trends": {
      "daily_jobs": [
        {"date": "2024-01-09", "count": 180},
        {"date": "2024-01-10", "count": 175},
        {"date": "2024-01-11", "count": 190}
      ]
    }
  }
}
```

### 获取用户任务统计

**接口地址**: `GET /jobs/stats/users/{user_id}`

**权限要求**: `job:read` 或自己的统计信息

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "user_id": "user-001",
    "username": "admin",
    "period": "30d",
    "total_jobs": 400,
    "summary": {
      "pending": 5,
      "running": 8,
      "completed": 350,
      "failed": 30,
      "cancelled": 7
    },
    "success_rate": 87.5,
    "avg_execution_time": "22m",
    "total_cpu_hours": 5200,
    "total_memory_gb_hours": 20800,
    "resource_usage": {
      "cpu_quota_used_percent": 52.0,
      "memory_quota_used_percent": 41.6,
      "jobs_quota_used_percent": 80.0
    },
    "top_job_types": [
      {"type": "spark", "count": 200},
      {"type": "mapreduce", "count": 150},
      {"type": "flink", "count": 50}
    ]
  }
}
```

## 🔍 任务搜索

### 高级搜索任务

**接口地址**: `POST /jobs/search`

**权限要求**: `job:read`

**请求参数**:
```json
{
  "query": {
    "name": "string",          // 任务名称模糊匹配
    "type": ["string"],        // 任务类型列表
    "status": ["string"],      // 状态列表
    "cluster_id": ["string"],  // 集群ID列表
    "user_id": ["string"],     // 用户ID列表
    "priority": ["string"],    // 优先级列表
    "tags": ["string"],        // 标签列表
    "created_after": "string", // 创建时间之后
    "created_before": "string", // 创建时间之前
    "duration_min": "string",  // 最小执行时间
    "duration_max": "string",  // 最大执行时间
    "resource_cpu_min": "string", // 最小CPU需求
    "resource_cpu_max": "string", // 最大CPU需求
    "resource_memory_min": "string", // 最小内存需求
    "resource_memory_max": "string"  // 最大内存需求
  },
  "sort": [
    {
      "field": "created_at",
      "order": "desc"
    }
  ],
  "page": 1,
  "size": 20
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "搜索成功",
  "data": {
    "total": 85,
    "page": 1,
    "size": 20,
    "jobs": [
      // 任务列表，格式同获取任务列表
    ],
    "aggregations": {
      "status_counts": {
        "running": 15,
        "completed": 60,
        "failed": 8,
        "cancelled": 2
      },
      "type_counts": {
        "spark": 45,
        "mapreduce": 30,
        "flink": 10
      }
    }
  }
}
```

## 🔗 任务依赖管理

### 获取任务依赖关系

**接口地址**: `GET /jobs/{job_id}/dependencies`

**权限要求**: `job:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "job_id": "job-12345",
    "dependencies": {
      "upstream": [
        {
          "job_id": "job-12340",
          "name": "数据预处理任务",
          "status": "completed",
          "dependency_type": "success"
        }
      ],
      "downstream": [
        {
          "job_id": "job-12350",
          "name": "结果分析任务",
          "status": "pending",
          "dependency_type": "success"
        }
      ]
    },
    "dependency_graph": {
      "nodes": [
        {"id": "job-12340", "name": "数据预处理任务"},
        {"id": "job-12345", "name": "当前任务"},
        {"id": "job-12350", "name": "结果分析任务"}
      ],
      "edges": [
        {"from": "job-12340", "to": "job-12345", "type": "success"},
        {"from": "job-12345", "to": "job-12350", "type": "success"}
      ]
    }
  }
}
```

### 添加任务依赖

**接口地址**: `POST /jobs/{job_id}/dependencies`

**权限要求**: `job:update`

**请求参数**:
```json
{
  "upstream_job_id": "string", // 上游任务ID，必填
  "dependency_type": "string"  // 依赖类型，必填 (success, completion, failure)
}
```

### 移除任务依赖

**接口地址**: `DELETE /jobs/{job_id}/dependencies/{upstream_job_id}`

**权限要求**: `job:update`

## 🚨 错误码说明

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| 404001 | 404 | 任务不存在 |
| 404002 | 404 | 任务日志不存在 |
| 409001 | 409 | 任务名称已存在 |
| 409002 | 409 | 任务状态不允许此操作 |
| 409003 | 409 | 任务依赖循环 |
| 422001 | 422 | 任务配置无效 |
| 422002 | 422 | 资源需求超出限制 |
| 422003 | 422 | 集群不支持此任务类型 |
| 429001 | 429 | 任务提交频率限制 |
| 500001 | 500 | 任务提交失败 |
| 500002 | 500 | 任务执行失败 |
| 503001 | 503 | 集群资源不足 |

## 📝 使用示例

### cURL 示例

```bash
# 提交 MapReduce 任务
curl -X POST http://localhost:8080/api/v1/jobs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "WordCount任务",
    "type": "mapreduce",
    "cluster_id": "cluster-001",
    "image": "nexus/hadoop-examples:3.3.4",
    "command": ["hadoop", "jar", "examples.jar", "wordcount", "/input", "/output"],
    "resources": {
      "cpu": "2000m",
      "memory": "4Gi",
      "instances": 2
    },
    "priority": "normal"
  }'

# 获取任务列表
curl -X GET "http://localhost:8080/api/v1/jobs?status=running&type=spark&page=1&size=20" \
  -H "Authorization: Bearer $TOKEN"

# 获取任务详情
curl -X GET http://localhost:8080/api/v1/jobs/job-12345 \
  -H "Authorization: Bearer $TOKEN"

# 取消任务
curl -X DELETE http://localhost:8080/api/v1/jobs/job-12345 \
  -H "Authorization: Bearer $TOKEN"

# 获取任务日志
curl -X GET "http://localhost:8080/api/v1/jobs/job-12345/logs/stdout?lines=100&follow=true" \
  -H "Authorization: Bearer $TOKEN"

# 批量提交任务
curl -X POST http://localhost:8080/api/v1/jobs/batch \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "jobs": [
      {
        "name": "批量任务1",
        "type": "spark",
        "cluster_id": "cluster-001",
        "image": "nexus/spark:3.4.0",
        "command": ["spark-submit", "app1.py"],
        "resources": {"cpu": "1000m", "memory": "2Gi"}
      },
      {
        "name": "批量任务2", 
        "type": "spark",
        "cluster_id": "cluster-001",
        "image": "nexus/spark:3.4.0",
        "command": ["spark-submit", "app2.py"],
        "resources": {"cpu": "1000m", "memory": "2Gi"}
      }
    ],
    "batch_config": {
      "max_concurrent": 2,
      "fail_fast": false
    }
  }'
```

### JavaScript 示例

```javascript
// 任务管理类
class JobManager {
  constructor(apiBase, token) {
    this.apiBase = apiBase;
    this.token = token;
  }

  // 提交任务
  async submitJob(jobConfig) {
    const response = await fetch(`${this.apiBase}/jobs`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(jobConfig),
    });
    return await response.json();
  }

  // 获取任务列表
  async getJobs(params = {}) {
    const query = new URLSearchParams(params).toString();
    const response = await fetch(`${this.apiBase}/jobs?${query}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 获取任务详情
  async getJobDetail(jobId) {
    const response = await fetch(`${this.apiBase}/jobs/${jobId}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 取消任务
  async cancelJob(jobId, force = false, reason = '') {
    const params = new URLSearchParams();
    if (force) params.append('force', 'true');
    if (reason) params.append('reason', reason);
    
    const response = await fetch(`${this.apiBase}/jobs/${jobId}?${params}`, {
      method: 'DELETE',
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 获取任务日志
  async getJobLogs(jobId, logType = 'stdout', options = {}) {
    const params = new URLSearchParams(options);
    const response = await fetch(`${this.apiBase}/jobs/${jobId}/logs/${logType}?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 获取任务指标
  async getJobMetrics(jobId, timeRange = {}) {
    const params = new URLSearchParams(timeRange);
    const response = await fetch(`${this.apiBase}/jobs/${jobId}/metrics?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 批量操作
  async batchSubmitJobs(jobs, batchConfig = {}) {
    const response = await fetch(`${this.apiBase}/jobs/batch`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ jobs, batch_config: batchConfig }),
    });
    return await response.json();
  }

  // 实时监控任务状态
  async monitorJob(jobId, callback, interval = 5000) {
    const monitor = async () => {
      try {
        const status = await this.getJobStatus(jobId);
        callback(null, status);
        
        // 如果任务还在运行，继续监控
        if (['pending', 'running'].includes(status.data.status)) {
          setTimeout(monitor, interval);
        }
      } catch (error) {
        callback(error, null);
      }
    };
    
    monitor();
  }

  // 获取任务状态
  async getJobStatus(jobId) {
    const response = await fetch(`${this.apiBase}/jobs/${jobId}/status`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }
}

// 使用示例
const jobManager = new JobManager('/api/v1', 'your-token');

// 提交 Spark 任务
const sparkJob = await jobManager.submitJob({
  name: 'Spark数据分析任务',
  type: 'spark',
  cluster_id: 'cluster-001',
  image: 'nexus/spark:3.4.0',
  command: ['spark-submit', '--class', 'com.example.DataAnalysis', 'app.jar'],
  resources: {
    cpu: '4000m',
    memory: '8Gi',
    instances: 2
  },
  config: {
    'spark.executor.memory': '4g',
    'spark.executor.cores': '2'
  },
  priority: 'high',
  tags: ['analytics', 'production']
});

console.log('任务提交成功:', sparkJob);

// 监控任务执行
jobManager.monitorJob(sparkJob.data.job_id, (error, status) => {
  if (error) {
    console.error('监控任务失败:', error);
    return;
  }
  
  console.log(`任务状态: ${status.data.status}, 进度: ${status.data.progress}%`);
  
  if (status.data.status === 'completed') {
    console.log('任务执行完成!');
  } else if (status.data.status === 'failed') {
    console.log('任务执行失败!');
  }
});

// 批量提交任务
const batchJobs = await jobManager.batchSubmitJobs([
  {
    name: '数据清洗任务1',
    type: 'spark',
    cluster_id: 'cluster-001',
    image: 'nexus/spark:3.4.0',
    command: ['spark-submit', 'clean_data1.py'],
    resources: { cpu: '2000m', memory: '4Gi' }
  },
  {
    name: '数据清洗任务2',
    type: 'spark', 
    cluster_id: 'cluster-001',
    image: 'nexus/spark:3.4.0',
    command: ['spark-submit', 'clean_data2.py'],
    resources: { cpu: '2000m', memory: '4Gi' }
  }
], {
  max_concurrent: 2,
  fail_fast: false
});

console.log('批量任务提交成功:', batchJobs);
```

### Python 示例

```python
import requests
import time
from typing import Dict, List, Optional

class JobManager:
    def __init__(self, api_base: str, token: str):
        self.api_base = api_base
        self.headers = {
            'Authorization': f'Bearer {token}',
            'Content-Type': 'application/json'
        }
    
    def submit_job(self, job_config: Dict) -> Dict:
        """提交任务"""
        response = requests.post(
            f'{self.api_base}/jobs',
            json=job_config,
            headers=self.headers
        )
        return response.json()
    
    def get_jobs(self, **params) -> Dict:
        """获取任务列表"""
        response = requests.get(
            f'{self.api_base}/jobs',
            params=params,
            headers=self.headers
        )
        return response.json()
    
    def get_job_detail(self, job_id: str) -> Dict:
        """获取任务详情"""
        response = requests.get(
            f'{self.api_base}/jobs/{job_id}',
            headers=self.headers
        )
        return response.json()
    
    def cancel_job(self, job_id: str, force: bool = False, reason: str = '') -> Dict:
        """取消任务"""
        params = {}
        if force:
            params['force'] = 'true'
        if reason:
            params['reason'] = reason
            
        response = requests.delete(
            f'{self.api_base}/jobs/{job_id}',
            params=params,
            headers=self.headers
        )
        return response.json()
    
    def get_job_logs(self, job_id: str, log_type: str = 'stdout', **options) -> Dict:
        """获取任务日志"""
        response = requests.get(
            f'{self.api_base}/jobs/{job_id}/logs/{log_type}',
            params=options,
            headers=self.headers
        )
        return response.json()
    
    def monitor_job(self, job_id: str, callback, interval: int = 5):
        """监控任务状态"""
        while True:
            try:
                status = self.get_job_status(job_id)
                callback(status)
                
                if status['data']['status'] not in ['pending', 'running']:
                    break
                    
                time.sleep(interval)
            except Exception as e:
                print(f"监控任务失败: {e}")
                break
    
    def get_job_status(self, job_id: str) -> Dict:
        """获取任务状态"""
        response = requests.get(
            f'{self.api_base}/jobs/{job_id}/status',
            headers=self.headers
        )
        return response.json()

# 使用示例
job_manager = JobManager('/api/v1', 'your-token')

# 提交 MapReduce 任务
mapreduce_job = job_manager.submit_job({
    'name': 'WordCount任务',
    'type': 'mapreduce',
    'cluster_id': 'cluster-001',
    'image': 'nexus/hadoop-examples:3.3.4',
    'command': ['hadoop', 'jar', 'examples.jar', 'wordcount', '/input', '/output'],
    'resources': {
        'cpu': '2000m',
        'memory': '4Gi',
        'instances': 2
    },
    'config': {
        'mapreduce.job.reduces': '2',
        'mapreduce.map.memory.mb': '2048'
    },
    'priority': 'normal',
    'tags': ['wordcount', 'example']
})

print(f"任务提交成功: {mapreduce_job}")

# 监控任务执行
def job_status_callback(status):
    job_status = status['data']['status']
    progress = status['data'].get('progress', 0)
    print(f"任务状态: {job_status}, 进度: {progress}%")
    
    if job_status == 'completed':
        print("任务执行完成!")
    elif job_status == 'failed':
        print("任务执行失败!")

job_manager.monitor_job(mapreduce_job['data']['job_id'], job_status_callback)
```

---

**注意**: 
1. 任务提交后会进入队列等待调度，实际开始时间取决于集群资源和队列情况
2. 长时间运行的任务建议设置合理的超时时间和重试策略
3. 任务日志可能较大，建议分页获取或使用流式接口
4. 批量操作时注意并发限制，避免对集群造成过大压力
5. 生产环境建议为重要任务配置通知和监控告警
6. 任务依赖关系要避免循环依赖，系统会自动检测并拒绝

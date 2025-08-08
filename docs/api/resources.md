# 资源管理 API

本文档描述 Nexus 平台的资源管理相关 API 接口，包括资源配额、使用统计、资源调度等功能。

## 基础信息

- **Base URL**: `/api/v1/resources`
- **认证方式**: JWT Bearer Token
- **内容类型**: `application/json`
- **权限要求**: 大部分接口需要 `resource:read` 或更高权限

## 💾 资源配额管理

### 获取资源配额列表

**接口地址**: `GET /resources/quotas`

**权限要求**: `resource:read`

**查询参数**:
- `user_id` (string): 用户ID筛选
- `namespace` (string): 命名空间筛选
- `resource_type` (string): 资源类型筛选 (cpu, memory, storage, gpu)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "quotas": [
      {
        "id": "quota-001",
        "user_id": "user-001",
        "username": "admin",
        "namespace": "nexus-system",
        "limits": {
          "cpu": "100000m",
          "memory": "200Gi",
          "storage": "10Ti",
          "gpu": "10",
          "jobs": 50,
          "pods": 100
        },
        "used": {
          "cpu": "45000m",
          "memory": "120Gi",
          "storage": "3Ti",
          "gpu": "4",
          "jobs": 12,
          "pods": 25
        },
        "usage_percent": {
          "cpu": 45.0,
          "memory": 60.0,
          "storage": 30.0,
          "gpu": 40.0,
          "jobs": 24.0,
          "pods": 25.0
        },
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### 获取用户资源配额

**接口地址**: `GET /resources/quotas/users/{user_id}`

**权限要求**: `resource:read` 或自己的配额信息

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "user_id": "user-001",
    "username": "admin",
    "total_limits": {
      "cpu": "100000m",
      "memory": "200Gi",
      "storage": "10Ti",
      "gpu": "10",
      "jobs": 50
    },
    "total_used": {
      "cpu": "45000m",
      "memory": "120Gi",
      "storage": "3Ti",
      "gpu": "4",
      "jobs": 12
    },
    "usage_percent": {
      "cpu": 45.0,
      "memory": 60.0,
      "storage": 30.0,
      "gpu": 40.0,
      "jobs": 24.0
    },
    "quotas_by_namespace": [
      {
        "namespace": "nexus-system",
        "limits": {
          "cpu": "50000m",
          "memory": "100Gi",
          "storage": "5Ti"
        },
        "used": {
          "cpu": "25000m",
          "memory": "60Gi",
          "storage": "1.5Ti"
        }
      }
    ],
    "recent_usage": [
      {
        "date": "2024-01-15",
        "cpu_hours": 1080,
        "memory_gb_hours": 2880,
        "jobs_count": 15
      }
    ]
  }
}
```

### 设置资源配额

**接口地址**: `PUT /resources/quotas/users/{user_id}`

**权限要求**: `resource:manage`

**请求参数**:
```json
{
  "limits": {
    "cpu": "string",         // CPU限制，如 "150000m"
    "memory": "string",      // 内存限制，如 "300Gi"
    "storage": "string",     // 存储限制，如 "15Ti"
    "gpu": "string",         // GPU限制，如 "20"
    "jobs": 100,             // 任务数量限制
    "pods": 200              // Pod数量限制
  },
  "namespace": "string",     // 命名空间，可选，默认用户默认命名空间
  "effective_date": "string" // 生效日期，可选，默认立即生效
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "资源配额设置成功",
  "data": {
    "quota_id": "quota-002",
    "user_id": "user-001",
    "limits": {
      "cpu": "150000m",
      "memory": "300Gi",
      "storage": "15Ti",
      "gpu": "20",
      "jobs": 100,
      "pods": 200
    },
    "effective_at": "2024-01-15T10:30:00Z"
  }
}
```

### 删除资源配额

**接口地址**: `DELETE /resources/quotas/{quota_id}`

**权限要求**: `resource:manage`

**响应示例**:
```json
{
  "code": 200,
  "message": "资源配额删除成功"
}
```

## 📊 资源使用统计

### 获取集群资源使用统计

**接口地址**: `GET /resources/usage/clusters/{cluster_id}`

**权限要求**: `resource:read`

**查询参数**:
- `period` (string): 统计周期 (1h, 1d, 7d, 30d)
- `granularity` (string): 数据粒度 (5m, 1h, 1d)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "cluster_id": "cluster-001",
    "cluster_name": "生产环境Hadoop集群",
    "period": "7d",
    "summary": {
      "total_capacity": {
        "cpu_cores": 240,
        "memory_gb": 960,
        "storage_tb": 100,
        "gpu_count": 20
      },
      "average_usage": {
        "cpu_percent": 65.5,
        "memory_percent": 72.3,
        "storage_percent": 45.8,
        "gpu_percent": 30.2
      },
      "peak_usage": {
        "cpu_percent": 95.2,
        "memory_percent": 89.1,
        "storage_percent": 48.5,
        "gpu_percent": 85.0,
        "peak_time": "2024-01-14T14:30:00Z"
      },
      "total_jobs": 1250,
      "successful_jobs": 1180,
      "failed_jobs": 70
    },
    "usage_trends": [
      {
        "timestamp": "2024-01-09T00:00:00Z",
        "cpu_percent": 62.1,
        "memory_percent": 68.5,
        "storage_percent": 45.2,
        "jobs_count": 180
      },
      {
        "timestamp": "2024-01-10T00:00:00Z",
        "cpu_percent": 65.8,
        "memory_percent": 71.2,
        "storage_percent": 45.5,
        "jobs_count": 195
      }
    ],
    "top_users": [
      {
        "user_id": "user-001",
        "username": "data-team",
        "cpu_hours": 2400,
        "memory_gb_hours": 9600,
        "jobs_count": 156,
        "usage_percent": 25.8
      }
    ],
    "resource_efficiency": {
      "cpu_efficiency": 78.5,
      "memory_efficiency": 82.1,
      "storage_efficiency": 91.2,
      "overall_efficiency": 83.9
    }
  }
}
```

### 获取用户资源使用统计

**接口地址**: `GET /resources/usage/users/{user_id}`

**权限要求**: `resource:read` 或自己的使用统计

**查询参数**:
- `period` (string): 统计周期 (1d, 7d, 30d)
- `cluster_id` (string): 集群ID筛选

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "user_id": "user-001",
    "username": "admin",
    "period": "30d",
    "summary": {
      "total_jobs": 400,
      "successful_jobs": 350,
      "failed_jobs": 30,
      "cancelled_jobs": 20,
      "success_rate": 87.5,
      "total_cpu_hours": 5200,
      "total_memory_gb_hours": 20800,
      "total_gpu_hours": 480,
      "avg_job_duration": "22m"
    },
    "quota_usage": {
      "cpu_quota_used_percent": 52.0,
      "memory_quota_used_percent": 41.6,
      "storage_quota_used_percent": 30.0,
      "jobs_quota_used_percent": 80.0
    },
    "usage_by_cluster": [
      {
        "cluster_id": "cluster-001",
        "cluster_name": "生产环境Hadoop集群",
        "jobs_count": 250,
        "cpu_hours": 3200,
        "memory_gb_hours": 12800
      },
      {
        "cluster_id": "cluster-002",
        "cluster_name": "开发环境集群",
        "jobs_count": 150,
        "cpu_hours": 2000,
        "memory_gb_hours": 8000
      }
    ],
    "usage_by_job_type": [
      {
        "job_type": "spark",
        "jobs_count": 200,
        "cpu_hours": 2600,
        "memory_gb_hours": 10400
      },
      {
        "job_type": "mapreduce",
        "jobs_count": 150,
        "cpu_hours": 1950,
        "memory_gb_hours": 7800
      }
    ],
    "daily_usage": [
      {
        "date": "2024-01-15",
        "jobs_count": 15,
        "cpu_hours": 180,
        "memory_gb_hours": 720,
        "avg_cpu_usage": 75.2,
        "avg_memory_usage": 68.5
      }
    ],
    "cost_analysis": {
      "total_cost": 1250.50,
      "cpu_cost": 520.00,
      "memory_cost": 416.00,
      "storage_cost": 150.00,
      "gpu_cost": 164.50,
      "currency": "USD"
    }
  }
}
```

### 获取资源使用排行

**接口地址**: `GET /resources/usage/ranking`

**权限要求**: `resource:read`

**查询参数**:
- `period` (string): 统计周期 (1d, 7d, 30d)
- `metric` (string): 排行指标 (cpu_hours, memory_gb_hours, jobs_count, cost)
- `limit` (int): 返回数量，默认 10

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "period": "7d",
    "metric": "cpu_hours",
    "ranking": [
      {
        "rank": 1,
        "user_id": "user-001",
        "username": "data-team",
        "value": 2400,
        "percentage": 25.8,
        "jobs_count": 156,
        "clusters": ["cluster-001", "cluster-002"]
      },
      {
        "rank": 2,
        "user_id": "user-002",
        "username": "ml-team",
        "value": 2100,
        "percentage": 22.6,
        "jobs_count": 89,
        "clusters": ["cluster-001"]
      }
    ],
    "total_value": 9300,
    "total_users": 25
  }
}
```

## 🎯 资源调度

### 获取资源调度策略

**接口地址**: `GET /resources/scheduling/policies`

**权限要求**: `resource:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "policies": [
      {
        "id": "policy-001",
        "name": "DRF调度策略",
        "type": "drf",
        "description": "基于主导资源公平性的调度算法",
        "enabled": true,
        "priority": 1,
        "config": {
          "weight_cpu": 1.0,
          "weight_memory": 1.0,
          "weight_gpu": 2.0,
          "fairness_threshold": 0.1
        },
        "clusters": ["cluster-001", "cluster-002"],
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-15T10:30:00Z"
      },
      {
        "id": "policy-002",
        "name": "优先级调度策略",
        "type": "priority",
        "description": "基于任务优先级的调度算法",
        "enabled": true,
        "priority": 2,
        "config": {
          "priority_levels": ["critical", "high", "normal", "low"],
          "preemption_enabled": true,
          "aging_factor": 0.1
        },
        "clusters": ["cluster-001"],
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-10T15:20:00Z"
      }
    ]
  }
}
```

### 获取调度队列状态

**接口地址**: `GET /resources/scheduling/queues`

**权限要求**: `resource:read`

**查询参数**:
- `cluster_id` (string): 集群ID筛选
- `queue_name` (string): 队列名称筛选

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "queues": [
      {
        "name": "default",
        "cluster_id": "cluster-001",
        "status": "active",
        "capacity": {
          "cpu_percent": 50.0,
          "memory_percent": 50.0,
          "max_applications": 100
        },
        "usage": {
          "cpu_percent": 35.2,
          "memory_percent": 42.1,
          "running_applications": 25,
          "pending_applications": 8
        },
        "pending_jobs": [
          {
            "job_id": "job-12345",
            "name": "数据处理任务",
            "user": "admin",
            "priority": "normal",
            "queue_time": "5m",
            "resources": {
              "cpu": "2000m",
              "memory": "4Gi"
            }
          }
        ],
        "running_jobs": [
          {
            "job_id": "job-12340",
            "name": "机器学习训练",
            "user": "ml-team",
            "priority": "high",
            "running_time": "25m",
            "progress": 65.5
          }
        ]
      },
      {
        "name": "high-priority",
        "cluster_id": "cluster-001",
        "status": "active",
        "capacity": {
          "cpu_percent": 30.0,
          "memory_percent": 30.0,
          "max_applications": 50
        },
        "usage": {
          "cpu_percent": 28.5,
          "memory_percent": 25.8,
          "running_applications": 12,
          "pending_applications": 2
        }
      }
    ],
    "cluster_summary": {
      "total_capacity": {
        "cpu_cores": 240,
        "memory_gb": 960
      },
      "total_usage": {
        "cpu_percent": 65.5,
        "memory_percent": 72.3
      },
      "total_jobs": {
        "running": 37,
        "pending": 10,
        "completed_today": 156
      }
    }
  }
}
```

### 获取资源分配建议

**接口地址**: `POST /resources/scheduling/recommendations`

**权限要求**: `resource:read`

**请求参数**:
```json
{
  "job_requirements": {
    "cpu": "string",         // CPU需求，必填
    "memory": "string",      // 内存需求，必填
    "gpu": "string",         // GPU需求，可选
    "instances": 1,          // 实例数量，默认 1
    "duration_estimate": "string" // 预估执行时间，可选
  },
  "constraints": {
    "cluster_ids": ["string"], // 候选集群，可选
    "max_wait_time": "string", // 最大等待时间，可选
    "priority": "string"       // 任务优先级，可选
  }
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "recommendations": [
      {
        "cluster_id": "cluster-001",
        "cluster_name": "生产环境Hadoop集群",
        "score": 95.2,
        "estimated_wait_time": "2m",
        "estimated_completion_time": "25m",
        "resource_availability": {
          "cpu_available": "50000m",
          "memory_available": "100Gi",
          "gpu_available": "5"
        },
        "queue_recommendation": "default",
        "reasons": [
          "资源充足",
          "队列等待时间短",
          "历史性能表现良好"
        ]
      },
      {
        "cluster_id": "cluster-002",
        "cluster_name": "开发环境集群",
        "score": 78.5,
        "estimated_wait_time": "8m",
        "estimated_completion_time": "30m",
        "resource_availability": {
          "cpu_available": "20000m",
          "memory_available": "40Gi",
          "gpu_available": "2"
        },
        "queue_recommendation": "default",
        "reasons": [
          "资源相对紧张",
          "队列有一定等待",
          "适合开发测试任务"
        ]
      }
    ],
    "optimal_choice": {
      "cluster_id": "cluster-001",
      "reason": "综合评分最高，资源充足，等待时间最短"
    }
  }
}
```

## 💰 成本管理

### 获取资源成本统计

**接口地址**: `GET /resources/costs`

**权限要求**: `resource:read`

**查询参数**:
- `period` (string): 统计周期 (1d, 7d, 30d)
- `user_id` (string): 用户ID筛选
- `cluster_id` (string): 集群ID筛选
- `currency` (string): 货币单位，默认 USD

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "period": "30d",
    "currency": "USD",
    "total_cost": 15680.50,
    "cost_breakdown": {
      "cpu_cost": 6272.20,
      "memory_cost": 4704.15,
      "storage_cost": 2355.75,
      "gpu_cost": 2348.40
    },
    "cost_by_cluster": [
      {
        "cluster_id": "cluster-001",
        "cluster_name": "生产环境Hadoop集群",
        "cost": 12544.40,
        "percentage": 80.0
      },
      {
        "cluster_id": "cluster-002",
        "cluster_name": "开发环境集群",
        "cost": 3136.10,
        "percentage": 20.0
      }
    ],
    "cost_by_user": [
      {
        "user_id": "user-001",
        "username": "data-team",
        "cost": 4704.15,
        "percentage": 30.0,
        "jobs_count": 450
      },
      {
        "user_id": "user-002",
        "username": "ml-team",
        "cost": 3920.12,
        "percentage": 25.0,
        "jobs_count": 280
      }
    ],
    "daily_costs": [
      {
        "date": "2024-01-15",
        "cost": 522.68,
        "cpu_cost": 208.91,
        "memory_cost": 156.89,
        "storage_cost": 78.44,
        "gpu_cost": 78.44
      }
    ],
    "cost_trends": {
      "trend": "increasing",
      "change_percent": 12.5,
      "previous_period_cost": 13938.22
    },
    "cost_optimization": {
      "potential_savings": 1568.05,
      "recommendations": [
        {
          "type": "resource_rightsizing",
          "description": "优化过度分配的资源",
          "potential_saving": 784.02
        },
        {
          "type": "idle_resource_cleanup",
          "description": "清理空闲资源",
          "potential_saving": 392.01
        },
        {
          "type": "scheduling_optimization",
          "description": "优化任务调度策略",
          "potential_saving": 392.02
        }
      ]
    }
  }
}
```

### 设置成本预算

**接口地址**: `POST /resources/costs/budgets`

**权限要求**: `resource:manage`

**请求参数**:
```json
{
  "name": "string",          // 预算名称，必填
  "period": "string",        // 预算周期，必填 (monthly, quarterly, yearly)
  "amount": 10000.00,        // 预算金额，必填
  "currency": "USD",         // 货币单位，默认 USD
  "scope": {                 // 预算范围，必填
    "type": "string",        // 范围类型 (global, cluster, user, project)
    "target_ids": ["string"] // 目标ID列表
  },
  "alerts": [                // 告警配置，可选
    {
      "threshold_percent": 80,
      "notification_channels": ["email:admin@company.com"]
    },
    {
      "threshold_percent": 100,
      "notification_channels": ["email:admin@company.com", "webhook:http://webhook.url"]
    }
  ],
  "start_date": "string",    // 开始日期，ISO 8601 格式
  "end_date": "string"       // 结束日期，ISO 8601 格式
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "成本预算创建成功",
  "data": {
    "budget_id": "budget-001",
    "name": "2024年第一季度预算",
    "period": "quarterly",
    "amount": 10000.00,
    "currency": "USD",
    "current_usage": 0.00,
    "usage_percent": 0.0,
    "remaining": 10000.00,
    "status": "active",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

## 🔧 资源优化

### 获取资源优化建议

**接口地址**: `GET /resources/optimization/recommendations`

**权限要求**: `resource:read`

**查询参数**:
- `cluster_id` (string): 集群ID筛选
- `optimization_type` (string): 优化类型 (performance, cost, efficiency)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "cluster_id": "cluster-001",
    "analysis_time": "2024-01-15T10:30:00Z",
    "overall_score": 78.5,
    "recommendations": [
      {
        "id": "rec-001",
        "type": "resource_rightsizing",
        "priority": "high",
        "title": "优化过度分配的CPU资源",
        "description": "检测到多个任务的CPU使用率长期低于50%，建议调整资源分配",
        "impact": {
          "cost_saving": 1200.00,
          "performance_improvement": "5%",
          "efficiency_gain": "15%"
        },
        "affected_jobs": [
          {
            "job_id": "job-12345",
            "current_cpu": "4000m",
            "recommended_cpu": "2000m",
            "avg_usage": "45%"
          }
        ],
        "implementation": {
          "effort": "low",
          "estimated_time": "1h",
          "steps": [
            "分析历史CPU使用率",
            "调整任务资源配置",
            "监控性能变化"
          ]
        }
      },
      {
        "id": "rec-002",
        "type": "scheduling_optimization",
        "priority": "medium",
        "title": "优化任务调度策略",
        "description": "当前调度策略导致资源碎片化，建议启用资源整合",
        "impact": {
          "cost_saving": 800.00,
          "performance_improvement": "8%",
          "efficiency_gain": "12%"
        },
        "implementation": {
          "effort": "medium",
          "estimated_time": "4h",
          "steps": [
            "分析当前调度模式",
            "配置资源整合策略",
            "测试调度效果",
            "全面部署"
          ]
        }
      }
    ],
    "resource_utilization": {
      "cpu_efficiency": 65.2,
      "memory_efficiency": 78.5,
      "storage_efficiency": 82.1,
      "network_efficiency": 71.8
    },
    "waste_analysis": {
      "idle_resources": {
        "cpu_cores": 48,
        "memory_gb": 192,
        "estimated_waste_cost": 2400.00
      },
      "over_provisioned": {
        "jobs_count": 25,
        "estimated_waste_cost": 1800.00
      }
    }
  }
}
```

### 应用优化建议

**接口地址**: `POST /resources/optimization/apply`

**权限要求**: `resource:manage`

**请求参数**:
```json
{
  "recommendation_ids": ["string"], // 建议ID列表，必填
  "apply_mode": "string",           // 应用模式 (immediate, scheduled, test)
  "schedule_time": "string",        // 计划时间，ISO 8601 格式，scheduled模式必填
  "test_duration": "string",        // 测试时长，test模式必填
  "rollback_on_failure": true       // 失败时回滚，默认 true
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "优化建议应用成功",
  "data": {
    "operation_id": "opt-12345",
    "applied_recommendations": [
      {
        "recommendation_id": "rec-001",
        "status": "applied",
        "affected_jobs": 15,
        "estimated_impact": {
          "cost_saving": 1200.00,
          "performance_change": "+5%"
        }
      }
    ],
    "failed_recommendations": [],
    "total_estimated_saving": 1200.00,
    "monitoring_period": "7d"
  }
}
```

## 🚨 错误码说明

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| 404001 | 404 | 资源配额不存在 |
| 404002 | 404 | 用户不存在 |
| 409001 | 409 | 资源配额已存在 |
| 409002 | 409 | 资源使用超出配额 |
| 422001 | 422 | 资源配额配置无效 |
| 422002 | 422 | 预算配置无效 |
| 500001 | 500 | 资源统计计算失败 |
| 500002 | 500 | 优化建议生成失败 |

## 📝 使用示例

### cURL 示例

```bash
# 获取用户资源配额
curl -X GET http://localhost:8080/api/v1/resources/quotas/users/user-001 \
  -H "Authorization: Bearer $TOKEN"

# 设置资源配额
curl -X PUT http://localhost:8080/api/v1/resources/quotas/users/user-001 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "limits": {
      "cpu": "150000m",
      "memory": "300Gi",
      "storage": "15Ti",
      "gpu": "20",
      "jobs": 100
    }
  }'

# 获取集群资源使用统计
curl -X GET "http://localhost:8080/api/v1/resources/usage/clusters/cluster-001?period=7d" \
  -H "Authorization: Bearer $TOKEN"

# 获取资源调度建议
curl -X POST http://localhost:8080/api/v1/resources/scheduling/recommendations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "job_requirements": {
      "cpu": "4000m",
      "memory": "8Gi",
      "instances": 2
    },
    "constraints": {
      "max_wait_time": "10m",
      "priority": "high"
    }
  }'

# 获取成本统计
curl -X GET "http://localhost:8080/api/v1/resources/costs?period=30d&user_id=user-001" \
  -H "Authorization: Bearer $TOKEN"

# 创建成本预算
curl -X POST http://localhost:8080/api/v1/resources/costs/budgets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "2024年第一季度预算",
    "period": "quarterly",
    "amount": 10000.00,
    "currency": "USD",
    "scope": {
      "type": "cluster",
      "target_ids": ["cluster-001"]
    },
    "alerts": [
      {
        "threshold_percent": 80,
        "notification_channels": ["email:admin@company.com"]
      }
    ]
  }'

# 获取资源优化建议
curl -X GET "http://localhost:8080/api/v1/resources/optimization/recommendations?cluster_id=cluster-001" \
  -H "Authorization: Bearer $TOKEN"
```

### JavaScript 示例

```javascript
// 资源管理类
class ResourceManager {
  constructor(apiBase, token) {
    this.apiBase = apiBase;
    this.token = token;
  }

  // 获取用户资源配额
  async getUserQuota(userId) {
    const response = await fetch(`${this.apiBase}/resources/quotas/users/${userId}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 设置资源配额
  async setUserQuota(userId, limits, namespace = null) {
    const response = await fetch(`${this.apiBase}/resources/quotas/users/${userId}`, {
      method: 'PUT',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ limits, namespace }),
    });
    return await response.json();
  }

  // 获取资源使用统计
  async getUsageStats(type, id, period = '7d') {
    const response = await fetch(`${this.apiBase}/resources/usage/${type}/${id}?period=${period}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 获取调度建议
  async getSchedulingRecommendations(jobRequirements, constraints = {}) {
    const response = await fetch(`${this.apiBase}/resources/scheduling/recommendations`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ job_requirements: jobRequirements, constraints }),
    });
    return await response.json();
  }

  // 获取成本统计
  async getCostStats(params = {}) {
    const query = new URLSearchParams(params).toString();
    const response = await fetch(`${this.apiBase}/resources/costs?${query}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 创建成本预算
  async createBudget(budgetConfig) {
    const response = await fetch(`${this.apiBase}/resources/costs/budgets`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(budgetConfig),
    });
    return await response.json();
  }

  // 获取优化建议
  async getOptimizationRecommendations(clusterId, optimizationType = 'efficiency') {
    const params = new URLSearchParams({ cluster_id: clusterId, optimization_type: optimizationType });
    const response = await fetch(`${this.apiBase}/resources/optimization/recommendations?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 应用优化建议
  async applyOptimizations(recommendationIds, applyMode = 'immediate') {
    const response = await fetch(`${this.apiBase}/resources/optimization/apply`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        recommendation_ids: recommendationIds,
        apply_mode: applyMode,
        rollback_on_failure: true
      }),
    });
    return await response.json();
  }

  // 监控资源使用情况
  async monitorResourceUsage(userId, callback, interval = 30000) {
    const monitor = async () => {
      try {
        const quota = await this.getUserQuota(userId);
        const usage = await this.getUsageStats('users', userId, '1d');
        
        callback(null, { quota: quota.data, usage: usage.data });
        
        setTimeout(monitor, interval);
      } catch (error) {
        callback(error, null);
      }
    };
    
    monitor();
  }
}

// 使用示例
const resourceManager = new ResourceManager('/api/v1', 'your-token');

// 获取用户资源配额和使用情况
const userQuota = await resourceManager.getUserQuota('user-001');
console.log('用户配额:', userQuota);

// 设置新的资源配额
const newQuota = await resourceManager.setUserQuota('user-001', {
  cpu: '200000m',
  memory: '400Gi',
  storage: '20Ti',
  gpu: '30',
  jobs: 150
});
console.log('配额设置成功:', newQuota);

// 获取集群资源使用统计
const clusterUsage = await resourceManager.getUsageStats('clusters', 'cluster-001', '30d');
console.log('集群使用统计:', clusterUsage);

// 获取任务调度建议
const recommendations = await resourceManager.getSchedulingRecommendations({
  cpu: '8000m',
  memory: '16Gi',
  gpu: '2',
  instances: 4
}, {
  max_wait_time: '5m',
  priority: 'high'
});
console.log('调度建议:', recommendations);

// 获取成本统计
const costStats = await resourceManager.getCostStats({
  period: '30d',
  user_id: 'user-001'
});
console.log('成本统计:', costStats);

// 创建季度预算
const budget = await resourceManager.createBudget({
  name: '2024年第二季度预算',
  period: 'quarterly',
  amount: 15000.00,
  currency: 'USD',
  scope: {
    type: 'user',
    target_ids: ['user-001', 'user-002']
  },
  alerts: [
    {
      threshold_percent: 75,
      notification_channels: ['email:admin@company.com']
    },
    {
      threshold_percent: 90,
      notification_channels: ['email:admin@company.com', 'webhook:http://webhook.url']
    }
  ]
});
console.log('预算创建成功:', budget);

// 获取优化建议
const optimizations = await resourceManager.getOptimizationRecommendations('cluster-001', 'cost');
console.log('优化建议:', optimizations);

// 应用优化建议
if (optimizations.data.recommendations.length > 0) {
  const highPriorityRecs = optimizations.data.recommendations
    .filter(rec => rec.priority === 'high')
    .map(rec => rec.id);
  
  if (highPriorityRecs.length > 0) {
    const applyResult = await resourceManager.applyOptimizations(highPriorityRecs, 'test');
    console.log('优化应用结果:', applyResult);
  }
}

// 监控资源使用情况
resourceManager.monitorResourceUsage('user-001', (error, data) => {
  if (error) {
    console.error('监控失败:', error);
    return;
  }
  
  const { quota, usage } = data;
  console.log(`用户资源使用情况:
    CPU: ${usage.quota_usage.cpu_quota_used_percent}% (${quota.total_used.cpu}/${quota.total_limits.cpu})
    内存: ${usage.quota_usage.memory_quota_used_percent}% (${quota.total_used.memory}/${quota.total_limits.memory})
    存储: ${usage.quota_usage.storage_quota_used_percent}% (${quota.total_used.storage}/${quota.total_limits.storage})
    任务: ${usage.quota_usage.jobs_quota_used_percent}% (${quota.total_used.jobs}/${quota.total_limits.jobs})
  `);
  
  // 检查是否接近配额限制
  Object.entries(usage.quota_usage).forEach(([resource, percent]) => {
    if (percent > 80) {
      console.warn(`警告: ${resource} 使用率已超过 80%`);
    }
  });
});
```

### Python 示例

```python
import requests
import time
from typing import Dict, List, Optional

class ResourceManager:
    def __init__(self, api_base: str, token: str):
        self.api_base = api_base
        self.headers = {
            'Authorization': f'Bearer {token}',
            'Content-Type': 'application/json'
        }
    
    def get_user_quota(self, user_id: str) -> Dict:
        """获取用户资源配额"""
        response = requests.get(
            f'{self.api_base}/resources/quotas/users/{user_id}',
            headers=self.headers
        )
        return response.json()
    
    def set_user_quota(self, user_id: str, limits: Dict, namespace: str = None) -> Dict:
        """设置用户资源配额"""
        data = {'limits': limits}
        if namespace:
            data['namespace'] = namespace
            
        response = requests.put(
            f'{self.api_base}/resources/quotas/users/{user_id}',
            json=data,
            headers=self.headers
        )
        return response.json()
    
    def get_usage_stats(self, resource_type: str, resource_id: str, period: str = '7d') -> Dict:
        """获取资源使用统计"""
        response = requests.get(
            f'{self.api_base}/resources/usage/{resource_type}/{resource_id}',
            params={'period': period},
            headers=self.headers
        )
        return response.json()
    
    def get_scheduling_recommendations(self, job_requirements: Dict, constraints: Dict = None) -> Dict:
        """获取调度建议"""
        data = {'job_requirements': job_requirements}
        if constraints:
            data['constraints'] = constraints
            
        response = requests.post(
            f'{self.api_base}/resources/scheduling/recommendations',
            json=data,
            headers=self.headers
        )
        return response.json()
    
    def get_cost_stats(self, **params) -> Dict:
        """获取成本统计"""
        response = requests.get(
            f'{self.api_base}/resources/costs',
            params=params,
            headers=self.headers
        )
        return response.json()
    
    def create_budget(self, budget_config: Dict) -> Dict:
        """创建成本预算"""
        response = requests.post(
            f'{self.api_base}/resources/costs/budgets',
            json=budget_config,
            headers=self.headers
        )
        return response.json()
    
    def get_optimization_recommendations(self, cluster_id: str, optimization_type: str = 'efficiency') -> Dict:
        """获取优化建议"""
        response = requests.get(
            f'{self.api_base}/resources/optimization/recommendations',
            params={'cluster_id': cluster_id, 'optimization_type': optimization_type},
            headers=self.headers
        )
        return response.json()
    
    def apply_optimizations(self, recommendation_ids: List[str], apply_mode: str = 'immediate') -> Dict:
        """应用优化建议"""
        response = requests.post(
            f'{self.api_base}/resources/optimization/apply',
            json={
                'recommendation_ids': recommendation_ids,
                'apply_mode': apply_mode,
                'rollback_on_failure': True
            },
            headers=self.headers
        )
        return response.json()

# 使用示例
resource_manager = ResourceManager('/api/v1', 'your-token')

# 获取并显示用户配额信息
user_quota = resource_manager.get_user_quota('user-001')
print(f"用户配额信息: {user_quota}")

# 设置新的资源配额
new_limits = {
    'cpu': '200000m',
    'memory': '400Gi',
    'storage': '20Ti',
    'gpu': '30',
    'jobs': 150
}

quota_result = resource_manager.set_user_quota('user-001', new_limits)
print(f"配额设置结果: {quota_result}")

# 获取集群使用统计
cluster_usage = resource_manager.get_usage_stats('clusters', 'cluster-001', '30d')
print(f"集群使用统计: {cluster_usage}")

# 获取调度建议
job_requirements = {
    'cpu': '8000m',
    'memory': '16Gi',
    'gpu': '2',
    'instances': 4
}

constraints = {
    'max_wait_time': '5m',
    'priority': 'high'
}

recommendations = resource_manager.get_scheduling_recommendations(job_requirements, constraints)
print(f"调度建议: {recommendations}")

# 成本分析
cost_stats = resource_manager.get_cost_stats(period='30d', user_id='user-001')
print(f"成本统计: {cost_stats}")

# 资源优化
optimizations = resource_manager.get_optimization_recommendations('cluster-001', 'cost')
if optimizations['data']['recommendations']:
    high_priority_recs = [
        rec['id'] for rec in optimizations['data']['recommendations'] 
        if rec['priority'] == 'high'
    ]
    
    if high_priority_recs:
        apply_result = resource_manager.apply_optimizations(high_priority_recs, 'test')
        print(f"优化应用结果: {apply_result}")
```

---

**注意**: 
1. 资源配额设置后可能需要一定时间生效，建议设置后验证
2. 成本统计基于资源使用量和定价策略计算，实际费用可能有差异
3. 优化建议基于历史数据分析，应结合实际业务需求评估
4. 预算告警会根据实际使用情况实时触发
5. 资源调度建议考虑了集群当前负载和历史性能数据
6. 大规模集群的资源统计查询可能需要较长时间

# 监控 API

本文档描述 Nexus 平台的监控相关 API 接口，包括指标查询、告警管理、健康检查等功能。

## 基础信息

- **Base URL**: `/api/v1/monitoring`
- **认证方式**: JWT Bearer Token
- **内容类型**: `application/json`
- **权限要求**: 大部分接口需要 `monitor:read` 或更高权限

## 📊 指标查询

### 查询指标数据

**接口地址**: `GET /monitoring/metrics`

**权限要求**: `monitor:read`

**查询参数**:
- `query` (string): PromQL 查询表达式，必填
- `start` (string): 开始时间，ISO 8601 格式
- `end` (string): 结束时间，ISO 8601 格式
- `step` (string): 时间间隔，如 "5m", "1h"
- `timeout` (string): 查询超时时间，默认 "30s"

**响应示例**:
```json
{
  "code": 200,
  "message": "查询成功",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {
          "__name__": "cpu_usage_percent",
          "instance": "node-001",
          "cluster": "cluster-001"
        },
        "values": [
          [1705305600, "45.2"],
          [1705305900, "47.1"],
          [1705306200, "43.8"]
        ]
      }
    ],
    "stats": {
      "timings": {
        "evalTotalTime": 0.002,
        "resultSortTime": 0.001,
        "queryPreparationTime": 0.001
      }
    }
  }
}
```

### 即时查询指标

**接口地址**: `GET /monitoring/metrics/instant`

**权限要求**: `monitor:read`

**查询参数**:
- `query` (string): PromQL 查询表达式，必填
- `time` (string): 查询时间点，ISO 8601 格式，可选，默认当前时间
- `timeout` (string): 查询超时时间，默认 "30s"

**响应示例**:
```json
{
  "code": 200,
  "message": "查询成功",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {
          "__name__": "cpu_usage_percent",
          "instance": "node-001",
          "cluster": "cluster-001"
        },
        "value": [1705305600, "45.2"]
      }
    ]
  }
}
```

### 获取指标标签

**接口地址**: `GET /monitoring/labels`

**权限要求**: `monitor:read`

**查询参数**:
- `match[]` (string): 标签匹配器，可选，可多个
- `start` (string): 开始时间，ISO 8601 格式
- `end` (string): 结束时间，ISO 8601 格式

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "labels": [
      "__name__",
      "cluster",
      "instance",
      "job",
      "node_type",
      "service"
    ]
  }
}
```

### 获取标签值

**接口地址**: `GET /monitoring/labels/{label_name}/values`

**权限要求**: `monitor:read`

**查询参数**:
- `match[]` (string): 标签匹配器，可选，可多个
- `start` (string): 开始时间，ISO 8601 格式
- `end` (string): 结束时间，ISO 8601 格式

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "values": [
      "cluster-001",
      "cluster-002",
      "cluster-003"
    ]
  }
}
```

## 🚨 告警管理

### 获取告警列表

**接口地址**: `GET /monitoring/alerts`

**权限要求**: `monitor:read`

**查询参数**:
- `active` (boolean): 是否只显示活跃告警，默认 true
- `silenced` (boolean): 是否包含静默告警，默认 false
- `inhibited` (boolean): 是否包含抑制告警，默认 false
- `unprocessed` (boolean): 是否包含未处理告警，默认 false
- `filter` (string): 告警过滤器，支持标签匹配
- `receiver` (string): 接收者过滤

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "alerts": [
      {
        "labels": {
          "alertname": "HighCPUUsage",
          "cluster": "cluster-001",
          "instance": "node-001",
          "severity": "warning"
        },
        "annotations": {
          "summary": "节点 node-001 CPU 使用率过高",
          "description": "节点 node-001 CPU 使用率为 85.2%，持续时间超过 10 分钟"
        },
        "state": "firing",
        "activeAt": "2024-01-15T10:25:00Z",
        "value": "85.2",
        "fingerprint": "0123456789abcdef",
        "receivers": [
          {
            "name": "web.hook"
          }
        ]
      }
    ],
    "groupLabels": {
      "cluster": "cluster-001"
    },
    "commonLabels": {
      "cluster": "cluster-001"
    },
    "commonAnnotations": {},
    "externalURL": "http://alertmanager:9093",
    "version": "4",
    "groupKey": "{}:{cluster=\"cluster-001\"}"
  }
}
```

### 获取告警规则

**接口地址**: `GET /monitoring/rules`

**权限要求**: `monitor:read`

**查询参数**:
- `type` (string): 规则类型过滤 (alerting, recording)
- `rule_name` (string): 规则名称过滤
- `rule_group` (string): 规则组过滤
- `file` (string): 规则文件过滤

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "groups": [
      {
        "name": "nexus-cluster",
        "file": "/etc/prometheus/rules/nexus.yml",
        "rules": [
          {
            "name": "HighCPUUsage",
            "query": "(100 - (avg by (instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)) > 80",
            "duration": 600,
            "labels": {
              "severity": "warning"
            },
            "annotations": {
              "summary": "节点 {{ $labels.instance }} CPU 使用率过高",
              "description": "节点 {{ $labels.instance }} CPU 使用率为 {{ $value }}%，持续时间超过 10 分钟"
            },
            "alerts": [
              {
                "labels": {
                  "alertname": "HighCPUUsage",
                  "instance": "node-001",
                  "severity": "warning"
                },
                "annotations": {
                  "summary": "节点 node-001 CPU 使用率过高",
                  "description": "节点 node-001 CPU 使用率为 85.2%，持续时间超过 10 分钟"
                },
                "state": "firing",
                "activeAt": "2024-01-15T10:25:00Z",
                "value": "85.2"
              }
            ],
            "health": "ok",
            "type": "alerting"
          }
        ],
        "interval": 30,
        "evaluationTime": 0.001,
        "lastEvaluation": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### 创建告警规则

**接口地址**: `POST /monitoring/rules`

**权限要求**: `monitor:config`

**请求参数**:
```json
{
  "group": "string",         // 规则组名称，必填
  "rule": {
    "alert": "string",       // 告警名称，必填
    "expr": "string",        // PromQL 表达式，必填
    "for": "string",         // 持续时间，如 "5m"
    "labels": {              // 标签，可选
      "severity": "warning"
    },
    "annotations": {         // 注释，可选
      "summary": "string",
      "description": "string"
    }
  }
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "告警规则创建成功",
  "data": {
    "rule_id": "rule-12345",
    "group": "custom-rules",
    "status": "active"
  }
}
```

### 更新告警规则

**接口地址**: `PUT /monitoring/rules/{rule_id}`

**权限要求**: `monitor:config`

**请求参数**:
```json
{
  "expr": "string",          // PromQL 表达式，可选
  "for": "string",           // 持续时间，可选
  "labels": {                // 标签，可选
    "severity": "critical"
  },
  "annotations": {           // 注释，可选
    "summary": "string",
    "description": "string"
  },
  "enabled": true            // 是否启用，可选
}
```

### 删除告警规则

**接口地址**: `DELETE /monitoring/rules/{rule_id}`

**权限要求**: `monitor:config`

**响应示例**:
```json
{
  "code": 200,
  "message": "告警规则删除成功"
}
```

## 🔕 静默管理

### 获取静默列表

**接口地址**: `GET /monitoring/silences`

**权限要求**: `monitor:read`

**查询参数**:
- `active` (boolean): 是否只显示活跃静默，默认 true
- `pending` (boolean): 是否包含待生效静默，默认 true
- `expired` (boolean): 是否包含已过期静默，默认 false
- `filter` (string): 静默过滤器

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "silences": [
      {
        "id": "silence-12345",
        "matchers": [
          {
            "name": "alertname",
            "value": "HighCPUUsage",
            "isRegex": false
          },
          {
            "name": "instance",
            "value": "node-001",
            "isRegex": false
          }
        ],
        "startsAt": "2024-01-15T10:30:00Z",
        "endsAt": "2024-01-15T12:30:00Z",
        "updatedAt": "2024-01-15T10:30:00Z",
        "createdBy": "admin",
        "comment": "维护期间静默告警",
        "status": {
          "state": "active"
        }
      }
    ]
  }
}
```

### 创建静默

**接口地址**: `POST /monitoring/silences`

**权限要求**: `monitor:silence`

**请求参数**:
```json
{
  "matchers": [              // 匹配器，必填
    {
      "name": "alertname",
      "value": "HighCPUUsage",
      "isRegex": false
    },
    {
      "name": "instance",
      "value": "node-.*",
      "isRegex": true
    }
  ],
  "startsAt": "string",      // 开始时间，ISO 8601 格式，必填
  "endsAt": "string",        // 结束时间，ISO 8601 格式，必填
  "createdBy": "string",     // 创建者，必填
  "comment": "string"        // 备注，必填
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "静默创建成功",
  "data": {
    "silenceID": "silence-12346"
  }
}
```

### 删除静默

**接口地址**: `DELETE /monitoring/silences/{silence_id}`

**权限要求**: `monitor:silence`

**响应示例**:
```json
{
  "code": 200,
  "message": "静默删除成功"
}
```

## 🏥 健康检查

### 系统健康状态

**接口地址**: `GET /monitoring/health`

**权限要求**: 无需认证

**响应示例**:
```json
{
  "code": 200,
  "message": "系统健康",
  "data": {
    "status": "healthy",
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0.0",
    "uptime": "15d 10h 30m",
    "components": {
      "prometheus": {
        "status": "healthy",
        "response_time": "5ms",
        "last_check": "2024-01-15T10:30:00Z"
      },
      "alertmanager": {
        "status": "healthy",
        "response_time": "3ms",
        "last_check": "2024-01-15T10:30:00Z"
      },
      "grafana": {
        "status": "healthy",
        "response_time": "8ms",
        "last_check": "2024-01-15T10:30:00Z"
      },
      "database": {
        "status": "healthy",
        "response_time": "2ms",
        "last_check": "2024-01-15T10:30:00Z"
      }
    },
    "metrics": {
      "total_series": 125000,
      "total_samples": 1500000,
      "ingestion_rate": 5000,
      "query_rate": 150
    }
  }
}
```

### 组件健康检查

**接口地址**: `GET /monitoring/health/{component}`

**权限要求**: `monitor:read`

**路径参数**:
- `component`: 组件名称 (prometheus, alertmanager, grafana)

**响应示例**:
```json
{
  "code": 200,
  "message": "组件健康",
  "data": {
    "component": "prometheus",
    "status": "healthy",
    "version": "2.45.0",
    "uptime": "15d 10h 30m",
    "response_time": "5ms",
    "last_check": "2024-01-15T10:30:00Z",
    "details": {
      "config_hash": "abc123def456",
      "storage_retention": "30d",
      "storage_size": "50GB",
      "active_series": 125000,
      "ingestion_rate": 5000,
      "query_duration_99p": "100ms"
    }
  }
}
```

## 📈 仪表板管理

### 获取仪表板列表

**接口地址**: `GET /monitoring/dashboards`

**权限要求**: `monitor:read`

**查询参数**:
- `tag` (string): 标签过滤
- `starred` (boolean): 是否只显示收藏的仪表板
- `search` (string): 搜索关键词

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "dashboards": [
      {
        "id": "dashboard-001",
        "uid": "nexus-cluster-overview",
        "title": "Nexus 集群概览",
        "tags": ["nexus", "cluster", "overview"],
        "isStarred": true,
        "folderId": 1,
        "folderTitle": "Nexus",
        "uri": "db/nexus-cluster-overview",
        "url": "/d/nexus-cluster-overview/nexus-cluster-overview",
        "type": "dash-db",
        "created": "2024-01-01T00:00:00Z",
        "updated": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### 获取仪表板详情

**接口地址**: `GET /monitoring/dashboards/{dashboard_uid}`

**权限要求**: `monitor:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "dashboard": {
      "id": 1,
      "uid": "nexus-cluster-overview",
      "title": "Nexus 集群概览",
      "tags": ["nexus", "cluster", "overview"],
      "timezone": "browser",
      "panels": [
        {
          "id": 1,
          "title": "CPU 使用率",
          "type": "graph",
          "targets": [
            {
              "expr": "100 - (avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
              "legendFormat": "CPU 使用率"
            }
          ],
          "gridPos": {
            "h": 8,
            "w": 12,
            "x": 0,
            "y": 0
          }
        }
      ],
      "time": {
        "from": "now-1h",
        "to": "now"
      },
      "refresh": "30s",
      "version": 5,
      "created": "2024-01-01T00:00:00Z",
      "updated": "2024-01-15T10:30:00Z"
    },
    "meta": {
      "type": "db",
      "canSave": true,
      "canEdit": true,
      "canAdmin": true,
      "canStar": true,
      "slug": "nexus-cluster-overview",
      "url": "/d/nexus-cluster-overview/nexus-cluster-overview",
      "expires": "0001-01-01T00:00:00Z",
      "created": "2024-01-01T00:00:00Z",
      "updated": "2024-01-15T10:30:00Z",
      "updatedBy": "admin",
      "createdBy": "admin",
      "version": 5,
      "hasAcl": false,
      "isFolder": false,
      "folderId": 1,
      "folderTitle": "Nexus",
      "folderUrl": "/dashboards/f/nexus/nexus",
      "provisioned": false,
      "provisionedExternalId": ""
    }
  }
}
```

### 创建仪表板

**接口地址**: `POST /monitoring/dashboards`

**权限要求**: `monitor:config`

**请求参数**:
```json
{
  "dashboard": {
    "title": "string",       // 仪表板标题，必填
    "tags": ["string"],      // 标签，可选
    "timezone": "browser",   // 时区，可选
    "panels": [              // 面板配置，必填
      {
        "title": "string",
        "type": "graph",
        "targets": [
          {
            "expr": "string",
            "legendFormat": "string"
          }
        ],
        "gridPos": {
          "h": 8,
          "w": 12,
          "x": 0,
          "y": 0
        }
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "30s"
  },
  "folderId": 1,             // 文件夹ID，可选
  "overwrite": false         // 是否覆盖，可选
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "仪表板创建成功",
  "data": {
    "id": 2,
    "uid": "custom-dashboard-001",
    "url": "/d/custom-dashboard-001/custom-dashboard",
    "status": "success",
    "version": 1,
    "slug": "custom-dashboard"
  }
}
```

## 📊 数据源管理

### 获取数据源列表

**接口地址**: `GET /monitoring/datasources`

**权限要求**: `monitor:read`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "datasources": [
      {
        "id": 1,
        "uid": "prometheus-001",
        "name": "Prometheus",
        "type": "prometheus",
        "url": "http://prometheus:9090",
        "access": "proxy",
        "isDefault": true,
        "created": "2024-01-01T00:00:00Z",
        "updated": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### 测试数据源连接

**接口地址**: `POST /monitoring/datasources/{datasource_id}/test`

**权限要求**: `monitor:config`

**响应示例**:
```json
{
  "code": 200,
  "message": "数据源连接正常",
  "data": {
    "status": "success",
    "message": "Data source is working",
    "details": {
      "response_time": "15ms",
      "version": "2.45.0"
    }
  }
}
```

## 🚨 错误码说明

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| 400001 | 400 | PromQL 查询语法错误 |
| 400002 | 400 | 时间范围参数无效 |
| 404001 | 404 | 告警规则不存在 |
| 404002 | 404 | 静默不存在 |
| 404003 | 404 | 仪表板不存在 |
| 409001 | 409 | 告警规则名称已存在 |
| 422001 | 422 | 告警规则配置无效 |
| 422002 | 422 | 静默配置无效 |
| 500001 | 500 | Prometheus 查询失败 |
| 500002 | 500 | Alertmanager 操作失败 |
| 503001 | 503 | 监控服务不可用 |

## 📝 使用示例

### cURL 示例

```bash
# 查询 CPU 使用率指标
curl -X GET "http://localhost:8080/api/v1/monitoring/metrics?query=cpu_usage_percent&start=2024-01-15T00:00:00Z&end=2024-01-15T23:59:59Z&step=5m" \
  -H "Authorization: Bearer $TOKEN"

# 即时查询当前 CPU 使用率
curl -X GET "http://localhost:8080/api/v1/monitoring/metrics/instant?query=cpu_usage_percent" \
  -H "Authorization: Bearer $TOKEN"

# 获取活跃告警
curl -X GET "http://localhost:8080/api/v1/monitoring/alerts?active=true" \
  -H "Authorization: Bearer $TOKEN"

# 创建告警规则
curl -X POST http://localhost:8080/api/v1/monitoring/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "group": "custom-rules",
    "rule": {
      "alert": "HighMemoryUsage",
      "expr": "(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85",
      "for": "5m",
      "labels": {
        "severity": "warning"
      },
      "annotations": {
        "summary": "节点内存使用率过高",
        "description": "节点 {{ $labels.instance }} 内存使用率为 {{ $value }}%"
      }
    }
  }'

# 创建静默
curl -X POST http://localhost:8080/api/v1/monitoring/silences \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "matchers": [
      {
        "name": "alertname",
        "value": "HighCPUUsage",
        "isRegex": false
      }
    ],
    "startsAt": "2024-01-15T10:30:00Z",
    "endsAt": "2024-01-15T12:30:00Z",
    "createdBy": "admin",
    "comment": "维护期间静默告警"
  }'

# 检查系统健康状态
curl -X GET http://localhost:8080/api/v1/monitoring/health
```

### JavaScript 示例

```javascript
// 监控管理类
class MonitoringManager {
  constructor(apiBase, token) {
    this.apiBase = apiBase;
    this.token = token;
  }

  // 查询指标
  async queryMetrics(query, timeRange = {}) {
    const params = new URLSearchParams({ query, ...timeRange });
    const response = await fetch(`${this.apiBase}/monitoring/metrics?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 即时查询
  async instantQuery(query, time = null) {
    const params = new URLSearchParams({ query });
    if (time) params.append('time', time);
    
    const response = await fetch(`${this.apiBase}/monitoring/metrics/instant?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 获取告警
  async getAlerts(filters = {}) {
    const params = new URLSearchParams(filters);
    const response = await fetch(`${this.apiBase}/monitoring/alerts?${params}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });
    return await response.json();
  }

  // 创建告警规则
  async createAlertRule(group, rule) {
    const response = await fetch(`${this.apiBase}/monitoring/rules`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ group, rule }),
    });
    return await response.json();
  }

  // 创建静默
  async createSilence(silenceConfig) {
    const response = await fetch(`${this.apiBase}/monitoring/silences`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(silenceConfig),
    });
    return await response.json();
  }

  // 检查健康状态
  async checkHealth() {
    const response = await fetch(`${this.apiBase}/monitoring/health`);
    return await response.json();
  }
}

// 使用示例
const monitoring = new MonitoringManager('/api/v1', 'your-token');

// 查询 CPU 使用率趋势
const cpuMetrics = await monitoring.queryMetrics(
  'cpu_usage_percent',
  {
    start: '2024-01-15T00:00:00Z',
    end: '2024-01-15T23:59:59Z',
    step: '5m'
  }
);

console.log('CPU 使用率趋势:', cpuMetrics);

// 获取当前活跃告警
const activeAlerts = await monitoring.getAlerts({ active: true });
console.log('活跃告警:', activeAlerts);

// 创建内存使用率告警规则
const memoryAlert = await monitoring.createAlertRule('custom-rules', {
  alert: 'HighMemoryUsage',
  expr: '(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85',
  for: '5m',
  labels: {
    severity: 'warning'
  },
  annotations: {
    summary: '节点内存使用率过高',
    description: '节点 {{ $labels.instance }} 内存使用率为 {{ $value }}%'
  }
});

console.log('告警规则创建成功:', memoryAlert);
```

---

**注意**: 
1. PromQL 查询语法需要符合 Prometheus 规范
2. 时间范围查询可能返回大量数据，建议合理设置时间间隔
3. 告警规则创建后需要等待下一个评估周期才会生效
4. 静默只对匹配的告警生效，不会影响指标数据收集
5. 仪表板配置较为复杂，建议先在 Grafana 中创建后导出配置
6. 监控数据的保留期限由 Prometheus 配置决定
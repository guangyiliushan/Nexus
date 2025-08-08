# 认证授权 API

本文档描述 Nexus 平台的认证授权相关 API 接口。

## 基础信息

- **Base URL**: `/api/v1/auth`
- **认证方式**: JWT Bearer Token
- **内容类型**: `application/json`

## 🔐 用户认证

### 用户登录

**接口地址**: `POST /auth/login`

**请求参数**:
```json
{
  "username": "string",     // 用户名，必填
  "password": "string",     // 密码，必填
  "remember": "boolean"     // 记住登录状态，可选，默认 false
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "user": {
      "id": "user-001",
      "username": "admin",
      "email": "admin@company.com",
      "role": "admin",
      "permissions": ["cluster:*", "job:*", "user:*"]
    }
  }
}
```

**错误响应**:
```json
{
  "code": 401,
  "message": "用户名或密码错误",
  "error": "INVALID_CREDENTIALS"
}
```

### 刷新令牌

**接口地址**: `POST /auth/refresh`

**请求头**:
```
Authorization: Bearer <refresh_token>
```

**请求参数**:
```json
{
  "refresh_token": "string"  // 刷新令牌，必填
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "令牌刷新成功",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 3600
  }
}
```

### 用户登出

**接口地址**: `POST /auth/logout`

**请求头**:
```
Authorization: Bearer <access_token>
```

**响应示例**:
```json
{
  "code": 200,
  "message": "登出成功"
}
```

### 获取当前用户信息

**接口地址**: `GET /auth/me`

**请求头**:
```
Authorization: Bearer <access_token>
```

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "user-001",
    "username": "admin",
    "email": "admin@company.com",
    "role": "admin",
    "status": "active",
    "created_at": "2024-01-01T00:00:00Z",
    "last_login": "2024-01-15T10:30:00Z",
    "permissions": ["cluster:*", "job:*", "user:*"],
    "quotas": {
      "cpu_limit": "100000m",
      "memory_limit": "200Gi",
      "storage_limit": "10Ti",
      "job_limit": 50
    }
  }
}
```

## 👥 用户管理

### 获取用户列表

**接口地址**: `GET /auth/users`

**查询参数**:
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20，最大 100
- `role` (string): 角色筛选 (admin, developer, viewer)
- `status` (string): 状态筛选 (active, inactive, locked)
- `search` (string): 搜索关键词 (用户名或邮箱)

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 25,
    "page": 1,
    "size": 20,
    "users": [
      {
        "id": "user-001",
        "username": "john.doe",
        "email": "john.doe@company.com",
        "role": "developer",
        "status": "active",
        "created_at": "2024-01-01T00:00:00Z",
        "last_login": "2024-01-15T09:30:00Z",
        "job_count": 156,
        "cpu_hours": 2400
      }
    ]
  }
}
```

### 创建用户

**接口地址**: `POST /auth/users`

**权限要求**: `user:create`

**请求参数**:
```json
{
  "username": "string",      // 用户名，必填，3-32字符
  "email": "string",         // 邮箱，必填
  "password": "string",      // 密码，必填，8-128字符
  "role": "string",          // 角色，必填 (admin, developer, viewer)
  "status": "string",        // 状态，可选，默认 active
  "quotas": {                // 资源配额，可选
    "cpu_limit": "string",
    "memory_limit": "string",
    "storage_limit": "string",
    "job_limit": "number"
  }
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "用户创建成功",
  "data": {
    "id": "user-002",
    "username": "jane.smith",
    "email": "jane.smith@company.com",
    "role": "developer",
    "status": "active",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### 更新用户信息

**接口地址**: `PUT /auth/users/{user_id}`

**权限要求**: `user:update` 或自己的用户信息

**请求参数**:
```json
{
  "email": "string",         // 邮箱，可选
  "role": "string",          // 角色，可选 (需要 user:update 权限)
  "status": "string",        // 状态，可选 (需要 user:update 权限)
  "quotas": {                // 资源配额，可选 (需要 user:update 权限)
    "cpu_limit": "string",
    "memory_limit": "string",
    "storage_limit": "string",
    "job_limit": "number"
  }
}
```

### 修改密码

**接口地址**: `PUT /auth/users/{user_id}/password`

**权限要求**: 自己的用户或 `user:update`

**请求参数**:
```json
{
  "old_password": "string",  // 旧密码，必填 (修改自己密码时)
  "new_password": "string"   // 新密码，必填，8-128字符
}
```

### 删除用户

**接口地址**: `DELETE /auth/users/{user_id}`

**权限要求**: `user:delete`

**响应示例**:
```json
{
  "code": 200,
  "message": "用户删除成功"
}
```

## 🔑 角色权限管理

### 获取角色列表

**接口地址**: `GET /auth/roles`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "roles": [
      {
        "id": "admin",
        "name": "系统管理员",
        "description": "拥有所有权限",
        "permissions": ["*"],
        "user_count": 3
      },
      {
        "id": "developer",
        "name": "开发者",
        "description": "可以创建和管理任务",
        "permissions": [
          "cluster:read",
          "job:create",
          "job:read",
          "job:update",
          "job:delete"
        ],
        "user_count": 15
      },
      {
        "id": "viewer",
        "name": "查看者",
        "description": "只能查看信息",
        "permissions": [
          "cluster:read",
          "job:read"
        ],
        "user_count": 7
      }
    ]
  }
}
```

### 获取权限列表

**接口地址**: `GET /auth/permissions`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "permissions": [
      {
        "resource": "cluster",
        "actions": ["create", "read", "update", "delete", "scale"],
        "description": "集群管理权限"
      },
      {
        "resource": "job",
        "actions": ["create", "read", "update", "delete", "cancel"],
        "description": "任务管理权限"
      },
      {
        "resource": "user",
        "actions": ["create", "read", "update", "delete"],
        "description": "用户管理权限"
      },
      {
        "resource": "monitor",
        "actions": ["read", "config"],
        "description": "监控管理权限"
      }
    ]
  }
}
```

## 🔒 API 密钥管理

### 获取 API 密钥列表

**接口地址**: `GET /auth/api-keys`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "api_keys": [
      {
        "id": "key-001",
        "name": "CI/CD 密钥",
        "prefix": "nxs_prod_",
        "permissions": ["job:create", "job:read"],
        "expires_at": "2024-12-31T23:59:59Z",
        "created_at": "2024-01-01T00:00:00Z",
        "last_used": "2024-01-15T10:30:00Z",
        "status": "active"
      }
    ]
  }
}
```

### 创建 API 密钥

**接口地址**: `POST /auth/api-keys`

**请求参数**:
```json
{
  "name": "string",          // 密钥名称，必填
  "permissions": ["string"], // 权限列表，必填
  "expires_at": "string",    // 过期时间，可选，ISO 8601 格式
  "description": "string"    // 描述，可选
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "API 密钥创建成功",
  "data": {
    "id": "key-002",
    "name": "新的 API 密钥",
    "api_key": "nxs_prod_1234567890abcdef",  // 完整密钥，仅创建时返回
    "prefix": "nxs_prod_",
    "permissions": ["job:create", "job:read"],
    "expires_at": "2024-12-31T23:59:59Z",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### 撤销 API 密钥

**接口地址**: `DELETE /auth/api-keys/{key_id}`

**响应示例**:
```json
{
  "code": 200,
  "message": "API 密钥已撤销"
}
```

## 📊 审计日志

### 获取审计日志

**接口地址**: `GET /auth/audit-logs`

**查询参数**:
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20
- `user_id` (string): 用户 ID 筛选
- `action` (string): 操作类型筛选
- `resource` (string): 资源类型筛选
- `start_time` (string): 开始时间，ISO 8601 格式
- `end_time` (string): 结束时间，ISO 8601 格式

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 1000,
    "page": 1,
    "size": 20,
    "logs": [
      {
        "id": "audit-001",
        "user_id": "user-001",
        "username": "admin",
        "action": "job:create",
        "resource": "job",
        "resource_id": "job-12345",
        "ip_address": "192.168.1.100",
        "user_agent": "Mozilla/5.0...",
        "timestamp": "2024-01-15T10:30:00Z",
        "details": {
          "job_name": "数据处理任务",
          "cluster_id": "cluster-001"
        },
        "result": "success"
      }
    ]
  }
}
```

## 🔧 会话管理

### 获取活跃会话

**接口地址**: `GET /auth/sessions`

**响应示例**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "sessions": [
      {
        "id": "session-001",
        "user_id": "user-001",
        "ip_address": "192.168.1.100",
        "user_agent": "Mozilla/5.0...",
        "created_at": "2024-01-15T10:00:00Z",
        "last_activity": "2024-01-15T10:30:00Z",
        "expires_at": "2024-01-15T14:00:00Z",
        "is_current": true
      }
    ]
  }
}
```

### 终止会话

**接口地址**: `DELETE /auth/sessions/{session_id}`

**响应示例**:
```json
{
  "code": 200,
  "message": "会话已终止"
}
```

### 终止所有其他会话

**接口地址**: `DELETE /auth/sessions/others`

**响应示例**:
```json
{
  "code": 200,
  "message": "其他会话已全部终止",
  "data": {
    "terminated_count": 3
  }
}
```

## 🚨 错误码说明

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| 401001 | 401 | 用户名或密码错误 |
| 401002 | 401 | 令牌已过期 |
| 401003 | 401 | 令牌无效 |
| 401004 | 401 | 账户已被锁定 |
| 401005 | 401 | 账户已被禁用 |
| 403001 | 403 | 权限不足 |
| 403002 | 403 | API 密钥权限不足 |
| 409001 | 409 | 用户名已存在 |
| 409002 | 409 | 邮箱已存在 |
| 422001 | 422 | 密码强度不足 |
| 422002 | 422 | 用户名格式无效 |
| 422003 | 422 | 邮箱格式无效 |

## 📝 使用示例

### cURL 示例

```bash
# 用户登录
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "your-password"
  }'

# 使用令牌访问 API
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
curl -X GET http://localhost:8080/api/v1/auth/me \
  -H "Authorization: Bearer $TOKEN"

# 创建用户
curl -X POST http://localhost:8080/api/v1/auth/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newuser",
    "email": "newuser@company.com",
    "password": "secure-password",
    "role": "developer"
  }'
```

### JavaScript 示例

```javascript
// 用户登录
const login = async (username, password) => {
  const response = await fetch('/api/v1/auth/login', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ username, password }),
  });
  
  const data = await response.json();
  if (data.code === 200) {
    localStorage.setItem('access_token', data.data.access_token);
    localStorage.setItem('refresh_token', data.data.refresh_token);
  }
  return data;
};

// 获取当前用户信息
const getCurrentUser = async () => {
  const token = localStorage.getItem('access_token');
  const response = await fetch('/api/v1/auth/me', {
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });
  
  return await response.json();
};
```

---

**注意**: 
1. 所有需要认证的接口都必须在请求头中包含有效的访问令牌
2. 令牌过期时需要使用刷新令牌获取新的访问令牌
3. 建议在生产环境中启用 HTTPS 以保护敏感信息
4. API 密钥应妥善保管，避免泄露
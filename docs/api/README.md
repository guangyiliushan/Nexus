# Nexus API 文档总览

欢迎使用 Nexus 大数据操作系统平台 API 文档。本文档提供了完整的 API 接口说明，帮助开发者快速集成和使用 Nexus 平台的各项功能。

## 📚 API 模块导航

### 🔐 [认证授权 API](auth.md)
管理用户认证、权限控制、API 密钥等安全相关功能。

**核心功能**:
- 用户登录/登出
- JWT 令牌管理
- 用户和角色管理
- API 密钥管理
- 审计日志
- 会话管理

**主要接口**:
- `POST /auth/login` - 用户登录
- `GET /auth/me` - 获取当前用户信息
- `POST /auth/users` - 创建用户
- `GET /auth/roles` - 获取角色列表
- `POST /auth/api-keys` - 创建 API 密钥

### 🏗️ [集群管理 API](clusters.md)
管理 Hadoop、Ceph、Spark 等大数据集群的创建、配置、监控和运维。

**核心功能**:
- 集群创建和删除
- 集群配置管理
- 节点管理
- 集群扩缩容
- 集群监控
- 备份恢复

**主要接口**:
- `GET /clusters` - 获取集群列表
- `POST /clusters` - 创建集群
- `POST /clusters/{id}/scale` - 扩缩容集群
- `GET /clusters/{id}/health` - 获取集群健康状态
- `GET /clusters/{id}/metrics` - 获取集群指标

### 📋 [任务管理 API](jobs.md)
管理大数据任务的提交、监控、调度和生命周期控制。

**核心功能**:
- 任务提交和取消
- 任务状态监控
- 任务日志查看
- 批量操作
- 任务依赖管理
- 任务统计分析

**主要接口**:
- `POST /jobs` - 提交任务
- `GET /jobs` - 获取任务列表
- `GET /jobs/{id}` - 获取任务详情
- `DELETE /jobs/{id}` - 取消任务
- `GET /jobs/{id}/logs/{type}` - 获取任务日志

### 📊 [监控 API](monitoring.md)
提供系统监控、指标查询、告警管理等监控相关功能。

**核心功能**:
- 指标数据查询
- 告警规则管理
- 静默管理
- 健康检查
- 仪表板管理
- 数据源管理

**主要接口**:
- `GET /monitoring/metrics` - 查询指标数据
- `GET /monitoring/alerts` - 获取告警列表
- `POST /monitoring/rules` - 创建告警规则
- `GET /monitoring/health` - 系统健康检查
- `GET /monitoring/dashboards` - 获取仪表板列表

### 💾 [资源管理 API](resources.md)
管理计算资源的配额、使用统计、调度优化和成本控制。

**核心功能**:
- 资源配额管理
- 使用统计分析
- 资源调度策略
- 成本管理
- 资源优化建议
- 预算控制

**主要接口**:
- `GET /resources/quotas` - 获取资源配额
- `PUT /resources/quotas/users/{id}` - 设置用户配额
- `GET /resources/usage/clusters/{id}` - 获取集群使用统计
- `GET /resources/costs` - 获取成本统计
- `GET /resources/optimization/recommendations` - 获取优化建议

## 🚀 快速开始

### 1. 获取访问令牌

首先需要通过认证获取访问令牌：

```bash
curl -X POST https://your-nexus-domain.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your-username",
    "password": "your-password"
  }'
```

### 2. 使用令牌访问 API

在后续的 API 请求中包含访问令牌：

```bash
curl -X GET https://your-nexus-domain.com/api/v1/clusters \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 3. 提交第一个任务

```bash
curl -X POST https://your-nexus-domain.com/api/v1/jobs \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "我的第一个任务",
    "type": "spark",
    "cluster_id": "cluster-001",
    "image": "nexus/spark:3.4.0",
    "command": ["spark-submit", "my-app.py"],
    "resources": {
      "cpu": "2000m",
      "memory": "4Gi"
    }
  }'
```

## 📖 API 设计规范

### 基础信息

- **协议**: HTTPS
- **数据格式**: JSON
- **字符编码**: UTF-8
- **认证方式**: JWT Bearer Token
- **API 版本**: v1

### URL 结构

```
https://your-nexus-domain.com/api/{version}/{resource}[/{id}][/{action}]
```

示例：
- `GET /api/v1/clusters` - 获取集群列表
- `GET /api/v1/clusters/cluster-001` - 获取特定集群
- `POST /api/v1/clusters/cluster-001/scale` - 扩缩容集群

### HTTP 方法

| 方法 | 用途 | 示例 |
|------|------|------|
| GET | 获取资源 | `GET /api/v1/jobs` |
| POST | 创建资源或执行操作 | `POST /api/v1/jobs` |
| PUT | 更新资源 | `PUT /api/v1/users/123` |
| DELETE | 删除资源 | `DELETE /api/v1/jobs/456` |

### 响应格式

所有 API 响应都遵循统一的格式：

```json
{
  "code": 200,
  "message": "操作成功",
  "data": {
    // 具体数据内容
  }
}
```

### 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 请求成功 |
| 201 | 创建成功 |
| 400 | 请求参数错误 |
| 401 | 未授权访问 |
| 403 | 权限不足 |
| 404 | 资源不存在 |
| 409 | 资源冲突 |
| 422 | 参数验证失败 |
| 429 | 请求频率限制 |
| 500 | 服务器内部错误 |
| 503 | 服务不可用 |

### 分页参数

对于返回列表的接口，支持以下分页参数：

- `page` (int): 页码，从 1 开始，默认 1
- `size` (int): 每页数量，默认 20，最大 100
- `sort` (string): 排序字段
- `order` (string): 排序方向，asc 或 desc

### 时间格式

所有时间字段都使用 ISO 8601 格式：

```
2024-01-15T10:30:00Z
```

### 错误处理

错误响应格式：

```json
{
  "code": 400,
  "message": "请求参数错误",
  "error": "INVALID_PARAMETER",
  "details": {
    "field": "cluster_id",
    "reason": "集群ID不能为空"
  }
}
```

## 🔧 SDK 和工具

### 官方 SDK

- **Go SDK**: `go get github.com/your-org/nexus-go-sdk`
- **Python SDK**: `pip install nexus-python-sdk`
- **JavaScript SDK**: `npm install nexus-js-sdk`

### 第三方工具

- **Postman Collection**: [下载链接](https://example.com/postman-collection)
- **OpenAPI Spec**: [查看规范](https://your-nexus-domain.com/api/v1/openapi.json)
- **CLI 工具**: `nexus-cli` 命令行工具

## 📊 API 使用统计

### 请求限制

| 用户类型 | 每分钟请求数 | 每小时请求数 | 每日请求数 |
|----------|--------------|--------------|------------|
| 免费用户 | 60 | 1000 | 10000 |
| 标准用户 | 300 | 5000 | 50000 |
| 企业用户 | 1000 | 20000 | 200000 |

### 性能指标

- **平均响应时间**: < 200ms
- **99% 响应时间**: < 1s
- **可用性**: 99.9%
- **并发支持**: 10000+ 请求/秒

## 🔒 安全最佳实践

### 1. 令牌管理

- 定期轮换访问令牌
- 使用最小权限原则
- 安全存储令牌，避免硬编码

### 2. HTTPS 通信

- 始终使用 HTTPS 协议
- 验证 SSL 证书
- 使用 TLS 1.2 或更高版本

### 3. 输入验证

- 验证所有输入参数
- 使用参数化查询
- 防止注入攻击

### 4. 错误处理

- 不在错误信息中暴露敏感信息
- 记录安全相关事件
- 实施适当的重试机制

## 📞 支持和反馈

### 技术支持

- **文档中心**: https://docs.nexus.io
- **API 状态页**: https://status.nexus.io
- **技术支持**: support@nexus.io
- **社区论坛**: https://community.nexus.io

### 问题反馈

- **Bug 报告**: [GitHub Issues](https://github.com/your-org/nexus/issues)
- **功能请求**: [GitHub Discussions](https://github.com/your-org/nexus/discussions)
- **安全问题**: security@nexus.io

### 更新通知

- **API 变更通知**: 订阅 api-updates@nexus.io
- **版本发布**: 关注 [GitHub Releases](https://github.com/your-org/nexus/releases)
- **维护通知**: 查看 [状态页面](https://status.nexus.io)

## 📋 版本历史

### v1.0.0 (当前版本)
- 初始 API 版本发布
- 支持集群管理、任务调度、监控告警
- 完整的认证授权体系
- 资源管理和成本控制

### 即将发布

### v1.1.0 (计划中)
- 增强的批量操作支持
- 更多监控指标和告警规则
- 改进的资源调度算法
- 新增数据管道管理 API

### v2.0.0 (规划中)
- GraphQL API 支持
- 实时事件流 API
- 增强的多租户支持
- 机器学习工作流 API

---

**注意**: 
1. API 文档会随着版本更新持续维护
2. 重大变更会提前通知并提供迁移指南
3. 建议在生产环境使用前先在测试环境验证
4. 遇到问题请及时联系技术支持团队
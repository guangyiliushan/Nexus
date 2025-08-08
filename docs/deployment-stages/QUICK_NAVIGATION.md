# Nexus平台部署快速导航

## 🚀 快速开始

### 新手用户
如果您是第一次部署Nexus平台，请按以下顺序阅读：

1. **[部署阶段总览](README.md)** - 了解整体部署流程
2. **[系统需求检查](01-environment-preparation/step-01-system-requirements.md)** - 确认硬件和软件要求
3. **[快速部署指南](../quick-start.md)** - 5分钟快速体验

### 有经验用户
如果您熟悉Kubernetes和大数据平台，可以直接跳转到相关章节：

- **Kubernetes专家** → [集群初始化](02-infrastructure-deployment/step-01-kubernetes-cluster-init.md)
- **存储专家** → [Ceph存储部署](02-infrastructure-deployment/step-04-storage-cluster-deployment.md)
- **容器专家** → [Harbor镜像仓库](03-core-services-deployment/step-01-container-registry.md)

## 📋 按功能导航

### 🔧 基础环境
| 功能 | 文档链接 | 预计时间 | 难度 |
|------|----------|----------|------|
| 系统需求检查 | [step-01](01-environment-preparation/step-01-system-requirements.md) | 30分钟 | ⭐ |
| 操作系统配置 | [step-02](01-environment-preparation/step-02-os-configuration.md) | 60分钟 | ⭐⭐ |
| Docker安装 | [step-03](01-environment-preparation/step-03-docker-installation.md) | 45分钟 | ⭐⭐ |
| K8s工具安装 | [step-04](01-environment-preparation/step-04-kubernetes-tools.md) | 30分钟 | ⭐⭐ |
| 网络存储准备 | [step-05](01-environment-preparation/step-05-network-storage-preparation.md) | 90分钟 | ⭐⭐⭐ |

### 🏗️ 基础设施
| 功能 | 文档链接 | 预计时间 | 难度 |
|------|----------|----------|------|
| K8s集群初始化 | [step-01](02-infrastructure-deployment/step-01-kubernetes-cluster-init.md) | 60分钟 | ⭐⭐⭐ |
| 添加主节点 | [step-02](02-infrastructure-deployment/step-02-add-master-nodes.md) | 45分钟 | ⭐⭐⭐ |
| 添加工作节点 | [step-03](02-infrastructure-deployment/step-03-add-worker-nodes.md) | 30分钟 | ⭐⭐ |
| Ceph存储集群 | [step-04](02-infrastructure-deployment/step-04-storage-cluster-deployment.md) | 120分钟 | ⭐⭐⭐⭐ |

### 🚀 核心服务
| 功能 | 文档链接 | 预计时间 | 难度 |
|------|----------|----------|------|
| Harbor镜像仓库 | [step-01](03-core-services-deployment/step-01-container-registry.md) | 60分钟 | ⭐⭐⭐ |
| Prometheus监控 | [step-02](03-core-services-deployment/step-02-monitoring-system.md) | 90分钟 | ⭐⭐⭐ |
| ELK日志系统 | [step-03](03-core-services-deployment/step-03-logging-system.md) | 75分钟 | ⭐⭐⭐ |
| Istio网关 | [step-04](03-core-services-deployment/step-04-api-gateway.md) | 60分钟 | ⭐⭐⭐⭐ |

## 🎯 按场景导航

### 🏢 生产环境部署
```
阶段1 → 阶段2 → 阶段3 → 阶段4 → 阶段5 → 阶段6
完整部署流程，适合生产环境
```

### 🧪 测试环境部署
```
阶段1(简化) → 阶段2(单节点) → 阶段3(基础服务)
快速搭建测试环境
```

### 🔧 开发环境部署
```
阶段1(最小化) → 阶段2(本地集群) → 阶段3(开发工具)
适合开发和调试
```

## 🚨 故障排查导航

### 常见问题快速定位
| 问题类型 | 检查步骤 | 相关文档 |
|----------|----------|----------|
| 节点无法加入集群 | 网络连通性、防火墙、时间同步 | [K8s集群初始化](02-infrastructure-deployment/step-01-kubernetes-cluster-init.md#故障排查) |
| Pod无法启动 | 镜像拉取、资源限制、存储挂载 | [工作节点](02-infrastructure-deployment/step-03-add-worker-nodes.md#故障排查) |
| 存储访问失败 | Ceph集群状态、PV/PVC配置 | [存储集群](02-infrastructure-deployment/step-04-storage-cluster-deployment.md#故障排查) |
| 镜像推送失败 | Harbor配置、证书、网络 | [镜像仓库](03-core-services-deployment/step-01-container-registry.md#故障排查) |

### 紧急恢复流程
1. **[集群故障恢复](../troubleshooting.md#集群故障恢复)**
2. **[数据备份恢复](../troubleshooting.md#数据备份恢复)**
3. **[服务重启流程](../troubleshooting.md#服务重启流程)**

## 📊 部署进度跟踪

### 检查清单模板
```bash
# 复制到本地使用
cp docs/deployment-stages/CHECKLIST.md /tmp/my-deployment-checklist.md
```

### 阶段完成标记
- [ ] 阶段1：环境准备完成
- [ ] 阶段2：基础设施部署完成
- [ ] 阶段3：核心服务部署完成
- [ ] 阶段4：配置和初始化完成
- [ ] 阶段5：验证和测试完成
- [ ] 阶段6：生产环境优化完成

## 🔍 搜索和查找

### 按关键词搜索
| 关键词 | 相关文档 |
|--------|----------|
| Docker | [Docker安装](01-environment-preparation/step-03-docker-installation.md) |
| Kubernetes/K8s | [K8s工具](01-environment-preparation/step-04-kubernetes-tools.md), [集群初始化](02-infrastructure-deployment/step-01-kubernetes-cluster-init.md) |
| Ceph | [存储集群](02-infrastructure-deployment/step-04-storage-cluster-deployment.md) |
| Harbor | [镜像仓库](03-core-services-deployment/step-01-container-registry.md) |
| 监控 | [监控系统](03-core-services-deployment/step-02-monitoring-system.md) |
| 日志 | [日志系统](03-core-services-deployment/step-03-logging-system.md) |
| 网关 | [API网关](03-core-services-deployment/step-04-api-gateway.md) |

### 按组件搜索
| 组件 | 部署文档 | 配置文档 | 故障排查 |
|------|----------|----------|----------|
| etcd | [集群初始化](02-infrastructure-deployment/step-01-kubernetes-cluster-init.md) | [主节点配置](02-infrastructure-deployment/step-02-add-master-nodes.md) | [故障排查](../troubleshooting.md) |
| kubelet | [K8s工具](01-environment-preparation/step-04-kubernetes-tools.md) | [工作节点](02-infrastructure-deployment/step-03-add-worker-nodes.md) | [故障排查](../troubleshooting.md) |
| containerd | [Docker安装](01-environment-preparation/step-03-docker-installation.md) | [容器运行时](01-environment-preparation/step-03-docker-installation.md) | [故障排查](../troubleshooting.md) |

## 📚 相关文档链接

### 核心文档
- **[项目总览](../README.md)** - Nexus平台介绍
- **[架构设计](../architecture.md)** - 系统架构详解
- **[快速开始](../quick-start.md)** - 5分钟快速体验
- **[运维指南](../operations.md)** - 生产环境运维
- **[开发指南](../development.md)** - 开发者指南
- **[故障排查](../troubleshooting.md)** - 问题诊断和解决

### API文档
- **[API总览](../api/README.md)** - API接口导航
- **[认证授权](../api/auth.md)** - 用户认证和权限管理
- **[集群管理](../api/clusters.md)** - 集群操作接口
- **[任务管理](../api/jobs.md)** - 作业调度接口
- **[监控接口](../api/monitoring.md)** - 监控数据接口
- **[资源管理](../api/resources.md)** - 资源分配接口

## 💡 最佳实践

### 部署建议
1. **分阶段部署**：不要跳过任何阶段，确保每个阶段完成后再进行下一阶段
2. **备份配置**：重要配置文件及时备份，便于回滚
3. **记录日志**：记录部署过程中的关键信息和遇到的问题
4. **测试验证**：每个步骤完成后进行功能验证

### 性能优化
1. **资源规划**：根据实际负载合理分配CPU、内存和存储资源
2. **网络优化**：配置高速网络，启用网络优化参数
3. **存储优化**：使用SSD存储，配置合适的副本数
4. **监控告警**：及时发现和处理性能瓶颈

### 安全加固
1. **网络隔离**：配置防火墙和网络策略
2. **权限控制**：实施最小权限原则
3. **证书管理**：使用有效的SSL/TLS证书
4. **定期更新**：及时更新系统和组件版本

## 📞 获取帮助

### 技术支持
- **邮箱**：support@nexus.local
- **文档反馈**：docs@nexus.local
- **紧急联系**：emergency@nexus.local

### 社区资源
- **GitHub仓库**：https://github.com/nexus-platform
- **技术论坛**：https://forum.nexus.local
- **知识库**：https://kb.nexus.local

---

**提示**：建议将此导航文档加入书签，便于快速查找相关信息。
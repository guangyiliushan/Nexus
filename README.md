# Nexus - 全托管大数据操作系统平台

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8.svg)](https://golang.org/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.25+-326ce5.svg)](https://kubernetes.io/)

Nexus 是一个企业级全托管大数据操作系统平台，提供 Hadoop/Ceph 集群的一键式部署、弹性资源调度、多计算模型支持和统一管理控制台。

## 🚀 核心特性

- **海量数据存储**: 支持海量数据存储及高并发访问
- **高性能计算**: 采用 Spark/Flink 等主流分布式计算引擎
- **多计算模型**: 集成批处理、流处理、交互式查询等多种计算模式
- **弹性调度**: 基于 DRF 算法的智能资源调度，根据负载动态调整
- **微服务架构**: 基于 Kubernetes 的容器编排和微服务设计
- **组件化**: 支持任意组件替换,可根据业务需求动态调整组件,支持组件热升级
- **一键式部署**: 支持 Hadoop/Ceph 集群的自动化部署与运维
- **动态扩容**: 不停机增加或减少节点,实时扩容缩容调整集群规模
- **高可用**: 集群高可用、数据备份和恢复、容灾备份
- **智能运维**: 节点监控、网络配置和故障自动恢复
- **统一管控**: 集群状态可视化、任务管理和告警系统
- **企业级安全**: 支持 RBAC 的权限管理系统,支持数据加密传输,支持网络隔离

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Nexus 管理控制台                          │
├─────────────────────────────────────────────────────────────┤
│  任务管理  │  集群监控  │  资源调度  │  告警系统  │  用户管理   │
├─────────────────────────────────────────────────────────────┤
│                      API 网关层                             │
├─────────────────────────────────────────────────────────────┤
│  调度服务  │  监控服务  │  部署服务  │  配置服务  │  认证服务   │
├─────────────────────────────────────────────────────────────┤
│                   Kubernetes 编排层                         │
├─────────────────────────────────────────────────────────────┤
│    Hadoop 集群    │    Ceph 集群    │    计算引擎集群        │
└─────────────────────────────────────────────────────────────┘
```

## 📋 快速开始

### 环境要求

- Kubernetes 1.25+
- Go 1.21+
- Docker 20.10+
- Helm 3.8+

### 安装部署

```bash
# 1. 克隆项目
git clone https://github.com/your-org/nexus.git
cd nexus

# 2. 安装依赖
make install-deps

# 3. 部署平台
make deploy

# 4. 访问控制台
kubectl port-forward svc/nexus-console 8080:80
```

访问 http://localhost:8080 进入管理控制台。

## 📚 文档导航

- [快速部署指南](docs/quick-start.md) - 5分钟快速体验
- [架构设计文档](docs/architecture.md) - 系统架构详解
- [API 参考文档](docs/api-reference.md) - 完整 API 说明
- [运维指南](docs/operations.md) - 生产环境运维
- [开发指南](docs/development.md) - 二次开发说明
- [故障排查](docs/troubleshooting.md) - 常见问题解决

## 🔧 核心组件

| 组件 | 描述 | 状态 |
|------|------|------|
| nexus-scheduler | DRF 资源调度器 | ❌ |
| nexus-monitor | Prometheus 监控体系 | ❌ |
| nexus-deployer | 集群部署服务 | ❌ |
| nexus-console | Web 管理控制台 | ❌ |
| nexus-gateway | API 网关 | ❌ |

## 🤝 贡献指南

我们欢迎社区贡献！请查看 [贡献指南](CONTRIBUTING.md) 了解如何参与项目开发。

## 📄 许可证

本项目采用 GNU General Public License v3.0 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。


## 🆘 支持

- 📖 [文档中心](docs/)
- 🐛 [问题反馈](https://github.com/your-org/nexus/issues)
- 💬 [讨论区](https://github.com/your-org/nexus/discussions)
- 📧 [邮件支持](mailto:support@nexus.io)
# Nexus 快速部署指南

本指南将帮助您在 5 分钟内快速部署和体验 Nexus 大数据操作系统平台。

## 🎯 部署目标

完成本指南后，您将拥有：
- 一个运行中的 Nexus 平台实例
- 基础的 Hadoop 集群
- 可访问的 Web 管理控制台
- 示例数据处理任务

## 📋 前置条件

### 系统要求
- **操作系统**: Linux/macOS/Windows (推荐 Ubuntu 25.04+)
- **内存**: 最少 8GB，推荐 16GB+
- **CPU**: 最少 4 核，推荐 8 核+
- **存储**: 最少 50GB 可用空间

### 软件依赖
```bash
# 检查 Docker 版本
docker --version  # 需要 20.10+

# 检查 Kubernetes 版本
kubectl version --client  # 需要 1.25+

# 检查 Helm 版本
helm version  # 需要 3.8+
```

## 🚀 一键部署

### 步骤 1: 获取部署脚本

```bash
# 下载快速部署脚本
curl -fsSL https://raw.githubusercontent.com/your-org/nexus/main/scripts/quick-install.sh -o quick-install.sh
chmod +x quick-install.sh
```

### 步骤 2: 执行部署

```bash
# 执行一键部署
./quick-install.sh

# 或者使用自定义配置
./quick-install.sh --config custom-config.yaml
```

部署过程大约需要 3-5 分钟，脚本会自动：
1. 检查环境依赖
2. 创建 Kubernetes 命名空间
3. 部署 Nexus 核心组件
4. 初始化 Hadoop 集群
5. 配置监控和告警

### 步骤 3: 验证部署

```bash
# 检查所有 Pod 状态
kubectl get pods -n nexus-system

# 预期输出：
# NAME                              READY   STATUS    RESTARTS   AGE
# nexus-scheduler-xxx               1/1     Running   0          2m
# nexus-monitor-xxx                 1/1     Running   0          2m
# nexus-console-xxx                 1/1     Running   0          2m
# nexus-gateway-xxx                 1/1     Running   0          2m
# hadoop-namenode-xxx               1/1     Running   0          2m
# hadoop-datanode-xxx               3/3     Running   0          2m
```

## 🌐 访问控制台

### 本地访问
```bash
# 端口转发到本地
kubectl port-forward -n nexus-system svc/nexus-console 8080:80

# 在浏览器中访问
open http://localhost:8080
```

### 获取访问凭据
```bash
# 获取默认管理员密码
kubectl get secret -n nexus-system nexus-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

默认登录信息：
- **用户名**: admin
- **密码**: 通过上述命令获取

## 🎮 快速体验

### 1. 集群状态检查

登录控制台后，您可以看到：
- **集群概览**: 节点数量、资源使用情况
- **服务状态**: 各组件运行状态
- **实时监控**: CPU、内存、存储使用率

### 2. 提交示例任务

```bash
# 提交 WordCount 示例任务
curl -X POST http://localhost:8080/api/v1/jobs \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "name": "wordcount-demo",
    "type": "mapreduce",
    "image": "nexus/hadoop-examples:latest",
    "command": ["hadoop", "jar", "/opt/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples.jar", "wordcount", "/input", "/output"],
    "resources": {
      "cpu": "1000m",
      "memory": "2Gi"
    }
  }'
```

### 3. 查看任务执行

在控制台的"任务管理"页面可以看到：
- 任务执行状态
- 资源使用情况
- 执行日志
- 结果输出

## 🔧 自定义配置

### 配置文件示例

创建 `custom-config.yaml`:

```yaml
# Nexus 平台配置
nexus:
  # 集群规模配置
  cluster:
    hadoop:
      namenode:
        replicas: 1
        resources:
          cpu: "2000m"
          memory: "4Gi"
      datanode:
        replicas: 3
        resources:
          cpu: "1000m"
          memory: "2Gi"
    
    # 存储配置
    storage:
      class: "fast-ssd"
      size: "100Gi"
  
  # 监控配置
  monitoring:
    retention: "30d"
    scrapeInterval: "15s"
  
  # 安全配置
  security:
    rbac:
      enabled: true
    tls:
      enabled: true
```

### 使用自定义配置部署

```bash
./quick-install.sh --config custom-config.yaml
```

## 🔍 验证功能

### 1. 资源调度验证

```bash
# 提交多个任务测试调度
for i in {1..5}; do
  curl -X POST http://localhost:8080/api/v1/jobs \
    -H "Content-Type: application/json" \
    -d "{\"name\": \"test-job-$i\", \"type\": \"spark\", \"resources\": {\"cpu\": \"500m\", \"memory\": \"1Gi\"}}"
done

# 观察调度情况
kubectl get pods -n nexus-system -w
```

### 2. 监控系统验证

```bash
# 访问 Prometheus
kubectl port-forward -n nexus-system svc/prometheus 9090:9090

# 访问 Grafana
kubectl port-forward -n nexus-system svc/grafana 3000:3000
```

### 3. 存储系统验证

```bash
# 检查 HDFS 状态
kubectl exec -n nexus-system hadoop-namenode-0 -- hdfs dfsadmin -report

# 检查 Ceph 状态
kubectl exec -n nexus-system ceph-mon-0 -- ceph status
```

## 🚨 故障排查

### 常见问题

1. **Pod 启动失败**
   ```bash
   # 查看 Pod 详细信息
   kubectl describe pod -n nexus-system POD_NAME
   
   # 查看日志
   kubectl logs -n nexus-system POD_NAME
   ```

2. **服务无法访问**
   ```bash
   # 检查服务状态
   kubectl get svc -n nexus-system
   
   # 检查端点
   kubectl get endpoints -n nexus-system
   ```

3. **资源不足**
   ```bash
   # 检查节点资源
   kubectl top nodes
   
   # 检查 Pod 资源使用
   kubectl top pods -n nexus-system
   ```

### 获取帮助

如果遇到问题，可以：
1. 查看 [故障排查文档](troubleshooting.md)
2. 在 [GitHub Issues](https://github.com/your-org/nexus/issues) 提交问题
3. 加入 [社区讨论](https://github.com/your-org/nexus/discussions)

## 🧹 清理环境

如需卸载 Nexus 平台：

```bash
# 卸载所有组件
./quick-install.sh --uninstall

# 或手动清理
kubectl delete namespace nexus-system
helm uninstall nexus -n nexus-system
```

## 📚 下一步

完成快速部署后，建议您：

1. 阅读 [架构设计文档](architecture.md) 了解系统原理
2. 查看 [API 参考文档](api-reference.md) 学习接口使用
3. 参考 [运维指南](operations.md) 进行生产环境配置
4. 探索 [开发指南](development.md) 进行功能扩展

恭喜！您已经成功部署了 Nexus 大数据操作系统平台。🎉
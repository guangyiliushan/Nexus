# Nexus 开发指南

本文档为 Nexus 大数据操作系统平台的开发者提供详细的开发指导，包括环境搭建、代码结构、开发规范和贡献流程。

## 🛠️ 开发环境搭建

### 前置要求

- **Go**: 1.21+
- **Node.js**: 18+
- **Docker**: 20.10+
- **Kubernetes**: 1.25+ (推荐使用 kind 或 minikube)
- **Git**: 2.30+

### 本地开发环境

#### 1. 克隆项目

```bash
git clone https://github.com/your-org/nexus.git
cd nexus
```

#### 2. 安装开发依赖

```bash
# 安装 Go 依赖
make deps

# 安装前端依赖
cd web && npm install && cd ..

# 安装开发工具
make install-tools
```

#### 3. 启动本地 Kubernetes 集群

```bash
# 使用 kind 创建本地集群
kind create cluster --config=hack/kind-config.yaml

# 或使用 minikube
minikube start --cpus=4 --memory=8192 --disk-size=50g
```

#### 4. 部署开发环境

```bash
# 部署依赖服务 (PostgreSQL, Redis, etc.)
make deploy-deps

# 构建并部署 Nexus 组件
make build-dev
make deploy-dev
```

#### 5. 验证环境

```bash
# 检查所有服务状态
kubectl get pods -n nexus-dev

# 端口转发访问服务
kubectl port-forward -n nexus-dev svc/nexus-console 8080:80
```

## 📁 项目结构

```
nexus/
├── cmd/                    # 主程序入口
│   ├── scheduler/         # 调度器服务
│   ├── monitor/           # 监控服务
│   ├── console/           # 控制台服务
│   └── gateway/           # API 网关
├── pkg/                   # 核心包
│   ├── api/              # API 定义
│   ├── scheduler/        # 调度器逻辑
│   ├── monitor/          # 监控逻辑
│   ├── storage/          # 存储接口
│   ├── auth/             # 认证授权
│   └── utils/            # 工具函数
├── internal/              # 内部包
│   ├── config/           # 配置管理
│   ├── database/         # 数据库操作
│   ├── cache/            # 缓存操作
│   └── metrics/          # 指标收集
├── web/                   # 前端代码
│   ├── src/              # 源码
│   ├── public/           # 静态资源
│   └── package.json      # 依赖配置
├── deployments/           # 部署配置
│   ├── kubernetes/       # K8s 配置
│   ├── helm/             # Helm Charts
│   └── docker/           # Docker 配置
├── scripts/               # 脚本文件
├── docs/                  # 文档
├── test/                  # 测试文件
├── hack/                  # 开发工具
├── Makefile              # 构建脚本
├── go.mod                # Go 模块
└── README.md             # 项目说明
```

## 🏗️ 核心架构

### 调度器架构

```go
// pkg/scheduler/scheduler.go
package scheduler

import (
    "context"
    "time"
    
    "github.com/your-org/nexus/pkg/api/v1"
    "github.com/your-org/nexus/pkg/storage"
)

// Scheduler 调度器接口
type Scheduler interface {
    // 启动调度器
    Start(ctx context.Context) error
    
    // 停止调度器
    Stop() error
    
    // 提交任务
    SubmitJob(ctx context.Context, job *v1.Job) (*v1.JobStatus, error)
    
    // 取消任务
    CancelJob(ctx context.Context, jobID string) error
    
    // 获取任务状态
    GetJobStatus(ctx context.Context, jobID string) (*v1.JobStatus, error)
}

// DRFScheduler DRF 调度器实现
type DRFScheduler struct {
    config     *Config
    storage    storage.Interface
    queue      JobQueue
    allocator  ResourceAllocator
    metrics    MetricsCollector
}

// NewDRFScheduler 创建 DRF 调度器
func NewDRFScheduler(config *Config, storage storage.Interface) *DRFScheduler {
    return &DRFScheduler{
        config:    config,
        storage:   storage,
        queue:     NewPriorityQueue(),
        allocator: NewDRFAllocator(),
        metrics:   NewMetricsCollector(),
    }
}

// Start 启动调度器
func (s *DRFScheduler) Start(ctx context.Context) error {
    // 启动调度循环
    go s.scheduleLoop(ctx)
    
    // 启动资源监控
    go s.monitorResources(ctx)
    
    // 启动指标收集
    go s.collectMetrics(ctx)
    
    return nil
}

// scheduleLoop 调度循环
func (s *DRFScheduler) scheduleLoop(ctx context.Context) {
    ticker := time.NewTicker(s.config.ScheduleInterval)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            s.schedule(ctx)
        }
    }
}

// schedule 执行调度
func (s *DRFScheduler) schedule(ctx context.Context) {
    // 获取待调度任务
    jobs := s.queue.GetPendingJobs()
    
    // 获取可用资源
    resources := s.getAllocatableResources()
    
    // 执行 DRF 算法
    allocations := s.allocator.Allocate(jobs, resources)
    
    // 提交任务到 Kubernetes
    for _, allocation := range allocations {
        if err := s.submitToKubernetes(ctx, allocation); err != nil {
            log.Errorf("Failed to submit job %s: %v", allocation.JobID, err)
        }
    }
}
```

### DRF 算法实现

```go
// pkg/scheduler/drf.go
package scheduler

import (
    "sort"
    "math"
)

// DRFAllocator DRF 资源分配器
type DRFAllocator struct {
    totalResources ResourceVector
}

// ResourceVector 资源向量
type ResourceVector struct {
    CPU    float64
    Memory float64
    GPU    float64
}

// UserShare 用户资源份额
type UserShare struct {
    UserID          string
    AllocatedCPU    float64
    AllocatedMemory float64
    AllocatedGPU    float64
    DominantShare   float64
    DominantResource string
}

// Allocate 执行 DRF 分配算法
func (d *DRFAllocator) Allocate(jobs []*Job, resources ResourceVector) []*Allocation {
    // 1. 计算每个用户的当前资源份额
    userShares := d.calculateUserShares(jobs)
    
    // 2. 按主导资源份额排序
    sort.Slice(userShares, func(i, j int) bool {
        return userShares[i].DominantShare < userShares[j].DominantShare
    })
    
    // 3. 为用户分配资源
    allocations := make([]*Allocation, 0)
    availableResources := resources
    
    for _, user := range userShares {
        userJobs := d.getJobsByUser(jobs, user.UserID)
        for _, job := range userJobs {
            if d.canAllocate(job.Resources, availableResources) {
                allocation := &Allocation{
                    JobID:     job.ID,
                    UserID:    job.UserID,
                    Resources: job.Resources,
                    NodeID:    d.selectBestNode(job.Resources),
                }
                allocations = append(allocations, allocation)
                
                // 更新可用资源
                availableResources.CPU -= job.Resources.CPU
                availableResources.Memory -= job.Resources.Memory
                availableResources.GPU -= job.Resources.GPU
            }
        }
    }
    
    return allocations
}

// calculateUserShares 计算用户资源份额
func (d *DRFAllocator) calculateUserShares(jobs []*Job) []*UserShare {
    userResources := make(map[string]*UserShare)
    
    for _, job := range jobs {
        if job.Status != JobStatusRunning {
            continue
        }
        
        if _, exists := userResources[job.UserID]; !exists {
            userResources[job.UserID] = &UserShare{
                UserID: job.UserID,
            }
        }
        
        user := userResources[job.UserID]
        user.AllocatedCPU += job.Resources.CPU
        user.AllocatedMemory += job.Resources.Memory
        user.AllocatedGPU += job.Resources.GPU
    }
    
    // 计算主导资源
    for _, user := range userResources {
        cpuShare := user.AllocatedCPU / d.totalResources.CPU
        memoryShare := user.AllocatedMemory / d.totalResources.Memory
        gpuShare := user.AllocatedGPU / d.totalResources.GPU
        
        if cpuShare >= memoryShare && cpuShare >= gpuShare {
            user.DominantShare = cpuShare
            user.DominantResource = "cpu"
        } else if memoryShare >= gpuShare {
            user.DominantShare = memoryShare
            user.DominantResource = "memory"
        } else {
            user.DominantShare = gpuShare
            user.DominantResource = "gpu"
        }
    }
    
    result := make([]*UserShare, 0, len(userResources))
    for _, user := range userResources {
        result = append(result, user)
    }
    
    return result
}
```

### 监控系统架构

```go
// pkg/monitor/monitor.go
package monitor

import (
    "context"
    "time"
    
    "github.com/prometheus/client_golang/api"
    "github.com/prometheus/client_golang/api/prometheus/v1"
)

// Monitor 监控接口
type Monitor interface {
    // 启动监控
    Start(ctx context.Context) error
    
    // 停止监控
    Stop() error
    
    // 收集指标
    CollectMetrics(ctx context.Context) error
    
    // 获取集群指标
    GetClusterMetrics(ctx context.Context, clusterID string) (*ClusterMetrics, error)
    
    // 获取任务指标
    GetJobMetrics(ctx context.Context, jobID string) (*JobMetrics, error)
}

// PrometheusMonitor Prometheus 监控实现
type PrometheusMonitor struct {
    config     *Config
    client     v1.API
    collectors []MetricsCollector
}

// NewPrometheusMonitor 创建 Prometheus 监控器
func NewPrometheusMonitor(config *Config) (*PrometheusMonitor, error) {
    client, err := api.NewClient(api.Config{
        Address: config.PrometheusURL,
    })
    if err != nil {
        return nil, err
    }
    
    return &PrometheusMonitor{
        config: config,
        client: v1.NewAPI(client),
        collectors: []MetricsCollector{
            NewClusterMetricsCollector(),
            NewJobMetricsCollector(),
            NewResourceMetricsCollector(),
        },
    }, nil
}

// Start 启动监控
func (m *PrometheusMonitor) Start(ctx context.Context) error {
    // 启动指标收集器
    for _, collector := range m.collectors {
        go collector.Start(ctx)
    }
    
    // 启动告警检查
    go m.checkAlerts(ctx)
    
    return nil
}

// CollectMetrics 收集指标
func (m *PrometheusMonitor) CollectMetrics(ctx context.Context) error {
    for _, collector := range m.collectors {
        if err := collector.Collect(ctx); err != nil {
            log.Errorf("Failed to collect metrics: %v", err)
        }
    }
    return nil
}
```

## 🔧 开发工具和脚本

### Makefile

```makefile
# Makefile

# 变量定义
GO_VERSION := 1.21
DOCKER_REGISTRY := nexus-registry.io
IMAGE_TAG := $(shell git rev-parse --short HEAD)
NAMESPACE := nexus-dev

# Go 相关
.PHONY: deps
deps:
	go mod download
	go mod tidy

.PHONY: build
build:
	CGO_ENABLED=0 GOOS=linux go build -o bin/scheduler ./cmd/scheduler
	CGO_ENABLED=0 GOOS=linux go build -o bin/monitor ./cmd/monitor
	CGO_ENABLED=0 GOOS=linux go build -o bin/console ./cmd/console
	CGO_ENABLED=0 GOOS=linux go build -o bin/gateway ./cmd/gateway

.PHONY: test
test:
	go test -v -race -coverprofile=coverage.out ./...

.PHONY: lint
lint:
	golangci-lint run

# Docker 相关
.PHONY: docker-build
docker-build:
	docker build -t $(DOCKER_REGISTRY)/nexus-scheduler:$(IMAGE_TAG) -f deployments/docker/scheduler/Dockerfile .
	docker build -t $(DOCKER_REGISTRY)/nexus-monitor:$(IMAGE_TAG) -f deployments/docker/monitor/Dockerfile .
	docker build -t $(DOCKER_REGISTRY)/nexus-console:$(IMAGE_TAG) -f deployments/docker/console/Dockerfile .
	docker build -t $(DOCKER_REGISTRY)/nexus-gateway:$(IMAGE_TAG) -f deployments/docker/gateway/Dockerfile .

.PHONY: docker-push
docker-push:
	docker push $(DOCKER_REGISTRY)/nexus-scheduler:$(IMAGE_TAG)
	docker push $(DOCKER_REGISTRY)/nexus-monitor:$(IMAGE_TAG)
	docker push $(DOCKER_REGISTRY)/nexus-console:$(IMAGE_TAG)
	docker push $(DOCKER_REGISTRY)/nexus-gateway:$(IMAGE_TAG)

# Kubernetes 相关
.PHONY: deploy-deps
deploy-deps:
	kubectl create namespace $(NAMESPACE) --dry-run=client -o yaml | kubectl apply -f -
	helm install postgresql bitnami/postgresql --namespace $(NAMESPACE) --set auth.postgresPassword=nexus123
	helm install redis bitnami/redis --namespace $(NAMESPACE) --set auth.password=nexus123

.PHONY: deploy-dev
deploy-dev:
	helm upgrade --install nexus deployments/helm/nexus \
		--namespace $(NAMESPACE) \
		--set image.tag=$(IMAGE_TAG) \
		--set environment=development

.PHONY: undeploy-dev
undeploy-dev:
	helm uninstall nexus --namespace $(NAMESPACE)
	kubectl delete namespace $(NAMESPACE)

# 开发工具
.PHONY: install-tools
install-tools:
	go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
	go install github.com/swaggo/swag/cmd/swag@latest
	go install github.com/golang/mock/mockgen@latest

.PHONY: generate
generate:
	go generate ./...
	swag init -g cmd/gateway/main.go -o api/swagger

.PHONY: mock
mock:
	mockgen -source=pkg/scheduler/scheduler.go -destination=test/mocks/scheduler_mock.go
	mockgen -source=pkg/monitor/monitor.go -destination=test/mocks/monitor_mock.go

# 前端相关
.PHONY: web-deps
web-deps:
	cd web && npm install

.PHONY: web-build
web-build:
	cd web && npm run build

.PHONY: web-dev
web-dev:
	cd web && npm run dev

# 清理
.PHONY: clean
clean:
	rm -rf bin/
	rm -rf web/dist/
	docker system prune -f
```

### 开发脚本

```bash
#!/bin/bash
# scripts/dev-setup.sh

set -e

echo "设置 Nexus 开发环境..."

# 检查依赖
check_dependencies() {
    echo "检查依赖..."
    
    if ! command -v go &> /dev/null; then
        echo "错误: Go 未安装"
        exit 1
    fi
    
    if ! command -v docker &> /dev/null; then
        echo "错误: Docker 未安装"
        exit 1
    fi
    
    if ! command -v kubectl &> /dev/null; then
        echo "错误: kubectl 未安装"
        exit 1
    fi
    
    if ! command -v helm &> /dev/null; then
        echo "错误: Helm 未安装"
        exit 1
    fi
    
    echo "依赖检查通过"
}

# 创建本地集群
setup_cluster() {
    echo "创建本地 Kubernetes 集群..."
    
    if ! kind get clusters | grep -q nexus-dev; then
        kind create cluster --name nexus-dev --config hack/kind-config.yaml
    else
        echo "集群 nexus-dev 已存在"
    fi
    
    kubectl cluster-info --context kind-nexus-dev
}

# 安装依赖
install_dependencies() {
    echo "安装项目依赖..."
    
    # Go 依赖
    go mod download
    
    # 前端依赖
    cd web && npm install && cd ..
    
    # 开发工具
    make install-tools
}

# 部署开发环境
deploy_dev_env() {
    echo "部署开发环境..."
    
    # 切换到开发集群
    kubectl config use-context kind-nexus-dev
    
    # 部署依赖服务
    make deploy-deps
    
    # 等待服务就绪
    kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=postgresql -n nexus-dev --timeout=300s
    kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=redis -n nexus-dev --timeout=300s
    
    # 构建并部署 Nexus
    make build
    make docker-build
    make deploy-dev
    
    echo "等待 Nexus 服务启动..."
    kubectl wait --for=condition=available deployment -l app=nexus -n nexus-dev --timeout=300s
}

# 验证环境
verify_environment() {
    echo "验证开发环境..."
    
    # 检查服务状态
    kubectl get pods -n nexus-dev
    
    # 端口转发
    echo "设置端口转发..."
    kubectl port-forward -n nexus-dev svc/nexus-console 8080:80 &
    kubectl port-forward -n nexus-dev svc/nexus-gateway 8081:80 &
    
    sleep 5
    
    # 健康检查
    if curl -f http://localhost:8081/health > /dev/null 2>&1; then
        echo "✅ Nexus API 网关运行正常"
    else
        echo "❌ Nexus API 网关无法访问"
    fi
    
    if curl -f http://localhost:8080 > /dev/null 2>&1; then
        echo "✅ Nexus 控制台运行正常"
    else
        echo "❌ Nexus 控制台无法访问"
    fi
}

# 主函数
main() {
    check_dependencies
    setup_cluster
    install_dependencies
    deploy_dev_env
    verify_environment
    
    echo "🎉 开发环境设置完成!"
    echo "访问地址:"
    echo "  - 控制台: http://localhost:8080"
    echo "  - API 网关: http://localhost:8081"
    echo ""
    echo "开发命令:"
    echo "  - 运行测试: make test"
    echo "  - 代码检查: make lint"
    echo "  - 重新部署: make deploy-dev"
}

main "$@"
```

## 🧪 测试指南

### 单元测试

```go
// pkg/scheduler/scheduler_test.go
package scheduler

import (
    "context"
    "testing"
    "time"
    
    "github.com/golang/mock/gomock"
    "github.com/stretchr/testify/assert"
    
    "github.com/your-org/nexus/pkg/api/v1"
    "github.com/your-org/nexus/test/mocks"
)

func TestDRFScheduler_SubmitJob(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()
    
    mockStorage := mocks.NewMockInterface(ctrl)
    
    scheduler := NewDRFScheduler(&Config{
        ScheduleInterval: time.Second,
    }, mockStorage)
    
    job := &v1.Job{
        ID:     "test-job-1",
        Name:   "测试任务",
        UserID: "user-1",
        Resources: v1.ResourceRequirements{
            CPU:    "1000m",
            Memory: "2Gi",
        },
    }
    
    mockStorage.EXPECT().
        CreateJob(gomock.Any(), job).
        Return(nil)
    
    status, err := scheduler.SubmitJob(context.Background(), job)
    
    assert.NoError(t, err)
    assert.Equal(t, v1.JobStatusPending, status.Status)
}

func TestDRFAllocator_Allocate(t *testing.T) {
    allocator := &DRFAllocator{
        totalResources: ResourceVector{
            CPU:    100.0,
            Memory: 200.0,
            GPU:    10.0,
        },
    }
    
    jobs := []*Job{
        {
            ID:     "job-1",
            UserID: "user-1",
            Resources: ResourceVector{CPU: 10, Memory: 20, GPU: 1},
            Status: JobStatusPending,
        },
        {
            ID:     "job-2",
            UserID: "user-2",
            Resources: ResourceVector{CPU: 20, Memory: 40, GPU: 2},
            Status: JobStatusPending,
        },
    }
    
    availableResources := ResourceVector{
        CPU:    50.0,
        Memory: 100.0,
        GPU:    5.0,
    }
    
    allocations := allocator.Allocate(jobs, availableResources)
    
    assert.Len(t, allocations, 2)
    assert.Equal(t, "job-1", allocations[0].JobID)
    assert.Equal(t, "job-2", allocations[1].JobID)
}
```

### 集成测试

```go
// test/integration/scheduler_test.go
package integration

import (
    "context"
    "testing"
    "time"
    
    "github.com/stretchr/testify/suite"
    "k8s.io/client-go/kubernetes"
    
    "github.com/your-org/nexus/pkg/scheduler"
    "github.com/your-org/nexus/test/testutil"
)

type SchedulerIntegrationTestSuite struct {
    suite.Suite
    scheduler scheduler.Scheduler
    k8sClient kubernetes.Interface
    cleanup   func()
}

func (s *SchedulerIntegrationTestSuite) SetupSuite() {
    // 设置测试环境
    config, cleanup := testutil.SetupTestEnvironment(s.T())
    s.cleanup = cleanup
    
    // 创建调度器
    s.scheduler = scheduler.NewDRFScheduler(config.Scheduler, config.Storage)
    s.k8sClient = config.KubernetesClient
    
    // 启动调度器
    ctx, cancel := context.WithCancel(context.Background())
    s.T().Cleanup(cancel)
    
    err := s.scheduler.Start(ctx)
    s.Require().NoError(err)
}

func (s *SchedulerIntegrationTestSuite) TearDownSuite() {
    if s.cleanup != nil {
        s.cleanup()
    }
}

func (s *SchedulerIntegrationTestSuite) TestJobLifecycle() {
    ctx := context.Background()
    
    // 提交任务
    job := &v1.Job{
        Name:   "集成测试任务",
        UserID: "test-user",
        Type:   "mapreduce",
        Image:  "nexus/test-job:latest",
        Resources: v1.ResourceRequirements{
            CPU:    "500m",
            Memory: "1Gi",
        },
    }
    
    status, err := s.scheduler.SubmitJob(ctx, job)
    s.Require().NoError(err)
    s.Equal(v1.JobStatusPending, status.Status)
    
    // 等待任务调度
    s.Eventually(func() bool {
        status, err := s.scheduler.GetJobStatus(ctx, status.JobID)
        s.Require().NoError(err)
        return status.Status == v1.JobStatusRunning
    }, 30*time.Second, time.Second)
    
    // 取消任务
    err = s.scheduler.CancelJob(ctx, status.JobID)
    s.Require().NoError(err)
    
    // 验证任务已取消
    s.Eventually(func() bool {
        status, err := s.scheduler.GetJobStatus(ctx, status.JobID)
        s.Require().NoError(err)
        return status.Status == v1.JobStatusCancelled
    }, 10*time.Second, time.Second)
}

func TestSchedulerIntegrationTestSuite(t *testing.T) {
    suite.Run(t, new(SchedulerIntegrationTestSuite))
}
```

### 性能测试

```go
// test/performance/scheduler_bench_test.go
package performance

import (
    "context"
    "testing"
    
    "github.com/your-org/nexus/pkg/api/v1"
    "github.com/your-org/nexus/pkg/scheduler"
    "github.com/your-org/nexus/test/testutil"
)

func BenchmarkScheduler_SubmitJob(b *testing.B) {
    config, cleanup := testutil.SetupBenchmarkEnvironment(b)
    defer cleanup()
    
    scheduler := scheduler.NewDRFScheduler(config.Scheduler, config.Storage)
    ctx := context.Background()
    
    b.ResetTimer()
    b.RunParallel(func(pb *testing.PB) {
        i := 0
        for pb.Next() {
            job := &v1.Job{
                Name:   fmt.Sprintf("bench-job-%d", i),
                UserID: "bench-user",
                Type:   "test",
                Resources: v1.ResourceRequirements{
                    CPU:    "100m",
                    Memory: "256Mi",
                },
            }
            
            _, err := scheduler.SubmitJob(ctx, job)
            if err != nil {
                b.Fatal(err)
            }
            i++
        }
    })
}

func BenchmarkDRFAllocator_Allocate(b *testing.B) {
    allocator := &scheduler.DRFAllocator{
        TotalResources: scheduler.ResourceVector{
            CPU:    1000.0,
            Memory: 2000.0,
            GPU:    100.0,
        },
    }
    
    // 生成测试任务
    jobs := make([]*scheduler.Job, 1000)
    for i := 0; i < 1000; i++ {
        jobs[i] = &scheduler.Job{
            ID:     fmt.Sprintf("job-%d", i),
            UserID: fmt.Sprintf("user-%d", i%10),
            Resources: scheduler.ResourceVector{
                CPU:    float64(1 + i%10),
                Memory: float64(2 + i%20),
                GPU:    float64(i % 5),
            },
            Status: scheduler.JobStatusPending,
        }
    }
    
    availableResources := scheduler.ResourceVector{
        CPU:    500.0,
        Memory: 1000.0,
        GPU:    50.0,
    }
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        allocator.Allocate(jobs, availableResources)
    }
}
```

## 📝 代码规范

### Go 代码规范

#### 1. 命名规范

```go
// ✅ 好的命名
type JobScheduler interface {
    SubmitJob(ctx context.Context, job *Job) error
    CancelJob(ctx context.Context, jobID string) error
}

type HTTPServer struct {
    port   int
    router *gin.Engine
}

func NewHTTPServer(port int) *HTTPServer {
    return &HTTPServer{
        port:   port,
        router: gin.New(),
    }
}

// ❌ 不好的命名
type js interface {
    submit(j *Job) error
    cancel(id string) error
}

type server struct {
    p int
    r *gin.Engine
}
```

#### 2. 错误处理

```go
// ✅ 好的错误处理
func (s *Scheduler) SubmitJob(ctx context.Context, job *Job) (*JobStatus, error) {
    if job == nil {
        return nil, errors.New("job cannot be nil")
    }
    
    if err := s.validateJob(job); err != nil {
        return nil, fmt.Errorf("invalid job: %w", err)
    }
    
    status, err := s.storage.CreateJob(ctx, job)
    if err != nil {
        return nil, fmt.Errorf("failed to create job: %w", err)
    }
    
    return status, nil
}

// ❌ 不好的错误处理
func (s *Scheduler) SubmitJob(job *Job) *JobStatus {
    s.storage.CreateJob(job) // 忽略错误
    return &JobStatus{}
}
```

#### 3. 日志记录

```go
// ✅ 好的日志记录
import "github.com/sirupsen/logrus"

func (s *Scheduler) processJob(ctx context.Context, job *Job) error {
    logger := logrus.WithFields(logrus.Fields{
        "job_id":   job.ID,
        "user_id":  job.UserID,
        "job_type": job.Type,
    })
    
    logger.Info("开始处理任务")
    
    if err := s.validateJob(job); err != nil {
        logger.WithError(err).Error("任务验证失败")
        return err
    }
    
    logger.Info("任务处理完成")
    return nil
}
```

#### 4. 上下文使用

```go
// ✅ 正确使用 context
func (s *Scheduler) SubmitJob(ctx context.Context, job *Job) error {
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }
    
    // 传递 context 到下游
    return s.storage.CreateJob(ctx, job)
}

// ❌ 不使用 context
func (s *Scheduler) SubmitJob(job *Job) error {
    return s.storage.CreateJob(job)
}
```

### 前端代码规范

#### 1. TypeScript 类型定义

```typescript
// ✅ 好的类型定义
interface Job {
  id: string;
  name: string;
  type: JobType;
  status: JobStatus;
  userId: string;
  resources: ResourceRequirements;
  createdAt: Date;
  updatedAt: Date;
}

enum JobStatus {
  PENDING = 'pending',
  RUNNING = 'running',
  COMPLETED = 'completed',
  FAILED = 'failed',
  CANCELLED = 'cancelled',
}

interface ResourceRequirements {
  cpu: string;
  memory: string;
  gpu?: string;
}

// ❌ 不好的类型定义
interface Job {
  id: any;
  name: string;
  data: any;
}
```

#### 2. React 组件规范

```tsx
// ✅ 好的组件定义
import React, { useState, useEffect, useCallback } from 'react';
import { Job, JobStatus } from '../types';
import { jobService } from '../services';

interface JobListProps {
  clusterId: string;
  onJobSelect?: (job: Job) => void;
}

export const JobList: React.FC<JobListProps> = ({ clusterId, onJobSelect }) => {
  const [jobs, setJobs] = useState<Job[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const fetchJobs = useCallback(async () => {
    try {
      setLoading(true);
      setError(null);
      const response = await jobService.getJobs({ clusterId });
      setJobs(response.data.jobs);
    } catch (err) {
      setError(err instanceof Error ? err.message : '获取任务列表失败');
    } finally {
      setLoading(false);
    }
  }, [clusterId]);

  useEffect(() => {
    fetchJobs();
  }, [fetchJobs]);

  const handleJobClick = useCallback((job: Job) => {
    onJobSelect?.(job);
  }, [onJobSelect]);

  if (loading) return <div>加载中...</div>;
  if (error) return <div>错误: {error}</div>;

  return (
    <div className="job-list">
      {jobs.map(job => (
        <JobItem
          key={job.id}
          job={job}
          onClick={handleJobClick}
        />
      ))}
    </div>
  );
};
```

## 🔄 Git 工作流

### 分支策略

```
main (生产分支)
├── develop (开发分支)
│   ├── feature/scheduler-optimization (功能分支)
│   ├── feature/monitoring-dashboard (功能分支)
│   └── bugfix/memory-leak-fix (修复分支)
├── release/v1.1.0 (发布分支)
└── hotfix/critical-security-fix (热修复分支)
```

### 提交规范

```bash
# 提交格式
<type>(<scope>): <subject>

<body>

<footer>

# 示例
feat(scheduler): 实现 DRF 资源调度算法

- 添加 DRF 算法核心逻辑
- 支持多资源类型的公平调度
- 优化资源分配性能

Closes #123
```

**提交类型**:
- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 代码重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建工具或辅助工具的变动

### Pull Request 流程

1. **创建功能分支**
```bash
git checkout develop
git pull origin develop
git checkout -b feature/new-feature
```

2. **开发和提交**
```bash
# 开发代码
git add .
git commit -m "feat(component): 添加新功能"
```

3. **推送分支**
```bash
git push origin feature/new-feature
```

4. **创建 Pull Request**
- 填写详细的 PR 描述
- 关联相关 Issue
- 添加适当的标签
- 请求代码审查

5. **代码审查**
- 至少需要 2 个审查者批准
- 通过所有自动化测试
- 解决所有审查意见

6. **合并代码**
```bash
# 使用 squash merge
git checkout develop
git pull origin develop
git merge --squash feature/new-feature
git commit -m "feat(component): 添加新功能"
git push origin develop
```

## 🚀 部署流程

### CI/CD 配置

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: 设置 Go 环境
      uses: actions/setup-go@v3
      with:
        go-version: 1.21
    
    - name: 安装依赖
      run: go mod download
    
    - name: 运行测试
      run: make test
    
    - name: 代码覆盖率
      run: |
        go test -coverprofile=coverage.out ./...
        go tool cover -html=coverage.out -o coverage.html
    
    - name: 上传覆盖率报告
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.out

  lint:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: 设置 Go 环境
      uses: actions/setup-go@v3
      with:
        go-version: 1.21
    
    - name: 运行 golangci-lint
      uses: golangci/golangci-lint-action@v3
      with:
        version: latest

  build:
    needs: [test, lint]
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: 设置 Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: 登录 Docker Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ secrets.DOCKER_REGISTRY }}
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: 构建并推送镜像
      run: |
        make docker-build
        make docker-push

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v3
    
    - name: 部署到生产环境
      run: |
        kubectl config use-context production
        helm upgrade nexus deployments/helm/nexus \
          --namespace nexus-system \
          --set image.tag=${{ github.sha }}
```

## 📚 贡献指南

### 如何贡献

1. **Fork 项目**
2. **创建功能分支** (`git checkout -b feature/amazing-feature`)
3. **提交更改** (`git commit -m 'feat: 添加惊人的功能'`)
4. **推送到分支** (`git push origin feature/amazing-feature`)
5. **创建 Pull Request**

### 代码审查清单

#### 功能性
- [ ] 功能是否按预期工作
- [ ] 是否有适当的错误处理
- [ ] 是否有足够的测试覆盖
- [ ] 是否考虑了边界情况

#### 代码质量
- [ ] 代码是否易于理解
- [ ] 是否遵循项目编码规范
- [ ] 是否有适当的注释
- [ ] 是否有重复代码

#### 性能
- [ ] 是否有性能问题
- [ ] 是否有内存泄漏
- [ ] 是否有不必要的资源消耗

#### 安全性
- [ ] 是否有安全漏洞
- [ ] 输入验证是否充分
- [ ] 是否正确处理敏感数据

### 文档贡献

- 更新 API 文档
- 添加使用示例
- 改进安装指南
- 翻译文档

## 🔧 调试指南

### 本地调试

#### 1. 使用 Delve 调试 Go 代码

```bash
# 安装 Delve
go install github.com/go-delve/delve/cmd/dlv@latest

# 调试调度器
dlv debug ./cmd/scheduler -- --config=config/dev.yaml

# 在代码中设置断点
(dlv) break main.main
(dlv) break pkg/scheduler.(*DRFScheduler).Schedule
(dlv) continue
```

#### 2. 使用 VS Code 调试

```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "调试调度器",
            "type": "go",
            "request": "launch",
            "mode": "debug",
            "program": "${workspaceFolder}/cmd/scheduler",
            "args": ["--config", "config/dev.yaml"],
            "env": {
                "NEXUS_ENV": "development"
            }
        }
    ]
}
```

### 远程调试

#### 1. 在 Kubernetes 中调试

```yaml
# debug-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nexus-scheduler-debug
  namespace: nexus-dev
spec:
  containers:
  - name: scheduler
    image: nexus/scheduler:debug
    command: ["/dlv"]
    args: ["--listen=:40000", "--headless=true", "--api-version=2", "exec", "/app/scheduler"]
    ports:
    - containerPort: 40000
      name: debug
    - containerPort: 8080
      name: http
```

```bash
# 端口转发
kubectl port-forward nexus-scheduler-debug 40000:40000

# 连接调试器
dlv connect localhost:40000
```

### 性能分析

#### 1. CPU 性能分析

```go
// 在代码中添加 pprof
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    
    // 应用程序逻辑
}
```

```bash
# 收集 CPU 性能数据
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 分析性能数据
(pprof) top
(pprof) web
```

#### 2. 内存分析

```bash
# 收集内存使用数据
go tool pprof http://localhost:6060/debug/pprof/heap

# 分析内存使用
(pprof) top
(pprof) list functionName
```

## 📖 学习资源

### 推荐阅读

- [Go 语言圣经](https://gopl.io/)
- [Kubernetes 权威指南](https://kubernetes.io/docs/)
- [分布式系统原理与范型](https://www.distributed-systems.net/)
- [大数据处理技术](https://hadoop.apache.org/docs/)

### 在线课程

- [Go 语言实战](https://www.golang.org/doc/tutorial/)
- [Kubernetes 深入浅出](https://kubernetes.io/training/)
- [分布式系统设计](https://www.coursera.org/learn/distributed-systems)

### 社区资源

- [Go 语言中文网](https://studygolang.com/)
- [Kubernetes 中文社区](https://kubernetes.io/zh/)
- [Apache Hadoop 社区](https://hadoop.apache.org/community.html)

---

**注意**: 本开发指南会随着项目发展持续更新，请定期查看最新版本。如有问题或建议，欢迎提交 Issue 或 Pull Request。

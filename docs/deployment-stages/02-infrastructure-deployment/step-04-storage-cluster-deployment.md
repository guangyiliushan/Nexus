# 步骤4：存储集群部署

## 概述
部署Ceph分布式存储集群，为Nexus平台提供可靠的持久化存储服务。

## 存储节点准备

### 存储节点硬件检查
```bash
# 在每个存储节点上检查磁盘
for node in nexus-storage-01 nexus-storage-02 nexus-storage-03; do
    echo "=== Storage Node: $node ==="
    ssh root@$node "
        echo 'Available disks:'
        lsblk
        echo
        echo 'Disk details:'
        fdisk -l | grep '^Disk /dev/'
        echo '---'
    "
done
```

### 准备存储磁盘
```bash
# 在每个存储节点上准备OSD磁盘
for node in nexus-storage-01 nexus-storage-02 nexus-storage-03; do
    ssh root@$node "
        # 清理磁盘（谨慎操作）
        wipefs -a /dev/sdb /dev/sdc /dev/sdd
        
        # 创建GPT分区表
        parted /dev/sdb mklabel gpt
        parted /dev/sdc mklabel gpt  
        parted /dev/sdd mklabel gpt
        
        echo 'Storage disks prepared on $node'
    "
done
```

## 安装Ceph

### 添加Ceph仓库
```bash
# 在所有存储节点上执行
for node in nexus-storage-01 nexus-storage-02 nexus-storage-03; do
    ssh root@$node "
        # Ubuntu/Debian
        wget -q -O- 'https://download.ceph.com/keys/release.asc' | apt-key add -
        echo 'deb https://download.ceph.com/debian-pacific/ focal main' > /etc/apt/sources.list.d/ceph.list
        apt-get update
        
        # 或者使用国内镜像
        # echo 'deb https://mirrors.aliyun.com/ceph/debian-pacific/ focal main' > /etc/apt/sources.list.d/ceph.list
        
        # CentOS/RHEL
        # cat > /etc/yum.repos.d/ceph.repo << EOF
        # [ceph]
        # name=Ceph packages
        # baseurl=https://download.ceph.com/rpm-pacific/el8/x86_64/
        # enabled=1
        # gpgcheck=1
        # gpgkey=https://download.ceph.com/keys/release.asc
        # EOF
    "
done
```

### 安装cephadm
```bash
# 在第一个存储节点上安装cephadm
ssh root@nexus-storage-01 "
    # Ubuntu/Debian
    apt-get install -y cephadm
    
    # CentOS/RHEL  
    # yum install -y cephadm
    
    # 验证安装
    cephadm version
"
```

## 初始化Ceph集群

### 引导Ceph集群
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 初始化集群
    cephadm bootstrap --mon-ip 192.168.1.30 --cluster-network 192.168.1.0/24 --ssh-user root
    
    # 保存输出的管理员密码和dashboard URL
"

# 获取集群状态
ssh root@nexus-storage-01 "
    ceph -s
"
```

### 配置SSH密钥
```bash
# 在第一个存储节点上生成SSH密钥并分发
ssh root@nexus-storage-01 "
    # 生成SSH密钥（如果不存在）
    if [ ! -f ~/.ssh/id_rsa ]; then
        ssh-keygen -t rsa -N '' -f ~/.ssh/id_rsa
    fi
    
    # 分发公钥到其他存储节点
    for node in nexus-storage-02 nexus-storage-03; do
        ssh-copy-id root@\$node
    done
    
    # 添加主机到已知主机
    ceph cephadm get-pub-key > ~/ceph.pub
    ceph cephadm add-repo --release pacific
"
```

## 添加存储节点

### 添加其他存储节点到集群
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 添加第二个存储节点
    ceph orch host add nexus-storage-02 192.168.1.31
    
    # 添加第三个存储节点  
    ceph orch host add nexus-storage-03 192.168.1.32
    
    # 检查主机状态
    ceph orch host ls
"
```

### 部署MON服务
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 部署MON到所有存储节点
    ceph orch apply mon --placement='nexus-storage-01,nexus-storage-02,nexus-storage-03'
    
    # 检查MON状态
    ceph mon stat
    ceph orch ps --service-name=mon
"
```

### 部署MGR服务
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 部署MGR服务
    ceph orch apply mgr --placement='nexus-storage-01,nexus-storage-02'
    
    # 检查MGR状态
    ceph mgr stat
    ceph orch ps --service-name=mgr
"
```

## 创建OSD

### 列出可用设备
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 列出所有可用设备
    ceph orch device ls
"
```

### 创建OSD
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 自动创建所有可用磁盘的OSD
    ceph orch apply osd --all-available-devices
    
    # 或者手动指定设备创建OSD
    # ceph orch daemon add osd nexus-storage-01:/dev/sdb
    # ceph orch daemon add osd nexus-storage-01:/dev/sdc
    # ceph orch daemon add osd nexus-storage-01:/dev/sdd
    # ceph orch daemon add osd nexus-storage-02:/dev/sdb
    # ceph orch daemon add osd nexus-storage-02:/dev/sdc
    # ceph orch daemon add osd nexus-storage-02:/dev/sdd
    # ceph orch daemon add osd nexus-storage-03:/dev/sdb
    # ceph orch daemon add osd nexus-storage-03:/dev/sdc
    # ceph orch daemon add osd nexus-storage-03:/dev/sdd
    
    # 检查OSD状态
    ceph osd stat
    ceph osd tree
"
```

## 配置存储池

### 创建存储池
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 创建RBD存储池（块存储）
    ceph osd pool create nexus-rbd 128 128
    ceph osd pool application enable nexus-rbd rbd
    
    # 创建CephFS存储池（文件系统）
    ceph osd pool create nexus-cephfs-data 128 128
    ceph osd pool create nexus-cephfs-metadata 64 64
    ceph osd pool application enable nexus-cephfs-data cephfs
    ceph osd pool application enable nexus-cephfs-metadata cephfs
    
    # 创建RGW存储池（对象存储）
    ceph osd pool create nexus-rgw-root 32 32
    ceph osd pool create nexus-rgw-control 32 32
    ceph osd pool create nexus-rgw-data 128 128
    ceph osd pool application enable nexus-rgw-root rgw
    ceph osd pool application enable nexus-rgw-control rgw
    ceph osd pool application enable nexus-rgw-data rgw
    
    # 检查存储池
    ceph osd pool ls
    ceph df
"
```

### 配置副本数和PG数
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 设置副本数为3
    ceph osd pool set nexus-rbd size 3
    ceph osd pool set nexus-cephfs-data size 3
    ceph osd pool set nexus-cephfs-metadata size 3
    ceph osd pool set nexus-rgw-data size 3
    
    # 设置最小副本数为2
    ceph osd pool set nexus-rbd min_size 2
    ceph osd pool set nexus-cephfs-data min_size 2
    ceph osd pool set nexus-cephfs-metadata min_size 2
    ceph osd pool set nexus-rgw-data min_size 2
"
```

## 部署CephFS

### 创建CephFS文件系统
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 创建CephFS文件系统
    ceph fs new nexus-cephfs nexus-cephfs-metadata nexus-cephfs-data
    
    # 部署MDS服务
    ceph orch apply mds nexus-cephfs --placement='nexus-storage-01,nexus-storage-02,nexus-storage-03'
    
    # 检查CephFS状态
    ceph fs status nexus-cephfs
    ceph mds stat
"
```

## 部署RGW对象存储

### 部署RGW服务
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 部署RGW服务
    ceph orch apply rgw nexus-rgw --realm=nexus --zone=default --placement='nexus-storage-01,nexus-storage-02' --port=8080
    
    # 检查RGW状态
    ceph orch ps --service-name=rgw.nexus-rgw
    
    # 创建RGW用户
    radosgw-admin user create --uid=nexus-admin --display-name='Nexus Admin' --email=admin@nexus.local
    radosgw-admin user create --uid=nexus-user --display-name='Nexus User' --email=user@nexus.local
"
```

## 集成Kubernetes

### 安装Rook Operator
```bash
# 在Kubernetes主节点上执行
kubectl create namespace rook-ceph

# 下载Rook配置文件
curl -O https://raw.githubusercontent.com/rook/rook/v1.10.8/deploy/examples/crds.yaml
curl -O https://raw.githubusercontent.com/rook/rook/v1.10.8/deploy/examples/common.yaml
curl -O https://raw.githubusercontent.com/rook/rook/v1.10.8/deploy/examples/operator.yaml

# 应用Rook CRDs和Operator
kubectl apply -f crds.yaml
kubectl apply -f common.yaml
kubectl apply -f operator.yaml

# 检查Operator状态
kubectl get pods -n rook-ceph
```

### 创建Ceph集群配置
```bash
# 创建外部Ceph集群配置
cat > /tmp/external-ceph-cluster.yaml << EOF
apiVersion: ceph.rook.io/v1
kind: CephCluster
metadata:
  name: nexus-ceph-external
  namespace: rook-ceph
spec:
  external:
    enable: true
  dataDirHostPath: /var/lib/rook
  cephVersion:
    image: quay.io/ceph/ceph:v16.2.10
  mon:
    endpoints:
    - 192.168.1.30:6789
    - 192.168.1.31:6789
    - 192.168.1.32:6789
EOF

kubectl apply -f /tmp/external-ceph-cluster.yaml
```

### 创建存储类
```bash
# 创建RBD存储类
cat > /tmp/ceph-rbd-storageclass.yaml << EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nexus-ceph-rbd
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: nexus-rbd
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-rbd-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph
  csi.storage.k8s.io/fstype: ext4
allowVolumeExpansion: true
reclaimPolicy: Delete
volumeBindingMode: Immediate
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nexus-ceph-cephfs
provisioner: rook-ceph.cephfs.csi.ceph.com
parameters:
  clusterID: rook-ceph
  fsName: nexus-cephfs
  pool: nexus-cephfs-data
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-cephfs-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-cephfs-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-cephfs-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph
allowVolumeExpansion: true
reclaimPolicy: Delete
volumeBindingMode: Immediate
EOF

kubectl apply -f /tmp/ceph-rbd-storageclass.yaml
```

## 配置Ceph Dashboard

### 启用Dashboard模块
```bash
# 在第一个存储节点上执行
ssh root@nexus-storage-01 "
    # 启用Dashboard模块
    ceph mgr module enable dashboard
    
    # 创建自签名证书
    ceph dashboard create-self-signed-cert
    
    # 创建管理员用户
    ceph dashboard ac-user-create admin -i <(echo 'nexus123') administrator
    
    # 配置Dashboard
    ceph config set mgr mgr/dashboard/server_addr 0.0.0.0
    ceph config set mgr mgr/dashboard/server_port 8443
    ceph config set mgr mgr/dashboard/ssl true
    
    # 重启MGR服务
    ceph orch restart mgr
    
    # 获取Dashboard URL
    ceph mgr services
"
```

### 配置Dashboard访问
```bash
# 创建Dashboard Service
cat > /tmp/ceph-dashboard-service.yaml << EOF
apiVersion: v1
kind: Service
metadata:
  name: ceph-dashboard
  namespace: rook-ceph
spec:
  type: NodePort
  ports:
  - port: 8443
    targetPort: 8443
    nodePort: 30443
    protocol: TCP
  selector:
    app: rook-ceph-mgr
EOF

kubectl apply -f /tmp/ceph-dashboard-service.yaml
```

## 存储性能测试

### 创建测试PVC
```bash
# 创建RBD测试PVC
cat > /tmp/test-rbd-pvc.yaml << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-rbd-pvc
  namespace: default
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-cephfs-pvc
  namespace: default
spec:
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: nexus-ceph-cephfs
EOF

kubectl apply -f /tmp/test-rbd-pvc.yaml
```

### 运行性能测试
```bash
# 创建性能测试Pod
cat > /tmp/storage-performance-test.yaml << EOF
apiVersion: v1
kind: Pod
metadata:
  name: storage-perf-test
  namespace: default
spec:
  containers:
  - name: fio-test
    image: ljishen/fio
    command: ["/bin/sh"]
    args: ["-c", "while true; do sleep 3600; done"]
    volumeMounts:
    - name: rbd-volume
      mountPath: /test-rbd
    - name: cephfs-volume
      mountPath: /test-cephfs
    resources:
      requests:
        cpu: 1000m
        memory: 1Gi
      limits:
        cpu: 2000m
        memory: 2Gi
  volumes:
  - name: rbd-volume
    persistentVolumeClaim:
      claimName: test-rbd-pvc
  - name: cephfs-volume
    persistentVolumeClaim:
      claimName: test-cephfs-pvc
EOF

kubectl apply -f /tmp/storage-performance-test.yaml

# 等待Pod运行
kubectl wait --for=condition=Ready pod/storage-perf-test --timeout=300s

# 运行RBD性能测试
kubectl exec -it storage-perf-test -- fio --name=rbd-test --directory=/test-rbd --size=1G --bs=4k --rw=randwrite --ioengine=libaio --iodepth=32 --runtime=60 --time_based --group_reporting

# 运行CephFS性能测试
kubectl exec -it storage-perf-test -- fio --name=cephfs-test --directory=/test-cephfs --size=1G --bs=4k --rw=randwrite --ioengine=libaio --iodepth=32 --runtime=60 --time_based --group_reporting
```

## 监控配置

### 部署Ceph Exporter
```bash
cat > /tmp/ceph-exporter.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ceph-exporter
  namespace: rook-ceph
  labels:
    app: ceph-exporter
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ceph-exporter
  template:
    metadata:
      labels:
        app: ceph-exporter
    spec:
      containers:
      - name: ceph-exporter
        image: digitalocean/ceph_exporter:2.0.1-luminous
        ports:
        - containerPort: 9128
          name: metrics
        env:
        - name: CEPH_CLUSTER
          value: "ceph"
        - name: RGW_MODE
          value: "1"
        volumeMounts:
        - name: ceph-config
          mountPath: /etc/ceph
          readOnly: true
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: ceph-config
        secret:
          secretName: rook-ceph-mon
---
apiVersion: v1
kind: Service
metadata:
  name: ceph-exporter
  namespace: rook-ceph
  labels:
    app: ceph-exporter
spec:
  ports:
  - port: 9128
    targetPort: 9128
    name: metrics
  selector:
    app: ceph-exporter
EOF

kubectl apply -f /tmp/ceph-exporter.yaml
```

## 备份和恢复

### 配置自动备份
```bash
# 在第一个存储节点上创建备份脚本
ssh root@nexus-storage-01 "
cat > /opt/nexus/scripts/ceph-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR=\"/opt/nexus/backup/ceph\"
DATE=\$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p \${BACKUP_DIR}

# 备份集群配置
ceph config dump > \${BACKUP_DIR}/ceph-config-\${DATE}.json
ceph osd tree > \${BACKUP_DIR}/ceph-osd-tree-\${DATE}.txt
ceph osd pool ls detail > \${BACKUP_DIR}/ceph-pools-\${DATE}.txt
ceph auth list > \${BACKUP_DIR}/ceph-auth-\${DATE}.txt

# 备份MON map
ceph mon getmap -o \${BACKUP_DIR}/ceph-monmap-\${DATE}.bin

# 备份OSD map
ceph osd getmap -o \${BACKUP_DIR}/ceph-osdmap-\${DATE}.bin

# 备份CRUSH map
ceph osd getcrushmap -o \${BACKUP_DIR}/ceph-crushmap-\${DATE}.bin

# 清理旧备份（保留7天）
find \${BACKUP_DIR} -name \"ceph-*\" -mtime +7 -delete

echo \"Ceph backup completed: \${BACKUP_DIR}/ceph-*-\${DATE}.*\"
EOF

chmod +x /opt/nexus/scripts/ceph-backup.sh

# 配置定时备份
cat > /tmp/ceph-backup-cron << EOF
# Ceph backup every day at 2:00 AM
0 2 * * * /opt/nexus/scripts/ceph-backup.sh >> /var/log/ceph-backup.log 2>&1
EOF

crontab /tmp/ceph-backup-cron
"
```

## 故障排查

### 常见问题及解决方案

#### 1. OSD无法启动
```bash
# 检查OSD状态
ssh root@nexus-storage-01 "
    ceph osd stat
    ceph osd tree
    ceph health detail
"

# 检查磁盘状态
for node in nexus-storage-01 nexus-storage-02 nexus-storage-03; do
    ssh root@$node "
        echo '=== $node disk status ==='
        lsblk
        dmesg | tail -20
    "
done
```

#### 2. MON仲裁丢失
```bash
# 检查MON状态
ssh root@nexus-storage-01 "
    ceph mon stat
    ceph quorum_status
"

# 重启MON服务
ssh root@nexus-storage-01 "
    ceph orch restart mon
"
```

#### 3. 存储池PG状态异常
```bash
# 检查PG状态
ssh root@nexus-storage-01 "
    ceph pg stat
    ceph health detail
    
    # 修复不一致的PG
    ceph pg repair <pg_id>
    
    # 深度清理
    ceph pg deep-scrub <pg_id>
"
```

### 集群维护操作
```bash
# 设置集群维护模式
ssh root@nexus-storage-01 "
    ceph osd set noout
    ceph osd set norebalance
    ceph osd set norecover
    ceph osd set nobackfill
"

# 退出维护模式
ssh root@nexus-storage-01 "
    ceph osd unset noout
    ceph osd unset norebalance
    ceph osd unset norecover
    ceph osd unset nobackfill
"
```

## 验证存储集群

### 最终验证检查清单
```bash
# 1. 检查集群健康状态
ssh root@nexus-storage-01 "
    ceph -s
    ceph health
"

# 2. 检查存储池状态
ssh root@nexus-storage-01 "
    ceph osd pool ls
    ceph df
"

# 3. 检查Kubernetes存储类
kubectl get storageclass
kubectl get pv
kubectl get pvc

# 4. 测试存储功能
kubectl get pod storage-perf-test
kubectl exec storage-perf-test -- df -h

# 5. 检查Dashboard访问
curl -k https://192.168.1.30:8443

# 6. 检查监控指标
kubectl get pods -n rook-ceph -l app=ceph-exporter
```

### 清理测试资源
```bash
# 清理测试资源
kubectl delete -f /tmp/storage-performance-test.yaml
kubectl delete -f /tmp/test-rbd-pvc.yaml
```

## 性能优化

### Ceph配置优化
```bash
# 在第一个存储节点上执行性能优化
ssh root@nexus-storage-01 "
    # OSD性能优化
    ceph config set osd osd_op_threads 8
    ceph config set osd osd_disk_threads 4
    ceph config set osd osd_recovery_threads 2
    ceph config set osd osd_scrub_sleep 0.1
    
    # 网络优化
    ceph config set global ms_tcp_nodelay true
    ceph config set global ms_tcp_rcvbuf 65536
    
    # 内存优化
    ceph config set osd osd_memory_target 4294967296
    ceph config set osd bluestore_cache_size 2147483648
    
    # 重启OSD服务使配置生效
    ceph orch restart osd
"
```

## 下一步
完成存储集群部署后，继续执行[阶段3：核心服务部署](../03-core-services-deployment/step-01-container-registry.md)。

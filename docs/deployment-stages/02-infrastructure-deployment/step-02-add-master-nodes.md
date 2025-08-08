# 步骤2：添加主节点

## 概述
向Kubernetes集群添加额外的主节点，实现控制平面的高可用性。

## 准备工作

### 在新主节点上执行环境准备
```bash
# 确保已完成阶段1的所有步骤
# - 系统需求检查
# - 操作系统配置
# - Docker安装配置
# - Kubernetes工具安装
# - 网络和存储准备

# 验证环境
systemctl status docker
systemctl status containerd
kubeadm version
kubectl version --client
```

### 获取加入命令和证书密钥
```bash
# 在第一个主节点上执行，获取证书密钥
kubeadm init phase upload-certs --upload-certs

# 获取主节点加入命令
kubeadm token create --print-join-command --certificate-key <certificate-key>

# 示例输出：
# kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
#   --discovery-token-ca-cert-hash sha256:1234567890abcdef... \
#   --control-plane --certificate-key fedcba0987654321...
```

## 添加第二个主节点

### 在第二个主节点（192.168.1.11）上执行
```bash
# 使用获取的加入命令
kubeadm join 192.168.1.100:6443 --token abcdef.1234567890abcdef \
  --discovery-token-ca-cert-hash sha256:1234567890abcdef... \
  --control-plane --certificate-key fedcba0987654321...

# 配置kubectl
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

### 验证第二个主节点
```bash
# 检查节点状态
kubectl get nodes -o wide

# 检查etcd集群状态
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list

# 检查控制平面Pod
kubectl get pods -n kube-system -o wide | grep -E "(kube-apiserver|kube-controller-manager|kube-scheduler|etcd)"
```

## 添加第三个主节点

### 在第三个主节点（192.168.1.12）上执行
```bash
# 如果token过期，需要重新生成
# 在任一主节点上执行：
kubeadm token create --print-join-command --certificate-key $(kubeadm init phase upload-certs --upload-certs 2>/dev/null | tail -1)

# 使用新的加入命令
kubeadm join 192.168.1.100:6443 --token newtoken.1234567890abcdef \
  --discovery-token-ca-cert-hash sha256:newhash... \
  --control-plane --certificate-key newcertkey...

# 配置kubectl
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

### 验证第三个主节点
```bash
# 检查所有节点状态
kubectl get nodes -o wide

# 检查etcd集群状态（应该有3个成员）
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list

# 检查集群健康状态
kubectl get componentstatuses
```

## 配置负载均衡器

### 更新HAProxy配置
```bash
# 在负载均衡器节点上更新配置
cat >> /etc/haproxy/haproxy.cfg << EOF

# 更新后端服务器列表
backend k8s-api-backend
    mode tcp
    balance roundrobin
    server nexus-master-01 192.168.1.10:6443 check
    server nexus-master-02 192.168.1.11:6443 check
    server nexus-master-03 192.168.1.12:6443 check
EOF

# 重启HAProxy
systemctl restart haproxy
systemctl status haproxy

# 测试负载均衡
curl -k https://192.168.1.100:6443/healthz
```

## 高可用性验证

### 测试API服务器高可用
```bash
# 创建测试脚本
cat > /tmp/test-ha.sh << 'EOF'
#!/bin/bash

echo "Testing Kubernetes API HA..."

for i in {1..10}; do
    echo "Test $i:"
    kubectl get nodes --request-timeout=5s
    if [ $? -eq 0 ]; then
        echo "✓ API request successful"
    else
        echo "✗ API request failed"
    fi
    sleep 2
done
EOF

chmod +x /tmp/test-ha.sh
/tmp/test-ha.sh
```

### 测试etcd高可用
```bash
# 检查etcd集群健康
ETCDCTL_API=3 etcdctl --endpoints=https://192.168.1.10:2379,https://192.168.1.11:2379,https://192.168.1.12:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health

# 检查etcd集群状态
ETCDCTL_API=3 etcdctl --endpoints=https://192.168.1.10:2379,https://192.168.1.11:2379,https://192.168.1.12:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint status --write-out=table
```

## 配置主节点标签和污点

### 设置节点标签
```bash
# 为主节点添加角色标签
kubectl label node nexus-master-01 node-role.kubernetes.io/control-plane=
kubectl label node nexus-master-02 node-role.kubernetes.io/control-plane=
kubectl label node nexus-master-03 node-role.kubernetes.io/control-plane=

# 添加Nexus特定标签
kubectl label node nexus-master-01 nexus.io/node-type=master nexus.io/zone=zone-a
kubectl label node nexus-master-02 nexus.io/node-type=master nexus.io/zone=zone-b
kubectl label node nexus-master-03 nexus.io/node-type=master nexus.io/zone=zone-c
```

### 配置节点污点（可选）
```bash
# 如果希望主节点不调度普通工作负载，添加污点
kubectl taint nodes nexus-master-01 node-role.kubernetes.io/control-plane:NoSchedule
kubectl taint nodes nexus-master-02 node-role.kubernetes.io/control-plane:NoSchedule
kubectl taint nodes nexus-master-03 node-role.kubernetes.io/control-plane:NoSchedule

# 如果需要移除污点（允许调度）
# kubectl taint nodes nexus-master-01 node-role.kubernetes.io/control-plane:NoSchedule-
```

## 备份配置

### 在所有主节点上配置etcd备份
```bash
# 复制备份脚本到其他主节点
scp /opt/nexus/scripts/etcd-backup.sh nexus-master-02:/opt/nexus/scripts/
scp /opt/nexus/scripts/etcd-backup.sh nexus-master-03:/opt/nexus/scripts/

# 在每个主节点上配置cron任务（错开时间）
# 主节点1：每6小时的第0分钟
# 主节点2：每6小时的第20分钟  
# 主节点3：每6小时的第40分钟

# 在nexus-master-02上
cat > /tmp/etcd-backup-cron-02 << EOF
20 */6 * * * /opt/nexus/scripts/etcd-backup.sh >> /var/log/etcd-backup.log 2>&1
EOF
crontab /tmp/etcd-backup-cron-02

# 在nexus-master-03上
cat > /tmp/etcd-backup-cron-03 << EOF
40 */6 * * * /opt/nexus/scripts/etcd-backup.sh >> /var/log/etcd-backup.log 2>&1
EOF
crontab /tmp/etcd-backup-cron-03
```

## 监控配置

### 配置主节点监控
```bash
# 创建主节点监控配置
cat > /tmp/master-node-monitor.yaml << EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: master-node-monitor
  namespace: kube-system
data:
  check-script.sh: |
    #!/bin/bash
    # 检查API服务器
    curl -k https://localhost:6443/healthz
    
    # 检查etcd
    ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
      --cacert=/etc/kubernetes/pki/etcd/ca.crt \
      --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
      --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
      endpoint health
    
    # 检查控制器管理器
    curl -k https://localhost:10257/healthz
    
    # 检查调度器
    curl -k https://localhost:10259/healthz
EOF

kubectl apply -f /tmp/master-node-monitor.yaml
```

## 故障排查

### 常见问题及解决方案

#### 1. 节点加入失败
```bash
# 检查token是否有效
kubeadm token list

# 重新生成token
kubeadm token create --print-join-command

# 检查证书密钥是否有效
kubeadm init phase upload-certs --upload-certs
```

#### 2. etcd集群问题
```bash
# 检查etcd日志
journalctl -u etcd -f

# 检查etcd数据目录权限
ls -la /var/lib/etcd/

# 重启etcd（谨慎操作）
systemctl restart etcd
```

#### 3. API服务器无法启动
```bash
# 检查API服务器日志
journalctl -u kubelet -f | grep apiserver

# 检查证书有效性
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

# 检查配置文件
cat /etc/kubernetes/manifests/kube-apiserver.yaml
```

### 集群恢复操作
```bash
# 如果某个主节点完全失败，从集群中移除
kubectl delete node nexus-master-02

# 从etcd集群中移除成员
MEMBER_ID=$(ETCDCTL_API=3 etcdctl --endpoints=https://192.168.1.10:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list | grep nexus-master-02 | cut -d',' -f1)

ETCDCTL_API=3 etcdctl --endpoints=https://192.168.1.10:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member remove $MEMBER_ID
```

## 验证高可用集群

### 最终验证检查清单
```bash
# 1. 检查所有主节点状态
kubectl get nodes -o wide

# 2. 检查系统Pod分布
kubectl get pods -n kube-system -o wide | grep -E "(apiserver|controller|scheduler|etcd)"

# 3. 检查etcd集群
ETCDCTL_API=3 etcdctl --endpoints=https://192.168.1.10:2379,https://192.168.1.11:2379,https://192.168.1.12:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list

# 4. 测试负载均衡
for i in {1..5}; do curl -k https://192.168.1.100:6443/healthz; done

# 5. 测试故障转移（模拟一个主节点下线）
# systemctl stop kubelet  # 在一个主节点上执行
# kubectl get nodes        # 观察集群状态
# systemctl start kubelet  # 恢复节点
```

## 下一步
完成主节点添加后，继续执行[步骤3：添加工作节点](step-03-add-worker-nodes.md)。

# 步骤3：日志系统部署

## 概述
部署基于Elasticsearch、Logstash、Kibana和Filebeat的ELK日志系统，为Nexus平台提供集中化的日志收集、存储、分析和可视化服务。

## 准备工作

### 创建日志命名空间
```bash
kubectl create namespace nexus-logging
kubectl label namespace nexus-logging nexus.io/component=logging
```

### 准备存储
```bash
# 创建日志系统存储PVC
cat > /tmp/logging-storage.yaml << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-master-pvc-0
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-master-pvc-1
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-master-pvc-2
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-data-pvc-0
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Ti
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-data-pvc-1
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Ti
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-data-pvc-2
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Ti
  storageClassName: nexus-ceph-rbd
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: kibana-data-pvc
  namespace: nexus-logging
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
  storageClassName: nexus-ceph-rbd
EOF

kubectl apply -f /tmp/logging-storage.yaml
```

## 安装Elasticsearch

### 添加Elastic Helm仓库
```bash
# 添加Elastic官方Helm仓库
helm repo add elastic https://helm.elastic.co
helm repo update

# 查看可用版本
helm search repo elastic/elasticsearch --versions
```

### 创建Elasticsearch配置文件
```bash
cat > /tmp/elasticsearch-values.yaml << EOF
# Elasticsearch集群配置
clusterName: "nexus-elasticsearch"
nodeGroup: "master"

# 主节点配置
masterService: "nexus-elasticsearch-master"
roles:
  master: "true"
  ingest: "true"
  data: "false"
  remote_cluster_client: "false"

replicas: 3
minimumMasterNodes: 2

# 资源配置
resources:
  requests:
    cpu: "1000m"
    memory: "2Gi"
  limits:
    cpu: "2000m"
    memory: "4Gi"

# JVM配置
esJavaOpts: "-Xmx2g -Xms2g"

# 存储配置
persistence:
  enabled: true
  labels:
    enabled: false
  annotations: {}

volumeClaimTemplate:
  accessModes: [ "ReadWriteOnce" ]
  storageClassName: "nexus-ceph-rbd"
  resources:
    requests:
      storage: 100Gi

# 网络配置
networkHost: "0.0.0.0"

# 服务配置
service:
  enabled: true
  labels: {}
  labelsHeadless: {}
  type: ClusterIP
  nodePort: ""
  annotations: {}
  httpPortName: http
  transportPortName: transport
  loadBalancerIP: ""
  loadBalancerSourceRanges: []
  externalTrafficPolicy: ""

# 安全配置
esConfig:
  elasticsearch.yml: |
    cluster.name: nexus-elasticsearch
    network.host: 0.0.0.0
    discovery.seed_hosts: nexus-elasticsearch-master-headless
    cluster.initial_master_nodes: nexus-elasticsearch-master-0,nexus-elasticsearch-master-1,nexus-elasticsearch-master-2
    
    # 索引配置
    action.destructive_requires_name: true
    cluster.routing.allocation.disk.threshold_enabled: true
    cluster.routing.allocation.disk.watermark.low: 85%
    cluster.routing.allocation.disk.watermark.high: 90%
    cluster.routing.allocation.disk.watermark.flood_stage: 95%
    
    # 性能优化
    indices.memory.index_buffer_size: 20%
    indices.queries.cache.size: 10%
    indices.fielddata.cache.size: 20%
    
    # 日志配置
    logger.org.elasticsearch.discovery: DEBUG

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# 容忍度
tolerations: []

# 亲和性
antiAffinity: "hard"

# 健康检查
readinessProbe:
  failureThreshold: 3
  initialDelaySeconds: 10
  periodSeconds: 10
  successThreshold: 3
  timeoutSeconds: 5

# 镜像配置
image: "docker.elastic.co/elasticsearch/elasticsearch"
imageTag: "8.5.1"
imagePullPolicy: "IfNotPresent"

# Pod配置
podSecurityPolicy:
  create: false
  name: ""
  spec:
    privileged: true
    fsGroup:
      rule: RunAsAny
    runAsUser:
      rule: RunAsAny
    seLinux:
      rule: RunAsAny
    supplementalGroups:
      rule: RunAsAny
    volumes:
      - secret
      - configMap
      - persistentVolumeClaim
      - emptyDir

sysctlVmMaxMapCount: 262144

# 生命周期钩子
lifecycle:
  preStop:
    exec:
      command: ["/bin/bash", "-c", "echo 'Stopping Elasticsearch'; sleep 20"]
EOF
```

### 部署Elasticsearch主节点
```bash
# 安装Elasticsearch主节点
helm install elasticsearch-master elastic/elasticsearch \
  --namespace nexus-logging \
  --values /tmp/elasticsearch-values.yaml \
  --version 8.5.1

# 检查部署状态
kubectl get pods -n nexus-logging -l app=elasticsearch-master
kubectl get services -n nexus-logging -l app=elasticsearch-master
```

### 部署Elasticsearch数据节点
```bash
cat > /tmp/elasticsearch-data-values.yaml << EOF
# Elasticsearch数据节点配置
clusterName: "nexus-elasticsearch"
nodeGroup: "data"

# 数据节点配置
masterService: "nexus-elasticsearch-master"
roles:
  master: "false"
  ingest: "false"
  data: "true"
  remote_cluster_client: "false"

replicas: 3

# 资源配置
resources:
  requests:
    cpu: "2000m"
    memory: "4Gi"
  limits:
    cpu: "4000m"
    memory: "8Gi"

# JVM配置
esJavaOpts: "-Xmx4g -Xms4g"

# 存储配置
persistence:
  enabled: true

volumeClaimTemplate:
  accessModes: [ "ReadWriteOnce" ]
  storageClassName: "nexus-ceph-rbd"
  resources:
    requests:
      storage: 1Ti

# 网络配置
networkHost: "0.0.0.0"

# 安全配置
esConfig:
  elasticsearch.yml: |
    cluster.name: nexus-elasticsearch
    network.host: 0.0.0.0
    discovery.seed_hosts: nexus-elasticsearch-master-headless
    cluster.initial_master_nodes: nexus-elasticsearch-master-0,nexus-elasticsearch-master-1,nexus-elasticsearch-master-2
    
    # 数据节点特定配置
    node.data: true
    node.master: false
    node.ingest: false
    
    # 性能优化
    indices.memory.index_buffer_size: 30%
    indices.queries.cache.size: 15%
    indices.fielddata.cache.size: 25%

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# 亲和性
antiAffinity: "hard"

# 镜像配置
image: "docker.elastic.co/elasticsearch/elasticsearch"
imageTag: "8.5.1"
imagePullPolicy: "IfNotPresent"

sysctlVmMaxMapCount: 262144
EOF

# 安装Elasticsearch数据节点
helm install elasticsearch-data elastic/elasticsearch \
  --namespace nexus-logging \
  --values /tmp/elasticsearch-data-values.yaml \
  --version 8.5.1
```

## 安装Kibana

### 创建Kibana配置文件
```bash
cat > /tmp/kibana-values.yaml << EOF
# Kibana配置
elasticsearchHosts: "http://nexus-elasticsearch-master:9200"

replicas: 2

# 资源配置
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "1000m"
    memory: "2Gi"

# 服务配置
service:
  type: NodePort
  nodePort: 30561
  port: 5601
  labels: {}
  annotations: {}

# Kibana配置
kibanaConfig:
  kibana.yml: |
    server.name: nexus-kibana
    server.host: 0.0.0.0
    elasticsearch.hosts: ["http://nexus-elasticsearch-master:9200"]
    
    # 安全配置
    server.ssl.enabled: false
    elasticsearch.ssl.verificationMode: none
    
    # 性能配置
    elasticsearch.requestTimeout: 90000
    elasticsearch.shardTimeout: 30000
    
    # 日志配置
    logging.appenders:
      file:
        type: file
        fileName: /usr/share/kibana/logs/kibana.log
        layout:
          type: json
    logging.loggers:
      - name: http.server.response
        level: debug

# 持久化存储
persistence:
  enabled: true
  storageClassName: "nexus-ceph-rbd"
  accessModes:
    - ReadWriteOnce
  size: 50Gi

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# 亲和性
antiAffinity: "soft"

# 健康检查
healthCheckPath: "/app/kibana"

# 镜像配置
image: "docker.elastic.co/kibana/kibana"
imageTag: "8.5.1"
imagePullPolicy: "IfNotPresent"

# 环境变量
extraEnvs:
  - name: "NODE_OPTIONS"
    value: "--max-old-space-size=1800"
  - name: "ELASTICSEARCH_REQUESTTIMEOUT"
    value: "90000"
EOF

# 安装Kibana
helm install kibana elastic/kibana \
  --namespace nexus-logging \
  --values /tmp/kibana-values.yaml \
  --version 8.5.1
```

## 安装Logstash

### 创建Logstash配置文件
```bash
cat > /tmp/logstash-values.yaml << EOF
# Logstash配置
replicas: 2

# 资源配置
resources:
  requests:
    cpu: "1000m"
    memory: "2Gi"
  limits:
    cpu: "2000m"
    memory: "4Gi"

# JVM配置
logstashJavaOpts: "-Xmx2g -Xms2g"

# 持久化队列配置
persistence:
  enabled: true
  storageClassName: "nexus-ceph-rbd"
  accessModes:
    - ReadWriteOnce
  size: 100Gi

# Logstash配置文件
logstashConfig:
  logstash.yml: |
    http.host: "0.0.0.0"
    path.config: /usr/share/logstash/pipeline
    path.data: /usr/share/logstash/data
    queue.type: persisted
    queue.max_events: 0
    queue.max_bytes: 10gb
    dead_letter_queue.enable: true
    log.level: info
    xpack.monitoring.enabled: false

# Pipeline配置
logstashPipeline:
  logstash.conf: |
    input {
      beats {
        port => 5044
      }
      http {
        port => 8080
        codec => json
      }
    }
    
    filter {
      # 解析Kubernetes日志
      if [kubernetes] {
        mutate {
          add_field => { "log_source" => "kubernetes" }
        }
        
        # 解析容器日志格式
        if [kubernetes][container][name] {
          mutate {
            add_field => { "container_name" => "%{[kubernetes][container][name]}" }
            add_field => { "namespace" => "%{[kubernetes][namespace]}" }
            add_field => { "pod_name" => "%{[kubernetes][pod][name]}" }
          }
        }
      }
      
      # 解析应用日志
      if [fields][log_type] == "application" {
        grok {
          match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{DATA:logger} - %{GREEDYDATA:msg}" }
        }
        
        date {
          match => [ "timestamp", "yyyy-MM-dd HH:mm:ss.SSS" ]
        }
      }
      
      # 解析Nginx访问日志
      if [fields][log_type] == "nginx" {
        grok {
          match => { "message" => "%{NGINXACCESS}" }
        }
        
        mutate {
          convert => { "response" => "integer" }
          convert => { "bytes" => "integer" }
          convert => { "responsetime" => "float" }
        }
      }
      
      # 添加地理位置信息
      if [clientip] {
        geoip {
          source => "clientip"
          target => "geoip"
        }
      }
      
      # 清理字段
      mutate {
        remove_field => [ "host", "agent", "ecs", "input", "log" ]
      }
    }
    
    output {
      elasticsearch {
        hosts => ["nexus-elasticsearch-master:9200"]
        index => "nexus-logs-%{+YYYY.MM.dd}"
        template_name => "nexus-logs"
        template => "/usr/share/logstash/templates/nexus-logs.json"
        template_overwrite => true
      }
      
      # 调试输出（可选）
      # stdout { codec => rubydebug }
    }

# 服务配置
service:
  annotations: {}
  type: ClusterIP
  loadBalancerIP: ""
  ports:
    - name: beats
      port: 5044
      protocol: TCP
      targetPort: 5044
    - name: http
      port: 8080
      protocol: TCP
      targetPort: 8080

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# 亲和性
antiAffinity: "soft"

# 镜像配置
image: "docker.elastic.co/logstash/logstash"
imageTag: "8.5.1"
imagePullPolicy: "IfNotPresent"

# 额外的配置文件
extraVolumes:
  - name: logstash-templates
    configMap:
      name: logstash-templates

extraVolumeMounts:
  - name: logstash-templates
    mountPath: /usr/share/logstash/templates
EOF

# 创建Logstash模板配置
cat > /tmp/logstash-templates.yaml << EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: logstash-templates
  namespace: nexus-logging
data:
  nexus-logs.json: |
    {
      "index_patterns": ["nexus-logs-*"],
      "settings": {
        "number_of_shards": 3,
        "number_of_replicas": 1,
        "index.refresh_interval": "30s",
        "index.codec": "best_compression"
      },
      "mappings": {
        "properties": {
          "@timestamp": {
            "type": "date"
          },
          "message": {
            "type": "text",
            "analyzer": "standard"
          },
          "level": {
            "type": "keyword"
          },
          "logger": {
            "type": "keyword"
          },
          "container_name": {
            "type": "keyword"
          },
          "namespace": {
            "type": "keyword"
          },
          "pod_name": {
            "type": "keyword"
          },
          "log_source": {
            "type": "keyword"
          },
          "clientip": {
            "type": "ip"
          },
          "geoip": {
            "properties": {
              "location": {
                "type": "geo_point"
              },
              "country_name": {
                "type": "keyword"
              },
              "city_name": {
                "type": "keyword"
              }
            }
          }
        }
      }
    }
EOF

kubectl apply -f /tmp/logstash-templates.yaml

# 安装Logstash
helm install logstash elastic/logstash \
  --namespace nexus-logging \
  --values /tmp/logstash-values.yaml \
  --version 8.5.1
```

## 安装Filebeat

### 创建Filebeat配置文件
```bash
cat > /tmp/filebeat-values.yaml << EOF
# Filebeat DaemonSet配置
daemonset:
  enabled: true
  
  # 资源配置
  resources:
    requests:
      cpu: "100m"
      memory: "100Mi"
    limits:
      cpu: "200m"
      memory: "200Mi"
  
  # 节点选择器
  nodeSelector: {}
  
  # 容忍度
  tolerations:
    - operator: Exists
      effect: NoSchedule
  
  # 主机网络
  hostNetworking: false
  
  # 安全上下文
  securityContext:
    runAsUser: 0
    privileged: false

# Filebeat配置
filebeatConfig:
  filebeat.yml: |
    filebeat.inputs:
    - type: container
      paths:
        - /var/log/containers/*.log
      processors:
        - add_kubernetes_metadata:
            host: ${NODE_NAME}
            matchers:
            - logs_path:
                logs_path: "/var/log/containers/"
        - drop_event:
            when:
              or:
                - equals:
                    kubernetes.container.name: "filebeat"
                - equals:
                    kubernetes.container.name: "logstash"
    
    - type: log
      paths:
        - /var/log/syslog
        - /var/log/messages
        - /var/log/auth.log
      fields:
        log_type: system
      fields_under_root: true
    
    # 输出到Logstash
    output.logstash:
      hosts: ["logstash-logstash:5044"]
      loadbalance: true
      worker: 2
    
    # 处理器配置
    processors:
      - add_host_metadata:
          when.not.contains.tags: forwarded
      - add_cloud_metadata: ~
      - add_docker_metadata: ~
      - add_kubernetes_metadata: ~
    
    # 日志配置
    logging.level: info
    logging.to_files: true
    logging.files:
      path: /usr/share/filebeat/logs
      name: filebeat
      keepfiles: 7
      permissions: 0644

# 额外的卷挂载
extraVolumes:
  - name: varlibdockercontainers
    hostPath:
      path: /var/lib/docker/containers
  - name: varlog
    hostPath:
      path: /var/log
  - name: varlibkubeletpods
    hostPath:
      path: /var/lib/kubelet/pods

extraVolumeMounts:
  - name: varlibdockercontainers
    mountPath: /var/lib/docker/containers
    readOnly: true
  - name: varlog
    mountPath: /var/log
    readOnly: true
  - name: varlibkubeletpods
    mountPath: /var/lib/kubelet/pods
    readOnly: true

# 环境变量
extraEnvs:
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName

# 镜像配置
image: "docker.elastic.co/beats/filebeat"
imageTag: "8.5.1"
imagePullPolicy: "IfNotPresent"

# 服务账户
serviceAccount: "filebeat"
clusterRoleRules:
  - apiGroups: [""]
    resources:
      - nodes
      - namespaces
      - events
      - pods
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources:
      - replicasets
    verbs: ["get", "list", "watch"]
EOF

# 安装Filebeat
helm install filebeat elastic/filebeat \
  --namespace nexus-logging \
  --values /tmp/filebeat-values.yaml \
  --version 8.5.1
```

## 配置索引生命周期管理

### 创建ILM策略
```bash
# 等待Elasticsearch就绪
kubectl wait --for=condition=Ready pod -l app=elasticsearch-master -n nexus-logging --timeout=600s

# 创建索引生命周期管理策略
cat > /tmp/ilm-policy.json << EOF
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "10gb",
            "max_age": "1d"
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "set_priority": {
            "priority": 50
          },
          "allocate": {
            "number_of_replicas": 0
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "set_priority": {
            "priority": 0
          },
          "allocate": {
            "number_of_replicas": 0
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
EOF

# 应用ILM策略
kubectl exec -n nexus-logging -it nexus-elasticsearch-master-0 -- \
  curl -X PUT "localhost:9200/_ilm/policy/nexus-logs-policy" \
  -H "Content-Type: application/json" \
  -d @/tmp/ilm-policy.json
```

## 配置Kibana仪表板

### 等待Kibana就绪
```bash
# 等待Kibana Pod就绪
kubectl wait --for=condition=Ready pod -l app=kibana -n nexus-logging --timeout=600s

# 获取Kibana访问信息
KIBANA_PORT=$(kubectl get service kibana-kibana -n nexus-logging -o jsonpath='{.spec.ports[0].nodePort}')
echo "Kibana Web UI: http://kibana.nexus.local:$KIBANA_PORT"
```

### 创建索引模式和仪表板
```bash
# 创建索引模式
cat > /tmp/kibana-index-pattern.json << EOF
{
  "attributes": {
    "title": "nexus-logs-*",
    "timeFieldName": "@timestamp",
    "fields": "[{\"name\":\"@timestamp\",\"type\":\"date\",\"searchable\":true,\"aggregatable\":true},{\"name\":\"message\",\"type\":\"string\",\"searchable\":true,\"aggregatable\":false},{\"name\":\"level\",\"type\":\"string\",\"searchable\":true,\"aggregatable\":true},{\"name\":\"container_name\",\"type\":\"string\",\"searchable\":true,\"aggregatable\":true},{\"name\":\"namespace\",\"type\":\"string\",\"searchable\":true,\"aggregatable\":true},{\"name\":\"pod_name\",\"type\":\"string\",\"searchable\":true,\"aggregatable\":true}]"
  }
}
EOF

# 通过API创建索引模式
kubectl exec -n nexus-logging -it $(kubectl get pods -n nexus-logging -l app=kibana -o jsonpath='{.items[0].metadata.name}') -- \
  curl -X POST "localhost:5601/api/saved_objects/index-pattern/nexus-logs" \
  -H "Content-Type: application/json" \
  -H "kbn-xsrf: true" \
  -d @/tmp/kibana-index-pattern.json
```

## 配置日志告警

### 创建ElastAlert配置
```bash
cat > /tmp/elastalert-values.yaml << EOF
# ElastAlert配置
replicaCount: 1

image:
  repository: jertel/elastalert2
  tag: "2.5.1"
  pullPolicy: IfNotPresent

# 资源配置
resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
  limits:
    cpu: "200m"
    memory: "512Mi"

# ElastAlert配置文件
config:
  elastalert.yaml: |
    rules_folder: /opt/elastalert/rules
    run_every:
      minutes: 1
    buffer_time:
      minutes: 15
    es_host: nexus-elasticsearch-master
    es_port: 9200
    writeback_index: elastalert_status
    writeback_alias: elastalert_alerts
    alert_time_limit:
      days: 2

# 告警规则
rules:
  error_logs.yaml: |
    name: Nexus Error Logs
    type: frequency
    index: nexus-logs-*
    num_events: 10
    timeframe:
      minutes: 5
    filter:
    - term:
        level: "ERROR"
    alert:
    - "email"
    email:
    - "admin@nexus.local"
    smtp_host: "smtp.nexus.local"
    smtp_port: 587
    smtp_auth_file: "/opt/elastalert/smtp_auth.yaml"
    from_addr: "elastalert@nexus.local"
    subject: "[Nexus] Error logs detected"
    body_type: html
    html_body: |
      <h2>Nexus Error Logs Alert</h2>
      <p>Detected {0} error logs in the last 5 minutes.</p>
      <p>Time: {1}</p>
      <p>Query: {2}</p>

  pod_crash.yaml: |
    name: Nexus Pod Crash
    type: frequency
    index: nexus-logs-*
    num_events: 1
    timeframe:
      minutes: 1
    filter:
    - query:
        query_string:
          query: 'message:"CrashLoopBackOff" OR message:"Error" OR message:"Failed"'
    - term:
        log_source: "kubernetes"
    alert:
    - "email"
    email:
    - "ops@nexus.local"
    smtp_host: "smtp.nexus.local"
    smtp_port: 587
    from_addr: "elastalert@nexus.local"
    subject: "[Nexus CRITICAL] Pod crash detected"

# 持久化存储
persistence:
  enabled: true
  storageClass: "nexus-ceph-rbd"
  size: 10Gi

# 节点选择器
nodeSelector:
  nexus.io/node-type: worker

# SMTP认证配置
extraVolumes:
  - name: smtp-auth
    secret:
      secretName: elastalert-smtp-auth

extraVolumeMounts:
  - name: smtp-auth
    mountPath: /opt/elastalert/smtp_auth.yaml
    subPath: smtp_auth.yaml
EOF

# 创建SMTP认证密钥
kubectl create secret generic elastalert-smtp-auth \
  --from-literal=smtp_auth.yaml="user: elastalert@nexus.local
password: smtp_password" \
  -n nexus-logging

# 部署ElastAlert（使用自定义Helm chart或直接部署）
# helm install elastalert ./elastalert-chart --namespace nexus-logging --values /tmp/elastalert-values.yaml
```

## 配置日志备份

### 创建日志备份脚本
```bash
cat > /opt/nexus/scripts/logging-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="/opt/nexus/backup/logging"
DATE=$(date +%Y%m%d_%H%M%S)
LOGGING_NAMESPACE="nexus-logging"

# 创建备份目录
mkdir -p ${BACKUP_DIR}

# 备份Elasticsearch配置
kubectl get configmaps -n ${LOGGING_NAMESPACE} -o yaml > ${BACKUP_DIR}/elasticsearch-configmaps-${DATE}.yaml
kubectl get secrets -n ${LOGGING_NAMESPACE} -o yaml > ${BACKUP_DIR}/elasticsearch-secrets-${DATE}.yaml

# 备份Elasticsearch索引
ES_POD=$(kubectl get pods -n ${LOGGING_NAMESPACE} -l app=elasticsearch-master -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n ${LOGGING_NAMESPACE} ${ES_POD} -- \
  curl -X POST "localhost:9200/_snapshot/nexus-backup/snapshot-${DATE}" \
  -H "Content-Type: application/json" \
  -d '{"indices": "nexus-logs-*", "ignore_unavailable": true, "include_global_state": false}'

# 备份Kibana配置
KIBANA_POD=$(kubectl get pods -n ${LOGGING_NAMESPACE} -l app=kibana -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n ${LOGGING_NAMESPACE} ${KIBANA_POD} -- \
  curl -X GET "localhost:5601/api/saved_objects/_export" \
  -H "Content-Type: application/json" \
  -H "kbn-xsrf: true" \
  -d '{"type": ["dashboard", "visualization", "search", "index-pattern"]}' \
  > ${BACKUP_DIR}/kibana-objects-${DATE}.ndjson

# 清理旧备份（保留7天）
find ${BACKUP_DIR} -name "*-${DATE%_*}*" -mtime +7 -delete

echo "Logging backup completed: ${BACKUP_DIR}/*-${DATE}.*"
EOF

chmod +x /opt/nexus/scripts/logging-backup.sh

# 配置定时备份
cat > /tmp/logging-backup-cron << EOF
# Logging backup every day at 5:00 AM
0 5 * * * /opt/nexus/scripts/logging-backup.sh >> /var/log/logging-backup.log 2>&1
EOF

crontab /tmp/logging-backup-cron
```

## 性能优化

### Elasticsearch性能调优
```bash
# 更新Elasticsearch配置以提高性能
cat > /tmp/elasticsearch-performance-values.yaml << EOF
# 主节点性能优化
esConfig:
  elasticsearch.yml: |
    cluster.name: nexus-elasticsearch
    network.host: 0.0.0.0
    discovery.seed_hosts: nexus-elasticsearch-master-headless
    cluster.initial_master_nodes: nexus-elasticsearch-master-0,nexus-elasticsearch-master-1,nexus-elasticsearch-master-2
    
    # 性能优化配置
    indices.memory.index_buffer_size: 30%
    indices.queries.cache.size: 20%
    indices.fielddata.cache.size: 30%
    
    # 线程池优化
    thread_pool.write.queue_size: 1000
    thread_pool.search.queue_size: 1000
    
    # 刷新间隔优化
    index.refresh_interval: 30s
    
    # 合并策略优化
    index.merge.policy.max_merge_at_once: 5
    index.merge.policy.segments_per_tier: 5
    
    # 压缩优化
    index.codec: best_compression

# 增加资源限制
resources:
  requests:
    cpu: "2000m"
    memory: "4Gi"
  limits:
    cpu: "4000m"
    memory: "8Gi"

# JVM优化
esJavaOpts: "-Xmx4g -Xms4g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
EOF

# 升级Elasticsearch配置
helm upgrade elasticsearch-master elastic/elasticsearch \
  --namespace nexus-logging \
  --values /tmp/elasticsearch-values.yaml \
  --values /tmp/elasticsearch-performance-values.yaml
```

### Logstash性能调优
```bash
# 更新Logstash配置以提高性能
cat > /tmp/logstash-performance-values.yaml << EOF
# 增加副本数
replicas: 3

# 增加资源限制
resources:
  requests:
    cpu: "2000m"
    memory: "4Gi"
  limits:
    cpu: "4000m"
    memory: "8Gi"

# JVM优化
logstashJavaOpts: "-Xmx4g -Xms4g -XX:+UseG1GC"

# Pipeline优化
logstashConfig:
  logstash.yml: |
    http.host: "0.0.0.0"
    path.config: /usr/share/logstash/pipeline
    path.data: /usr/share/logstash/data
    queue.type: persisted
    queue.max_events: 0
    queue.max_bytes: 20gb
    pipeline.workers: 4
    pipeline.batch.size: 2000
    pipeline.batch.delay: 50
    dead_letter_queue.enable: true
    log.level: info
EOF

# 升级Logstash配置
helm upgrade logstash elastic/logstash \
  --namespace nexus-logging \
  --values /tmp/logstash-values.yaml \
  --values /tmp/logstash-performance-values.yaml
```

## 故障排查

### 常见问题及解决方案

#### 1. Elasticsearch集群无法启动
```bash
# 检查Pod状态
kubectl get pods -n nexus-logging -l app=elasticsearch-master

# 检查日志
kubectl logs -n nexus-logging -l app=elasticsearch-master

# 检查存储
kubectl get pvc -n nexus-logging
kubectl describe pvc elasticsearch-master-pvc-0 -n nexus-logging

# 检查集群状态
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X GET "localhost:9200/_cluster/health?pretty"
```

#### 2. Kibana无法连接Elasticsearch
```bash
# 检查Kibana配置
kubectl get configmap kibana-kibana-config -n nexus-logging -o yaml

# 检查网络连通性
kubectl exec -n nexus-logging -it $(kubectl get pods -n nexus-logging -l app=kibana -o jsonpath='{.items[0].metadata.name}') -- \
  curl -X GET "nexus-elasticsearch-master:9200/_cluster/health"

# 重启Kibana
kubectl rollout restart deployment kibana-kibana -n nexus-logging
```

#### 3. 日志数据丢失
```bash
# 检查Filebeat状态
kubectl get pods -n nexus-logging -l app=filebeat

# 检查Logstash处理状态
kubectl logs -n nexus-logging -l app=logstash

# 检查Elasticsearch索引
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X GET "localhost:9200/_cat/indices/nexus-logs-*?v"

# 检查磁盘空间
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- df -h
```

#### 4. 日志解析错误
```bash
# 检查Logstash解析规则
kubectl get configmap logstash-logstash-pipeline -n nexus-logging -o yaml

# 查看解析错误
kubectl logs -n nexus-logging -l app=logstash | grep -i error

# 测试Grok模式
kubectl exec -n nexus-logging -it $(kubectl get pods -n nexus-logging -l app=logstash -o jsonpath='{.items[0].metadata.name}') -- \
  /usr/share/logstash/bin/logstash --config.test_and_exit --path.config /usr/share/logstash/pipeline
```

### 日志系统维护操作
```bash
# 清理旧索引
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X DELETE "localhost:9200/nexus-logs-$(date -d '30 days ago' +%Y.%m.%d)"

# 强制合并索引
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X POST "localhost:9200/nexus-logs-*/_forcemerge?max_num_segments=1"

# 重新平衡分片
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X POST "localhost:9200/_cluster/reroute?retry_failed=true"
```

## 验证日志系统

### 最终验证检查清单
```bash
# 1. 检查所有日志组件状态
kubectl get pods -n nexus-logging

# 2. 检查服务状态
kubectl get services -n nexus-logging

# 3. 检查存储状态
kubectl get pvc -n nexus-logging

# 4. 测试Elasticsearch集群
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X GET "localhost:9200/_cluster/health?pretty"

# 5. 测试Kibana访问
KIBANA_PORT=$(kubectl get service kibana-kibana -n nexus-logging -o jsonpath='{.spec.ports[0].nodePort}')
curl -I http://kibana.nexus.local:$KIBANA_PORT

# 6. 检查日志收集
kubectl logs -n nexus-logging -l app=filebeat | head -20

# 7. 检查日志处理
kubectl logs -n nexus-logging -l app=logstash | head -20

# 8. 验证索引创建
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X GET "localhost:9200/_cat/indices/nexus-logs-*?v"

# 9. 测试日志查询
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -X GET "localhost:9200/nexus-logs-*/_search?size=5&pretty"
```

### 日志系统健康检查
```bash
# 创建日志系统健康检查脚本
cat > /opt/nexus/scripts/logging-health-check.sh << 'EOF'
#!/bin/bash

echo "=== Nexus Logging System Health Check ==="
echo "Date: $(date)"
echo

# 检查Elasticsearch集群状态
echo "=== Elasticsearch Cluster Status ==="
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -s -X GET "localhost:9200/_cluster/health?pretty"

# 检查索引状态
echo "=== Elasticsearch Indices ==="
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -s -X GET "localhost:9200/_cat/indices/nexus-logs-*?v"

# 检查Kibana状态
echo "=== Kibana Status ==="
kubectl get pods -n nexus-logging -l app=kibana

# 检查Logstash状态
echo "=== Logstash Status ==="
kubectl get pods -n nexus-logging -l app=logstash

# 检查Filebeat状态
echo "=== Filebeat Status ==="
kubectl get pods -n nexus-logging -l app=filebeat

# 检查存储使用情况
echo "=== Storage Usage ==="
kubectl get pvc -n nexus-logging

# 检查最近的日志
echo "=== Recent Logs Sample ==="
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -s -X GET "localhost:9200/nexus-logs-*/_search?size=3&sort=@timestamp:desc&pretty" | \
  jq '.hits.hits[]._source | {timestamp: ."@timestamp", level: .level, message: .message}'

echo "=== Health Check Completed ==="
EOF

chmod +x /opt/nexus/scripts/logging-health-check.sh
```

### 性能监控
```bash
# 创建日志系统性能监控脚本
cat > /opt/nexus/scripts/logging-performance-monitor.sh << 'EOF'
#!/bin/bash

echo "=== Nexus Logging System Performance Monitor ==="
echo "Date: $(date)"
echo

# Elasticsearch性能指标
echo "=== Elasticsearch Performance ==="
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -s -X GET "localhost:9200/_nodes/stats?pretty" | \
  jq '.nodes | to_entries[] | {name: .value.name, heap_used: .value.jvm.mem.heap_used_percent, cpu: .value.os.cpu.percent}'

# 索引大小统计
echo "=== Index Size Statistics ==="
kubectl exec -n nexus-logging nexus-elasticsearch-master-0 -- \
  curl -s -X GET "localhost:9200/_cat/indices/nexus-logs-*?h=index,docs.count,store.size&s=index"

# Logstash处理统计
echo "=== Logstash Processing Stats ==="
kubectl exec -n nexus-logging $(kubectl get pods -n nexus-logging -l app=logstash -o jsonpath='{.items[0].metadata.name}') -- \
  curl -s -X GET "localhost:9600/_node/stats/pipeline" | \
  jq '.pipeline.main.events'

echo "=== Performance Monitor Completed ==="
EOF

chmod +x /opt/nexus/scripts/logging-performance-monitor.sh
```

## 下一步
完成日志系统部署后，继续执行[步骤4：API网关部署](step-04-api-gateway.md)。

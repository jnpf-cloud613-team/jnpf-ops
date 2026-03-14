# JNPF Ops - 运维配置

## 部署架构

```
Ubuntu Docker
├── 基础设施
│   ├── Nexus (8081) - Maven 私服
│   └── Jenkins (8080) - CI/CD
├── 核心中间件
│   ├── MySQL (3306) - 业务数据库（共用）
│   ├── Redis (6379) - 缓存（共用）
│   ├── Nacos (8848) - 注册中心 + 配置中心
│   └── RocketMQ (9876/10911) - 消息队列
├── 可选中间件
│   ├── Sentinel (8858) - 熔断限流
│   ├── XXL-JOB (9999) - 任务调度
│   ├── MinIO (9000/9001) - 文件存储
│   ├── Seata (8091) - 分布式事务
│   └── SkyWalking (11800) - 链路追踪
└── 微服务（按优先级启动）
    ├── P0: gateway, oauth, system, permission
    ├── P1: visualdev, workflow, file, message, scheduletask
    └── P2: visualdata, app, extend, example, provider
```

## 部署步骤

### 1. 部署基础设施

```bash
# 上传 docker-compose.yml 到 Ubuntu
scp docker-compose.yml leey@100.77.128.110:~/jnpf/

# 部署 Nexus 和 Jenkins
cd ~/jnpf
docker-compose up -d nexus jenkins
```

### 2. 部署中间件

```bash
# 部署核心中间件
docker-compose up -d mysql redis nacos rocketmq-nameserver rocketmq-broker

# 初始化数据库
mysql -u root -p < sql/nacos/jnpf_nacos_mysql.sql
mysql -u root -p < sql/jnpf_init.sql
# ... 其他数据库

# 部署可选中间件
docker-compose up -d sentinel xxl-job minio seata
```

### 3. 配置 Nacos

```bash
# 访问 http://100.77.128.110:8848/nacos
# 账号: nacos / nacos

# 1. 创建命名空间: develop
# 2. 导入配置: nacos_config_export_develop_xxx.zip
# 3. 修改配置
#    - datasource.yaml: 数据库、Redis
#    - mq.yaml: 消息队列
#    - router.yaml: 网关路由
```

### 4. 部署微服务

```bash
# P0 - 核心服务
docker-compose up -d jnpf-gateway jnpf-oauth jnpf-system jnpf-permission

# P1 - 业务服务
docker-compose up -d jnpf-visualdev jnpf-workflow jnpf-file jnpf-message jnpf-scheduletask

# P2 - 扩展服务
docker-compose up -d jnpf-visualdata jnpf-app jnpf-extend jnpf-example jnpf-provider
```

### 5. 部署前端

```bash
# 构建前端
cd jnpf-web-admin
pnpm install
pnpm build

# 部署到 Nginx
docker-compose up -d nginx
```

## 端口规划

| 端口范围 | 用途 |
|---------|------|
| 30000-30100 | JNPF 微服务 |
| 8080-8090 | 基础设施（Jenkins、Nexus） |
| 8848-8858 | Nacos、Sentinel |
| 9000-9999 | 可选中间件 |
| 3306 | MySQL（共用） |
| 6379 | Redis（共用） |

## 监控

- **Nacos:** http://100.77.128.110:8848/nacos
- **Sentinel:** http://100.77.128.110:8858
- **RocketMQ:** http://100.77.128.110:8180
- **MinIO:** http://100.77.128.110:9001
- **Jenkins:** http://100.77.128.110:8080
- **Nexus:** http://100.77.128.110:8081

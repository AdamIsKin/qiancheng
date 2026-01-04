# hm-dianping-microservice

自研微服务架构本地生活点评系统

## 📋 项目简介

基于Spring Cloud Alibaba的微服务架构本地生活点评系统，采用领域驱动设计（DDD）思想，实现高可用、高性能、可扩展的分布式系统。

## 🏗️ 项目结构

```
hm-dianping-microservice/
├── pom.xml                          # 父POM（版本管理）
├── hm-dianping-common/              # 公共模块
│   ├── hm-dianping-common-core/     # 核心工具类
│   └── hm-dianping-common-feign/    # Feign客户端
├── hm-dianping-gateway/             # 网关服务
├── hm-dianping-user-service/        # 用户服务
├── hm-dianping-shop-service/        # 商铺服务
├── hm-dianping-voucher-service/     # 优惠券服务
├── hm-dianping-order-service/       # 订单服务
├── hm-dianping-content-service/     # 内容服务
└── hm-dianping-social-service/      # 社交服务
```

## 🏛️ 架构部署图

```
┌─────────────────────────────────────────────────────────┐
│                     基础设施层                            │
├─────────────────────────────────────────────────────────┤
│  MySQL集群  │  Redis集群  │  RocketMQ  │  Nacos集群    │
│  Seata      │  Canal      │  Sentinel  │  SkyWalking   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     网关层                               │
├─────────────────────────────────────────────────────────┤
│         Spring Cloud Gateway (8080)                      │
│         - 路由转发                                       │
│         - 统一鉴权                                       │
│         - 限流熔断                                       │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     服务层                               │
├──────────┬──────────┬──────────┬──────────┬──────────┐
│ 用户服务  │ 商铺服务  │ 优惠券服务│ 订单服务  │ 内容服务  │
│ (8081)   │ (8082)   │ (8083)   │ (8084)   │ (8085)   │
└──────────┴──────────┴──────────┴──────────┴──────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     监控层                               │
├─────────────────────────────────────────────────────────┤
│  Prometheus + Grafana  │  SkyWalking  │  Sentinel Dashboard│
└─────────────────────────────────────────────────────────┘
```

## 🛠️ 技术栈版本

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.6.13 | 稳定版本 |
| Spring Cloud | 2021.0.5 | 与Spring Boot兼容 |
| Spring Cloud Alibaba | 2021.0.5.0 | 与Spring Cloud兼容 |
| Nacos | 2.2.0 | 注册中心、配置中心 |
| Seata | 1.6.1 | 分布式事务 |
| Sentinel | 1.8.6 | 限流熔断 |
| RocketMQ | 4.9.4 | 消息队列 |
| Canal | 1.1.6 | 数据同步 |
| SkyWalking | 8.15.0 | 链路追踪 |
| MyBatis Plus | 3.5.3 | ORM框架 |
| Redisson | 3.18.0 | Redis客户端 |

## 📦 核心模块说明

### 基础设施层
- **MySQL集群**: 主数据库，各服务独立数据库
- **Redis集群**: 缓存、分布式锁、Session存储
- **RocketMQ**: 异步消息队列，实现最终一致性
- **Nacos集群**: 服务注册发现、配置中心
- **Seata**: 分布式事务管理
- **Canal**: MySQL binlog增量订阅，实现数据同步
- **Sentinel**: 流量控制、熔断降级
- **SkyWalking**: 分布式链路追踪

### 网关层
- **Spring Cloud Gateway**: API网关，统一入口
  - 路由转发：根据路径转发到对应服务
  - 统一鉴权：JWT Token验证
  - 限流熔断：Sentinel集成

### 服务层
- **用户服务 (8081)**: 用户注册、登录、信息管理
- **商铺服务 (8082)**: 商铺信息管理、查询
- **优惠券服务 (8083)**: 优惠券管理、秒杀券、库存管理
- **订单服务 (8084)**: 订单创建、秒杀下单、订单管理
- **内容服务 (8085)**: 博客发布、评论、点赞
- **社交服务 (8086)**: 关注关系、共同关注

### 监控层
- **Prometheus + Grafana**: 指标监控、可视化
- **SkyWalking**: 分布式链路追踪、性能分析
- **Sentinel Dashboard**: 流量控制、熔断规则配置

## 🚀 快速开始

### 环境要求
- JDK 1.8+
- Maven 3.6+
- MySQL 5.7+
- Redis 6.0+
- RocketMQ 4.9+
- Nacos 2.2+

### 启动步骤
1. 启动基础设施服务（MySQL、Redis、RocketMQ、Nacos）
2. 启动Seata Server
3. 启动Canal Server
4. 启动各业务服务
5. 启动网关服务

## 📝 接口规范

- **GET**: 仅用于根据ID查询单个资源
- **POST**: 其他所有操作（查询列表、创建、更新、删除等）

统一响应格式：
{
    "errno": 0,
    "errmsg": "success",
    "data": {},
    "trace_id": "1a2b3c4d5e6f7g8h9i0j"
}
**字段说明：**
- `errno`: 错误码，0表示成功，非0表示失败
- `errmsg`: 错误消息，成功时为"success"，失败时为具体错误信息
- `data`: 响应数据，成功时包含业务数据，失败时为null
- `trace_id`: SkyWalking分布式链路追踪ID，用于问题排查和日志关联

## 🔗 相关文档

- [接口设计文档](./docs/api-design.md)
- [数据库设计文档](./docs/database-design.md)
- [部署文档](./docs/deployment.md)

## 📄 License

MIT License

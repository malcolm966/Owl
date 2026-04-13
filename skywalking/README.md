# Apache SkyWalking 配置

本目录包含 SkyWalking OAP（Observability Analysis Platform）服务端的配置文件。

## 目录结构

```
skywalking/
├── config/
│   ├── application.yml     # OAP 核心配置（存储、模块等）
│   └── alarm-settings.yml  # 告警规则配置
└── oal/                    # OAL（可观测性分析语言）自定义脚本
    └── custom.oal
```

## 核心组件

### OAP Server（分析服务）

SkyWalking 的核心，负责：
- 接收 Agent 上报的链路追踪数据（gRPC 端口 11800）
- 提供 REST 查询接口供 Grafana 调用（HTTP 端口 12800）
- 聚合计算指标（请求量、响应时间、错误率等）

### 存储后端

开发/测试环境默认使用内置 H2（内存），生产环境建议切换：

| 存储 | 适用场景 |
|------|----------|
| H2（默认） | 本地开发，重启后数据清空 |
| Elasticsearch | 推荐生产环境，强大全文索引 |
| BanyanDB | SkyWalking 原生存储，轻量化部署 |

切换存储方式修改 `config/application.yml` 中的 `storage` 部分。

## Agent 接入端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 11800 | gRPC | Java Agent / .NET Agent 数据上报 |
| 12800 | HTTP | REST API（Grafana 查询 / 前端 JS Agent 上报） |

## 告警规则

`config/alarm-settings.yml` 中定义告警规则，触发后可通过以下方式通知：
- Webhook（推荐，对接企业微信/钉钉/Slack）
- Email
- PagerDuty

## 常用 OAP REST API

```bash
# 查询所有服务
curl http://localhost:12800/graphql -d '{"query": "{ getAllServices(duration: {start: \"2024-01-01 0000\", end: \"2024-12-31 2359\", step: DAY}) { id name } }"}'
```

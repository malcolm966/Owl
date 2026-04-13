# Owl - 全栈监控平台

基于 **Apache SkyWalking** + **Grafana** 构建的全栈可观测性平台，用于监控 Java 后端与 JavaScript 前端应用。

## 架构概览

```
┌─────────────────────────────────────────────────────────┐
│                      Grafana (UI)                        │
│              可视化仪表盘 / 告警管理                        │
└────────────────────────┬────────────────────────────────┘
                         │ 查询
┌────────────────────────▼────────────────────────────────┐
│               Apache SkyWalking OAP Server               │
│           链路追踪 / 指标聚合 / 日志分析                    │
└──────────┬──────────────────────────────┬───────────────┘
           │ Java Agent (gRPC)            │ JS Agent (HTTP)
┌──────────▼──────────┐       ┌───────────▼───────────────┐
│   Java 后端服务      │       │     JavaScript 前端        │
│  (Spring Boot)      │       │   (Browser / Node.js)     │
└─────────────────────┘       └───────────────────────────┘
```

## 目录结构

```
Owl/
├── grafana/          # Grafana 配置、仪表盘、数据源
├── skywalking/       # SkyWalking OAP 及 UI 配置
├── agents/           # SkyWalking Agent 下载与配置
├── demo-app/         # 演示应用（用于生成测试数据）
│   ├── backend/      # Spring Boot 后端
│   └── frontend/     # JavaScript 前端
├── docs/             # 项目文档
└── scripts/          # 部署 & 运维脚本
```

## 快速开始

```bash
# 1. 启动基础设施（SkyWalking + Grafana）
docker-compose up -d

# 2. 启动演示应用生成测试数据
cd demo-app && docker-compose up -d

# 3. 访问 Grafana
open http://localhost:3000  # admin / admin
```

## 组件版本

| 组件 | 版本 | 说明 |
|------|------|------|
| Apache SkyWalking OAP | 9.x | 后端分析服务 |
| Apache SkyWalking UI | 9.x | SkyWalking 原生 UI |
| Grafana | 10.x | 可视化 UI |
| SkyWalking Java Agent | 9.x | Java 应用探针 |
| skywalking-client-js | 0.x | 前端浏览器探针 |

## 端口说明

| 端口 | 服务 | 说明 |
|------|------|------|
| 3000 | Grafana | Web UI |
| 8080 | SkyWalking UI | 原生 UI |
| 11800 | SkyWalking OAP | gRPC（Java Agent 上报） |
| 12800 | SkyWalking OAP | HTTP REST API |
| 8088 | Demo Backend | Spring Boot 演示服务 |
| 5173 | Demo Frontend | 前端演示页面 |

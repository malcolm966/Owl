# Grafana 配置

本目录包含 Grafana 的所有配置，通过 **Provisioning（预配置）** 机制实现配置即代码，避免手动操作。

## 目录结构

```
grafana/
├── provisioning/
│   ├── datasources/        # 数据源配置（自动加载）
│   │   └── skywalking.yml  # SkyWalking 数据源
│   └── dashboards/
│       ├── dashboard.yml   # 仪表盘加载配置
│       └── *.json          # 仪表盘 JSON 定义
├── dashboards/             # 手动导出的仪表盘备份
└── grafana.ini             # Grafana 主配置（可选覆盖）
```

## 数据源

Grafana 通过以下方式连接 SkyWalking：

- **SkyWalking 官方 Grafana 插件**（`apache-skywalking-datasource`）
- 连接地址：`http://skywalking-oap:12800`（Docker 内网）

## 仪表盘说明

| 文件 | 内容 |
|------|------|
| `java-service.json` | Java 服务 JVM 指标、请求量、错误率 |
| `frontend.json` | 前端页面性能、JS 错误、用户行为 |
| `topology.json` | 服务拓扑图 |
| `alerts.json` | 告警规则概览 |

## Provisioning 机制

Grafana 启动时会自动读取 `provisioning/` 目录：

- **datasources/**：自动注册数据源，无需手动添加
- **dashboards/**：自动导入仪表盘 JSON 文件

修改配置后重启 Grafana 容器即可生效：

```bash
docker-compose restart grafana
```

## 访问

- URL: http://localhost:3000
- 默认账号: `admin` / `admin`（首次登录需修改密码）

# Scripts - 运维脚本

本目录存放项目部署、维护和调试相关的脚本。

## 脚本列表

| 脚本 | 说明 |
|------|------|
| `start.sh` | 启动完整监控平台 |
| `stop.sh` | 停止所有服务 |
| `health-check.sh` | 检查各组件健康状态 |
| `export-dashboards.sh` | 导出 Grafana 仪表盘到 JSON 文件 |
| `load-test.sh` | 对 Demo 应用发起压力测试（生成测试数据） |

## 使用方式

```bash
# 添加执行权限
chmod +x scripts/*.sh

# 启动平台
./scripts/start.sh

# 检查服务状态
./scripts/health-check.sh

# 生成测试数据（持续 5 分钟）
./scripts/load-test.sh --duration 5m
```

## health-check.sh 检查项

- SkyWalking OAP 是否就绪（`/actuator/health`）
- Grafana 是否可访问
- Demo Backend 是否运行中
- Agent 是否成功连接到 OAP（查看 OAP 中是否有服务注册）

## load-test.sh 说明

使用 `curl` 或 `wrk` 对后端接口持续发送请求，以便在 Grafana 中看到有意义的监控图表。

发送的请求比例：
- 70% 正常请求（`/api/users`）
- 20% 慢请求（`/api/slow`）
- 10% 错误请求（`/api/error`）

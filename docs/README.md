# 项目文档

本目录存放项目相关的设计文档、操作手册和参考资料。

## 文档列表

| 文件 | 内容 |
|------|------|
| `architecture.md` | 系统架构设计说明 |
| `getting-started.md` | 快速上手指南 |
| `grafana-dashboards.md` | Grafana 仪表盘使用说明 |
| `alerting.md` | 告警规则配置指南 |
| `faq.md` | 常见问题与解决方案 |

## 监控体系说明

### 可观测性三大支柱

本项目实现了可观测性（Observability）的三大支柱：

```
┌──────────────────────────────────────────────────────┐
│                  可观测性三大支柱                       │
├───────────────┬──────────────────┬───────────────────┤
│   Traces      │     Metrics      │      Logs         │
│   链路追踪    │     指标监控      │     日志分析       │
│               │                  │                   │
│ 请求在各服务  │ 响应时间/错误率/ │ 结构化日志，       │
│ 间的完整路径  │ 吞吐量/JVM 指标  │ 关联 TraceID      │
└───────────────┴──────────────────┴───────────────────┘
```

### 数据流向

```
应用（Java/JS）
    │
    │ Agent 采集（无侵入）
    ▼
SkyWalking OAP（聚合分析）
    │
    │ GraphQL / REST API
    ▼
Grafana（可视化展示）
    │
    │ 告警规则
    ▼
通知渠道（Webhook / Email）
```

## 参考链接

- [Apache SkyWalking 官方文档](https://skywalking.apache.org/docs/)
- [Grafana 官方文档](https://grafana.com/docs/)
- [skywalking-client-js GitHub](https://github.com/apache/skywalking-client-js)
- [SkyWalking Java Agent 插件列表](https://skywalking.apache.org/docs/skywalking-java/latest/en/setup/service-agent/java-agent/supported-list/)

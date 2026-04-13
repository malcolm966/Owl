# SkyWalking Agents

本目录管理各语言/平台的 SkyWalking 探针（Agent）配置与说明。

## 目录结构

```
agents/
├── java/               # Java Agent 配置
│   ├── README.md
│   └── agent.config    # Agent 配置模板
└── js/                 # 前端 JS Agent 配置
    ├── README.md
    └── sw.config.js    # 浏览器端配置示例
```

## Java Agent

适用于所有 JVM 语言（Java、Kotlin、Scala）。

**接入方式：** 无侵入，通过 JVM 启动参数注入：

```bash
java -javaagent:/path/to/skywalking-agent.jar \
     -Dskywalking.agent.service_name=my-service \
     -Dskywalking.collector.backend_service=localhost:11800 \
     -jar app.jar
```

支持自动追踪的框架（无需改代码）：
- Spring Boot / Spring MVC / Spring WebFlux
- MyBatis / Hibernate / JPA
- MySQL / PostgreSQL / Redis / MongoDB
- Kafka / RocketMQ / RabbitMQ
- Feign / OpenFeign / RestTemplate
- gRPC / Dubbo

详见 `java/README.md`

## JavaScript Agent（浏览器端）

通过 `skywalking-client-js` SDK 追踪浏览器端性能与错误。

**接入方式：**

```bash
npm install skywalking-client-js
```

```javascript
import ClientMonitor from 'skywalking-client-js';

ClientMonitor.register({
  collector: 'http://localhost:12800',
  service: 'my-frontend',
  pagePath: window.location.pathname,
  serviceVersion: 'v1.0.0',
});
```

监控指标包括：
- 页面加载时间（FCP、LCP、TTFB）
- JS 错误堆栈
- Ajax / Fetch 请求追踪
- 资源加载性能

详见 `js/README.md`

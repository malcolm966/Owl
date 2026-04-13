# Java Agent 配置

## 下载 Agent

从 SkyWalking 官方下载，或使用 Docker 镜像中内置的版本：

```bash
# 方式一：直接下载
wget https://archive.apache.org/dist/skywalking/java-agent/9.3.0/apache-skywalking-java-agent-9.3.0.tgz
tar -xzf apache-skywalking-java-agent-9.3.0.tgz

# 方式二：从 Docker 镜像复制（推荐在 CI/CD 中使用）
docker cp $(docker create apache/skywalking-java-agent:9.3.0-java17):/skywalking/agent ./agent
```

## 目录结构（解压后）

```
skywalking-agent/
├── skywalking-agent.jar     # 主 Agent JAR
├── config/
│   └── agent.config         # 配置文件
├── plugins/                 # 内置插件（自动激活）
└── optional-plugins/        # 可选插件（按需复制到 plugins/）
```

## 关键配置项（agent.config）

```properties
# 服务名（在 SkyWalking / Grafana 中显示的名称）
agent.service_name=${SW_AGENT_NAME:my-service}

# OAP 服务地址
collector.backend_service=${SW_AGENT_COLLECTOR_BACKEND_SERVICES:localhost:11800}

# 采样率（0~10000，10000 = 100%）
agent.sample_n_per_3_secs=${SW_AGENT_SAMPLE:-1}

# 日志级别
logging.level=${SW_LOGGING_LEVEL:INFO}
```

## Spring Boot 集成示例

### 方式一：JVM 参数（推荐）

```bash
java -javaagent:./skywalking-agent/skywalking-agent.jar \
     -DSW_AGENT_NAME=demo-backend \
     -DSW_AGENT_COLLECTOR_BACKEND_SERVICES=localhost:11800 \
     -jar demo-backend.jar
```

### 方式二：Docker 中使用

```dockerfile
FROM apache/skywalking-java-agent:9.3.0-java17 AS skywalking
FROM eclipse-temurin:17-jre

COPY --from=skywalking /skywalking/agent /skywalking/agent
COPY target/app.jar /app.jar

ENTRYPOINT ["java", \
  "-javaagent:/skywalking/agent/skywalking-agent.jar", \
  "-jar", "/app.jar"]
```

## 常见问题

**Q: Agent 已启动但 SkyWalking 看不到数据？**
- 确认 OAP 地址和端口（11800）可达
- 查看应用启动日志中是否有 `[SkyWalking]` 前缀的日志
- 确认服务有实际 HTTP 请求进入（Agent 在有流量时才上报）

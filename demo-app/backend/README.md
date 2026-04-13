# Demo Backend - Spring Boot 演示服务

基于 Spring Boot 3.x 的演示后端，已集成 SkyWalking Java Agent，用于生成链路追踪测试数据。

## 技术栈

- Java 17
- Spring Boot 3.x
- Spring Web MVC
- Spring Data JPA
- H2 内存数据库（开发用）
- SkyWalking Java Agent 9.x

## 项目结构

```
backend/
├── src/
│   └── main/
│       ├── java/com/owl/demo/
│       │   ├── DemoApplication.java
│       │   ├── controller/         # REST 控制器
│       │   ├── service/            # 业务逻辑
│       │   ├── repository/         # 数据访问层
│       │   └── entity/             # 数据实体
│       └── resources/
│           ├── application.yml     # 应用配置
│           └── data.sql            # 初始化数据
├── Dockerfile
└── pom.xml
```

## 本地开发

### 前置要求

- JDK 17+
- Maven 3.8+

### 启动方式

**方式一：不挂 Agent（无监控数据）**

```bash
cd demo-app/backend
mvn spring-boot:run
```

**方式二：挂载 SkyWalking Agent（推荐）**

```bash
# 先下载 Agent（参考 agents/java/README.md）
mvn spring-boot:run \
  -Dspring-boot.run.jvmArguments="-javaagent:../../agents/java/skywalking-agent/skywalking-agent.jar -DSW_AGENT_NAME=demo-backend -DSW_AGENT_COLLECTOR_BACKEND_SERVICES=localhost:11800"
```

### 验证接口

```bash
# 正常接口
curl http://localhost:8088/api/users

# 模拟慢请求
curl http://localhost:8088/api/slow

# 模拟错误
curl http://localhost:8088/api/error
```

## Docker 构建

```bash
# 构建镜像
docker build -t owl-demo-backend .

# 运行（挂载 Agent）
docker run -p 8088:8088 \
  -e SW_AGENT_COLLECTOR_BACKEND_SERVICES=skywalking-oap:11800 \
  owl-demo-backend
```

## 关键依赖（pom.xml）

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <!-- SkyWalking 工具包（可选，用于手动埋点） -->
    <dependency>
        <groupId>org.apache.skywalking</groupId>
        <artifactId>apm-toolkit-trace</artifactId>
        <version>9.3.0</version>
    </dependency>
</dependencies>
```

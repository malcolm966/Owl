# Demo App - 演示应用

用于生成真实的链路追踪数据，验证监控平台配置是否正确。

## 目录结构

```
demo-app/
├── backend/            # Spring Boot 后端服务
│   ├── src/
│   ├── pom.xml
│   └── README.md
├── frontend/           # JavaScript 前端
│   ├── src/
│   ├── package.json
│   └── README.md
└── docker-compose.yml  # 一键启动演示应用
```

## 功能说明

### 后端（Spring Boot）

提供以下接口用于产生不同类型的监控数据：

| 接口 | 说明 | 产生的数据 |
|------|------|-----------|
| `GET /api/users` | 查询用户列表（含 DB 查询） | 数据库追踪 |
| `GET /api/slow` | 模拟慢接口（2~5s 延迟） | 响应时间指标 |
| `GET /api/error` | 模拟 500 错误 | 错误率指标 |
| `POST /api/orders` | 创建订单（多服务调用） | 链路追踪 |

### 前端（JavaScript）

- 模拟用户操作，自动发起 Ajax 请求
- 触发 JS 错误，上报错误堆栈
- 展示页面加载性能数据

## 快速启动

```bash
# 确保监控平台已启动（根目录 docker-compose.yml）
cd /path/to/Owl && docker-compose up -d

# 启动演示应用
cd demo-app
docker-compose up -d

# 查看日志
docker-compose logs -f backend
```

## 服务地址

| 服务 | 地址 |
|------|------|
| 后端 API | http://localhost:8088 |
| 前端页面 | http://localhost:5173 |
| API 文档 | http://localhost:8088/swagger-ui.html |

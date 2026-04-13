# Demo Frontend - JavaScript 前端演示

基于原生 JavaScript（或 Vite + Vue）的前端演示页面，集成 `skywalking-client-js`，用于生成浏览器端监控数据。

## 技术栈

- Vite 5.x（构建工具）
- Vue 3（可选，也可纯 JS）
- skywalking-client-js（浏览器监控 SDK）
- Axios（HTTP 请求）

## 项目结构

```
frontend/
├── src/
│   ├── main.js           # 入口，初始化 SkyWalking 监控
│   ├── App.vue           # 根组件
│   ├── views/
│   │   ├── Home.vue      # 首页（触发正常请求）
│   │   └── Test.vue      # 测试页（触发慢/错误请求）
│   └── api/
│       └── index.js      # API 请求封装
├── index.html
├── vite.config.js
└── package.json
```

## 本地开发

```bash
cd demo-app/frontend

# 安装依赖
npm install

# 启动开发服务器（默认端口 5173）
npm run dev
```

## SkyWalking 初始化（main.js）

```javascript
import ClientMonitor from 'skywalking-client-js';

// 初始化监控（应在应用启动最早期调用）
ClientMonitor.register({
  collector: import.meta.env.VITE_SW_COLLECTOR || 'http://localhost:12800',
  service: 'demo-frontend',
  serviceVersion: '1.0.0',
  pagePath: window.location.pathname,
  enableSPA: true,
});
```

## 环境变量（.env.local）

```env
# SkyWalking OAP 地址
VITE_SW_COLLECTOR=http://localhost:12800

# 后端 API 地址
VITE_API_BASE_URL=http://localhost:8088
```

## 测试场景

页面提供以下按钮触发不同测试场景：

| 场景 | 操作 | 预期监控数据 |
|------|------|------------|
| 正常请求 | 点击"查询用户" | Ajax 请求追踪，正常响应时间 |
| 慢请求 | 点击"慢接口测试" | 响应时间 > 2s 告警触发 |
| 错误请求 | 点击"触发错误" | Ajax 错误 + JS 错误堆栈 |
| 页面跳转 | 切换路由 | 页面 PV 上报 |

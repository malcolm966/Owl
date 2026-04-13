# JavaScript Agent（浏览器端）配置

使用 `skywalking-client-js` 对浏览器端进行监控，追踪页面性能、JS 异常和 AJAX 请求。

## 安装

```bash
npm install skywalking-client-js
# 或
yarn add skywalking-client-js
```

## 基本配置

```javascript
import ClientMonitor from 'skywalking-client-js';

ClientMonitor.register({
  // SkyWalking OAP HTTP 接口地址（注意是 12800，不是 gRPC 的 11800）
  collector: 'http://localhost:12800',

  // 服务名（与后端服务区分，建议加 -frontend 后缀）
  service: 'demo-frontend',

  // 服务版本
  serviceVersion: 'v1.0.0',

  // 当前页面路径（SPA 中需手动更新）
  pagePath: window.location.pathname,

  // 是否开启性能监控（Core Web Vitals）
  enableSPA: true,

  // 是否追踪 Ajax / Fetch 请求
  traceSDKInternal: true,
});
```

## Vue / React SPA 路由追踪

对于单页应用，需在路由变化时更新 `pagePath`：

**Vue Router:**
```javascript
router.afterEach((to) => {
  ClientMonitor.setPerformance({ pagePath: to.path });
});
```

**React Router:**
```javascript
import { useEffect } from 'react';
import { useLocation } from 'react-router-dom';

function TrackPageView() {
  const location = useLocation();
  useEffect(() => {
    ClientMonitor.setPerformance({ pagePath: location.pathname });
  }, [location]);
  return null;
}
```

## 监控指标说明

| 指标 | 说明 |
|------|------|
| FCP | First Contentful Paint - 首次内容渲染 |
| LCP | Largest Contentful Paint - 最大内容渲染 |
| FID | First Input Delay - 首次输入延迟 |
| CLS | Cumulative Layout Shift - 累计布局偏移 |
| TTFB | Time to First Byte - 首字节时间 |
| Ajax Error | AJAX / Fetch 请求错误 |
| JS Error | JavaScript 运行时错误 |

## 跨域注意事项

如果前端和 OAP 不同域，需要在 OAP 侧配置 CORS，或通过 Nginx 反向代理转发 `/v3/segments` 接口。

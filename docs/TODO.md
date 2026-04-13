- 最小可用实例, ES + Skywalking + Grfana 全部放在容器里
- ES, Skywalking, Grfana 集群

--

# SkyWalking + ES 集群规模估算

基于你的场景（10商户多租户SaaS，QPS 1000-2000，前后端监控，保留2周），我来做个比较实际的规划。

---

## 数据量估算

先算每天的数据规模：

**Trace 数据：** QPS 1500（取中值）× 平均每请求 5 span（前端1 + 网关1 + 服务2-3）× 86400秒 ≈ **6.5亿 span/天**。不过实际上你应该做采样，全量采集没必要也扛不住。按 **采样率 20%** 算，约 1.3亿 span/天，每个 span 约 1-2KB，日增量大概 **130-260GB**。

**Metrics 数据：** 假设 20-30 个服务实例 + 前端，每分钟上报 JVM、线程池、连接池、HTTP 状态码等，日增量大概 **5-10GB**。

**14 天总量（ES 侧）：** 大约 **2-4TB**（采样 20% 的情况下）。

---

## 推荐集群配置

### Elasticsearch 集群：5 节点

| 角色 | 数量 | 配置 | 说明 |
|---|---|---|---|
| Master-only | 3 | 2C / 4GB / 50GB SSD | 专职管理集群状态，轻量即可 |
| Data 节点 | 3 | 8C / 32GB / 1TB SSD | 存储主力，JVM heap 给 16GB |
| *(可选) Coordinating* | *1* | *4C / 8GB* | *查询量大时加* |

实际上小规模可以 **3 节点混合部署**（master + data），但我建议拆开：

**精简方案（推荐起步）：3 台 Data+Master 混合**

每台 **8C / 32GB / 1.5TB SSD**，JVM heap 16GB。3 节点既满足 master 选举最小要求，又有足够的数据容量。14 天约 3TB 数据，3 个节点每个分 1TB，加上副本设置为 0 或 1（监控数据丢了可以重采，副本 0 也可接受）。

### SkyWalking OAP：2-3 节点

| 项 | 推荐 |
|---|---|
| 节点数 | **2 台**（HA 最小要求），高峰期可弹到 3 |
| 配置 | 每台 **4C / 8-16GB**，JVM heap 4-8GB |
| 部署模式 | 集群模式，通过 ES 或 Kubernetes 做协调 |

OAP 是无状态的，聚合计算主要靠内存，2 台就够处理 QPS 1500 + 20% 采样的负载。如果后续发现 OAP CPU 或 GC 压力大，水平加一台即可。

---

## 关键配置建议

**采样策略（非常重要）：**

```yaml
# OAP 端 - application.yml
receiver-trace:
  sampleRate: 2000  # 20% 采样, 10000 = 100%
```

如果你想按商户差异化采样（大商户低采样、小商户全量），可以在 Agent 端配置。

**ES 索引优化：**

```yaml
storage:
  elasticsearch:
    indexShardsNumber: 3        # 3 个 data 节点对应 3 shard
    indexReplicasNumber: 0      # 监控数据可以不要副本
    recordDataTTL: 14           # trace 保留 14 天
    metricsDataTTL: 14          # metrics 保留 14 天
    bulkActions: 5000           # 批量写入大小
    flushInterval: 15           # 刷新间隔(秒)
```

**前端监控（browser 端）：**

使用 `skywalking-client-js`，注意前端上报量可能很大，建议前端采样率设更低（5-10%）。

---

## 整体架构总结

```
前端 (client-js, 5%采样)
     ↓
后端 Agent (20%采样)
     ↓
OAP × 2  (4C/8GB each, gRPC 11800, HTTP 12800)
     ↓
ES × 3   (8C/32GB/1.5TB SSD each, 混合 master+data)
     ↓
Grafana / SkyWalking UI  (查询用)
```

**成本估算（AWS 参考）：** OAP 用 c5.xlarge × 2，ES 用 r5.2xlarge × 3 或直接用 Amazon OpenSearch 3 节点。月费大概 $800-1200 左右，用 OpenSearch 托管会再贵一些但省运维。

---

有几个点你可以根据实际情况调：采样率是最大的杠杆——从 20% 降到 10% 整个 ES 集群规模可以减半；副本数 0 vs 1 也直接影响存储需求。你那边目前是自建 ES 还是打算用云托管？
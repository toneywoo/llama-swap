---
title: 路由容量与请求队列
summary: 配置 concurrencyLimit 与 globalConcurrencyLimit，并理解模型在加载或忙碌时排队的请求。
category: guides
tags: [routing, queue, capacity, concurrency, concurrency-limit, max-concurrent-requests, global-concurrency-limit, rate-limit]
config_keys: [routing, models.*.concurrencyLimit, globalConcurrencyLimit]
updated: 2026-11-04
---

> 译自 [docs/kb/guides/routing/capacity-and-queues.md](../../../../../docs/kb/guides/routing/capacity-and-queues.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 路由容量与请求队列

没有 `models.*.maxConcurrentRequests` 这个设置。真正的每模型键是 `models.*.concurrencyLimit`，它限制活跃的并行请求数。

路由器把模型切换串行化，并把请求排队直到选中的模型就绪。避免把大量并发的客户端重试当作容量控制来用：那只会制造更多排队的活。选一个契合"可能共存的那些模型"的路由策略，再把客户端超时设得足够覆盖排队与加载时间。

延迟变大时查看 Activity 视图与日志。一个从不排空的队列通常意味着命令、proxy 或健康检查是错的；见 `guides/model-runtime/troubleshooting-model-wont-load`。

## 全局并发上限

`globalConcurrencyLimit` 是一个顶层设置，与 `models.*.concurrencyLimit` 相互独立。它用单个共享信号量封顶所有模型加在一起同时服务的推理请求数：

```yaml
globalConcurrencyLimit: 8
```

默认是 `0`，意味着无上限——信号量根本不会被加进请求链，所以默认配置不为这个特性付任何代价。一旦达到上限，后续请求立即以 HTTP 429 应答被拒绝，而不是排队；没有等待空位的说法。客户端应把 429 当作后退并重试的信号，就像处理每模型并发上限的拒绝一样。

用它来保护共享硬件（CPU、磁盘、网络），不被分散在许多不同模型上的流量压垮——每模型的 `concurrencyLimit` 做不到这一点，因为它一次只数一个模型的请求。

两个上限都把 websocket（比如一个 `/v1/realtime` 会话）在其保持打开期间算作一个请求；见 `guides/api-integration/v1-realtime`。
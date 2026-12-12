---
title: 上游 API 直通
summary: 控制哪些 /upstream 模型路径被忽略，而不是触发一次模型切换。
category: guides
tags: [upstream, proxy, api]
config_keys: [upstream]
updated: 2026-08-28
---

> 译自 [docs/kb/guides/connectivity/upstream-passthrough.md](../../../../../docs/kb/guides/connectivity/upstream-passthrough.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 上游 API 直通

`upstream` 控制 `/upstream/<model>/<path>` 直通端点。它的 `ignorePaths` 表达式防止静态或 UI 路径触发模型切换；它不为未匹配的请求配置一个兜底的 OpenAI 服务。

使用 RE2 兼容的表达式，并保留默认的静态资产模式，除非客户端需要不同的路径。查日志以区分被忽略的路径与模型路由请求。
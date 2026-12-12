---
title: 代理与模型启动超时
summary: 分清客户端代理超时与健康检查、模型启动失败，并修复流式响应结束后的 502 EOF 错误。
category: guides
tags: [proxy, timeout, health-check, loading, keep-alive, 502, eof]
config_keys: [healthCheckTimeout, models.*.proxy, models.*.checkEndpoint, models.*.timeouts.idleConn, models.*.disableKeepAlives]
updated: 2026-10-07
---

> 译自 [docs/kb/guides/connectivity/proxy-timeouts.md](../../../../../docs/kb/guides/connectivity/proxy-timeouts.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 代理与模型启动超时

`healthCheckTimeout` 限制 llama-swap 等待新启动的模型变健康的时间。`proxy` 必须指向 llama-swap 能够到的模型服务器，且 `checkEndpoint` 在那里必须返回成功。

如果进程启动之后请求仍然超时，先从 llama-swap 所在主机核实代理 URL 与端点。调高超时只会掩盖错误的端口、Docker 映射或不可用的健康端点。

## 流式响应刚结束就 502 "proxy error: EOF"

llama-swap 会把空闲的上游连接保持打开，供下一个请求复用；`timeouts.idleConn` 设定空闲连接保留多久。有些上游——llama-server 就是其一——在流式应答上宣称 keep-alive，随后却又关掉连接。流结束后紧跟着发出的请求可能落在那条已关闭的连接上，以 502 `proxy error: EOF` 失败。重试会成功，因为重试打开的是一条新连接。

为那个模型关掉连接复用：

```yaml
models:
  my-model:
    cmd: llama-server --port ${PORT} -m model.gguf
    disableKeepAlives: true
```

这样每个请求都开新连接，`timeouts.idleConn` 对这个模型不再起作用。在 localhost 上多出来的连接耗时远不到一毫秒；对没有这个错误的上游就保持不动。
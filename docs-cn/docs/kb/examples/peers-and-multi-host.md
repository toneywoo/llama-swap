---
title: 对等节点——把模型分摊到多台机器与多个提供商
summary: 在同一个端点后面路由到另一台 llama-swap、远程的 OpenAI 兼容服务器，或托管提供商。
category: examples
tags: [peers, remote, multi-host, openrouter, spillover]
config_keys: [peers, peers.*.proxy, peers.*.models, peers.*.apiKey, peers.*.filters, peers.*.timeouts]
updated: 2026-08-25
---

> 译自 [docs/kb/examples/peers-and-multi-host.md](../../../../docs/kb/examples/peers-and-multi-host.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../INDEX.md)

# 对等节点：把模型分摊到多台机器与多个提供商

对等节点让一个 llama-swap 实例服务住在别处的模型——你局域网里的第二台机器，或一个托管 API。客户端看到一个端点、一份模型列表。

```yaml
peers:
  # 局域网里的另一台 llama-swap
  workstation:
    proxy: http://192.168.1.23
    models:
      - qwen3-coder-30b
      - gemma-3-27b

  # 一个托管提供商
  openrouter:
    proxy: https://openrouter.ai/api
    apiKey: ${env.OPENROUTER_API_KEY}
    models:
      - z-ai/glm-4.7
      - moonshotai/kimi-k2-0905
      - deepseek/deepseek-v3.2
```

一个对等节点可以是另一台 llama-swap，也可以是提供 llama-swap 所支持的 `/v1/` 端点的**任何**服务器。请求路径被追加到 `proxy` 后面，所以 `proxy: https://openrouter.ai/api` 加上 `/v1/chat/completions` 得到 `https://openrouter.ai/api/v1/chat/completions`。

## 命名

对等模型**永远**以 `<peerID>/<modelID>` 寻址：

```console
$ curl http://localhost:8080/v1/chat/completions \
    -d '{"model":"workstation/qwen3-coder-30b", ...}'
```

不带限定的 ID 也行，但只在恰好一个对等节点提供它时。本地模型 ID 与别名永远优先于不带限定的对等 ID。当你有两个对等节点服务同一个模型名时，就用限定名。

## API key

`apiKey` 被注入到出站请求里，作为 `Authorization: Bearer <key>` 与 `x-api-key: <key>` 两者。留空表示不加 key。用 env 宏——见 `guides/api-integration/api-keys-and-auth`。

这是 llama-swap 出示*给*对等节点的 key，与客户端出示给 llama-swap 的顶层 `apiKeys` 无关。

## 超时

远程对等节点比本地进程需要更多余量，尤其在慢链路上、或对着一个会排队的提供商：

```yaml
peers:
  workstation:
    proxy: http://192.168.1.23
    models: [qwen3-coder-30b]
    timeouts:
      connect: 30
      keepalive: 30
      responseHeader: 120
      tlsHandshake: 10
      idleConn: 90
```

所有值都是秒。`0` 禁用那个超时，这一般是个坏主意。对一个要先冷启动模型才能应答的对等节点，要调高的是 `responseHeader`。

## 对等节点上的 filters

与模型相同的 `stripParams` / `setParams`——适合去掉提供商拒绝的参数，或注入提供商特定的策略：

```yaml
peers:
  openrouter:
    proxy: https://openrouter.ai/api
    apiKey: ${env.OPENROUTER_API_KEY}
    models: [z-ai/glm-4.7]
    filters:
      stripParams: "top_k"
      setParams:
        provider:
          data_collection: "deny"
          zdr: true
```

见 `guides/api-integration/filters-and-request-rewriting`。

## 本地优先，远程兜底

把对等节点与 `spillover` selector 组合，先用本地容量直到它忙起来，再回落到远程：

```yaml
selectors:
  llama:
    strategy: spillover
    targets:
      - local-llama                  # 本地、免费、有限
      - workstation/qwen3-coder-30b  # 另一台机器
      - openrouter/z-ai/glm-4.7      # 付费、无限
    settings:
      spillover: 4                   # 每个目标溢出前接多少请求
```

客户端请求 `llama`，拿到还有容量的最便宜目标。见 `guides/routing/profiles-and-selectors`。

## 注意

- 全限定的对等名字是保留的——它们就是 `/v1/models` 报告的 ID。
- `/upstream/<model>` 路径上不支持 selector，所以对等模型经上游直通够不着。
- llama-swap 不管对等节点的生命周期。它启动、停止或 TTL 卸载不了对面任何东西。

## 相关

- `reference/config/peers` — 带完整注释的那一节
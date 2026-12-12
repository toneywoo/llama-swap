---
title: 路由到远程对等节点
summary: 暴露另一台 llama-swap 主机或 API 提供商的模型，可手动列出，也可从对等节点的模型列表里发现。
category: guides
tags: [peers, remote, networking, discovery, catalog]
config_keys: [peers, peers.*.proxy, peers.*.apiKey, peers.*.models, peers.*.catalog, peers.*.catalog.path, peers.*.catalog.refresh, peers.*.catalog.limit, peers.*.catalog.transitive]
updated: 2026-11-21
---

> 译自 [docs/kb/guides/connectivity/remote-peers.md](../../../../../docs/kb/guides/connectivity/remote-peers.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 路由到远程对等节点

用对方的 llama-swap `proxy` URL 和它的模型列表声明一个对等节点（peer）。它的模型以 `peer-name/model-id` 寻址，所以一个叫 `sippy`、提供 `gemma-4-12B` 的对等节点呈现为 `sippy/gemma-4-12B`。

```yaml
peers:
  sippy:
    proxy: http://sippy:8080
    apiKey: ${env.SIPPY_API_KEY}
    models: [gemma-4-12B]
```

这个对等节点必须从本主机可达，且它的 API key 必须与远程服务器一致。怎么让它不进提交的文件，见 `guides/api-integration/api-keys-and-auth`。

## 自动发现模型

与其手动列出每个模型，不如让 llama-swap 去读对等节点的模型列表（`GET /v1/models`），再用 `add <regex>` 和 `remove <regex>` 规则挑模型，规则作为普通字符串写在 `models` 里：

```yaml
peers:
  kitchen:
    proxy: http://kitchen:8080
    catalog:
      refresh: 120   # 两次抓取之间的秒数（默认 120，最小 10）
      limit: 512     # 从这个对等节点最多保留的模型数（默认 512）
    models:
      - gemma-4-12B      # 普通 ID：永远可路由
      - add qwen         # 加入 ID 含 "qwen" 的目录模型
      - remove embed     # 再去掉含 "embed" 的
```

- 规则自上而下运行，就像 `grep qwen | grep -v embed`。`remove` 只会丢掉由更早的 `add` 规则加入的模型，所以列表不能以它开头。正则在 ID 的任意位置匹配；要精确匹配就用 `^...$`。
- 关键字与正则之间用空白分隔。如果正则包含 `: ` 或以 `[`、`*` 这类 YAML 符号开头，就给条目加引号，例如 `- "add ^qwen: "`。没有正则的规则是错误。
- 普通模型 ID 永远不会被移除，且对等节点宕机时也可路由。
- 省略 `models` 会发现对等节点列出的全部模型，相当于 `add .*`。任何 `add` 或 `remove` 规则、或一个 `catalog` 块，都会开启发现。只有普通 ID 且没有 `catalog` 的对等节点永远不会被抓取。
- 发现出来的模型带着对等节点的名字、描述、上下文长度与能力出现在 `/v1/models` 里，且无需重启即更新。
- 本身就是 llama-swap 的对等节点会列出它自己的对等节点的模型与别名。这些会被跳过，除非 `catalog.transitive: true`，这样互相对等的两台主机不会循环。

## 会出的错

- **少了个模型。**查 `GET /api/peers`：它显示每个目录何时抓取的、最近的错误、列出了多少模型、保留了多少个，以及被 `catalog.limit` 丢弃或因冲突丢掉的任何名字。想现在就抓目录而不是等 `catalog.refresh`，用 Models 页上对等节点旁边的刷新按钮，或 `POST /api/peers/<peer>/refresh`。每个对等节点至多 5 秒抓一次；更早的请求拿到的是上一次的结果。对没有发现的节点它什么都不做。
- **名字冲突。**发现出来的 `peer/model` 若与本地模型、别名、selector、profile pin 或另一个对等节点的模型相同，会被跳过并给出警告。本地名字永远获胜。
- **对等节点离线。**上一份好列表被保留并缓存进 store，所以发现出来的模型在重启后仍可路由；请求只在真正到达对等节点时才失败。
- **Selector 与 profile pin** 可以在 `kitchen/some-model` 被发现之前就写上它。如果这个模型始终没出现，请求就像对任何未知模型一样失败。
---
title: profile 与选择器
summary: 用 profile 在运行时切换模型集合，或用选择器按请求解析虚拟模型 ID。
category: guides
tags: [profiles, selectors, aliases, routing, virtual-models, fit, eviction, capacity]
config_keys: [profiles, profiles.*.pins, selectors, selectors.*.strategy, selectors.*.targets, selectors.*.settings.no_evict]
updated: 2026-11-15
---

> 译自 [docs/kb/guides/routing/profiles-and-selectors.md](../../../../../docs/kb/guides/routing/profiles-and-selectors.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# profile 与选择器

两者都让客户端请求一个稳定的模型名，而在它背后拿到不同的真实模型。它们解决的是不同的问题。

## profile：一次切换一整组

profile 是一组有名字的模型 ID 替换。同一时刻生效一个 profile，或者一个都不生效；你从网页界面或 API 切换它。

```yaml
profiles:
  coding:
    description: "Coding-focused model routing"
    pins:
      llm-code: "qwen3-coder-30b"
      llm-plan: "gpt-oss-120b"
      image-gen: ~

  writing:
    description: "Long-form writing"
    pins:
      llm-code: "gemma-3-27b"
      llm-plan: "gemma-3-27b"
```

你的编辑器始终请求 `llm-code`。翻转生效的 profile，它拿到的是另一个模型，客户端这边什么都不用改。

- pin 的目标可以是本地模型、全限定的对等模型名、别名、`setParamsByID` 别名或选择器。
- 空字符串或 YAML `~` **禁用**该 pin——请求得 404，且它不再出现在模型列表里。已有的本地、别名与对等 ID 照常可达。
- pin 最先应用，先于别名、过滤器与路由。
- 启动与配置重载选择**不**生效任何 profile。

运行时切换：

```console
$ curl http://localhost:8080/api/profiles
$ curl -X PUT http://localhost:8080/api/profiles/active -d '{"name":"coding"}'
$ curl -X PUT http://localhost:8080/api/profiles/active -d '{"name":null}'
```

## 选择器：按请求解析

选择器是一个虚拟模型 ID，它按策略在*每一个请求*上解析到一个具体目标。

```yaml
selectors:
  coding-model:
    strategy: warm
    targets: [gpt-oss-120b, qwen3-coder-30b]
    name: "Coding Model"
    description: "Best currently loaded coding model"
```

四种策略：

**`warm`**——用第一个已经就绪的目标；没有就用一个已在启动中的；再没有就冷启动第一个。你要的是"就用已经加载着的、别让我等"时，选它。

**`pin`**——永远是第一个目标。其余条目只是参考数据。适合当可以在一处修改的稳定间接层。

**`spillover`**——把每个目标填到预留数，然后移到下一个。适合把负载摊到本地与远程容量上：

```yaml
selectors:
  llama:
    strategy: spillover
    targets: [local-llama, peer-a/llama, peer-b/llama]
    settings:
      spillover: 4     # 每个活动目标溢出前的请求数
```

**`fit`**——挑现在跑起来最便宜的目标，依据是容量路由器不得不卸载什么。需要 `routing.router.use: capacity`。目标必须是本地模型。

```yaml
routing:
  router:
    use: capacity
    settings:
      capacity:
        pools: {vram: 24}

models:
  llama-70b:
    cmd: llama-server -m /models/llama-70b-q4.gguf --port ${PORT}
    capacities: {vram: 20}
    evict_cost: 10
  llama-8b-q8:
    cmd: llama-server -m /models/llama-8b-q8.gguf --port ${PORT}
    capacities: {vram: 9}
  llama-8b-q4:
    cmd: llama-server -m /models/llama-8b-q4.gguf --port ${PORT}
    capacities: {vram: 5}

selectors:
  any-llama:
    strategy: fit
    targets: [llama-70b, llama-8b-q8, llama-8b-q4]   # 顺序 = 偏好
    settings:
      no_evict: false   # true：宁可 429，也不选会卸载模型的目标
    name: "Any Llama"
```

对每个请求，选择器问路由器每个目标会卸载哪些运行中的模型，然后按以下顺序挑：

1. 被卸载模型的 `evict_cost` 总和最低
2. 被卸载的模型最少
3. 就绪的，然后启动中的，然后未加载的
4. 在 `targets` 里最靠前的

已经加载的目标不卸载任何东西，所以它总是赢过会卸载东西的目标。两个都无需卸载就装得下的目标之间，已加载的赢过需要启动的。

`no_evict: true` 时，会卸载任何东西的目标被跳过，哪怕被卸载的模型 `evict_cost: 0`。如果一个都不剩，选择器应答 **429**，请求根本到不了路由器。稍后重试，或加一个装得下的目标。

`no_evict` **不**承诺的事：它只控制选择器挑哪个目标。如果在选择器检查之后、这个请求到达路由器之前，另一个请求发起了切换，路由器仍可能为了服务这个请求而卸载模型。它绝不在模型服务请求期间停掉它；它会等它干完。

会出的错：

- 用 `capacity` 以外的任何路由器时，fit 选择器被**忽略**：配置照常加载，llama-swap 在启动时记 `selector: ignoring fit selectors [...]`，该选择器不出现在 `/v1/models` 里，对它的请求得 404。其他选择器照常工作。
- 没有 `capacities` 的模型什么都不占，所以它总是装得下。给每个 fit 目标它的真实用量。
- `evict_cost` 默认 0，所以没有成本时，选择落到"被卸载模型最少"，再落到热度，再落到顺序。
- 在 `fit` 以外的任何策略上写 `settings.no_evict` 是配置错误。

值得知道的规则：

- 选择器 ID 不能与模型 ID、别名或全限定对等模型名冲突。
- 选择器的目标不能是其他选择器。
- `/upstream/<model>` 路径**不**支持选择器。
- profile 先运行，所以 profile 的 pin 可以指向一个选择器。

## 用哪个？

**profile** 是你有意去拨的模式开关——"我在写代码了"。它一次改变若干映射，并且保持到你再次改变它为止。

**选择器**是自动的、按请求的、基于当前状态的。没有人去拨它们。

两者可以组合：把 `coding` profile 里的 `llm-code` pin 到一个 `warm` 选择器上，你就得到"写代码时，用哪个已热的编码模型就用哪个"。

## 相关

- `reference/config/profiles` 与 `reference/config/selectors`
- `guides/routing/groups-and-matrix` — 哪些模型可以同时加载，包括 `fit` 所需的容量路由器
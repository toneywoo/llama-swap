---
title: 用 groups、matrix 与 capacity 同时运行多个模型
summary: 在 group、matrix 与 capacity 路由器之间挑选，以及每一种如何决定逐出什么。
category: guides
tags: [routing, groups, matrix, capacity, concurrency, swap, vram, memory]
config_keys: [routing, routing.router.use, routing.router.settings.groups, routing.router.settings.matrix, routing.router.settings.capacity.pools, models.*.capacities, models.*.evict_cost, routing.scheduler.settings.fifo.priority]
updated: 2026-12-07
---

> 译自 [docs/kb/guides/routing/groups-and-matrix.md](../../../../../docs/kb/guides/routing/groups-and-matrix.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 同时运行多个模型：groups、matrix 与 capacity

开箱即用的 llama-swap 一次只运行一个模型。`routing` 一节改变这一点。这里有三种引擎，你挑一种：

```yaml
routing:
  router:
    use: group     # 或：matrix、capacity
```

## `group`——默认，更简单

你定义有名字的模型组，并给每组设两个 flag。

```yaml
routing:
  router:
    use: group
    settings:
      groups:
        # 默认行为：整个实例一次一个模型
        main:
          swap: true         # 一次只有一个成员运行
          exclusive: true    # 运行一个成员就卸载其他所有组
          members: [llama, qwen]

        # 这三个一起运行，但任何其他组都会把它们逐出
        small:
          swap: false        # 所有成员可同时加载
          exclusive: false   # 加载一个不会卸载其他组
          members: [embeddings, reranker, whisper]

        # 绝不会被任何其他东西卸载
        forever:
          persistent: true
          swap: false
          exclusive: false
          members: [always-on-embeddings]
```

三个 flag：

- **`swap`**（默认 `true`）——成员*彼此之间*如何相处。`true` 表示一次一个；`false` 表示它们全部共存。
- **`exclusive`**（默认 `true`）——这个组如何影响*其他*组。`true` 表示加载一个成员就卸载其他所有东西。
- **`persistent`**（默认 `false`）——其他组绝不能卸载这一组。

**一个模型只能属于一个组**，且每个成员必须是真实的模型 ID。

经典布置是一个排他组给大 LLM，一个非排他组给 embedding、reranker 这类始终有用的小模型。

## `matrix`——费点事，灵活得多

matrix 路由器接收一张允许并发运行的模型组合列表，并为每个请求解出最便宜的满足方式。

```yaml
routing:
  router:
    use: matrix
    settings:
      matrix:
        vars:
          g: gemma-model
          q: qwen-model
          v: voxtral-model

        evict_costs:
          v: 50              # vLLM，冷启动慢——避免逐出
          llama-70B: 30

        sets:
          standard:    "(g | q) & v"
          creative:    "(g | q) & stable-diffusion"
          full:        "llama-70B"
```

`sets` 的值是表达式：

| 运算符 | 含义 |
| --- | --- |
| `&` | AND——这些一起运行 |
| `\|` | OR——二选一的备选 |
| `()` | 分组 |
| `+name` | 内联另一个 set 的表达式 |

`"(g \| q) & v"` 展开为 `[gemma, voxtral]` 与 `[qwen, voxtral]`。混合表达式要加括号，让本意的容量规则一目了然，并测试每一种被请求的组合：一个漏掉所需 set 的表达式会让路由器出乎意料地逐出某个模型。

对模型 X 的请求到达时，求解器这样工作：

1. 如果 X 已经在运行，转发请求。
2. 否则收集包含 X 的每个 set。
3. 对每个 set，把*不在*该 set 里的运行中模型的 `evict_costs` 加起来。
4. 优先选保住每个有在途请求的运行中模型的 set。在这些里面挑成本最低的；没有合格的就在全部候选里挑。平局按定义顺序打破。
5. 如果选中的 set 要求一个忙碌的模型停下，把 X 排队，等某个模型干完它剩下的请求时重试。否则逐出 set 之外的模型，启动 X，并转发请求。

两件事值得牢记：

- **子集是允许的。**set `[a, b, c]` 也允许 `[a, b]`、`[a]` 等等。只启动被请求的模型；其余的不预载。
- **不在任何 set 里的模型只能独自运行。**

`evict_costs`（默认 1）是你表达"这个重新加载很痛"的方式。给冷启动慢的后端高成本。

当你用 kubeswap Helm chart 部署 head end 时，chart 的 `config.matrix` 值可以*生成*整个这一节，代替你自己写 DSL（见 `guides/tools/kubeswap` 文章的 matrix-builder 部分）；手写的 routing 与 builder 互斥。

### 对没有 set 点名的模型用 `+auto:orphans`

叶子（leaf）是 set 表达式里的模型 ID 或 var。保留引用 `+auto:orphans` 包含每一个在你的 sets 里不是叶子的模型。llama-swap 在这个测试之前把 var 换成它的模型 ID。像 `+base` 这样的引用不是叶子，不添加任何模型。

这个 set 的名字是 `auto:orphans`。开头的 `+` 是引用 set 的常规语法。只有引用名可以含冒号；模型名或 var 名不能含冒号。

llama-swap 在读取配置时做一次孤儿列表，并按模型 ID 排序。因此表达式总是相同的。例如，叶子点名了 `a`，但没有叶子点名 `b` 或 `c`。那么 `+auto:orphans` 的作用就是 `(b | c)`：

```yaml
sets:
  always:  "task-small & embed-model"
  main:    "+always & moe-medium & (dense-a | dense-b)"
  scratch: "+always & +auto:orphans"
```

如果没有孤儿模型，llama-swap 会移除 `+auto:orphans` 项。空项也会穿过引用传递。例如，set `empty` 只解析出一个空的 `+auto:orphans`。那么 set `outer: "+empty & x"` 的作用就是 `x`。llama-swap 绝不会选一个只含空 `+auto:orphans` 的 set。

如果你定义了一个名字叫 `auto:orphans` 的 set，llama-swap 用你的 set，不再做自动的那个。

如果某个 set 引用了 `+auto:orphans`，llama-swap 在启动时以及每次重载配置时向日志写这些行之一：

- `matrix: synthesized set "auto:orphans" = (modelA | modelB | ...)`
- `matrix: synthesized set "auto:orphans" is empty; +auto:orphans terms dropped`
- `matrix: set "auto:orphans" is user-defined; orphan synthesis disabled`

如果你改了 `models:`，llama-swap 在下次重载时做一份新的孤儿列表。这是预期行为。

## `capacity`——声明的资源池

任何装得进每个池上限的组合都可共存，无需列出组合。池的名字与单位由你选：RAM、单块 GPU 或其他资源。池的上限与模型的需求用同一单位，包括上下文与后端开销。llama-swap 不测量用量、也不分配 GPU；设备布置在每个模型的 `cmd` 里配置。

```yaml
routing:
  router:
    use: capacity
    settings:
      capacity:
        pools:
          ram: 20000
          gpu0: 12000
models:
  a:
    cmd: llama-server -m /models/a.gguf --port ${PORT}
    capacities:
      ram: 10000
      gpu0: 6000
    evict_cost: 100
  b:
    cmd: llama-server -m /models/b.gguf --port ${PORT}
    capacities:
      ram: 5000
    evict_cost: 1
  c:
    cmd: llama-server -m /models/c.gguf --port ${PORT}
    capacities:
      ram: 5000
    evict_cost: 1
  d:
    cmd: llama-server -m /models/d.gguf --port ${PORT}
    capacities:
      ram: 10000
      gpu0: 6000
```

A、B 与 C 恰好装下。请求 D 会逐出 B+C（成本 2）、保住 A（成本 100）。本来就装得下的请求不引起任何逐出。只启动被请求的模型。规划器按如下规则选一个完整的逐出集合：

1. 优先选保住每个有在途请求的模型的方案。
2. 选 `evict_cost` 总和最低的，像 matrix 的 `evict_costs` 那样。
3. 成本相同时逐出最少的模型。
4. 剩余平局按排序后的被逐出模型 ID 的字典序比较打破。

`evict_cost` 是可选的非负整数，默认 0。成本越高越倾向于保住模型驻留，哪怕那需要在别处逐出更多。它表达的是你的工作负载偏好，不是从加载时间测出来的。成本相同时，必须逐出的一个大受害者被单独逐出；加一个不需要的小工具模型会输掉逐出个数的平局。

`capacities` 可选，默认为空字典。省略的池消耗零；省略或为空的字典声明不占资源，也不会把其他模型挤出去。把模型实际需要的资源都声明出来，以免超出硬件上限。对等模型不消耗本地容量。

池的上限必须是正整数；需求与逐出成本必须是 int64 以内的非负整数。未知的池名、超过池上限的需求、分数、以及需求或成本求和溢出都是配置错误。其他引擎的设置可以留在 `routing.router.settings` 下；`use` 选出活动的引擎。使用新的 routing 块之前，先把旧的顶层 `groups`/`matrix` 迁移进 `routing`。

待启动的启动也计入预算。如果空闲模型无法在所有池上腾出足够的容量，请求就等待，规划器在某个模型干完它剩下的请求时重试。TTL 与显式卸载在进程停止时释放容量。预载用同一个路由器，可能逐出更早的预载。profile 与选择器在记账之前解析到具体模型。本地 spillover 目标必须一起装得下。重载用新预算构建一个新路由器，旧服务器经既有的重载生命周期关闭。记账是按路由器实例的：重载先构建新服务器再停旧的，所以新请求或预载可能与旧进程短暂重叠。在贴近物理内存上限处重载时要留出余量。

搜索只在驻留模型上进行，最坏情况的工作量是指数级的。它在 100,000 个搜索节点后停止，使用找到的最好的可行方案——那未必成本最低或逐出最少。发生这种情况时，逐出日志会带 `search_limited=true`。兜底方案仍装得进每个池，且不需要逐出的模型被保留。

## 用哪个？

如果你的布置能描述成"这些一起跑，那些被换出去"，用 **group**。它更易读、也更不容易出错。

当组合取决于涉及哪些模型时用 **matrix**——一个需要独占所有 GPU 的 70B，对比几个装得下的小模型，再对比一个中等 LLM 加 TTS。group 表达不了这个；matrix 可以。

当声明的资源上限之内的每一种组合都有效、而维护显式的 matrix 组合很烦时用 **capacity**。

## 请求顺序

排队的请求是 FIFO。你可以给某些模型优先级：

```yaml
routing:
  scheduler:
    use: fifo
    settings:
      fifo:
        priority:
          interactive-model: 10
          batch-model: 1
```

数字大的先被服务。模型默认 0。

键可以是模型 ID 或它的某个别名，别名设定它所解析到的模型的优先级。每个模型只列一次：用 ID 加别名（或用两个别名）点同一个模型，配置会以 `routing.scheduler.settings.fifo.priority lists model "..." more than once (by ID or alias)` 停止加载。

## 相关

- `reference/config/routing` — 完整带注释的一节
- `guides/model-runtime/ttl-and-unloading` — 从空闲模型收回显存
- `guides/routing/profiles-and-selectors` — `fit` 选择器，它挑容量路由器现在能最便宜跑起来的目标
- `guides/tools/kubeswap` — kubeswap Helm chart，它的 `config.matrix` 从模型名单构建这一节
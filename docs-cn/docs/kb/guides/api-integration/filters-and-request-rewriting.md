---
title: 用 filters 改写请求
summary: 使用 stripParams、setParams 与 setParamsByID，同时保住受保护的 model 参数。
category: guides
tags: [filters, strip-params, set-params, set-if-undefined, aliases, sampling]
config_keys: [models.*.filters, models.*.filters.stripParams, models.*.filters.setParams, models.*.filters.setParamsByID, peers.*.filters]
updated: 2026-09-01
---

> 译自 [docs/kb/guides/api-integration/filters-and-request-rewriting.md](../../../../../docs/kb/guides/api-integration/filters-and-request-rewriting.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 filters 改写请求

filters 在 JSON 请求体到达上游服务器之前修改它。模型与对等节点上都有它们，同样是那三个设置。

请求的 `model` 参数受保护：`stripParams` 不能移除它，`setParams` 不能覆盖它。

## `stripParams` — 移除参数

一个逗号分隔的 JSON 键列表，从请求体里删掉它们：

```yaml
models:
  qwen-coder:
    filters:
      stripParams: "temperature, top_p, top_k"
```

当模型已在 `cmd` 里用特定的采样设置调过、你不希望客户端覆盖它们时用它；或者当某个对等节点拒绝它不认识的参数时用它。

`model` 参数永远不能被剥掉。只动采样参数——剥掉结构性字段会弄坏请求。

## `setParams` — 强制值

```yaml
models:
  qwen-coder:
    filters:
      setParams:
        temperature: 0.7
        top_p: 0.9
```

它对这个模型的每个请求都运行，覆盖客户端发来的一切。值可以是字符串、数字、布尔、数组或对象。`model` 与其他受保护的参数不能被覆盖。

以 `?` 结尾的键改为 **set-if-undefined**：只有当请求体里还没有那个参数时才应用，所以自己发了值的客户端获胜。在 `setParams` 与 `setParamsByID` 里都一样管用——见 `guides/api-integration/set-if-undefined`。

```yaml
      setParams:
        temperature: 0.7    # 强制
        max_tokens?: 4096   # 仅当请求没设 max_tokens 时
```

对对等节点，这是注入提供商特定设置的途径：

```yaml
peers:
  openrouter:
    proxy: https://openrouter.ai/api
    apiKey: ${env.OPENROUTER_API_KEY}
    models: [z-ai/glm-4.7]
    filters:
      setParams:
        provider:
          data_collection: "deny"
          zdr: true
```

## `setParamsByID` — 不重载的变体

这个最有意思。它把一个模型 ID 映射到一组参数，并且**为每个键自动创建一个模型别名**。于是一个已加载的模型同时服务多个 API 可见的变体：

```yaml
models:
  gpt-oss-120b:
    filters:
      setParamsByID:
        "${MODEL_ID}":
          chat_template_kwargs: { reasoning_effort: medium }
        "${MODEL_ID}:high":
          chat_template_kwargs: { reasoning_effort: high }
        "${MODEL_ID}:low":
          chat_template_kwargs: { reasoning_effort: low }
```

客户端现在可以请求 `gpt-oss-120b`、`gpt-oss-120b:high` 或 `gpt-oss-120b:low`。三者打到的都是同一个运行中的进程——不切换、不重载——只是应用着不同的参数。

`setParamsByID` 在 `setParams` **之后**运行，所以它们共有的任何键上它获胜。

## 执行顺序

1. profile pin 解析请求的 ID
2. 别名解析
3. `stripParams` 移除键
4. `setParams` 应用
5. `setParamsByID` 应用，覆盖 `setParams`
6. 请求被代理出去

filters 像管道一样应用：`stripParams | setParams | setParamsByID`。set-if-undefined 键（`key?`）在它自己那一阶段检查请求体，所以被剥掉的键算未定义，而被更早阶段设过的键算已定义。

## 什么时候不该用 filters

如果你要的是一份真正不同的配置——不同的上下文大小、不同的 GPU 层数——那该是一个单独的模型条目，不是 filter。filters 只改写请求体；它们改不了服务器是怎么启动的。

## 相关

- `guides/api-integration/set-if-undefined` — 只在请求没带某参数时才设它
- `reference/config/models` — 带注释的 `filters` 块
- `reference/config/peers` — 对等节点的 filters
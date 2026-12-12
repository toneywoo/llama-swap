---
title: Set-if-undefined——只在请求没带某参数时才设它
summary: 给 setParams 或 setParamsByID 的键加上 ?，只在请求没有携带该参数时才应用这个值。
category: guides
tags: [filters, set-params, set-if-undefined, aliases, sampling]
config_keys: [models.*.filters.setParams, models.*.filters.setParamsByID, peers.*.filters.setParams]
updated: 2026-09-02
---

> 译自 [docs/kb/guides/api-integration/set-if-undefined.md](../../../../../docs/kb/guides/api-integration/set-if-undefined.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# Set-if-undefined——只在请求没带某参数时才设它

`setParams` 与 `setParamsByID` 通常强制它们的值，覆盖客户端发来的一切。给一个参数键加上 `?` 就让它变成 **set-if-undefined**：只有当请求里还没有那个参数时才应用这个值。

```yaml
models:
  qwen:
    filters:
      setParamsByID:
        "${MODEL_ID}:extraction":
          temperature: 0.2      # 强制——客户端改不了
          max_tokens?: 32768    # 默认值——带了 max_tokens 的请求获胜
```

对 `qwen:extraction` 的请求若没有 `max_tokens`，得到 32768。设了 `max_tokens: 4096` 的请求保留 4096。`temperature` 无论哪种情况都是 0.2。

这填上了"服务器没有意见"（参数不在配置里）与"客户端没有发言权"（普通的 `setParams`）之间的空档：服务器给出一个调好的值，客户端仍可为单个请求偏离它，而谁也不用新加一个别名、或把这个值抄进每一个客户端。

它在 `setParams` 管用的任何地方都同样管用：模型的 filters、按别名的 `setParamsByID` 条目，以及对等节点的 filters。

## 语义

filters 像管道一样应用——`stripParams | setParams | setParamsByID`——`?` 键只填它自己那一阶段尚未定义的东西：

- **请求体里存在的任何值都算已定义**——包括 `0`、`false`、`""` 与 `null`。`?` 键只填真正缺失的键。
- **被剥掉的参数算未定义。**`stripParams` 先运行，所以被剥掉的键可以被后面的 `?` 键重新填上。
- **被更早阶段设过的值算已定义。**如果 `setParams` 已经设了某个键，`setParamsByID` 里的 `?` 键就是空操作——只有硬性的 `setParamsByID` 键才覆盖 `setParams`。
- **硬写法赢过 `?` 写法。**如果同一个块里既有 `max_tokens` 又有 `max_tokens?`，用硬值，`?` 那个被无视。
- **键是路径，与 filters 里任何地方一样。**像 `chat_template_kwargs.enable_thinking?` 这样的点号键检查并设置嵌套值；存在性检查针对的正是写入会改动的那个位置，与硬性的 `setParams` 键相同。
- 受保护的参数（`model`）不能被设置，带不带 `?` 都不能。

## 什么时候用哪种

| 写法 | 含义 |
| --- | --- |
| 键不在配置里 | 客户端说了算，上游服务器自己的默认生效 |
| `max_tokens?: 32768` | 服务器建议——请求带了这个键就以请求为准 |
| `max_tokens: 32768` | 服务器强制——请求的值被覆盖 |

## 相关

- `guides/api-integration/filters-and-request-rewriting` — 完整的 filter 管道与执行顺序
---
title: 把 MCP 客户端连到 llama-swap
summary: 把任何 MCP 客户端指向 /api/mcp，搜索 llama-swap 的文档与源代码。
category: guides
tags: [mcp, tools, agent, api, integration, source, code, help, disable]
config_keys: [apiKeys, auth, helpagent.disable]
updated: 2026-10-23
---

> 译自 [docs/kb/guides/api-integration/mcp-endpoint.md](../../../../../docs/kb/guides/api-integration/mcp-endpoint.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 把 MCP 客户端连到 llama-swap

llama-swap 在 `/api/mcp` 上把自己的文档作为一个 MCP 服务器提供。任何 MCP 客户端都能指向一个运行中的实例、询问 llama-swap 的配置——用的就是网页界面 Help 页的那套工具。

```
http://localhost:8080/api/mcp
```

## 要求

这个端点**只说 MCP revision 2026-07-28**。就是这个修订去掉了 `initialize`/`initialized` 握手与 `Mcp-Session-Id` 头，这才让 llama-swap 能用单条无状态 POST 路由提供 MCP，不做任何会话记账。

钉在更老修订上的客户端会拿到一条清晰的 JSON-RPC 错误，而不是莫名其妙的行为：

```json
{"jsonrpc":"2.0","id":0,"error":{
  "code":-32022,
  "message":"unsupported protocol version; this server speaks MCP 2026-07-28 only",
  "data":{"supported":["2026-07-28"],"requested":"2025-06-18"}}}
```

见到这个，说明客户端需要更新；llama-swap 这边没有东西可配置。

## 认证

MCP 端点走的是与 llama-swap 其他 API 相同的认证。如果你的配置设了 `apiKeys`，或设了不带 `allow` hook 的 `auth` 链，它就要求 key。`allow` hook 放行不带 key 的请求，包括更早的 hook 没放行的请求。把 key 作为 bearer token 出示：

```
Authorization: Bearer sk-your-key
```

`x-api-key` 与 HTTP Basic 也行。`apiKeys` 与 `auth` 都没配置时端点是敞开的，所以按你对待 llama-swap 其余部分的方式对待它——见 `guides/api-integration/api-keys-and-auth`。

## 把它关掉

`helpagent.disable` 同时关掉 UI 的 Help 页与这个端点：

```yaml
helpagent:
  disable: true
```

Help 项从侧边栏消失，UI 里的 `/help` 回到主页，`/api/mcp` 回答 `404`，于是没有 MCP 客户端能用这些工具。它在配置重载时生效。默认是 `false`。

没人在用 Help、或这个实例根本不该提供它的配置与源代码工具时，就把它关掉。想保住 Help 而又不想敞开，替代办法是要求 key——用 `apiKeys`，或不带 `allow` hook 的 `auth` 链。

## 这些工具

工具名带命名空间 `<provider>__<tool>`。前缀说明工具来自哪里，等 llama-swap 开始代理别的 MCP 服务器时，名字仍保持唯一。

**`docs__*` — llama-swap 自己的文档**

| 工具 | 它做什么 |
| --- | --- |
| `docs__list_docs` | 每篇文档的 id、标题与摘要；可按 category 或 tag 过滤 |
| `docs__get_doc` | 按 id 取一篇文档，包括 `config.example.yaml` 各节的原文 |
| `docs__search_docs` | 在全部文档里做关键词搜索，返回带 id 的片段 |
| `docs__get_config_schema` | 某个配置键的 JSON schema：类型、默认值、允许的取值、子键 |

**`config__*` — 运行中的配置**

| 工具 | 它做什么 |
| --- | --- |
| `config__get_config` | 这个实例此刻正在运行的配置，YAML 格式，凭据已打码；传一个 jq `query` 来选取其中一部分 |

`config__get_config` 返回的是*有效*配置：默认值已填上，`${env.*}` 与宏引用已展开。`apiKeys`、`auth` 下的各个键、`peers.<id>.apiKey`、看着像秘密的 `cmd`/`env` 参数，以及任何认得出的凭据串，在结果离开服务器之前都被替换成 `[REDACTED]`。正是这一点让 agent 能就眼前实际的配置给出建议。

`query` 参数是一个 [jq](https://jqlang.org/manual/) 表达式，由 [gojq](https://github.com/itchyny/gojq) 求值，所以客户端要什么就问什么，不必读整份文档再把大半扔掉：

| query | 拿回什么 |
| --- | --- |
| 省略，或 `.` | 整个配置 |
| `.models \| keys` | 配置里的模型 id |
| `.models.qwen3` | 一个模型 |
| `.models["qwen3-8b"].ttl` | 某个模型的单个字段（其 id 含 jq 无法裸写的字符） |
| `.models \| to_entries \| map({id: .key, ttl: .value.ttl})` | 每个模型的一个字段 |
| `.models \| to_entries \| map(select(.value.ttl == null)) \| map(.key)` | 没设 `ttl` 的模型 |

结果是 YAML。产生多于一个结果的查询以 `---` 分隔的多个 YAML 文档返回。`null` 表示那个键上什么都没设：要么它不存在，要么它的值就是默认值——默认值是被省略的。`env` 与 `$ENV` 不可用：进程环境里存的正是打码要挡在结果之外的凭据。

一个查询受三重限制，每种拒绝都自带解释，客户端可以拿更窄的查询重试：求值上限五秒；大于 32KB 的结果被拒绝而不是截断返回；构造一个大到存不下的值的查询——`[range(0; 1000000000)]` 之类的——在还在构造时就被叫停。

**`sys__*` — 这台机器的事实**

| 工具 | 它做什么 |
| --- | --- |
| `sys__now` | 当前日期与时间：UTC、服务器本地时间，以及可选的具名时区 |

**`code__*` — llama-swap 的源代码**

| 工具 | 它做什么 |
| --- | --- |
| `code__grep` | 在源码上做正则搜索，ripgrep 风格，返回 `path:line: text` 形式的匹配；可用目录或文件 `path`（如 `internal/config`）与 `glob`（如 `*.go`）收窄 |
| `code__read` | 一个文件，行号形如 `L12:`，附指向 GitHub 上同样几行的链接；`offset` 与 `limit` 翻页 |
| `code__find` | 匹配某个 glob（如 `internal/**/*.go`）的文件路径 |
| `code__ls` | 一个目录的条目，目录以尾部 `/` 标记 |

这些让 agent 能拿实现它的代码来核对文档。

源码是构建本身的 Go 与 TypeScript 文件（不含测试），嵌在二进制里。发行构建与 `make` 构建目标都带它：`make src` 把文件拷进 `internal/mcptools/sourcecode/_src`，`embed_src` 构建标签把它们嵌入。它给二进制增加约 1.7MB，在工具读它之前不占内存。什么都不用下载，运行时也不需要 git。`code__read` 链接到 GitHub 上发行标签的同几行（llama-swap v266 用 `v266`；开发构建用 `main`）。

会出的错：

- **"source code is not embedded in this build"。**二进制构建时没带 `-tags embed_src`，比如用了裸的 `go build` 或 `go install`。跑 `make src` 再带 `-tags embed_src` 构建，或者用发行构建。
- **构建以 `pattern _src: no matching files found` 失败。**设了 `embed_src` 标签却没先跑 `make src`。
- **本地构建显示的是旧代码。**`_src` 是 `make src` 运行时做的拷贝。`make` 构建目标每次都跑它；手动的 `go build` 不跑。

每个工具都标了 `readOnlyHint`，所以在运行工具前会先询问的客户端可以放心地自动批准。`sys__now` 不是 `idempotentHint`——它的答复本来就应该在调用之间变化。

一个不错的首个请求是 `docs__list_docs`——它是所有可用东西的地图。

## 列出与缓存

`tools/list` 是分页的。应答带着 `nextCursor` 时，把它作为 `params.cursor` 传回去拿下一页；没有 `nextCursor` 就说明你拿到全部了。今天工具只有寥寥几个，一页就装得下，但客户端应该跟着 cursor 走，而不是假定如此。

应答还带着 `ttlMs` 与 `cacheScope`。因为端点是无状态的，它永远发不出 `notifications/tools/list_changed`，所以 `ttlMs` 是客户端获知多久重新列一次的方式，而不是等通知说什么时候变了。

## 手动调用它

从 2026-07-28 起需要三个头，好让代理不必解析请求体就能路由：`Mcp-Protocol-Version`、`Mcp-Method`（必须与体里的 `method` 一致）、以及 `Mcp-Name`（必须与 `params.name` 一致，仅 `tools/call` 时）。

```console
$ curl -s localhost:8080/api/mcp \
    -H 'Content-Type: application/json' \
    -H 'Mcp-Protocol-Version: 2026-07-28' \
    -H 'Mcp-Method: tools/list' \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```console
$ curl -s localhost:8080/api/mcp \
    -H 'Content-Type: application/json' \
    -H 'Mcp-Protocol-Version: 2026-07-28' \
    -H 'Mcp-Method: tools/call' \
    -H 'Mcp-Name: docs__search_docs' \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/call",
         "params":{"name":"docs__search_docs","arguments":{"query":"ttl unload"}}}'
```

## 会拿回什么

跑了但答不上来的工具——未知的文档 id、没有匹配的搜索——返回一个**正常结果**，带 `isError: true` 与解释问题的文本，好让模型读到纠正再来一次：

```json
{"content":[{"type":"text","text":"Error: no document with id \"guides/model-runtime/ttl\". Did you mean one of: guides/model-runtime/ttl-and-unloading?"}],
 "isError":true}
```

只有协议层面的问题——未知的方法、头不匹配、坏的请求体——才以 JSON-RPC 错误的形式回来。

## 注意事项

- `GET` 与 `DELETE` 返回 `405`。端点只收 POST；它从不流式，也没有会话可删。
- 不支持 JSON-RPC 批处理。MCP 在修订 2025-06-18 里把它去掉了。
- 结果有大小上限，好装进本地模型的上下文窗口。`docs__get_doc` 截断时会说明，并告诉你续读的 `offset`；`config__get_config` 从不截断，它会要一个更窄的 `query`。被切掉的 `code__*` 结果以一个方括号提示结尾，说明省掉了什么、怎么拿到，比如 `[Showing lines 1-200 of 387. Use offset=201 to continue.]`。

## 相关

- `guides/api-integration/api-keys-and-auth` — 保护这个端点
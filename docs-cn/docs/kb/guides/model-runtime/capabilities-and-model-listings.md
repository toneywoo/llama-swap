---
title: 模型能力与模型列表
summary: 在 /v1/models 里宣传图像、工具、推理强度等级与上下文长度，自动或手动。
category: guides
tags: [capabilities, voices, speech, models, tools, reasoning, vision, context, autodetect, embeddings, reranker, llama-server, vllm, halogen, playground, decisions]
config_keys: [models.*.capabilities, models.*.capabilities.disableAuto, models.*.capabilities.voices, models.*.capabilities.embeddings, models.*.capabilities.reranker, models.*.capabilities.reasoning, models.*.capabilities.reasoning_efforts, models.*.metadata, store.path]
updated: 2026-12-17
---

> 译自 [docs/kb/guides/model-runtime/capabilities-and-model-listings.md](../../../../../docs/kb/guides/model-runtime/capabilities-and-model-listings.md)｜基线 commit `d23881a`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 模型能力与模型列表

`capabilities` 描述一个模型能接受或产出什么。llama-swap 通过 `/v1/models` 报告它，客户端就能挑到兼容的模型。这只是列表元数据：它不改变路由，也不改变请求怎么被代理。特别是 `tools: true` 让列表报告 `capabilities.function_calling: true` 并宣传 `tools` 与 `tool_choice` 为支持的参数。它本身并不启用工具调用；模型仍然需要兼容的聊天模板与运行时。

## 自动发现

模型第一次就绪时，llama-swap 问上游服务器它支持什么，并缓存答案。凡是你自己没有设置的，都从那个答案里填充。

```yaml
models:
  vision-model:
    cmd: llama-server -m vision.gguf --mmproj mmproj.gguf --port ${PORT}
    # 不需要 capabilities 块
```

这个模型被加载过一次之后，`/v1/models` 就会自己报告它的上下文长度与图像输入。

报告的上下文长度是一个请求实际能用的窗口，不是模型被训练的那个。用比模型支持的更小的 `--ctx-size` 启动的 llama-server 宣传那个更小的数字；槽被封顶的服务器宣传每槽的窗口，而不是它加载的总量。

每种服务器能报告什么：

| | llama-server | vLLM | halogen |
| --- | --- | --- | --- |
| 上下文长度 | 是，加载的 `n_ctx` | 是，`max_model_len` | 是 |
| 图像输入 | 是 | 否 | 是 |
| 音频或视频输入 | 是 | 否 | 否 |
| 工具 | 是，从聊天模板读 | 否 | 是 |
| decision 模型输出 | 是，从 `/v1/models` 读 | 否 | 否 |
| 音频输出（speech） | 是，从 `/v1/models` 读 | 否 | 否 |
| reasoning 支持与等级 | 是，从 `/props` 读 | 从 `/v1/models` 的能力读 | 是，从 `/health` 读 |
| reranker | 否 | 否 | 否 |
| embeddings | 否 | 否 | 否 |

llama-server 从 `/props` 读，halogen-flash-server 从它的 `/health` 读——该项目文档写明那是运行中的构建接受什么的权威报告。两者都随部署而变：halogen 只在带视觉塔启动时才提供图像，这是读出来的、不是假定的。

模型输出什么是 `/props` 显示不了的唯一一件事，所以它从 llama-server 自己的 `/v1/models` 的 `output_modalities` 里读。decision 模型应答 `/v1/systemone` 且不生成文本；llama-server 用 `["decisions"]` 标记它们，llama-swap 为它们报告 `out: [decisions]`、不给工具，无论它们的聊天模板说什么。列表还给它们挂上 `capabilities.decisions: true`，UI 把它显示为 Decisions 徽章。speech 模型报告音频：LFM Audio 报告 `["text", "audio"]`、得到 `out: [text, audio]`；纯 speech 模型报告 `["audio"]`、得到 `out: [audio]`。只有音频输出并不意味着模型能主持 `/v1/realtime` 会话（Playground 的 Realtime 页签）；那还需要一个会聊天的模型，比如 LFM Audio。

vLLM 是那个单薄的。它提供的东西什么都不说：说不说它是以 `--enable-auto-tool-choice` 启动的，也说不说模型收不收图像，所以 vLLM 模型上这些要手动设置。其他在 `/v1/models` 里列上下文长度的服务器，如 Gufo 与 yamz（`max_context`），也以同样的方式读：只有上下文长度。

llama-swap 从服务器自己的 `/v1/models` 的 `owned_by` 字段挑对读取器：`llamacpp`、`vllm` 或 `halogen`。想查一个服务器会被识别成什么，直接问它：

```bash
curl -s localhost:PORT/v1/models | jq -r '.data[0].owned_by'
```

报告别的什么的服务器被晾在一边，包括图像、speech 与转写服务器——它们没有可读的能力面。保持上游 API 的 llama.cpp 分支报告 `llamacpp`，以同样方式被读。

## 手动设置 capabilities

你写的值按字段获胜，只要它们不是该类型的零值。发现只填空隙，所以你可以只纠正一个字段而不放弃其余的：

```yaml
models:
  vllm-model:
    cmd: vllm serve my-model --port ${PORT} --enable-auto-tool-choice
    capabilities:
      # vLLM 报告不了这个，所以在这里说
      tools: true
      # context 仍从 max_model_len 自动填充
```

只设置模型真正支持的东西。虚假的宣称会让客户端发出失败或被忽略的请求。

## 宣传推理强度等级

带推理强度选择器的客户端需要知道模型会不会推理、接受哪些等级。`capabilities.reasoning` 标记支持，`capabilities.reasoning_efforts` 按选择器的顺序列出等级。上游公布它们时两者都会自动发现：llama-server 的 `/props`（`supports_reasoning_effort` 与 `reasoning_effort_levels`）、halogen 的 `/health`（`reasoning_effort_values`）、radiance 的能力对象、Neuralwatt 的 `metadata.reasoning` 块，以及其他宣传 `reasoning` 或 `supported_parameters: [reasoning]` 的列表。上游支持强度但不公布等级时，手动设置：

```yaml
models:
  reasoner:
    cmd: llama-server -m model.gguf --port ${PORT}
    capabilities:
      reasoning: true
      reasoning_efforts: [low, medium, high]
```

`/v1/models` 按我们支持的客户端兼容形状报告结果：

- OpenRouter 的顶层 `reasoning` 对象，带 `mandatory` 与 `supported_efforts`
- Vercel AI Gateway 的 `reasoning_options`（等级已知时为 `{ "type": "effort", "values": [...] }`）与 `tags: ["reasoning"]`
- Anthropic 的 `capabilities.effort` 与 `capabilities.thinking`
- llama-swap 的 `meta.llamaswap.reasoning`，形如 `{ "supported": true, "efforts": [...] }`
- 带 `reasoning` 与 `reasoning_effort` 的 `supported_parameters`

强度值是接受的字符串，不是固定枚举。对等节点模型从对等节点的模型列表拉取 reasoning 元数据，包括按字面列出的普通对等 ID，并保持其对等节点宣传的形状。对等节点只报告一种形状时（比如 OpenRouter 的 `reasoning` 块、Vercel 的 `reasoning_options` 或 Anthropic 的 `capabilities.effort`），缺少的形状会被补齐。未配置也未发现 reasoning 能力时，自定义的 `metadata.reasoning` 与 `metadata.reasoning_efforts` 值原样保留；有可用能力时，生成的列表元数据会替换它们。

这些字段只是列表元数据：它们不改写请求，也不让上游遵守 `reasoning_effort`。那仍然取决于服务器构建与模型的聊天模板，所以只宣传后端真正映射的等级。

## 标记 embedding 与 rerank 模型

embedding 服务器没有可探测的东西：没有哪个端点能在不发真实请求的情况下把一个 embedding 模型与聊天模型区分开，所以发现永远不会填这个。reranker 同理。两者都手动设 flag：

```yaml
models:
  gte-modernbert:
    cmd: llama-server -m gte-modernbert-F16.gguf --embedding --pooling cls --port ${PORT}
    capabilities:
      embeddings: true
      context: 8192
  gte-reranker:
    cmd: llama-server -m gte-reranker-F16.gguf --embedding --pooling rank --port ${PORT}
    capabilities:
      reranker: true
      context: 8192
```

这些 flag 只改变列表元数据：`/v1/models` 报告 `capabilities.embeddings: true` 或 `capabilities.reranker: true`，客户端就能把这些模型与聊天模型区分开、为它们过滤、并显示徽章。哪个 flag 都不启动、停止或改路由任何东西；服务器实际提供什么由它的命令行决定。没有 flag 时，一个从 `/props` 报告 `text -> text` 的 embedding 模型在列表里与聊天模型无法区分。

## 不加载模型就读 /props

`GET /props?model=<id>` 被转发给模型，所以默认它会启动模型，而在吃紧的 `capacity` 池下它会停掉另一个模型来腾地方。一个读取列表里每个模型的上下文大小的客户端，比如 llama.vscode 扩展，会把它们一个接一个地加载。

加上 `autoload=false`——llama-server 路由模式收的同一个参数——就只从已经在运行的模型读 `/props`：

```bash
curl -i "localhost:8080/props?model=my-model&autoload=false"
```

就绪或仍在启动的本地模型照常应答。处于任何其他状态的本地模型不被启动、也什么都不停；请求得到 `409 Conflict`。客户端然后可以用 `/v1/models` 的 `context_length`，它在模型被加载过一次之后填充。

只有 `autoload=false` 与其他不是 `true` 或 `1` 的值跳过加载，所以 `autoload=0` 也一样。省略这个参数、或留空，照常加载模型。只有 `/props` 检查它，且只对本地模型。对对等模型的请求原样转发，由对等模型决定怎么处理。

## 关掉发现

设为零值的字段（`false`、`0`、`[]`）与你从没写过的字段分辨不出，所以 `tools: false` 覆盖不了发现出来的 `true`。要完全掌控一个模型的列表，把发现关掉：

```yaml
models:
  my-model:
    cmd: llama-server -m model.gguf --port ${PORT}
    capabilities:
      disableAuto: true
      in: [text]
      out: [text]
      context: 8192
```

`disableAuto: true` 时模型宣传的恰好是你写的，别无其他。只设它自己、不带其他字段时，它什么都不宣传。

## 给 speech 模型设置声音列表

`GET /v1/audio/voices?model={id}` 通常发往上游服务器。`capabilities.voices` 是一个覆盖：设置它，改为从配置应答请求：

```yaml
models:
  tts:
    cmd: my-tts-server --port ${PORT}
    capabilities:
      in: [text]
      out: [audio]
      voices: ["voicea", "voiceb", "voicec"]
```

```bash
curl -s 'localhost:8080/v1/audio/voices?model=tts'
# {"model":"tts","voices":["voicea","voiceb","voicec"]}
```

应答是一个带 `voices` 数组与 `model` id 的 JSON 对象。OpenAI 没有列声音的端点，所以这是 llama-swap 的约定，不是 OpenAI 格式。Playground 的 speech 页签读它。应答不启动模型，声音也不出现在 `/v1/models` 里。`voices` 为空或未设置时没有覆盖，请求照常去上游服务器，它会在模型没运行时启动模型。这只适用于本地模型，不适用于对等模型。

## 模型列表里的自定义元数据

模型的 `metadata` 块按原样复制进 `/v1/models` 的 `meta.llamaswap` 下。它与从 capabilities 生成的字段分开——那些在模型条目的顶层——所以两者从不互相覆盖：

```yaml
models:
  example:
    cmd: llama-server -m model.gguf --port ${PORT}
    metadata:
      context_window: 59940
      reasoning: true
```

模型被加载、能力被发现之后，列表长这样：

```json
{
  "id": "example",
  "context_length": 60160,
  "context_window": 60160,
  "meta": {
    "llamaswap": { "context_window": 59940, "reasoning": true },
    "n_ctx": 60160
  }
}
```

顶层的 `context_window` 是发现出来的值，`meta.llamaswap.context_window` 是你自己的。读你自己键的客户端必须到 `meta.llamaswap` 下面找。元数据在发现前后是相同的。

llama-swap 会往 `meta.llamaswap` 里加几个它自己的键（`type`、`aliases`、`upstream`，以及别名条目上的 `modelID`）。如果你的 `metadata` 用了其中一个名字，llama-swap 的值获胜。

## Playground 怎么用它

Playground 的每个页签找它需要的模态，并把那些模型列在最前，放在"Matching Capabilities"下：

| 页签 | 要什么 |
| --- | --- |
| Chat | `in` 有 `text` 或 `image`，`out` 有 `text` |
| Images | `out` 有 `image` |
| Videos | `out` 有 `video` |
| Speech | `in` 有 `text`，`out` 有 `audio` |
| Transcription | `in` 有 `audio`，`out` 有 `text` |
| Rerank | `reranker: true` |
| Embeddings | `embeddings: true` |
| Help 的 Docs agent | `tools: true` |

模型一旦被加载，发现就自己填好这里的大多数，所以 llama-server 模型通常自己就排好序。什么都不报告的模型仍会被列出，放在更下面的"Local"里，所以没有东西会因为缺配置而从选择器里消失。图像、视频、speech 与转写服务器是最值得手动设置的：从它们那里什么都读不到，所以没有 `in`/`out` 块它们永远不会排到自己页签的最前。

## 会出的错

**从没被加载过的模型什么都不显示。**得服务器在跑才能问它。把模型加载一次，值就出现了，之后它再被卸载也还在。

**除非你配置一个 store，发现出来的值活不过重启。**缓存住在 llama-swap 的 SQLite 数据库里，而它除非设了 `store.path` 否则在内存中：

```yaml
store:
  path: /var/lib/llama-swap/llama-swap.db
```

没有它，每次重启都从空缓存开始，每个模型都得再加载一次能力才重新出现。

**缓存可能是陈旧的。**值在模型每次启动时刷新，所以在两次加载之间它们描述的是上一次运行。改模型的 `cmd` 会立即作废它的条目，所以缩小 `--ctx-size` 不会继续宣传旧数字；但同一条命令的其他改动（比如换个 `--mmproj`）要到模型下次加载才生效。

**工具支持是从聊天模板读的。**llama-server 报告的是模板能做什么，不是模型被训练成什么。一个能渲染工具列表的模板会被宣传为支持工具，哪怕模型根本不擅长用它们。
---
title: 没有 GPU 也用 fake-model 测试 llama-swap
summary: fake-model 是一个以可配置的加载时间与 token 速度应答的迷你 OpenAI 兼容服务器，用于在没有真模型的情况下测试切换、加载与流式。
category: guides
tags: [fake-model, testing, mock, load-test, streaming, health-check, video, tools]
config_keys: [models.*.cmd, models.*.checkEndpoint, models.*.ttl]
updated: 2026-12-24
---

> 译自 [docs/kb/guides/tools/fake-model.md](../../../../../docs/kb/guides/tools/fake-model.md)｜基线 commit `2942629`（2026-12-26 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 没有 GPU 也用 fake-model 测试 llama-swap

`fake-model` 是 llama-swap 仓库里的一个小服务器，它以固定速度用 lorem ipsum 应答 `/v1/chat/completions`，用预置片段应答 `/v1/videos` 与 stable-diffusion.cpp 的 `/sdcpp/v1/vid_gen` API。它不加载任何模型，所以用它来试切换、TTL、group、客户端流式与加载反馈，既不花 VRAM 也不用等真后端。它无视提示词。

从仓库根构建它：

```bash
go build -o fake-model ./cmd/fake-model
```

## flags

| flag | 默认 | 含义 |
| --- | --- | --- |
| `-listen` | `localhost:9898` | 监听的地址 |
| `-tokens` | `1000` | 每条回复里的补全（输出）token 数 |
| `-tps` | `75` | 每秒补全（输出）token 数（decode） |
| `-prompt-tokens` | `100` | 报告的整个提示词 token 数，含缓存的（Prompt 与 Prefill） |
| `-cache-tokens` | `0` | 多少提示词 token 是缓存的；它们不占 prefill 时间（Cached） |
| `-prefill-tps` | `2000` | 模拟的提示词（prefill）每秒 token 数（Prefill） |
| `-draft-tokens` | `0` | 投机解码的草稿 token（Drafted；0 表示不显示） |
| `-draft-accepted` | `0` | 投机解码被接受的草稿 token（Draft Accepted） |
| `-load` | `0s` | 模拟的加载时间（`2s`、`500ms`） |
| `-video-time` | `10s` | 每个视频任务生成需要多长时间 |
| `-video-fail` | `false` | 让每个视频任务都以 `failed` 结束 |

它在每条回复上报告完整的 usage 与 timings 块，所以 activity 的各列（Prompt、Generated、Cached、Prefill、Decode、Duration、Drafted）全都有值，不只是 token 计数。

## 配置

```yaml
models:
  fake-slow:
    cmd: ./fake-model -listen localhost:${PORT} -load 10s -tokens 300 -tps 30 -prompt-tokens 120 -cache-tokens 60
    ttl: 60
  fake-fast:
    cmd: ./fake-model -listen localhost:${PORT} -tps 200 -prefill-tps 4000
```

`/health` 在 `-load` 走完之前返回 503，之后返回 200，所以 llama-swap 在这段时间里把模型报告为加载中。把 `-load` 选得比 `healthCheckTimeout` 大，就能看到一个永远变不成 Ready 的模型是怎么被报告的。

## 它做什么、不做什么

- 流式（`"stream": true`）时按角色分块、每 tick 一个词，然后一个带 usage/timings 的末块，然后 `data: [DONE]`。不流式时它等 `(prompt-tokens - cache-tokens) / prefill-tps + tokens / tps` 秒，返回单个 JSON 应答。
- 加载期间到达的请求等到加载完成。
- `/v1/videos` 与 `/sdcpp/v1/vid_gen` 返回一个在 `-video-time` 之后于后台完成的任务，用于测试 `guides/api-integration/v1-videos`。任务一次只跑一个，fake-model 停止时它们丢失。
- 发到 `/sdcpp/v1/vid_gen` 的 Settings 会写进日志，用来检查 Playground 这类客户端发了什么。
- 只有 `/health`、`/v1/chat/completions`、`/v1/videos` 与 `/sdcpp/v1/` 存在。其他一切都返回 404，所以经它的 embeddings、`/v1/models` 之类请求会失败。
- 回复永远是同一段文本，`model` 字段永远是 `fake-model`，不管请求说什么。
- `-listen` 必须与模型的 `proxy` 一致。在 `cmd` 里用 `${PORT}` 能让它们保持一致（见 `guides/model-runtime/writing-cmd`）。

`/sdcpp/v1/img_gen` 模拟一个带进度的图像任务，返回 `batch_count` 张合成 PNG（1–8，默认 1）。
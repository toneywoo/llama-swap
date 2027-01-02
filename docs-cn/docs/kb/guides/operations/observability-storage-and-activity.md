---
title: 可观测性、存储与 Activity
summary: 用日志、metrics、captures 与 Activity 视图诊断请求并保留有用的历史。
category: guides
tags: [operations, logs, metrics, activity, captures, stdout, http, realtime, websocket]
config_keys: [logLevel, logToStdout, metricsMaxInMemory, captureBuffer, store.path, store.persistCaptures]
updated: 2026-12-31
---

> 译自 [docs/kb/guides/operations/observability-storage-and-activity.md](../../../../../docs/kb/guides/operations/observability-storage-and-activity.md)｜基线 commit `3f2ad63`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 可观测性、存储与 Activity

用 Activity 视图看近期的请求耗时与模型事件，用日志看进程与代理故障，用 metrics 看趋势。`metricsMaxInMemory` 与 `captureBuffer` 限定内存里保留的数据量；只在内存代价可接受时调大它们。

```yaml
logLevel: debug
logToStdout: "proxy,http"
metricsMaxInMemory: 1000
captureBuffer: 100
```

## Hipfire 请求指标

Hipfire 从 `/v1/models` 里的 `owned_by: hipfire` 自动认出。不需要任何指标配置：JSON 与流式应答使用 API 的用量计数，`timings.prefill_tok_s` / `timings.decode_tok_s` 供 Activity 视图的 Prefill 与 Decode 两列使用。缓存的提示词 token 计入输入数，不会第二次加上。

如果 Hipfire 不报告解码速率（例如在多槽路由上），Decode 保持未知。`hipfire.tok_s` 包含 prefill 时间，不作为 decode 的兜底。`tau` 与 `cycles` 不是草稿/接受 token 计数，所以那些列也保持未知。Hipfire 的模型列表不报告上下文长度或工具/视觉能力；需要时手动配置它们。

## 日志流

llama-swap 保留三条日志流。每条在 UI 的 Logs 页上有自己的页签，也有自己的端点 `GET /logs/stream/<stream>`：

- `proxy`：llama-swap 自己的消息，比如模型切换、加载与错误。
- `upstream`：上游进程的 stdout 与 stderr 的副本。
- `http`：每个 HTTP 请求一行访问日志（客户端、方法、路径、状态、大小、耗时）。

`logToStdout` 选择哪些流同时写进 stdout。它接受一个逗号分隔的列表，比如 `"proxy,http"` 或 `"upstream,http"`，或者 `"both"`（所有流）与 `"none"` 之一。默认是 `"proxy"`。

会出的错：

- HTTP 访问行过去是 proxy 日志的一部分。用默认的 `"proxy"` 它们不再到达 stdout。想保留就用 `"proxy,http"`。
- 列表之外的值，比如 `true` 或 `"proxy,debug"`，会让配置加载失败。
- `logToStdout` 只在启动时读取。改它之后要重启 llama-swap。

## 让 activity 与 captures 挺过重启

默认 activity 行与请求/应答 captures 存在内存里，重启即丢。`store.path` 把 activity 行存进一个 SQLite 文件。`store.persistCaptures: true` 连 captures 一起存，放在它旁边的第二个 SQLite 文件里，名字是在基名上加 `_captures`：

```yaml
store:
  path: /data/metrics.db # captures 进 /data/metrics_captures.db
  persistCaptures: true
captureBuffer: 2048 # 保留的压缩 captures 的 MB 数
```

captures 住在自己的文件里，大块头不会拖慢 activity 日志。每条 activity 行记录它那次 capture 的 ID，比如 `26103120-a7Kq`：UTC 小时（yymmddhh）加四个随机字符。capture 被修剪掉的行不显示 capture。

`captureBuffer` 按压缩后的大小同时限制内存与磁盘上的 captures。新 capture 把总量推过上限时，最旧的 captures 在后台被删除。`captureBuffer: 0` 关掉 captures。已存的 captures 留在文件里，但在 captures 重新打开之前被藏起来。SQLite 复用已删 captures 的空间，所以文件涨到大约 `captureBuffer` 后就停在那个大小。

会出的错：

- 只有 `persistCaptures` 而没有 `store.path` 会让配置加载失败。
- 只移动或重命名两个文件之一会破坏这对。要么两个一起动，要么改 `store.path` 并把 `metrics_captures.db` 重命名成匹配的。
- 单个 capture 大于 `captureBuffer` 时被跳过，并记一条警告。
- 在极高的请求率下，同一小时里的两个请求可能抽到同一个 capture ID。第二个 capture 被跳过并警告；第一个绝不被覆盖。

## 任务状态与结果

`GET /api/metrics/activity` 返回的每一行带一个 `task`（如 `chat`、
`image_generation` 或 `video_generation`）和一个 `task_status`：

| 状态 | 含义 |
| --- | --- |
| `completed` | 任务给出了结果 |
| `failed` | 服务器以错误应答或中途停止，或其任务失败。见 `error_msg` |
| `cancelled` | 客户方挂断，或任务被取消 |
| `interrupted` | 后台任务丢失，例如因为它的模型被卸载或 llama-swap 停止 |

`task_results` 里有 token 计数表达不了的数值：

| 任务 | 结果 |
| --- | --- |
| 图像 | `count`、`width`、`height`、`steps` |
| 视频 | `width`、`height`、`seconds`、`steps`、`frames`、`fps` |
| 嵌入 | `count`、`dimensions` |

视频任务、以及经 `/sdcpp/v1/img_gen` 创建的图像任务，运行期间列在
In-flight Requests 下，结束时得到它们的那一行。

Activity 页有只显示一种模态的按钮：文本、图像、视频、音频或嵌入。图表与
表列随它改变，例如改成每图像耗时与最常见的尺寸。"All" 有一张任务类型图，
跨时间对比各模态。Table 页签里，"Group by modality" 给每种模态自己的表。

API 接受同样的过滤，作为可重复的 `task` 参数：

```
GET /api/metrics/activity?task=image_generation&task=image_edit
```

会出的错：

- **结果缺失。** 服务器没有报告它。只有 stable-diffusion.cpp 报告图像的
  `steps`，图像尺寸只对 PNG、或响应点名尺寸时已知。流式图像没有结果。
- **模态按钮缺失。** 所选模型在 Activity 日志里有多于一种模态时，它们才出现。

## Realtime 会话

一条 `/v1/realtime` websocket（Playground 的 Realtime 页签，或任何 OpenAI Realtime 客户端）是一行 Activity，在 socket 关闭时写入。它的任务是 `realtime`，状态是 `101`，耗时是整个会话。llama-swap 在会话事件经过时读取它们，填出：

- Generated：每条回复的 `output_tokens` 之和。
- Decode：这些 token 除以从每条回复的首个输出到它结束的时间。Prompt 与 Prefill 留空；llama-server 两样都不报。
- Meta：`session` id、`replies`、`interrupted`（被插话取消的回复）、以秒计的 `audio_in` 与 `audio_out`、`text_messages`，以及带 `last_error` 消息的 `errors`。

会出的错：

- 会话结束之前不出现行。一直开着的会话还没有行；它显示在 Activity 页的在途列表里。
- 被拒的 upgrade，比如启动失败的模型，按一次普通的失败请求连同它的错误记录，而不是记成会话。
- 会话没有 capture。它们的流量大多是 base64 音频。

不要把秘密放进 captures 或调试日志。诊断完一个问题后就缩短保留。
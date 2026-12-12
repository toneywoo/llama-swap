---
title: 为模型编写 cmd
summary: 用 cmd 与 ${PORT} 的最小模型配置，外加 proxy、checkEndpoint 加载进度、Docker，以及 llama-server 的 --jinja flag。
category: guides
tags: [cmd, port, proxy, model-id, check-endpoint, health-check, loading-progress, tools, tool-calling, jinja, llama-server, minimal, configuration, getting-started, docker, container]
config_keys: [models.*.cmd, models.*.proxy, models.*.checkEndpoint, models.*.env, startPort, healthCheckTimeout]
updated: 2026-11-04
---

> 译自 [docs/kb/guides/model-runtime/writing-cmd.md](../../../../../docs/kb/guides/model-runtime/writing-cmd.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 为模型编写 `cmd`

`cmd` 是模型上唯一必填的设置。它是一条普通的命令行——就是你自己会在 shell 里敲来启动服务器的那条。

较新的 `llama-server` 构建默认启用 `--jinja`。如果模型用散文描述一次工具调用而不是真的发起调用，你的构建早于那个默认——在 `cmd` 里显式加上 `--jinja`。没有它，llama.cpp 会悄悄忽略请求里的 tools 数组。单独的 `capabilities.tools` 设置只向客户端宣称支持；它不在 llama-server 里启用工具调用。

## 最小可用配置

最小的 `llama-server` 配置必须把分配到的 `${PORT}` 传给服务器。省略 `--port ${PORT}` 会让 llama-server 监听在 llama-swap 默认 proxy 目标之外的地方。

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

最小的 `llama-server` 命令里要保留 `${PORT}`。它是 llama-swap 分配的主机端口，也是默认 `proxy` 使用的端口。

## 多行与注释

用 YAML 块标量（`|`）把它拆开。以 `#` 开头的行在命令运行前被剥掉，所以你可以给 flag 加注释：

```yaml
cmd: |
  llama-server --port ${PORT}
  --model /models/qwen3-8b.gguf
  --ctx-size 16384
  # 只有早于 --jinja 默认开启变化的构建才需要
  --jinja
  --cache-type-k q8_0
```

## 三个内置宏

| 宏 | 展开为 | 可用处 |
| --- | --- | --- |
| `${PORT}` | 分配给这个模型的空闲端口，从 `startPort`（默认 5800）起 | `cmd`，以及 `cmd` 用到它之后模型里的任何其他地方 |
| `${MODEL_ID}` | 模型在 `models` 映射里的键 | 模型里的任何地方，以及全局宏 |
| `${PID}` | 上游进程 id | 只在 `cmdStop` |

这些名字是保留的——你不能定义一个叫 `PORT`、`PID` 或 `MODEL_ID` 的宏。

## `proxy`：什么时候需要它

`proxy` 告诉 llama-swap 把请求发到哪里。它默认是 `http://localhost:${PORT}`。

- **`cmd` 里用了 `${PORT}`？**省略 `proxy`。默认就是对的。
- **`cmd` 里写死了端口？**你*必须*把 `proxy` 设成一致，否则 llama-swap 代理到错地方，每个请求都超时。
- **在容器里运行？**显式设置——`proxy: "http://127.0.0.1:${PORT}"`——因为容器内的端口与容器外的不同。在 `-p ${PORT}:8080` 里，`${PORT}` 是主机端口，`8080` 是容器端口。

这个不一致是最常见的单个配置错误。如果模型启动成功但请求挂起或返回连接错误，先查它。

## `checkEndpoint`：知道它何时就绪

llama-swap 轮询 `checkEndpoint`（默认 `/health`）直到它返回 HTTP 200，在此之前压着请求。不暴露 `/health` 的服务器需要改它：

```yaml
checkEndpoint: /v1/models
```

设 `checkEndpoint: "none"` 完全跳过健康检查——llama-swap 随即转发第一个请求，这通常意味着它在服务器还在加载权重时就失败。只对没有可用就绪端点的服务器使用它。

### 加载进度

服务器未就绪时，它可以用非 200 状态加这样一个 JSON 体回答健康检查来报告进度：

```json
{"progress": 0.42, "message": "loading tensors 12/28"}
```

- `progress` 是已加载的比例，从 `0` 到 `1`。范围外的值会被钳制，所以像 `42` 这样的百分比会被读作已全部加载。
- `message` 是当前步骤的简短描述。llama-swap 保留前 1024 个字符。
- 任一字段都可以省略。两者都没有的体、或不是 JSON 的体，被当作普通的"还没就绪"。llama-server 自己的加载应答就属于这一类。

Models 页与模型的详情页在模型启动期间显示百分比、进度条与消息。

报告的 `progress` 值每次变化，llama-swap 就重启 `healthCheckTimeout` 倒计时。于是这个超时限制的是加载*没有进展*可以持续多久，而不是总共可以花多久——一个不断报告进度的大模型永远不会被掐断。`progress` 停止变化的服务器会以 `health check timed out after ... without loading progress` 失败，即使它的 `message` 一直在变（比如一个 ETA 倒计时）。

没有 `progress` 时，超时照常工作：服务器必须在 `healthCheckTimeout` 内返回 200。单独的 `message` 会显示在 UI 里，但不延长超时。把 `healthCheckTimeout` 设得比任何 `progress` 不动的加载步骤都长。

## 环境变量

`env` 往命令的环境里注入变量。每个条目是一个 `NAME=value` 字符串：

```yaml
env:
  - "CUDA_VISIBLE_DEVICES=0,1"
  - "HSA_OVERRIDE_GFX_VERSION=11.0.0"
```

这是给单个模型钉 GPU 的正确地方。注意 `env` 的值是你的配置文件的一部分——把秘密挡在它外面见 `guides/api-integration/api-keys-and-auth`。

## 模型文件

llama-swap 没有任何设置会从 Hugging Face 或其他模型仓库下载缺失的 GGUF。文件必须已经存在，或者配置好的 `cmd` 必须在启动推理服务器之前把它取来。

## 任何兼容 OpenAI 的服务器

这里没有什么是 llama.cpp 特有的。vLLM、SGLang、TabbyAPI、Ollama 的 OpenAI 端点以及任何说这个 API 的东西都同样工作——启动它，把端口告诉 llama-swap，让 `checkEndpoint` 指向一个会返回 200 的东西。

如果上游期望的模型名与你的 llama-swap ID 不同，用 `useModelName` 在出去的路上改写它。

## 相关

- `reference/config/models` — 每个模型设置，带注释
- `guides/configuration/macros` — 从长命令里去掉重复
- `guides/model-runtime/troubleshooting-model-wont-load` — 它起不来的时候
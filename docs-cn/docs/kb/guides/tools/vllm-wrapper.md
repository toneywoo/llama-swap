---
title: 用 vllm-wrapper 与 sleep mode 快速切换 vLLM
summary: vllm-wrapper 用作 cmd 与 cmdStop，让 llama-swap 把运行中的 vLLM 服务器放入睡眠而不是停掉它，并在下一个请求时唤醒。
category: guides
tags: [vllm-wrapper, vllm, sleep-mode, wake-up, vram, swap, tools]
config_keys: [models.*.cmd, models.*.cmdStop, models.*.proxy, models.*.ttl]
updated: 2026-12-22
---

> 译自 [docs/kb/guides/tools/vllm-wrapper.md](../../../../../docs/kb/guides/tools/vllm-wrapper.md)｜基线 commit `d23881a`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 vllm-wrapper 与 sleep mode 快速切换 vLLM

从零启动 vLLM 很慢。vLLM 的 sleep mode 在保住进程存活的同时释放 GPU 内存，所以唤醒它比冷启动快得多。`vllm-wrapper` 把这个接到 llama-swap 上：

- `vllm-wrapper serve` 是模型的 `cmd`。它唤醒 vLLM 服务器（没在跑就启动它），等到它健康，然后把 `${PORT}` 代理到它。
- `vllm-wrapper sleep` 是模型的 `cmdStop`。它让 vLLM 入睡并停掉 `serve` 进程。vLLM 服务器保持运行、睡着。

vLLM 必须以 `--enable-sleep-mode` 启动。vllm-wrapper 跑在 Linux 与 macOS 上，随统一的 llama-swap 镜像发布。从仓库根构建它：

```bash
go build -o vllm-wrapper ./cmd/vllm-wrapper
```

## 配置

`--` 之后的一切是 vLLM 命令，被直接启动（不经 shell）：

```yaml
models:
  qwen-7b:
    cmd: |
      vllm-wrapper serve
      --vllm-url http://127.0.0.1:8000
      --listen :${PORT}
      --wait-timeout 600s
      --
      vllm serve /models/qwen-7b
      --host 127.0.0.1
      --port 8000
      --enable-sleep-mode
    cmdStop: vllm-wrapper sleep --vllm-url http://127.0.0.1:8000 --stop-pid ${PID}
    proxy: http://127.0.0.1:${PORT}
    ttl: 3600
```

`--vllm-url` 必须与你给 vLLM 的端口一致。每个 vLLM 模型给一个自己的端口；两个模型共享一个会唤醒同一台服务器。

## flags

`serve`：

| flag | 默认 | 含义 |
| --- | --- | --- |
| `--vllm-url` | 必填 | vLLM 服务器的基础 URL |
| `--listen` | 必填 | 代理所用的地址，通常 `:${PORT}` |
| `--wait-timeout` | `120s` | 冷启动后等 vLLM 变健康多久 |
| `--health-path` | `/health` | vLLM 健康端点 |
| `--sleep-level` | `1` | `serve` 收到 SIGTERM 时用的睡眠级别 |
| `--journal-unit` | 无 | 日志被拷进 llama-swap 日志的 systemd 用户单元（见 `guides/tools/vllm-wrapper-systemd`） |

`sleep`：

| flag | 默认 | 含义 |
| --- | --- | --- |
| `--vllm-url` | 必填 | vLLM 服务器的基础 URL |
| `--sleep-level` | `1` | `/sleep` 请求里发送的 vLLM 睡眠级别 |
| `--stop-pid` | 无 | vLLM 入睡后要停掉的 `serve` 进程的 PID。设成 `${PID}`；没有它，卸载以杀进程组收场 |

## 会出的错

- **第一次换入超时。**冷启动要加载模型。调高 `--wait-timeout` 与 `healthCheckTimeout`。
- **sleep mode 出错。**vLLM 只在以 `--enable-sleep-mode` 启动时才应答 `/sleep` 与 `/wake_up`；没有它 `cmdStop` 失败。
- **VRAM 没有被释放。**查 vLLM 自己的日志里 `/sleep` 请求与它的结果。一个睡眠级别释放什么由 vLLM 定义，不由 vllm-wrapper 定义。
- **卸载时 vLLM 被杀、下一次换入成了冷启动。**`serve` 已退出且 `cmdStop` 已返回时，llama-swap 才把模型当作已停止。`cmdStop` 里没有 `--stop-pid ${PID}` 时，`serve` 继续跑；`unloadTimeout`（默认 10s）之后 llama-swap 杀掉整个进程组，包括 `--` 之后直接启动的 vLLM。永远传 `--stop-pid ${PID}`。用 `systemd-run` 启动 vLLM 也能让它不进进程组。
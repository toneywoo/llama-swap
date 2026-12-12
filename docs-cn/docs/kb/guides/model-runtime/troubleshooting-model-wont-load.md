---
title: 故障排查——模型加载不了
summary: 模型启动失败、超时或每个请求都挂起时，逐条排查常见原因。
category: guides
tags: [troubleshooting, debugging, health-check, check-endpoint, logs, port]
config_keys: [healthCheckTimeout, models.*.checkEndpoint, models.*.proxy, models.*.cmd, logLevel]
updated: 2026-08-25
---

> 译自 [docs/kb/guides/model-runtime/troubleshooting-model-wont-load.md](../../../../../docs/kb/guides/model-runtime/troubleshooting-model-wont-load.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 故障排查：模型加载不了

按顺序过这些。前两条占大多数报告。

第一步检查是把配置好的 `cmd` 抄出来，给 `${PORT}` 代一个真实端口，在 shell 里单独运行这条命令。

## 1. 命令单独跑得了吗？

把 `cmd` 从你的配置里抄出来，给 `${PORT}` 代一个真实端口，在 shell 里运行它。

```console
$ llama-server --port 10001 --model /models/qwen.gguf
```

如果在那里就失败，那不是 llama-swap 的问题——路径错、GGUF 缺失、显存不够、flag 坏。先在那边修好。

## 2. `proxy` 与 `cmd` 里的端口一致吗？

这是最常见的配置错误。

- `cmd` 里用了 `${PORT}` → `proxy` 保持不设。
- `cmd` 里写死了端口 → `proxy` **必须**指向那个端口。
- 跑容器 → `proxy: "http://127.0.0.1:${PORT}"`，并检查 `-p ${PORT}:NNNN` 的右边与服务器在容器*内部*监听的端口一致。

不一致的症状：进程启动得好好的，但每个请求都挂起或返回连接错误。

## 3. 读日志

```console
$ curl http://localhost:8080/logs
```

网页界面有一个 Logs 页，代理流与上游流分开。**upstream** 流是模型自己的 stdout/stderr——真正的错误通常在那里。

用 `logLevel: debug` 加大细节。

## 4. 健康检查对吗？

llama-swap 轮询 `checkEndpoint`（默认 `/health`）直到它返回 HTTP 200。没有 `/health` 的服务器永远看起来没就绪，每个请求都等到 `healthCheckTimeout` 过期。

```yaml
models:
  vllm-model:
    checkEndpoint: /v1/models     # vLLM 风格
```

`checkEndpoint: "none"` 完全跳过检查。这是拿超时去换请求打到一个还没加载完的服务器上，当作最后手段。

## 5. 只是慢吗？

```yaml
healthCheckTimeout: 500   # 秒；默认 120，最小 15
```

大模型、冷的页缓存与 vLLM 的编译步骤都可能超过默认。如果日志显示 llama-swap 放弃时服务器还在启动，就调高它。

## 6. 有别的东西占着端口或 GPU 吗？

上一次运行的残留进程两样都会占。

```console
$ curl -X POST http://localhost:8080/api/models/unload
$ nvidia-smi                    # 或 rocm-smi
$ docker ps                     # 残留的容器？
```

缺失或错误的 `cmdStop` 留下的容器是反复出现的原因；对 Docker 管理的模型用 `cmdStop: docker stop ${MODEL_ID}`。

## 7. 校验配置文件

```console
$ llama-swap --config config.yaml -validate
```

它检查配置并退出。在文件顶部加 schema modeline，编辑器就能在你打字时校验：

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/mostlygeek/llama-swap/refs/heads/main/docs/config-schema.json
```

## 快速参考

| 症状 | 可能原因 |
| --- | --- |
| 请求挂起，进程在跑 | `proxy` / `${PORT}` 不一致 |
| "model not found" | 请求里的 ID 与 `models` 键或某个别名对不上 |
| 每个第一个请求都超时 | `checkEndpoint` 错，或 `healthCheckTimeout` 太低 |
| 好一次，切换后失败 | 上一个进程没停——查 `cmdStop` 与 `unloadTimeout` |
| 端口已被占用 | 残留的进程或容器 |
| 配置根本加载不了 | 未设置的 `${env.VAR}`，或 YAML 语法——用 `-validate` 跑 |

## 相关

- `guides/model-runtime/writing-cmd`、`guides/model-runtime/ttl-and-unloading`
- `reference/config/healthCheckTimeout`、`reference/config/logLevel`
---
title: 用 ttl 自动卸载模型
summary: ttl、globalTTL、unloadTimeout 与 Docker cmdStop 如何相互作用，以及如何按需卸载或暂停推理。
category: guides
tags: [ttl, unload, vram, memory, idle, docker, container, cmd-stop, pause, resume, gaming]
config_keys: [globalTTL, unloadTimeout, models.*.ttl, models.*.unloadTimeout, models.*.cmdStop, models.*.compat.ignoreWebsockets]
updated: 2026-11-04
---

> 译自 [docs/kb/guides/model-runtime/ttl-and-unloading.md](../../../../../docs/kb/guides/model-runtime/ttl-and-unloading.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 ttl 自动卸载模型

默认情况下 llama-swap 让模型保持加载，直到别的东西需要 GPU。TTL 改为在一段不活动之后释放显存。

Docker 需要多一个设置：用 `cmdStop: docker stop ${MODEL_ID}`，这样卸载停掉的是容器，而不只是本地的 `docker run` 客户端进程。

## 两个设置

```yaml
# 全局默认，秒。0 = 从不自动卸载
globalTTL: 0

models:
  qwen-coder:
    ttl: 300      # 空闲 5 分钟后卸载
    cmd: llama-server --port ${PORT} -m /models/qwen.gguf
```

`models.*.ttl` 的值及含义：

| 值 | 行为 |
| --- | --- |
| `-1`（默认） | 继承 `globalTTL` |
| `0` | 从不自动卸载 |
| `> 0` | 不活动这么多秒后卸载 |

所以 `globalTTL: 600` 且没有每模型 `ttl` 时，每个模型空闲 10 分钟后被卸载。应该常驻的模型设 `ttl: 0` 来退出。

计时器量的是**不活动**，不是寿命——它在每个请求时重置。`compat.ignoreWebsockets` 打开时（对 ComfyUI 它总是打开的），websocket 流量在这里不算请求，所以一个你通过 websocket 观看的长渲染算作空闲、可能被卸载。用更长的 `ttl`，或 `ttl: 0`；见 `guides/upstreams/comfyui`。

## `unloadTimeout` 是另一回事

`ttl` 决定*何时*卸载。`unloadTimeout` 决定卸载开始后*等多久*让进程退出。

```yaml
unloadTimeout: 10        # 全局默认，秒

models:
  docker-llama:
    unloadTimeout: 30    # docker stop 很慢
```

它适用于每一种卸载——TTL 到期、手动卸载或切换。`unloadTimeout` 为 `0` 的模型用全局值。

对任何关闭慢的东西调高它：容器、vLLM、任何 `cmdStop` 要跟别的 daemon 说话的。太低了 llama-swap 会在关闭中途强杀进程，可能留下容器在跑、显存被占着。

对 Docker，设 `cmdStop: docker stop ${MODEL_ID}`。否则 llama-swap 停的是本地 Docker 客户端进程，可能留下容器在跑。因此容器的十分钟空闲超时需要两个设置一起：

```yaml
models:
  docker-llama:
    ttl: 600
    cmdStop: docker stop ${MODEL_ID}
    unloadTimeout: 30
```

## 按需卸载

```console
$ curl http://localhost:8080/unload                        # 全部
$ curl -X POST http://localhost:8080/api/models/unload      # 全部
$ curl -X POST http://localhost:8080/api/models/unload/qwen-coder
```

网页界面的模型列表里每个模型有一个卸载按钮，打的是同一个端点。

## 暂停推理

一次卸载只撑到下一个请求再加载模型为止。想让 GPU 一直空着——比如玩游戏时——暂停推理：

```console
$ curl -X POST http://localhost:8080/api/models/pause    # 卸载全部，拒绝请求
$ curl -X POST http://localhost:8080/api/models/resume
```

Models 页有一个做同样事情的 Pause / Resume 按钮，网页界面顶部有一条横幅在推理暂停期间显示。

暂停期间，对本地模型的每个请求（`/v1/...`、`/upstream/...`、`/comfyui/...`、`/audiocpp/...`）得到一个带消息 `all inference is paused` 的 `503`，启动预载被跳过。你暂停时正在跑的请求随它们的模型一起被停掉。对等模型不受影响。配置重载保留暂停；重启 llama-swap 清除它。

## 挑一个值

- **单 GPU、一次一个模型。**TTL 给你的不多——切换本来就逐出旧模型。`globalTTL: 0` 就行。
- **多个模型一起驻留**（见 `guides/routing/groups-and-matrix`）。TTL 是你从安静下来的模型那里收回显存的方式。300–900 秒区间是个合理的起点。
- **加载慢的模型**（大权重、vLLM）。短 TTL 很贵——你在下一个请求上付一次长冷启动。给它们长 TTL 或 `ttl: 0`，让路由器只在必须时逐出它们。
- **让一个小模型一直热着。**`ttl: 0` 加一个 `persistent` 组。

## 相关

- `reference/config/globalTTL` 与 `reference/config/unloadTimeout`
- `guides/routing/groups-and-matrix` — 控制什么一起运行
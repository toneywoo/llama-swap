---
title: 用 /audiocpp 端点访问 audio.cpp 的 UI
summary: 把一个模型命名为 audiocpp_auto，用 /audiocpp/ 触及 audio.cpp 自己的 UI 与模型管理，不必在每个请求里点名模型。
category: guides
tags: [audiocpp, audio, tts, upstream, ui, docker]
config_keys: [models.*.cmd, models.*.checkEndpoint, models.*.ttl, models.*.unlisted]
updated: 2026-10-11
---

> 译自 [docs/kb/guides/upstreams/audiocpp.md](../../../../../docs/kb/guides/upstreams/audiocpp.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 /audiocpp 端点访问 audio.cpp 的 UI

`audiocpp_server` 有自己的网页 UI 与模型管理。`/audiocpp/` 是到那台服务器的直通。它接到一个保留的模型 ID 上——`audiocpp_auto`——所以请求不必说用哪个模型。

## 配置

把模型恰好命名为 `audiocpp_auto`，浏览器指向 `http://localhost:8080/audiocpp/`。

```yaml
models:
  audiocpp_auto:
    # audio.cpp 已编译进统一镜像
    cmd: >
      docker run --rm --runtime nvidia
      -p ${PORT}:8080
      -v /mnt/nvme/audio.cpp:/models
      --entrypoint audiocpp_server
      ghcr.io/mostlygeek/llama-swap:unified-cuda-rootless
      --ui --host 0.0.0.0 --ui-management
```

`/audiocpp`（无末尾斜杠）重定向到 `/audiocpp/` 并保留查询串。API key 检查与其他端点一样适用。`/audiocpp` 之后的路径原样发给 audio.cpp，所以 `/audiocpp/v1/tasks/run` 到达 audio.cpp 的 `/v1/tasks/run`。

与 `comfyui_auto` 不同，没有别的东西被强加在这个模型上。它是一个碰巧有个固定 URL 的普通模型。

## 会出的错

- **`404 local model audiocpp_auto not found`。**模型叫别的名字，或它定义在一个对等节点上。`/audiocpp/` 只服务恰好是这个 ID 的本地模型。别名在这里不管用——查找按模型 ID。
- **页面能加载但模型管理缺失。**用 `--ui --ui-management` 启动 `audiocpp_server`。
- **从主机到不了这个页面。**服务器必须在容器内监听 `0.0.0.0`，且容器端口必须与 `-p ${PORT}:8080` 一致。
- **模型永远变不成就绪。**默认的 `checkEndpoint` 是 `/health`。把 `checkEndpoint` 设成服务器会应答的路径，或设 `none`。见 `guides/model-runtime/troubleshooting-model-wont-load`。
- **要用别的模型 ID、或跑不止一个。**改经 `/upstream/<model>/` 提供它。

## 相关

- `guides/connectivity/upstream-passthrough` — 通用的直通端点
- `guides/upstreams/comfyui` — ComfyUI 的同一模式
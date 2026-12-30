---
title: 用 /comfyui 端点跑 ComfyUI
summary: 把一个模型命名为 comfyui_auto，用 /comfyui/，让 ComfyUI 的 websocket 不挡住模型切换。
category: guides
tags: [comfyui, image, websocket, upstream, swapping, ttl, docker]
config_keys: [models.*.compat.ignoreWebsockets, models.*.concurrencyLimit, models.*.checkEndpoint, models.*.cmdStop, models.*.unloadTimeout, models.*.ttl, models.*.unlisted, upstream.ignorePaths]
updated: 2026-12-28
---

> 译自 [docs/kb/guides/upstreams/comfyui.md](../../../../../docs/kb/guides/upstreams/comfyui.md)｜基线 commit `3543ad9`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 /comfyui 端点跑 ComfyUI

ComfyUI 是一个网页应用，不是 OpenAI 兼容服务器，所以经普通端点切换它切不好。它的浏览器前端在页签开着期间一直 hold 一条 websocket。按普通请求计数时，这条连接让模型看起来永远忙碌，llama-swap 就不会把它切出去。

`/comfyui/` 是一个专用直通，替你把需要的设置都应用上。它接到一个保留的模型 ID 上：`comfyui_auto`。

## 配置

把模型恰好命名为 `comfyui_auto`，浏览器指向 `http://localhost:8080/comfyui/`。

```yaml
models:
  comfyui_auto:
    # ComfyUI 没有 /health；服务器起来后它的根返回 200
    checkEndpoint: /
    cmdStop: docker stop comfyui-auto
    cmd: >
      docker run --rm
      --name comfyui-auto --runtime=nvidia
      --gpus '"device=2,3"' -p ${PORT}:8188
      -v /path/to/comfyui/storage-cache/dot-cache:/root/.cache
      -v /path/to/comfyui/storage-cache/dot-config:/root/.config
      -v /path/to/comfyui/storage-nodes/dot-local:/root/.local
      -v /path/to/comfyui/storage-nodes/custom_nodes:/root/ComfyUI/custom_nodes
      -v /path/to/comfyui/storage-models/models:/root/ComfyUI/models
      -v /path/to/comfyui/storage-models/hf-hub:/root/.cache/huggingface/hub
      -v /path/to/comfyui/storage-models/torch-hub:/root/.cache/torch/hub
      -v /path/to/comfyui/storage-user/input:/root/ComfyUI/input
      -v /path/to/comfyui/storage-user/output:/root/ComfyUI/output
      -v /path/to/comfyui/storage-user/user-profile:/root/ComfyUI/user
      -v /path/to/comfyui/storage-user/user-scripts:/root/user-scripts
      -e CLI_ARGS=""
      yanwk/comfyui-boot:cu130-slim-v2
    unloadTimeout: 30   # docker stop 很慢
    ttl: 600
    unlisted: true      # 它不是 OpenAI 模型，别让它进 /v1/models
```

`cmdStop` 在这里要紧：没有它，llama-swap 停掉的是本地 `docker run` 客户端，容器还占着 GPU。见 `guides/model-runtime/ttl-and-unloading`。

别的都不需要。`/comfyui`（无末尾斜杠）重定向到 `/comfyui/` 并保留查询串，所以 `?token=...` 式的链接活得下来。API key 检查与其他端点完全一样适用。

## llama-swap 强加在 comfyui_auto 上的东西

配置加载时有两个设置被应用：

| 设置 | 值 | 为什么 |
| --- | --- | --- |
| `compat.ignoreWebsockets` | 强制为 `true` | websocket 连接不启动也不排队模型，且不计入并发、在途请求、TTL 活动或切换决策 |
| `concurrencyLimit` | 抬到至少 `999` | 按模型的默认是 10；一个打开的 ComfyUI 页签会产生许多并行的资产与 API 请求 |

自己设 `ignoreWebsockets: false` 没有效果。负的 `concurrencyLimit` 会在覆盖应用之前就让配置加载失败；`0`（默认值）与低于 999 的正值会被抬到 999，更高的值会保留。

## 什么不能启动模型

ComfyUI 前端在页签开着期间一直重试它的 websocket，所以卸载之后它会自己把模型拉回来、永远不放 GPU。两条独立的规则防止这个。模型未就绪时两者都答 `409 Conflict`，消息不同：

| 请求 | 消息 | 来自 |
| --- | --- | --- |
| 对被忽略路径的 `GET` | `ignored ComfyUI paths cannot start it` | `/comfyui/` 端点 |
| 任何路径上的 websocket upgrade | `ignored websocket requests cannot start it` | `compat.ignoreWebsockets` |

第二条规则是 `ignoreWebsockets` 在哪里都做的事，不是 `/comfyui/` 额外加的；它还让这条连接完全不进调度器。端点自己的规则只按路径匹配，所以它也覆盖不带 upgrade 头的、对 `/ws` 的普通 `GET`。

被忽略的路径是固定的。它们就是你要经 `/upstream/` 提供 ComfyUI 时会手动配置的同一组：

| 模式 | 覆盖 |
| --- | --- |
| `.*\.(js\|json\|css\|png\|gif\|jpg\|jpeg\|ico\|txt)$` | 静态资产，`upstream.ignorePaths` 的共享默认 |
| `^/ws(/\|$)` | 前端的 websocket，及其下的任何路径 |
| `^/api/jobs$` | 打开的 UI 轮询的任务列表 |

只有 `GET` 被忽略。写操作即使在一条被忽略的路径上也是有意动作，所以用 `POST` 排队一个任务仍会启动模型。其他一切都照常启动它：页面本身、`/api/prompt`，以及列表之外的任何路径。

查询参数不参与匹配，所以 `?clientId=...` 没有区别。`/wsapi` 与 `/api/jobs/12` 是不同的路径，不被忽略。

## 会出的错

- **`404 local model comfyui_auto not found`。**模型叫别的名字，或它定义在一个对等节点上。`/comfyui/` 只服务恰好是这个 ID 的本地模型。别名在这里不管用——查找按模型 ID。
- **一个陈旧的页签报告连接丢失。**模型在页签开着时被卸载，它的 websocket 现在拿到上面某个 409。与页面交互会再次启动模型；就绪后 websocket 重连。
- **一个闲置的页签让模型保持加载。**页面轮询的任何东西，只要不在上面的列表里，仍算真实请求，可能在 TTL 卸载后重载模型。关掉页签，或把那个实例经 `/upstream/` 路由、为它轮询的路径配一条 `upstream.ignorePaths`。
- **打开一个保存的 workflow 返回 409。**workflow 文件以 `.json` 结尾，被静态资产模式覆盖，所以取一个不能启动模型。先加载 `/comfyui/`。
- **你干活时模型被卸载。**websocket 流量被忽略，所以它不重置 TTL 计时器。经 websocket 看一个长渲染算作空闲。用更长的 `ttl`，或 `ttl: 0` 关掉自动卸载，靠一次切换来释放 VRAM。
- **ComfyUI 永远变不成就绪。**默认的 `checkEndpoint` 是 `/health`，ComfyUI 不提供它。设 `checkEndpoint: /`，或 `none` 跳过检查。见 `guides/model-runtime/troubleshooting-model-wont-load`。

## 用不了 comfyui_auto 时

只有一个 ComfyUI 实例能用 `/comfyui/`。要第二个，或要保住你自己的模型 ID，就经 `/upstream/<model>/` 提供它，并手动重现那些设置：

```yaml
models:
  my-other-comfyui-model:
    checkEndpoint: /
    # /comfyui/ 本来会替你应用的那两个设置
    concurrencyLimit: 999
    compat:
      ignoreWebsockets: true
    cmdStop: docker stop ${MODEL_ID}
    cmd: >
      docker run --rm
      --name ${MODEL_ID} --runtime=nvidia
      --gpus '"device=2,3"' -p ${PORT}:8188
      -v /path/to/comfyui/storage-models/models:/root/ComfyUI/models
      -v /path/to/comfyui/storage-user/output:/root/ComfyUI/output
      -e CLI_ARGS=""
      yanwk/comfyui-boot:cu130-slim-v2

upstream:
  ignorePaths:
    # /comfyui/ 自己应用的同样三个模式
    - '.*\.(js|json|css|png|gif|jpg|jpeg|ico|txt)$'
    - ^\/ws(\/|$)
    - ^\/api\/jobs$
```

这里的挂载是删节过的；从上面的块里抄全套。`cmd` 是折叠的 YAML 标量，所以里面以 `#` 开头的行是参数，不是注释。

容器名用 `${MODEL_ID}`，这样第二个实例不会与 `comfyui-auto` 容器相撞；并保留默认的静态资产模式——列出 `ignorePaths` 是替换默认，不是往里面加。

`compat.ignoreWebsockets` 在这里干的活与它在 `/comfyui/` 上相同。`upstream.ignorePaths` 顶替端点内置的那份列表——它只适用于 `/comfyui/`——也是你添加那份列表没覆盖的路径的地方。两点不同：列出任何模式都会替换静态资产默认，所以要把它重抄一遍；而且 `ignorePaths` 匹配所有方法，不只是 `GET`。

## 相关

- `guides/connectivity/upstream-passthrough` — 通用的直通端点
- `guides/model-runtime/ttl-and-unloading` — TTL 与卸载行为
- `guides/routing/capacity-and-queues` — `concurrencyLimit` 做什么
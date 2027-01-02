---
title: 用 /v1/videos 与 sd-server 生成视频
summary: 代理 OpenAI 风格的视频 API 与 stable-diffusion.cpp 的 vid_gen API；模型有视频任务在跑时不会被换出，async.wait 留出下载结果的时间。
category: guides
tags: [video, async, background, job, swapping, ttl, download, playground, stable-diffusion.cpp, sd-server, sdcpp, vid_gen]
config_keys: [models.*.async, models.*.async.wait, models.*.ttl, models.*.concurrencyLimit, models.*.capabilities]
updated: 2026-12-24
---

> 译自 [docs/kb/guides/api-integration/v1-videos.md](../../../../../docs/kb/guides/api-integration/v1-videos.md)｜基线 commit `3f2ad63`（2027-01-02 随上游 main 重译）｜2026-12-24 译｜[索引与约定](../../../../INDEX.md)

# 用 /v1/videos 与 sd-server 生成视频

`POST /v1/videos` 立即应答一个任务，服务器在后台制作视频。llama-swap 跟踪每个任务，
在任务结束之前既不把模型换出，也不因到达它的 `ttl` 而卸载。

```yaml
models:
  wan-video:
    cmd: my-video-server --port ${PORT}
    ttl: 600
    async:
      wait: 60
    capabilities:
      in: [text]
      out: [video]
```

`capabilities` 是可选的。它让模型排在 Playground 的 Videos 标签页最前；该标签页
创建一个视频、显示它的进度、完成后下载。

| 请求 | 作用 |
| --- | --- |
| `POST /v1/videos` | 创建任务；JSON 或表单体里的 `model` 选择模型 |
| `GET /v1/videos/{id}` | 状态与进度 |
| `GET /v1/videos/{id}/content` | 下载完成的视频 |
| `DELETE /v1/videos/{id}` | 取消或删除任务 |

只有第一个请求点名模型。llama-swap 记住每个任务属于哪个模型，其余按 ID 路由。

## stable-diffusion.cpp

`sd-server` 用它自己的 API 制作视频，跟踪方式相同：

| 请求 | 作用 |
| --- | --- |
| `POST /sdcpp/v1/vid_gen` | 创建任务；JSON 体里的 `model` 选择模型 |
| `GET /sdcpp/v1/jobs/{id}` | 状态，完成后含视频 |
| `POST /sdcpp/v1/jobs/{id}/cancel` | 取消任务 |
| `GET /sdcpp/v1/capabilities?model=...` | 采样器、格式、LoRA 与默认值；会启动模型 |

```yaml
models:
  minimax-h3:
    cmd: |
      sd-server --listen-port ${PORT}
      --diffusion-model /models/minimax_h3_fl2va-Q4_K_M.gguf
      --llm /models/qwen3vl_32b_minimax_h3-Q4_K_M.gguf
      --vae /models/minimax_h3_video_vae_fp16.safetensors
      --audio-vae /models/minimax_h3_audio_vae_fp32.safetensors
      --cors-origins https://llama-swap.example.com
    checkEndpoint: /sdcpp/v1/capabilities
```

- 客户端用一个 `sd-server` 不认识的主机名访问它时，它应答
  `403 Request origin is not allowed`。把客户端访问 llama-swap 用的地址列进
  `--cors-origins`。用 IP 地址或 `localhost` 的客户端不需要它。
- 视频在完成任务的状态里，为 `result.b64_json`。第一次读取该状态的请求算作
  下载，并释放模型。
- `model` 在转发前被移除，因为 `sd-server` 用它选择配方。无法经 llama-swap
  选择一个配方。
- `sd-server` 在视频生成 10 分钟后丢弃它，即使 `async.wait` 更长也一样。

在 Playground 的 Videos 标签页里，在模型旁边选 `SD.cpp`。**Settings** 里有该 API
的其他选项，如采样、首帧与尾帧、LoRA 与实时预览。它们按模型保存在浏览器里，
文件和 LoRA 除外。留空的一律用 `sd-server` 命令行的默认值，实时预览除外：
它是 `proj`，一张小而模糊、几乎不花成本的图像。选 `none` 关掉它，选 `tae` 或
`vae` 得到更清晰但更慢的。选 `webm` 或 `mp4` 作为格式，可以直接在浏览器里
观看视频。

## 用 sd-server 生成原生图像

在 Images 标签页里选 `SD.cpp`，再选一个图像模型。打开 **Settings**、选 Load
options 启动模型，就能看到它的默认值、采样器、格式与 LoRA。你也可以提供一张
初始图像、一个掩码和参考图像。

发送 `POST /sdcpp/v1/img_gen`，JSON 体如
`{"model":"sd","prompt":"A lighthouse","preview":"proj"}`。把 `sd` 换成配置好
的模型 ID。状态与取消路由和视频的相同。完成的任务把整批结果放在
`result.images[].b64_json` 里返回。读取结果即释放模型。

## 模型被占有多久

llama-swap 每 2 秒向服务器询问一次任务状态，所以客户端不需要保持连接。
模型在以下情况被释放：

- 任务失败，或被取消
- 任务完成且视频已下载
- 任务完成且 `async.wait` 秒过去仍没有下载（为 `0` 时永不）
- 服务器停止，或丢弃了视频
- 任务未完成，而服务器连续 5 分钟给不出可用状态

许多服务器在停止时会丢掉做完的视频。`async.wait`（默认 60）是一个客户端下载
视频、而另一个模型在等待加载的时间。对很少来检查的客户端调高它。`0` 没有时限：
模型一直被占用，直到视频被下载、任务被取消、或服务器不再持有该视频。没有其他
模型在等待时，视频一直可用，直到模型被卸载或服务器丢弃它。

## 同时多少个任务

一个任务占用模型 `concurrencyLimit`（默认 10）的一个槽位，直到它释放模型——
在服务器上排队时也占。槽位占满时再创建任务会应答 429。关于已有任务的请求
不需要槽位。

## 在 Activity 页上

任务在它占用模型期间列在 In-flight Requests 下，带着它的进度。取消按钮删除
服务器上正在运行的任务；对 `sd-server` 则是请求它停止，这可能要等到当前步
做完。对一个已完成、等待下载的任务，取消按钮改为释放模型：如果有别的模型在
等待，换出立即开始，视频可能丢失。

任务结束后，Activity 表给每个任务加一行。它的耗时从创建请求算到生成结束，
所以包含加载模型、但不包含等待下载。非 `sd-server` 的服务器不报精确时间，
这让数值至多偏长 2 秒。该行的 `task_status` 与 `task_results` 在
`guides/operations/observability-storage-and-activity` 里有说明。

## 会出的问题

- **其他模型的请求挂住。** 它们排在任务后面。在 Activity 页取消它，或用
  `DELETE /v1/videos/{id}`，或卸载模型。
- **模型从不卸载。** `async.wait: 0` 时，一个没人下载已完成视频会一直占着它，
  超过它的 `ttl` 也一样。在 Activity 页释放它。
- **创建任务时 429。** 未完成或未下载的任务太多，见上文。调高
  `concurrencyLimit`，或设一个更短的 `async.wait`。
- **`video ... not found` 或 `job ... not found`。** 任务创建之后模型被停止了，任务因此丢失。手动
  卸载、暂停模型、重载配置都不等任务。询问一个丢失的任务不会再次加载模型。
- **换出打断任务。** 只有经 `/v1/videos`、`/sdcpp/v1/vid_gen` 与
  `/sdcpp/v1/img_gen` 创建的任务被跟踪。经 `/upstream/<model>/...` 创建的不跟踪。
- **`does not support peer models`。** 模型必须运行在这个 llama-swap 上。
- **`GET /v1/videos` 返回 404。** 不支持列出任务。没有 `admin` 的 Tailcat
  客户端完全不能用视频 API。

## 相关

- `guides/operations/observability-storage-and-activity`：Activity 表
- `guides/routing/capacity-and-queues`：等待中的请求如何排队
- `guides/tools/fake-model`：不用 GPU 试这个
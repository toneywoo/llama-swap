---
title: 请求体大小上限
summary: 大型音频上传或 base64 图像以 HTTP 413 Request Entity Too Large 失败时，调高 maxRequestBodyMB。
category: guides
tags: [413, request-entity-too-large, chunked, upload, body-size, audio, images, base64, limit]
config_keys: [maxRequestBodyMB]
updated: 2026-12-07
---

> 译自 [docs/kb/guides/connectivity/request-body-size-limit.md](../../../../../docs/kb/guides/connectivity/request-body-size-limit.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 请求体大小上限

`maxRequestBodyMB` 以兆字节为单位，限制发给模型端点（如 `/v1/chat/completions`、`/v1/embeddings` 或 `/v1/audio/transcriptions`）的请求体大小。默认是 `250`。

```yaml
maxRequestBodyMB: 1024
```

超限的请求以 HTTP 413 和消息 `request body exceeds the 250 MB limit` 失败（显示的是你配置的值）。请求到不了模型，也不会为它加载模型。

这个上限数的是实际收到的字节，所以它也适用于不发 `Content-Length` 头的分块上传。`Content-Length` 超限的请求在读取任何请求体之前就被拒绝。

直通路由（`/upstream/<model>/...`、`/comfyui/...`、`/audiocpp/...`）不受此限。对本地模型，llama-swap 在转发之前把 HTTP/1.x 的请求体读到上限为止，所以一个正等着自己模型的请求若客户端挂断就被丢弃；更大的请求体则随到随流式地传给模型，若客户端在模型加载期间挂断，请求仍会被转发。HTTP/2 不需要这样的读取就能察觉挂断，所以它的请求体总是流式的。发往对等模型的请求随到随流式地传给对等节点。

## 会出的错

- **大上传以 413 失败。**常见原因是长的音频文件和带许多 base64 编码图像的请求。base64 让图像比磁盘上的文件大约三分之一。调高 `maxRequestBodyMB`。
- **内存占用随上限增长。**llama-swap 把请求体读进内存来找 `model` 字段并应用 filters，所以一个请求可能用掉自身体数倍的 RAM。调高上限让每个请求能用更多内存，并发的大请求会叠加。
- **`0` 或负值**在配置加载时被拒绝。没有"无限制"这个设置。
- **别处来的 413。**llama-swap 前面的反向代理（比如 nginx 的 `client_max_body_size`）或上游服务器可能有自己更小上限。如果错误消息不是上面那条，就去那里找。
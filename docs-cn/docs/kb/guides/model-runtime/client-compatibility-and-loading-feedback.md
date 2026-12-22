---
title: 客户端兼容性与加载反馈
summary: 让客户端发现模型、并把加载中的应答当作回事，而不是把一次切换当作失败。
category: guides
tags: [clients, loading, models, api]
config_keys: [includeAliasesInList, sendLoadingState, models.*.aliases]
updated: 2026-12-12
---

> 译自 [docs/kb/guides/model-runtime/client-compatibility-and-loading-feedback.md](../../../../../docs/kb/guides/model-runtime/client-compatibility-and-loading-feedback.md)｜基线 commit `400da27`（2026-12-22 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 客户端兼容性与加载反馈

客户端应在挑模型之前先读 `/v1/models`，并为一个请求在 llama-swap 加载它期间等待做好准备。当客户端能显示加载中的应答、而不是超时或盲目重试时，设 `sendLoadingState: true`。`includeAliasesInList` 还会把配置好的别名暴露到模型列表里。

```yaml
sendLoadingState: true
includeAliasesInList: true
```

这改变的是反馈，不是加载速度。把客户端超时保持得比模型的启动时间长，并使用理解所选 API 的客户端。

每个别名必须唯一，并且不能与任何本地模型 ID 相同。

```yaml
models:
  local-chat:
    cmd: llama-server --port ${PORT} -m /models/chat.gguf
    aliases: [chat]
```

如果你再加一个名为 `chat` 的模型，配置就会加载失败。给 `local-chat` 改名或删掉它的 `chat` 别名即可。客户端永远可以直接用模型 ID。
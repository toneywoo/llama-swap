---
title: 客户端兼容性与加载反馈
summary: 让客户端发现模型、并把加载中的应答当作回事，而不是把一次切换当作失败。
category: guides
tags: [clients, loading, models, api]
config_keys: [includeAliasesInList, sendLoadingState, models.*.aliases]
updated: 2026-11-18
---

> 译自 [docs/kb/guides/model-runtime/client-compatibility-and-loading-feedback.md](../../../../../docs/kb/guides/model-runtime/client-compatibility-and-loading-feedback.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 客户端兼容性与加载反馈

客户端应在挑模型之前先读 `/v1/models`，并为一个请求在 llama-swap 加载它期间等待做好准备。当客户端能显示加载中的应答、而不是超时或盲目重试时，设 `sendLoadingState: true`。`includeAliasesInList` 还会把配置好的别名暴露到模型列表里。

```yaml
sendLoadingState: true
includeAliasesInList: true
```

这改变的是反馈，不是加载速度。把客户端超时保持得比模型的启动时间长，并使用理解所选 API 的客户端。

别名必须不同于它自己的模型 ID，并在整个配置里唯一。例如：

```yaml
models:
  local-chat:
    proxy: http://127.0.0.1:9999
    aliases: [chat]
```

在那个同一个模型上给 `local-chat` 起别名会导致配置加载失败。删掉这个多余的别名；客户端已经可以直接用模型 ID。
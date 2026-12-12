---
title: 启动预载与 hooks
summary: 在启动时加载选定的模型，并在生命周期事件周围运行 hooks。
category: guides
tags: [startup, preload, hooks, operations]
config_keys: [hooks, models.*.ttl]
updated: 2026-08-28
---

> 译自 [docs/kb/guides/operations/startup-preloading-and-hooks.md](../../../../../docs/kb/guides/operations/startup-preloading-and-hooks.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 启动预载与 hooks

当某个外部动作必须在 llama-swap 启动时运行时用启动 hooks；预载只放你的机器能驻留住的模型。`ttl: 0` 的模型在被请求之后保持加载；预载不能让一个放不进内存的模型变得放得进。

hook 命令要保持快、可观察。一个失败的 hook、或一个变不健康的模型，应该先在日志里诊断，然后再加重试。
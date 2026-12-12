> 译自 [docs/kb/README.md](../../../docs/kb/README.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../INDEX.md)

# llama-swap 知识库

短小、聚焦的文章，Help 页的 Docs agent 可以搜索并阅读它们。这里的每个文件都在构建时被索引，并经 MCP 在 `/api/mcp` 上提供服务，所以运行在你自己硬件上的 LLM 能用真实文本而不是靠猜来回答关于 llama-swap 的问题。

## 布局

```
docs/kb/
  guides/
    configuration/*.md
    model-runtime/*.md
    routing/*.md
    connectivity/*.md
    api-integration/*.md
    operations/*.md
    upstreams/*.md       具体的推理服务器（comfyui、audio.cpp、...）
    tools/*.md           cmd/ 里随附的程序（wol-proxy、vllm-wrapper、...）
  examples/*.md    具体的、可直接照抄的配置
  tutorials/*.md   从头到尾的手把手教程
```

一篇文档的 **id** 是它去掉扩展名的路径，例如 `guides/model-runtime/ttl-and-unloading`。Guide 的 id 包含它的主题目录。id 是稳定的——重命名文件会改变它的 id 并破坏其他文章指向它的链接。

## 工具文章

`cmd/` 里用户会运行的程序在 `guides/tools/<binary>.md` 有一篇文章（额外文章：`<binary>-<topic>.md`）。每个工具还有一个 `cmd/<tool>/README.md`，讲它为什么存在、怎么构建与基本用法。这篇文章是同样材料的更短版本，供 Docs agent 使用，所以有些重叠没问题；工具变化时把两者保持同步。写一篇新工具文章是维护者的决定，不是 `cmd/` 里每个程序都需要一篇。

## Frontmatter

每篇文章以一个 YAML frontmatter 块开始：

```markdown
---
title: Automatic model unloading with ttl
summary: How ttl, globalTTL and unloadTimeout interact, and how to unload on demand.
category: guides
tags: [ttl, unload, vram, memory]
config_keys: [globalTTL, unloadTimeout, models.*.ttl]
updated: 2026-08-25
---

# Automatic model unloading with ttl
...
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `title` | 是 | 一行，句式大写 |
| `summary` | 是 | 一句话，200 字符以内——这就是索引列表显示的内容 |
| `category` | 是 | 必须与顶层目录一致：`guides`、`examples` 或 `tutorials` |
| `tags` | 否 | 小写关键词，用于过滤与搜索排名 |
| `config_keys` | 否 | 文章讲解的配置键；每一个都必须在 `docs/config-schema.json` 里可解析 |
| `updated` | 否 | `YYYY-MM-DD` |

`internal/docagent` 里的 `TestKB_FrontmatterIsValid` 强制执行以上全部，包括每个 `config_keys` 条目都必须是真实的键。加了文章之后跑 `make test-dev`。

## 写作指南

- **保持短小。**这些文章会被读进本地模型的上下文窗口，往往只有 4k–32k token。一屏文字胜过三段。
- **不要复述 `config.example.yaml`。**它也被索引，作 `reference/config/<section>`。链接到它，转而解释人们困惑的部分。
- **给出能用的配置。**一个别人能直接粘贴的 ```yaml 围栏块比一段描述它的文字更有价值。
- **说清会出什么错。**失败模式是这里最有价值的内容，也是在别处最难找到的。
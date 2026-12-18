---
title: 配置总览
summary: 先从一个小的 config.yaml 开始，把 Docs agent 跑起来，之后按需长成 config.example.yaml 的样子。
category: guides
tags: [getting-started, configuration, minimal, docs-agent, cmd]
config_keys: [models.*.cmd, models.*.capabilities]
updated: 2026-12-12
---

> 译自 [docs/kb/guides/configuration/configuration-overview.md](../../../../../docs/kb/guides/configuration/configuration-overview.md)｜基线 commit `c19d635`（2026-12-18 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 配置总览

llama-swap 的全部配置就在一个 YAML 文件里，启动二进制时用 `-config` 传入。模型、路由、profile、对等模型——所有东西都在一个你逐步编辑的文件里，而不是散落在多处的独立设置。（`-config-dir` 以后可以把它拆进多个文件，但现在还不需要。）

## 比你想的更小地开始

llama-swap 运行之前，没有任何东西要求一份完整的配置。最有用的第一步是让一个模型跑到够用的程度，好把其余的一切都拿去问 Help 页的 Docs agent，而不是在这里把文档全读一遍。

`cmd` 是模型上唯一必填的设置——全貌见 `guides/model-runtime/writing-cmd`。下面是 gemma-4-12B 的最小配置，Docs agent 就是对着它的 [Q4_K_M](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) 评测的。如果你的 GPU 更小或者根本没有，改用更轻的 [gemma-4-E4B](https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF)——配置相同，只是把 `--model` 指向那个 GGUF。

```yaml
models:
  gemma-4-12B:
    cmd: |
      llama-server --port ${PORT}
      --model /path/to/gemma-4-12b-it-Q4_K_M.gguf
    capabilities:
      tools: true
```

较新的 llama-server 构建默认启用 `--jinja`（工具调用需要它）。如果模型用散文描述一次工具调用而不是真的发起调用，你的构建比那个默认要旧——在 `cmd` 里显式加上 `--jinja`。关于 `capabilities.tools: true` 的更多说明见 `guides/model-runtime/writing-cmd` 与 `guides/model-runtime/capabilities-and-model-listings`：它只是在 `/v1/models` 里宣称支持，本身并不启用它。

启动 llama-swap 并打开 http://localhost:8080：

```bash
llama-swap -config config.yaml -listen localhost:8080
```

在 Unix 上，`-listen unix:///absolute/path` 经文件系统套接字提供 HTTP。绝对路径要保持得对你的操作系统足够短。llama-swap 在服务请求之前把套接字模式设为 `0600`。要只允许所有者访问，就建一个模式 `0700` 的私有父目录——这样其他用户无法穿过该目录够到套接字。目录的写权限只授给你信任的、会替换该套接字的用户。

```bash
mkdir -m 700 "$HOME/llama-swap-run"
llama-swap -config config.yaml -listen "unix://$HOME/llama-swap-run/http.sock"
```

从另一个 shell：

```bash
curl --unix-socket "$HOME/llama-swap-run/http.sock" http://localhost/v1/models
```

如果路径已经存在，启动会失败。llama-swap 运行期间让套接字留在原处。优雅关闭会移除套接字。崩溃之后，先确认旧进程已经停止，再移除它的套接字并重启。

`-validate` 检查配置文件并退出，不启动任何东西——在你还在把 YAML 调对的时候很有用。它也会读取 `auth` hook 用到的任何文件（比如 `authFile`），所以这类文件坏了会在这里就报错，而不是等到启动时：

```bash
llama-swap -config config.yaml -validate
```

## 问，别 grep

模型跑起来之后，在侧边栏打开 **Help**，挑一个有工具能力的模型，直接问它——怎么加第二个模型、`ttl` 是干什么的、我的模型为什么加载不了。它读的是支撑这些文章的同一份知识库与 `config.example.yaml`，所以它的答案指向同样的真实设置，而不是靠猜。

## 当你需要全部时

llama-swap 的 [`config.example.yaml`](../../../../../config.example.yaml) 记录了它有的每一个设置，各带自己的注释。它很长，覆盖了大多数配置永远碰不到的高级情形——把它当作可搜索的参考，而不是要从头读到尾的东西。

## 相关

- `guides/model-runtime/writing-cmd` — `cmd` 与 `proxy` 的全貌
- `guides/model-runtime/capabilities-and-model-listings` — `capabilities` 做什么、不做什么
- `guides/model-runtime/troubleshooting-model-wont-load` — 模型起不来的时候
- `reference/config/*` — `config.example.yaml` 里的每个设置，可按节搜索
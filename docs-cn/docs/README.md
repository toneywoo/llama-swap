> 译自 [docs/README.md](../../docs/README.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../INDEX.md)

# 你好！

在这里你会找到 llama-swap 的知识库。用几行 YAML 就能轻松上手 llama-swap。不过，真正的力量来自那几十个配置选项，它们让你精确地控制路由与资源加载。

llama-swap 不带传统文档。取而代之，它带一个文档 agent，阅读知识库直接回答你的问题。

三步上手：

1. 下载 gemma-4-12B
2. 安装 llama-server
3. 写下你的第一个配置文件并启动 llama-swap

## 下载 gemma-4-12B

文档是对着一个 Unsloth 的 gemma-4-12B Q4_K_M 评测的。它小而能干。

从 https://huggingface.co/unsloth/gemma-4-12b-it-GGUF 下载

```bash
uvx hf download unsloth/gemma-4-12b-it-GGUF gemma-4-12b-it-Q4_K_M.gguf --local-dir .

# 下载 MTP
uvx hf download unsloth/gemma-4-12b-it-GGUF MTP/mtp-gemma-4-12b-it-Q8_0.gguf --local-dir .
```

如果你的 GPU 更小或者根本没有，改用更轻的 [gemma-4-E4B](https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF)。

## 安装 llama-server

（找你所在操作系统的说明）——待写。

## 安装 llama-swap

（待写）

## config.yaml

用这个最小配置把 gemma-4-12B 跑起来，为 Docs agent 供力。

```yaml
models:
  gemma-4-12B:
    cmd: |
      /path/to/llama-server-latest
      --host 127.0.0.1 --port ${PORT}
      --log-verbosity 4 --log-colors on
      --temp 1.0 --top-p 0.95 --top-k 64

      # 模型参数
      --model /path/to/gemma-4-12b-it-Q4_K_M.gguf
      --model-draft /path/to/mtp-gemma-4-12b-it-Q8_0.gguf

      # 启用 MTP
      --spec-type draft-mtp
      --spec-draft-n-max 4 --spec-draft-p-min 0.75
    capabilities:
      tools: true
    filters:
      stripParams: "temperature, top_k, top_p, repeat_penalty, min_p, presence_penalty"
```

## 运行 llama-swap

启动 llama-swap 并访问 http://localhost:8080

```bash
llama-swap -config config.yaml -listen localhost:8080
```
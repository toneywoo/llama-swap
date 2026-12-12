# 术语对照表

全书统一。左列原文不译或保留英文之处，右列为译本采用的中文。

## 产品与专有名词（不译）

| 原文 | 说明 |
| --- | --- |
| llama-swap | 本项目名；产品语境下永不译 |
| llama-server、llama.cpp、ggml | 上游推理服务器与库 |
| ik-llama-server、stable-diffusion.cpp、audio.cpp、whisper.cpp、ComfyUI、vLLM、SGLang、TabbyAPI、Ollama、halogen | 各上游/后端项目名 |
| Docker、Podman、Homebrew、MacPorts、WinGet、Kubernetes、Helm、Prometheus、SQLite | 产品名 |
| GGUF、Q4_K_M、Q8_0、MTP、SSE、websocket、MCP、DSL、FIFO、TTL、VRAM | 格式/协议/缩写 |
| Playground | Web UI 的"游玩"页签，保留英文并首次出现时加注 |
| Docs agent | Help 页的文档问答 agent（本地模型驱动），保留英文 |
| group、matrix、capacity | 三种路由器引擎名（配置值 `routing.router.use`），不译 |
| warm、pin、spillover、fit | 选择器策略名（配置值），不译，首次出现时加注含义 |
| profile | 配置键 `profiles`；命名的模型 ID 替换集，正文保留英文"profile"，首次出现时释为"配置文件式的模型切换档"——统一译作 **profile** |
| kubeswap、tailcat、wol-proxy、vllm-wrapper、fake-model、perftool | `cmd/` 内随附工具名 |

## 概念术语

| 原文 | 译文 | 备注 |
| --- | --- | --- |
| hot-swap / swap（模型切换事件） | 热切换 / 切换 | "the swap" 一事译为"这次切换" |
| upstream (server) | 上游（服务器） | `proxy` 指向的推理服务器 |
| model ID | 模型 ID | `models` 映射的键 |
| alias | 别名 | `aliases` |
| router / routing | 路由器 / 路由 | |
| peer model | 对等模型 | 远端机器上的模型，全限定名 `peer/model` |
| peer（配置块 `peers`、对端主机） | 对等节点 | 首次出现时加注英文 peer |
| evict / eviction / evicted | 逐出 / 逐出 | `evict_cost`（配置键）= 逐出成本 |
| capacity pool | 容量池 | `capacity.pools` |
| unload | 卸载 | 释放显存/停进程；`unloadTimeout` 配置键保留 |
| resident / resident model | 驻留 / 驻留模型 | |
| cold start | 冷启动 | |
| in flight（requests in flight） | 在途（请求在途） | |
| concurrency limit | 并发上限 | `concurrencyLimit`、`globalConcurrencyLimit` 配置键保留 |
| semaphore | 信号量 | |
| priority | 优先级 | fifo 调度器 |
| health check | 健康检查 | `checkEndpoint`、`healthCheckTimeout` 配置键保留 |
| proxy | 代理 | 配置键 `proxy` 保留英文 |
| cmd / cmdStop | cmd / cmdStop | 配置键，永不译 |
| macro | 宏 | |
| knowledge base (kb) | 知识库 | `docs/kb/` |
| frontmatter | frontmatter | kb 文章的 YAML 头，保留英文 |
| web UI / console | 网页界面 / 控制台 | |
| pin（动词，钉住映射） | 钉住 | profile 的 `pins` |
| selector | 选择器 | |
| reservation count（spillover） | 预留数 | |
| budget（capacity 记账） | 预算 | |
| orphan models（matrix） | 孤儿模型 | 不出现在任何 set 叶子里的模型 |
| set（matrix 表达式） | set | matrix 的组合表达式，保留英文 |
| leaf（表达式叶子） | 叶子 | |
| modeline（YAML schema 注释行） | modeline | `# yaml-language-server: $schema=...` |

## 句式惯例

- "You can ..." → "可以……"；"must" → "必须"；"never" → "绝不/从不"。
- 警告块 `> [!TIP]` / `> [!NOTE]` / `> [!WARNING]` 语法原样保留，正文译出。
- 日志原文、错误消息字符串（如 `all inference is paused`）保留英文，可附中文说明。
- 表格表头译出，单元格内的配置键、命令、值保留英文。
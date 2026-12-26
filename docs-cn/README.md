> 译自 [README.md](../README.md)｜基线 commit `2942629`（2026-12-26 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

![llama-swap header image](../docs/assets/hero5.webp)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/mostlygeek/llama-swap/total)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/mostlygeek/llama-swap/go-ci.yml)
![GitHub Repo stars](https://img.shields.io/github/stars/mostlygeek/llama-swap)

# llama-swap

在一台机器上运行多个生成式 AI 模型，并按需在其间热切换。llama-swap 与任何兼容 OpenAI 和 Anthropic API 的服务器配合工作，被数千人用来支撑他们的本地 AI 工作流。

用 Go 构建，追求性能与简单：llama-swap 零依赖，安装极其容易。几分钟即可上手——只要一个二进制和一个配置文件。

> [!TIP]
> 对配置 llama-swap 有疑问？试试 [llama-swap.ai 上的聊天 agent](https://llama-swap.ai/docs/chat)。
> 它完全在你的浏览器里运行，由[在文档上微调的 LFM3-1.7B](https://huggingface.co/llama-swap/LFM3-1.7B-HelpAgent) 驱动。

## 功能：

- ✅ 部署与配置容易：一个二进制、一个配置文件，无外部依赖
- ✅ 为许多本地 AI 服务器提供按需模型切换（llama.cpp 及其分支、vllm、stable-diffusion.cpp、audio.cpp、ComfyUI 等）
  - 面向未来：推理服务器随时可升级。
- ✅ OpenAI API 支持的端点：
  - `v1/completions`
  - `v1/chat/completions`
  - `v1/responses`
  - `v1/embeddings`
  - `v1/models` - 列出可用模型
  - `v1/audio/speech` ([#36](https://github.com/mostlygeek/llama-swap/issues/36))
  - `v1/audio/transcriptions` ([docs](https://github.com/mostlygeek/llama-swap/issues/41#issuecomment-2722637867))
  - `v1/audio/voices`
  - `v1/realtime` - websocket，模型来自 `?model={model_id}` 查询参数或第一个 `session.update` 事件
  - `v1/images/generations`
  - `v1/images/edits`
  - `v1/videos` - 有视频任务在跑时模型不会被换出（[#1523](https://github.com/mostlygeek/llama-swap/issues/1523)）
- ✅ Anthropic API 支持的端点：
  - `v1/messages`
  - `v1/messages/count_tokens`
- ✅ llama-server（llama.cpp）支持的端点
  - `v1/rerank`、`v1/reranking`、`/rerank`
  - `/infill` - 用于代码填充
  - `/completion` - 用于补全端点
  - `/models` - 列出可用模型，行为与 `v1/models` 相同
  - `/props` - 需要给出 `?model={model_id}` 查询参数。autoload 参数不受支持，会被忽略。
- ✅ Stable Diffusion WebUI API（SDAPI）
  - `/sdapi/v1/txt2img`
  - `/sdapi/v1/img2img`
  - `/sdapi/v1/loras?model={model_id}` - 列出所选模型的 LoRA
- ✅ 原生 [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/tree/master/examples/server) API（SD.cpp）
  - `POST /sdcpp/v1/img_gen` - 创建图像任务
  - `POST /sdcpp/v1/vid_gen` - 创建视频任务（[#1551](https://github.com/mostlygeek/llama-swap/issues/1551)）
  - `GET /sdcpp/v1/jobs/{id}` - 获取进度、预览与完成的结果
  - `POST /sdcpp/v1/jobs/{id}/cancel` - 请求取消
  - `GET /sdcpp/v1/capabilities?model={model_id}` - 获取支持的选项与默认值
  - 创建任务时在 JSON 体里给出 `model`。任务运行期间 llama-swap 让模型保持加载。
    在 Playground 里，于 Images 或 Videos 标签页选 **SD.cpp**，可配置
    [设置与实时预览](docs/kb/guides/api-integration/v1-videos.md)。
- ✅ [audio.cpp](https://github.com/0xShug0/audio.cpp) 支持的[额外端点](https://github.com/0xShug0/audio.cpp/blob/main/app/server/README.md#post-v1tasksrun)
  - `/audioapi/v1/tasks/run`
- ✅ `/audiocpp/` - audio.cpp 的 UI 端点，由 `audiocpp_auto` 模型提供（[#1221](https://github.com/mostlygeek/llama-swap/issues/1221)）
- ✅ `/comfyui/` - ComfyUI 自定义端点（[#1001](https://github.com/mostlygeek/llama-swap/issues/1001)），切换更可靠
- ✅ llama-swap API
  - `/ui` - 网页界面
  - `/upstream/:model_id` - 直接访问上游服务器（[demo](https://github.com/mostlygeek/llama-swap/pull/31)）  
  - `/running` - 列出当前运行的模型（[#61](https://github.com/mostlygeek/llama-swap/issues/61)）
  - `POST /api/models/unload` - 手动卸载所有运行中的模型（[#58](https://github.com/mostlygeek/llama-swap/issues/58)）
  - `POST /api/models/unload/:model_id` - 卸载指定模型
  - `POST /api/models/pause` - 卸载所有模型并拒绝推理请求，直到恢复（[#1268](https://github.com/mostlygeek/llama-swap/issues/1268)）
  - `POST /api/models/resume` - 重新接受推理请求
  - `GET /api/profiles` - 列出已配置的 profile 与当前生效的选择
  - `PUT /api/profiles/active` - 激活一个 profile 或一个都不选
  - `/logs` - 远程日志监控
    - `GET /logs` 返回缓冲的纯文本日志。
      - 若发送 `Accept: text/html`，`/logs` 重定向到 `/ui/`。
    - `GET /logs/stream` 保持连接打开，实时流式输出日志。
      - 流端点默认先发缓冲的历史；加 `?no-history` 只流新行。
    - `GET /logs/stream/proxy` 只流代理日志。
    - `GET /logs/stream/upstream` 只流上游进程日志。
    - `GET /logs/stream/http` 只流 HTTP 访问日志。
    - `GET /logs/stream/{model_id}` 流一个模型的日志（包括带斜杠的 ID，如 `author/model`）。
  - `/health` - 只返回 "OK"
  - `/metrics` - 供 prometheus 使用的系统与 GPU 指标
- ✅ API key 支持——定义 key 以限制对 API 端点的访问
- ✅ 定制化
  - 用 profile 在运行时切换模型 ID 路由
  - 用自定义 DSL 交换矩阵（swap matrix）并发运行模型（[#643](https://github.com/mostlygeek/llama-swap/issues/643)）
  - 设 `ttl` 在超时后自动卸载模型
  - `cmd` 与 `cmdStop` 配合，支持 Docker 和 Podman
  - 用 `hooks` 在启动时预载模型（[#235](https://github.com/mostlygeek/llama-swap/pull/235)）
  - 对请求应用过滤器，用 `stripParams`、`setParams` 与 `setParamsByID` 控制推理

### 网页界面

一个二进制加一个配置文件，就给你 `/ui/` 上的网页界面。按需热切换兼容的推理服务器、在 Playground 里试模型、查看请求指标与捕获，并用 profile、选择器与对等模型路由请求。

<details open>
<summary>2 分钟网页界面动画导览</summary>

<a href="#安装">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="../docs/assets/ui-tour-still.svg">
    <img src="../docs/assets/ui-tour.svg" alt="2 分钟看懂 llama-swap：部署容易、与任何本地 AI 服务器配合、指标与捕获、Playground 以及安装">
  </picture>
</a>

</details>

## 安装

llama-swap 有多种安装方式

1. Docker
2. Homebrew（macOS 与 Linux）
3. MacPorts（macOS）
4. WinGet
5. 发布二进制
6. 从源码构建

### Docker 安装（[下载镜像](https://github.com/mostlygeek/llama-swap/pkgs/container/llama-swap)）

llama-swap 每夜构建两类容器镜像：

1. 统一容器：llama-server、ik-llama-server、stable-diffusion.cpp、whisper.cpp、audio.cpp 与 llama-swap 全部从源码构建。有 CUDA 12、CUDA 13 与 Vulkan 三种。推荐使用这个。
2. 旧式镜像：把 llama-swap 拷进 llama.cpp 自己的 `llama-server` 容器。它只带那个基础镜像自带的东西，所以没有图像生成、语音或 ik-llama-server。

#### 统一容器（推荐）

统一镜像有三种，挑与你 GPU 匹配的那个：

| tag | 平台 | GPU |
| --- | --- | --- |
| `unified-cuda13` | amd64、arm64 | NVIDIA Turing 到 Blackwell：RTX 20xx、GTX 16xx、Quadro T 系列、A100、RTX 30xx/40xx/50xx、H100、RTX PRO，以及 DGX Spark 上的 GB10。用 CUDA 13 构建。 |
| `unified-cuda` | amd64 | NVIDIA Pascal 到 Ada：P40、P100、GTX 10xx、RTX 20xx/30xx/40xx。用 CUDA 12 构建，面向 CUDA 13 已放弃的卡。 |
| `unified-vulkan` | amd64 | AMD 及其他支持 Vulkan 的 GPU。 |

`unified-cuda13` 是多架构 tag，所以 `docker pull` 会为宿主机挑对镜像——包括 DGX Spark 需要的 aarch64 那个。

```shell
$ docker pull ghcr.io/mostlygeek/llama-swap:unified-cuda13

# 用自定义配置与模型目录运行
$ docker run -it --rm --runtime nvidia -p 9292:8080 \
 -v /path/to/models:/models \
 -v /path/to/custom/config.yaml:/etc/llama-swap/config/config.yaml \
 ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

##### 用环境变量配置启动

统一镜像可以用 `LLAMA_SWAP_*` 环境变量配置，代替命令行 flag——在 compose 文件或 Kubernetes manifest 里这通常更容易。每个变量对应一个 llama-swap flag：

| 变量 | flag | 镜像内默认 |
| --- | --- | --- |
| `LLAMA_SWAP_CONFIG` | `-config` | `/etc/llama-swap/config/config.yaml` |
| `LLAMA_SWAP_CONFIG_DIR` | `-config-dir` | — |
| `LLAMA_SWAP_LISTEN` | `-listen` | `0.0.0.0:8080` |
| `LLAMA_SWAP_TLS_CERT_FILE` | `-tls-cert-file` | — |
| `LLAMA_SWAP_TLS_KEY_FILE` | `-tls-key-file` | — |
| `LLAMA_SWAP_LISTEN_TAILCAT` | `-listen-tailcat` | — |
| `LLAMA_SWAP_WATCH_CONFIG` | `-watch-config` | `true` |

```shell
# 用环境变量而不是 flag 配置启动
$ docker run -it --rm --runtime nvidia -p 9292:8080 \
 -v /path/to/models:/models \
 -e LLAMA_SWAP_CONFIG=/models/llama-swap.yaml \
 -e LLAMA_SWAP_LISTEN=0.0.0.0:8080 \
 -e LLAMA_SWAP_WATCH_CONFIG=false \
 ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

```yaml
services:
  llama-swap:
    image: ghcr.io/mostlygeek/llama-swap:unified-cuda13
    ports:
      - "9292:8080"
    volumes:
      - /path/to/models:/models
    environment:
      LLAMA_SWAP_CONFIG: /models/llama-swap.yaml
      LLAMA_SWAP_LISTEN: 0.0.0.0:8080
      LLAMA_SWAP_WATCH_CONFIG: "false"
```

**只要你发布端口，就让 `LLAMA_SWAP_LISTEN` 保持 `0.0.0.0`。**容器只绑自己的回环时，经 `-p` 到不了它，所以那里的 `localhost:8080` 会给连接拒绝。只有当容器共享宿主机的网络时才绑回环——那样能把 llama-swap 限制在宿主机本身，是有用的：

```shell
# 只有宿主机能访问，网络不能
$ docker run -it --rm --runtime nvidia --network host \
 -v /path/to/models:/models \
 -e LLAMA_SWAP_LISTEN=localhost:8080 \
 ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

未设置或为空的变量不贡献任何东西，保留 llama-swap 自己的默认。布尔值接受任意大小写的 `true`/`false`、`1`/`0`、`yes`/`no` 或 `on`/`off`；别的值会停掉容器，而不是被读作 "off"。`-version` 是故意不映射的——用 `docker run <image> -version`。

向容器传 flag 仍然可行，行为与以往完全一致：参数替换上面的所有默认值，而不是与它们叠加。

```shell
# 不变：运行 `llama-swap -config /models/my.yaml`，不添加别的
$ docker run ghcr.io/mostlygeek/llama-swap:unified-cuda13 -config /models/my.yaml
```

细节见 [docker/unified/README.md](../docker/unified/README.md#configuring-with-environment-variables)。

#### 旧式容器

这个镜像是 llama.cpp 自己的 `llama-server` 容器（[ghcr.io/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/pkgs/container/llama.cpp)），把 llama-swap 的二进制拷了进去。它紧跟 llama.cpp 的每夜服务器镜像，这是它唯一真正的好处。

**优先用统一容器。**旧式镜像继承 `llama-server` 基础镜像自带的东西、别无其他，所以没有 stable-diffusion.cpp、whisper.cpp、audio.cpp 或 ik-llama-server，也不支持 `LLAMA_SWAP_*` 环境变量。只有当你必须停留在 llama.cpp 确切的服务器镜像上时才用它。

```shell
$ docker pull ghcr.io/mostlygeek/llama-swap:cuda

# 用自定义配置与模型目录运行
$ docker run -it --rm --runtime nvidia -p 9292:8080 \
 -v /path/to/models:/models \
 -v /path/to/custom/config.yaml:/app/config.yaml \
 ghcr.io/mostlygeek/llama-swap:cuda
```

<details>
<summary>
更多示例
</summary>

```shell
# 按平台拉最新镜像
docker pull ghcr.io/mostlygeek/llama-swap:cpu
docker pull ghcr.io/mostlygeek/llama-swap:cuda
docker pull ghcr.io/mostlygeek/llama-swap:vulkan
docker pull ghcr.io/mostlygeek/llama-swap:intel
docker pull ghcr.io/mostlygeek/llama-swap:musa

# 带 llama-swap、平台与 llama-server 版本 tag 的镜像
docker pull ghcr.io/mostlygeek/llama-swap:v166-cuda-b6795

# 非 root 的 cuda
docker pull ghcr.io/mostlygeek/llama-swap:cuda-non-root

```

</details>

### Homebrew 安装（macOS/Linux）

```shell
brew tap mostlygeek/llama-swap
brew install llama-swap
llama-swap --config path/to/config.yaml --listen localhost:8080
```

### MacPorts（macOS）

> [!NOTE]
> 由 MacPorts 社区维护——[llama-swap port](https://ports.macports.org/port/llama-swap)。它不是 llama-swap 的官方部分。

```shell
sudo port install llama-swap
llama-swap --config path/to/config.yaml --listen localhost:8080
```

### WinGet 安装（Windows）

> [!NOTE]
> WinGet 由社区贡献者 [Dvd-Znf](https://github.com/Dvd-Znf) 维护（[#327](https://github.com/mostlygeek/llama-swap/issues/327)）。它不是 llama-swap 的官方部分。

```shell
# 安装
C:\> winget install llama-swap

# 升级
C:\> winget upgrade llama-swap
```

### 预构建二进制

Linux、Mac、Windows 与 FreeBSD 的二进制在 [release](https://github.com/mostlygeek/llama-swap/releases) 页上。

### 从源码构建

1. 构建需要 Go 与 Node.js（用于 UI）。
1. `git clone https://github.com/mostlygeek/llama-swap.git`
1. `make clean` 然后 `make`，为你正在构建的平台构建一个二进制
   - `make all` 构建 macOS（arm64）、Linux（arm64 + amd64）、Windows（amd64）与 FreeBSD（amd64），外加测试 responder
   - `make mac`、`make linux`、`make windows` 或 `make freebsd` 构建一个 OS；`make darwin-arm64`、`make linux-amd64`、`make windows-amd64`、... 构建一个架构
   - 用 `make GOOS=linux GOARCH=arm64 native` 交叉编译单个二进制
   - Intel Mac 的二进制不在这里构建，从 release 页获取
1. 在 `build/` 子目录里找 llama-swap 二进制

## 配置

```yaml
# 最小可用的 config.yaml

models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

要开始，你需要的就是这些：

1. `models` - 持有所有模型配置
2. `model1` - API 调用中使用的 ID
3. `cmd` - 启动服务器要运行的命令。
4. `${PORT}` - 自动分配的端口号

几乎所有配置项都是可选的，可以一步加一点：

- 高级特性
  - `matrix`：用自定义交换逻辑 DSL 并发运行模型
  - `hooks`：在启动时运行东西
  - `macros`：可复用的片段
- 模型定制
  - `ttl`：自动卸载模型
  - `unloadTimeout`：调优雅卸载（手动、API 与 `ttl` 到期）
  - `aliases`：使用熟悉的模型名（如 "gpt-4o-mini"）
  - `env`：给推理服务器传自定义环境变量
  - `cmdStop`：优雅地停止 Docker/Podman 容器
  - `useModelName`：覆盖发给上游服务器的模型名
  - `${PORT}`：动态端口分配的自动端口变量
  - `filters`：在发给上游服务器前重写请求的部分内容

从[配置总览](docs/kb/guides/configuration/configuration-overview.md)开始，[知识库](docs/kb/)里有大家问得最多的特性的专题指南。

你也可以直接问。**Help** 页（在侧边栏）是一个 agent，它调用 llama-swap 自己的文档工具，用 `config.example.yaml` 与知识库的真实文本回答你关于配置的问题，完全在本地模型上运行。在 **Help** 页挑一个有工具能力的模型然后随便问——如果模型回答时不调用任何东西，见[为模型写 cmd](docs/kb/guides/model-runtime/writing-cmd.md)（较旧的 llama-server 构建需要显式加上 `--jinja`）。

同样的工具作为 MCP 端点在 `/api/mcp` 提供服务，所以任何 MCP 客户端也能问你的配置。见[连接 MCP 客户端](docs/kb/guides/api-integration/mcp-endpoint.md)。

## llama-swap 是怎么工作的？

当有请求到达兼容 OpenAI 的端点时，llama-swap 会抽出 `model` 的值，并加载相应的服务器配置来服务它。如果运行中的上游服务器不对，它会被换成正确的那个。这就是"swap"（切换）所在的部分：上游服务器被自动切换，以正确处理请求。

在最基本的配置里，llama-swap 一次处理一个模型。对于更高级的用例，用 `matrix` 可以让多个模型同时加载。系统资源怎么使用完全由你控制。

## 反向代理配置（nginx）

如果你把 llama-swap 部署在 nginx 后面，为流式端点关掉响应缓冲。默认情况下 nginx 会缓冲响应，这会破坏 Server-Sent Events（SSE）与流式聊天补全。（[#236](https://github.com/mostlygeek/llama-swap/issues/236)）

推荐的 nginx 配置片段：

```nginx
# UI 事件与日志的 SSE（也覆盖 /api/events/logs）
location /api/events {
    proxy_pass http://your-llama-swap-backend;
    proxy_buffering off;
    proxy_cache off;
}

# 流式聊天补全（stream=true）
location /v1/chat/completions {
    proxy_pass http://your-llama-swap-backend;
    proxy_buffering off;
    proxy_cache off;
}
```

作为兜底，llama-swap 也会在 SSE 响应上设 `X-Accel-Buffering: no`。不过为了可靠的流式行为，仍建议在你的反向代理上显式关掉 `proxy_buffering`。

## 在 CLI 上监控日志

```sh
# 发送最多最后 10KB 的日志
$ curl http://host/logs

# 流式输出合并日志
curl -Ns http://host/logs/stream

# 流式输出 llama-swap 的代理状态日志
curl -Ns http://host/logs/stream/proxy

# 流式输出 llama-swap 加载的上游进程的日志
curl -Ns http://host/logs/stream/upstream

# 流式输出 HTTP 访问日志，每请求一行
curl -Ns http://host/logs/stream/http

# 只流式输出特定模型的日志
curl -Ns http://host/logs/stream/{model_id}

# 用 linux 管道流式输出并过滤日志
curl -Ns http://host/logs/stream | grep 'eval time'

# 追加 ?no-history 会取消"先发缓冲历史"
curl -Ns 'http://host/logs/stream?no-history'
```

## 我必须用 llama.cpp 的服务器（llama-server）吗？

任何兼容 OpenAI 的服务器都可以。llama-swap 最初是为 llama-server 设计的，它得到的支持最好。

对于 vllm 或 tabbyAPI 这类基于 Python 的推理服务器，建议经 podman 或 docker 运行它们。这提供干净的环境隔离，也能正确响应 `SIGTERM` 信号以正常关闭。
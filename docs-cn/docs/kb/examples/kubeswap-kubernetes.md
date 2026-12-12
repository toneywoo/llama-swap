---
title: "kubeswap：一份完整的多引擎 Kubernetes 配置"
summary: 一份验证过的 llama-swap 配置，经 kubeswap wrapper 把 llama-server、sd-server、whisper-server 与 audiocpp_server 作为 Kubernetes 工作负载运行。
category: examples
tags: [kubeswap, kubernetes, multi-backend, sd-server, whisper-server, audiocpp_server, llama-server, pvc, gpu, exclusive-group, helm]
config_keys: [models.*.cmd, models.*.cmdStop, models.*.proxy, models.*.capabilities, healthCheckTimeout, unloadTimeout, routing]
updated: 2026-11-04
---

> 译自 [docs/kb/examples/kubeswap-kubernetes.md](../../../../docs/kb/examples/kubeswap-kubernetes.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../INDEX.md)

# kubeswap：一份完整的多引擎 Kubernetes 配置

一份可直接抄的 `config.yaml`，在一个 llama-swap 端点后面服务四个引擎家族：聊天（llama-server）、图像生成（sd-server）、语音识别（whisper-server）与文本转语音（audiocpp_server）。每个模型都是一个经 `kubeswap` wrapper 管理的 Kubernetes 工作负载——没有什么特殊的后端关键字，就是 `cmd`/`cmdStop`。四种服务器都装在**一个镜像**里（统一的 llama-swap 镜像），所以下面每个模型用同一个 `--image`，只有 `--command` 选服务器。这个确切的形状已在一个 k3s 集群上端到端验证过（请求进、生成物出、`cmdStop` 拆除）。

想让 chart 生成路由段而不是手写 matrix DSL，见 `guides/tools/kubeswap` 里的"Matrix 路由器构建器"。

前提：一个前端部署——`cmd/kubeswap/chart/` 里的 Helm chart 是标准路径（见下）。前端镜像必须带 `/usr/local/bin/kubeswap`（一个发行版，或从含 `cmd/kubeswap/` 的版本构建的镜像）。要用模型缓存 PVC 而不是 emptyDir，就把它列在 chart 的 `extraResources` 下（原样渲染、由 helm 跟踪），并让各模型的 `--volume` flag 指向它。

## 模型缓存布局

所有权重住在共享的 ReadWriteMany PVC（`llama-swap-models`）上，在每个后端 pod 里以只读挂到 `/models`。布局随你选——容器参数只是指向路径：

```
/models/
  LFM2.5-230M-Q4_0.gguf
  krea-2-turbo-Q4_K_M.gguf
  Qwen3VL-4B-Instruct-Q4_K_M.gguf
  wan_2.1_vae.safetensors
  ideogram4-Q4_0.gguf
  ideogram4_uncond-Q4_0.gguf
  Qwen3-VL-8B-Instruct-Q4_K_M.gguf
  flux2-vae.safetensors
  distil-large-v3-q5_0.bin
  qwen3-tts-0.6b-base-q8_0.gguf
  tts-ref.wav
  qwen3-tts-server.json
```

## config.yaml

```yaml
# kubernetes 模型就是指向 kubeswap wrapper 的 `cmd`/`cmdStop`。
# healthCheckTimeout 是全局的（不是按模型的），必须罩得住最慢的后端：
# 图像模型在第一个请求上加载约 10-16GB 权重，所以按这个定尺寸
# （并保持 >= --startup-timeout）。
healthCheckTimeout: 600
unloadTimeout: 60        # 等 cmdStop（pod 终止）的秒数

routing:
  router:
    use: group
    settings:
      groups:
        # 独占切换组：一次一个成员（单 GPU）。
        # 往一个组里加更多成员，它们就按请求切换。
        llm:
          swap: true
          exclusive: true
          members: [lfm25-230m]
        image:
          swap: true
          exclusive: true
          members: [krea2-turbo, ideogram4]
        audio:
          swap: true
          exclusive: true
          members: [distil-whisper-lgv3, qwen3-tts-06b]

models:
  # --- 聊天（llama.cpp）--------------------------------------------------
  # 统一镜像的 entrypoint 运行 llama-swap（前端）；--command 覆盖它
  # 改为运行一个后端服务器。llama-server 在镜像里的
  # /usr/local/bin/llama-server。
  lfm25-230m:
    proxy: "http://127.0.0.1:${PORT}"
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model lfm25-230m
      --namespace {{ .Release.Namespace }}
      --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
      --command llama-server
      --gpu amd.com/gpu=1
      --node-selector feature.node.kubernetes.io/amd-gpu=true
      --volume pvc:llama-swap-models:/models:ro
      --volume emptydir:slots:/slots
      --
      --model /models/LFM2.5-230M-Q4_0.gguf
      --port 8080
      -ngl 99
      -np 2
      --cache-ram 8
      --slot-save-path /slots
    cmdStop: kubeswap delete --model lfm25-230m --namespace {{ .Release.Namespace }} --wait 60s
    ttl: 1800

  # --- 图像生成（stable-diffusion.cpp）-----------------------------------
  # 一个 sd-server 是几个文件：扩散模型、VAE、文本编码器、
  # （可选一个无条件模型）。sd-server 默认绑定 127.0.0.1
  # （--listen-ip 0.0.0.0），且没有 /health 路由
  # （--health-path /v1/models）。
  krea2-turbo:
    proxy: "http://127.0.0.1:${PORT}"
    capabilities: { in: [text], out: [image] }
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model krea2-turbo
      --namespace {{ .Release.Namespace }}
      --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
      --command sd-server
      --health-path /v1/models
      --gpu amd.com/gpu=1
      --node-selector feature.node.kubernetes.io/amd-gpu=true
      --request cpu=4
      --volume pvc:llama-swap-models:/models:ro
      --
      --diffusion-model /models/krea-2-turbo-Q4_K_M.gguf
      --llm /models/Qwen3VL-4B-Instruct-Q4_K_M.gguf
      --vae /models/wan_2.1_vae.safetensors
      --listen-ip 0.0.0.0
      --listen-port 8080
      --diffusion-fa
      --offload-to-cpu
      --cfg-scale 1.0
      -H 1024 -W 1024
    cmdStop: kubeswap delete --model krea2-turbo --namespace {{ .Release.Namespace }} --wait 60s
    ttl: 1800

  ideogram4:
    proxy: "http://127.0.0.1:${PORT}"
    capabilities: { in: [text], out: [image] }
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model ideogram4
      --namespace {{ .Release.Namespace }}
      --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
      --command sd-server
      --health-path /v1/models
      --gpu amd.com/gpu=1
      --node-selector feature.node.kubernetes.io/amd-gpu=true
      --request cpu=4
      --volume pvc:llama-swap-models:/models:ro
      --
      --diffusion-model /models/ideogram4-Q4_0.gguf
      --uncond-diffusion-model /models/ideogram4_uncond-Q4_0.gguf
      --llm /models/Qwen3-VL-8B-Instruct-Q4_K_M.gguf
      --vae /models/flux2-vae.safetensors
      --listen-ip 0.0.0.0
      --listen-port 8080
      --diffusion-fa
      --offload-to-cpu
      --cfg-scale 1.0
      -H 1024 -W 1024
    cmdStop: kubeswap delete --model ideogram4 --namespace {{ .Release.Namespace }} --wait 60s
    ttl: 1800

  # --- 语音识别（whisper.cpp）--------------------------------------------
  # distil-large-v3 用 CPU 就行。whisper-server 默认绑定 127.0.0.1
  # （--host 0.0.0.0），且只加载 Whisper 家族的权重
  # （.bin/.gguf 的 whisper 或 distil-whisper）。
  distil-whisper-lgv3:
    proxy: "http://127.0.0.1:${PORT}"
    capabilities: { in: [audio], out: [text] }
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model distil-whisper-lgv3
      --namespace {{ .Release.Namespace }}
      --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
      --command whisper-server
      --volume pvc:llama-swap-models:/models:ro
      --
      --host 0.0.0.0
      --port 8080
      --model /models/distil-large-v3-q5_0.bin
      --inference-path /v1/audio/transcriptions
    cmdStop: kubeswap delete --model distil-whisper-lgv3 --namespace {{ .Release.Namespace }} --wait 60s
    ttl: 1800

  # --- 文本转语音（audio.cpp）--------------------------------------------
  # audiocpp_server 读一份 JSON 配置（见下）；它的 models[].id 必须
  # 等于 llama-swap 模型 id——服务器拒绝未知的 `model` 请求字段。
  # CPU 后端让它不碰 GPU。
  qwen3-tts-06b:
    proxy: "http://127.0.0.1:${PORT}"
    capabilities: { in: [text], out: [audio] }
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model qwen3-tts-06b
      --namespace {{ .Release.Namespace }}
      --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
      --command audiocpp_server
      --volume pvc:llama-swap-models:/models:ro
      --
      server
      --config /models/qwen3-tts-server.json
      --backend cpu
    cmdStop: kubeswap delete --model qwen3-tts-06b --namespace {{ .Release.Namespace }} --wait 60s
    ttl: 1800
```

NVIDIA 集群用 `--gpu nvidia.com/gpu=1` 并去掉 AMD 节点 selector（或把它指向你自己的 GPU 标签）。仅 CPU 是一等模式，不是兜底：去掉 `--gpu`/`--node-selector`（图像模型的 `--diffusion-fa` 也去掉），pod 就调度到任何节点——上面的 whisper 与 TTS 模型正是这么跑的。小模型上 CPU LLM 同理：去掉 `-ngl`；期待 CPU 的速度，不是 GPU 的。

### /models/qwen3-tts-server.json

```json
{
  "host": "0.0.0.0",
  "port": 8080,
  "models": [
    {
      "id": "qwen3-tts-06b",
      "family": "qwen3_tts",
      "path": "/models/qwen3-tts-0.6b-base-q8_0.gguf",
      "task": "tts",
      "mode": "offline",
      "voice_presets": {
        "alloy": {
          "voice_ref": "/models/tts-ref.wav",
          "reference_text": "Some call me nature. Others call me Mother Nature. I've been here for over 4.5 billion years. 22,500 times longer than you."
        },
        "default": {
          "voice_ref": "/models/tts-ref.wav",
          "reference_text": "Some call me nature. Others call me Mother Nature. I've been here for over 4.5 billion years. 22,500 times longer than you."
        }
      },
      "default_voice_preset_id": "default"
    }
  ]
}
```

请求里的 `voice` 值必须点名这些预设之一（默认预设只在 `voice` 缺席时使用）。声音克隆需要参考 WAV **加它的确切转写文本**（`reference_text`）。qwen3_tts 用 `audio-cpp/audio.cpp-gguf` 的自包含 GGUF 包——老格式的文件加载不了。

## 部署这份配置

把上面的配置存成 `config.yaml`（保住 `{{ .Release.Namespace }}` 令牌——chart 会对内联配置做模板），并从一份 checkout 内联它来安装 chart：

```bash
helm install llama-swap ./cmd/kubeswap/chart \
  -n llama-swap --create-namespace \
  --set-file config.inline=./config.yaml
```

可选的暴露与存储（完整 values 列表见 chart README）：

```yaml
ingress:            # 或 Gateway API 用 gateway.enabled
  enabled: true
  className: traefik
  hosts:
    - host: llama-swap.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:              # ingress 级的列表（k8s 没有按主机的 tls）
    - secretName: llama-swap-tls
      hosts: [llama-swap.example.com]
service:
  type: LoadBalancer      # 默认是 ClusterIP
  loadBalancerSourceRanges: ["203.0.113.0/24"]
extraResources:      # 完整 manifest，原样渲染
  - apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: llama-swap-models
    spec:
      accessModes: [ReadWriteMany]
      storageClassName: longhorn
      resources:
        requests:
          storage: 35Gi
```

chart 自己的默认完全不需要 PVC（一个小模型，从 Hugging Face 拉进 per-pod emptyDir），所以不带 values 文件的 `helm install` 开箱即用。改了 `config.inline` 的 `helm upgrade` 会热重载模型（前端带着 `-watch-config` 跑）；改 `selectorLabels` 不受支持。

## 同一个机群、结构化的 chart values

chart 可以从结构化的 values 渲染 `config.yaml`，而不是用 `config.inline`：`config.top`（标量、宏、routing）、`config.defaults`（多数模型共享的）与 `config.models`（每个模型一个条目）。于是 chart 生成每个模型的 `proxy`、整条 `kubeswap serve ... -- <args>` 命令与 `cmdStop`——一个模型条目只带它的 ID、后端参数，以及与默认不同的东西。这就是上面同一个机群，短约四倍：

```yaml
# values.yaml——config.models 非空时取代 config.inline
config:
  top:
    healthCheckTimeout: 600
    unloadTimeout: 60
    # kubeswap 用 --command 选服务器二进制，所以这些基座只带
    # flag（后端端口固定在 8080，kubeswap --port）。
    # "最后的 flag 获胜"仍让按模型的参数能覆盖。
    macros:
      server_base: --port 8080 -ngl 99 -np 2 --cache-ram 8 --slot-save-path /slots
      sd_base: --listen-ip 0.0.0.0 --listen-port 8080 --diffusion-fa --offload-to-cpu --cfg-scale 1.0 -H 1024 -W 1024
    routing:
      router:
        use: group
        settings:
          groups:
            llm:    { swap: true, exclusive: true, members: [lfm25-230m] }
            image:  { swap: true, exclusive: true, members: [krea2-turbo, ideogram4] }
            audio:  { swap: true, exclusive: true, members: [distil-whisper-lgv3, qwen3-tts-06b] }
  defaults:
    image: ghcr.io/mostlygeek/llama-swap:unified-vulkan
    command: llama-server
    gpu: [amd.com/gpu=1]
    volumes: ["pvc:llama-swap-models:/models:ro", "emptydir:slots:/slots"]
    extraKubeArgs: ["--node-selector feature.node.kubernetes.io/amd-gpu=true"]
    ttl: 1800
  models:
    - id: lfm25-230m
      args: ${server_base} --model /models/LFM2.5-230M-Q4_0.gguf

    # 图像模型：sd-server 没有 /health 路由（healthPath），且
    # 文本编码器很大——经 extraKubeArgs 加 CPU 余量
    - id: krea2-turbo
      command: sd-server
      healthPath: /v1/models
      capabilities: { in: [text], out: [image] }
      extraKubeArgs: ["--node-selector feature.node.kubernetes.io/amd-gpu=true", "--request cpu=4"]
      args: ${sd_base} --diffusion-model /models/krea-2-turbo-Q4_K_M.gguf --llm /models/Qwen3VL-4B-Instruct-Q4_K_M.gguf --vae /models/wan_2.1_vae.safetensors

    - id: ideogram4
      command: sd-server
      healthPath: /v1/models
      capabilities: { in: [text], out: [image] }
      extraKubeArgs: ["--node-selector feature.node.kubernetes.io/amd-gpu=true", "--request cpu=4"]
      args: ${sd_base} --diffusion-model /models/ideogram4-Q4_0.gguf --uncond-diffusion-model /models/ideogram4_uncond-Q4_0.gguf --llm /models/Qwen3-VL-8B-Instruct-Q4_K_M.gguf --vae /models/flux2-vae.safetensors

    # 音频模型：仅 CPU——空列表清掉默认的 gpu
    - id: distil-whisper-lgv3
      command: whisper-server
      capabilities: { in: [audio], out: [text] }
      gpu: []
      extraKubeArgs: []
      args: --host 0.0.0.0 --port 8080 --model /models/distil-large-v3-q5_0.bin --inference-path /v1/audio/transcriptions

    - id: qwen3-tts-06b
      command: audiocpp_server
      capabilities: { in: [text], out: [audio] }
      gpu: []
      extraKubeArgs: []
      args: server --config /models/qwen3-tts-server.json --backend cpu
```

模型条目上不是 kubeswap 字段的每个键（`command`、`healthPath`、`gpu`、`extraKubeArgs`……）都原样渲染成一个 llama-swap 模型字段——所以 `capabilities`、`ttl`、`macros`、`filters` 与 `aliases` 都直穿。用 values 文件安装，代替 `--set-file config.inline`：

```bash
helm install llama-swap ./cmd/kubeswap/chart \
  -n llama-swap --create-namespace \
  -f values.yaml
```

## 同一个机群、matrix 路由

上面的 group 路由说的是"这些一起跑，那些切换"。matrix 路由器改为枚举可能一起跑的组合，并按服务每个请求最便宜的方式逐出（groups-and-matrix 那篇讲求解器怎么工作）。对这个机群，matrix 视图是：*一次至多一个 GPU 模型，两个音频模型永远在*。有两种写法。

### 手写（不用构建器）

把 matrix 放在 `config.top.routing` 下，与你写在普通 `config.yaml` 里完全一样（或放下面的 `config.matrix.manual`）。在上面的 values 里，把 `config.top` 下的 `routing:` 块换成：

```yaml
    routing:
      router:
        use: matrix
        settings:
          matrix:
            evict_costs:
              krea2-turbo: 10     # 图像模型加载 10-16GB 权重——
              ideogram4: 10       # 路由器最后才逐出它们
            sets:
              gpu: (lfm25-230m | krea2-turbo | ideogram4)
              all: "+gpu & distil-whisper-lgv3 & qwen3-tts-06b"
```

三个 GPU 模型中任意一个，加两个 CPU 模型。请求第二个 GPU 模型会逐出正在跑的最便宜的那个（`evict_costs` 打破平手；默认 1）。

### Matrix 构建器

`config.matrix` 从模型名单渲染出同样的路由，用每个模型的 `gpu` flag 定池成员——defaults 给了三个 GPU 模型 `amd.com/gpu=1`，两个音频模型设 `gpu: []`。把 `routing:` 块从 `config.top` 删掉（两者互斥），加上：

```yaml
  matrix:
    builder: gpu-budget
    budget: 1
    evict_costs:
      krea2-turbo: 10
      ideogram4: 10
```

它渲染出上面的 `routing` 段：`gpu_pool` 来自三个 `gpu` 模型，`cpu_pool` 来自两个 `gpu: []` 模型，`budget: 1` 对应一个 `+gpu_pool` 槽。构建器的存在是为了让大机群（几十个模型、大多共享同样的池形状）保持几行；对像这个这样的小机群，手写 matrix 长度差不多，还给你完整的 DSL 控制。其他构建器形状（按类别预算的 `pools`、原样直穿的 `manual`）与 `exclusive:` 选项，记在 `guides/tools/kubeswap` 那篇与 chart README 里。

## 跟它说话

四个引擎都坐在前端的 `${START_PORT}` 服务后面：

```bash
LS=http://<head-end>:8080

# 聊天（llama-server）
curl -s $LS/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"lfm25-230m","messages":[{"role":"user","content":"Say hello"}],"max_tokens":50}'

# 图像（sd-server）——OpenAI 风格 JSON，PNG 以 base64 到 data[0].b64_json
curl -s $LS/v1/images/generations -H 'Content-Type: application/json' \
  -d '{"model":"krea2-turbo","prompt":"a red cube on a blue floor","size":"1024x1024"}' \
  | jq -r '.data[0].b64_json' | base64 -d > out.png

# 语音识别（whisper-server）——multipart
curl -s $LS/v1/audio/transcriptions \
  -F model=distil-whisper-lgv3 -F file=@recording.wav

# 文本转语音（audiocpp_server）——WAV 字节回来
curl -s $LS/v1/audio/speech -H 'Content-Type: application/json' \
  -d '{"model":"qwen3-tts-06b","input":"Hello from Kubernetes","voice":"alloy"}' -o out.wav
```

## 坑

- `healthCheckTimeout` 是**全局的**——按模型的条目会被悄悄丢弃。按最慢的后端定尺寸，并保持不低于 `kubeswap` 的 `--startup-timeout`（默认 10m），它限定 pod 被重启前可以花多久加载模型。
- sd-server 与 whisper-server 都**默认绑定 127.0.0.1**——传 `--listen-ip 0.0.0.0` / `--host 0.0.0.0`，否则 pod 外面什么都够不着它们（症状：pod Running、永远不 Ready）。
- sd-server 没有 `/health` 路由——就绪用 `--health-path /v1/models`。llama-swap 自己的健康检查不管三七二十一仍打 wrapper 自答的 `/health`。
- audio.cpp：配置里的模型 id == llama-swap 模型 id；`voice` 必须点名一个已声明的预设。
- 统一镜像的 entrypoint 运行的是 **llama-swap**（前端），不是后端服务器——`--command` 覆盖它去运行选定的服务器二进制（`llama-server`、`sd-server`、`whisper-server`、`audiocpp_server`）。每种服务器都装在一个镜像的 `/usr/local/bin` 里，所以同一个 `--image` 对每种引擎都行。
- 图像模型的第一个请求加载 10-16GB 权重——第一张 PNG 之前期待几分钟，不是几秒。

## 相关

- `guides/tools/kubeswap` — wrapper 怎么工作、生命周期语义、GPU/CPU 资源映射、手搓 RBAC
- `guides/operations/debugging-backends` — status → logs → kubectl 的失败链与症状表
- `guides/operations/storage-options-kubernetes` — 模型缓存的 RWX、RWO、emptyDir 之别与钉节点的 escape
- `guides/operations/building-unified-image` — 构建镜像、添加引擎、验证 kubeswap 在里面
- `cmd/kubeswap/README.md` — 完整的 flag 参考与故障排查
- `cmd/kubeswap/chart/` — Helm chart（values 参考、暴露与存储选项）
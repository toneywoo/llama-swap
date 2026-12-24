---
title: 用 kubeswap 在 Kubernetes 里运行推理服务器
summary: 把 kubeswap wrapper 用作 cmd/cmdStop，让 llama-swap 把后端服务器作为 Kubernetes 工作负载在专用 namespace 里启动与停止。
category: guides
tags: [kubernetes, kubeswap, deployment, k8s, operator, pod, namespace, pvc, gpu, dra, resourceclaim, multi-backend, sd-server, whisper-server, audiocpp_server]
config_keys: [models.*.cmd, models.*.cmdStop, models.*.proxy, models.*.checkEndpoint, models.*.capabilities, healthCheckTimeout, unloadTimeout, routing]
updated: 2026-12-22
---

> 译自 [docs/kb/guides/tools/kubeswap.md](../../../../../docs/kb/guides/tools/kubeswap.md)｜基线 commit `d23881a`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 kubeswap 在 Kubernetes 里运行推理服务器

`kubeswap` 是随 llama-swap 发布的一个小 wrapper 二进制。它站在模型 `cmd`/`cmdStop` 里 `docker` 会站的位置：`kubeswap serve` 不启动本地进程，而是创建（或收养）一个 Deployment，在专用 namespace 里运行推理服务器，代理到它在 `${PORT}` 上，`kubeswap delete` 把它拆掉。llama-swap 核心不变——一个 Kubernetes 模型只是一个命令恰好跟 Kubernetes API 说话的模型。

## 它怎么嵌进来

- **前端**：llama-swap（PATH 上有 `kubeswap`）作为一个 Deployment 运行，挂着一个 `config.yaml`（开了 `-watch-config`），带一个有 namespace 内 RBAC 的 ServiceAccount（deployments、services、PVCs、pods、pods/log）。
- **后端**：每个模型一个 pod，标签 `llama-swap.io/managed-by: llama-swap`。wrapper 轮询 pod 的就绪状态，把后端的日志流进 llama-swap 的日志，并用 pod 就绪状态应答 llama-swap 的健康检查，所以每种引擎的 `checkEndpoint` 都能保持默认的 `/health`。
- **模型**：一个共享的 ReadWriteMany PVC（比如 longhorn）放着权重；后端以只读挂到 `/models`。RWX、RWO、emptyDir 的区别与各自适用的场合，见下面的存储那篇。

## 模型配置

在 Kubernetes 上跑的模型需要 `cmd`、`cmdStop` 与 `proxy` 指向 wrapper。`--` 之后的一切是引擎自己的命令行：

```yaml
models:
  krea2-turbo:
    proxy: "http://127.0.0.1:${PORT}"
    capabilities: { in: [text], out: [image] }
    cmd: >-
      kubeswap serve
      --listen 127.0.0.1:${PORT}
      --model krea2-turbo
      --namespace {{ .Release.Namespace }}
      --image <backend image>
      --gpu amd.com/gpu=1
      --node-selector feature.node.kubernetes.io/amd-gpu=true
      --volume pvc:llama-swap-models:/models:ro
      --
      --diffusion-model /models/krea-2-turbo-Q4_K_M.gguf
      --listen-port 8080
    cmdStop: kubeswap delete --model krea2-turbo --namespace {{ .Release.Namespace }} --wait 60s
    unloadTimeout: 75   # longer than cmdStop's --wait
```

`--namespace` 必须是前端运行的那个 namespace：kubeswap 的 RBAC（chart 的 Role/RoleBinding）是 namespace 级的，换个 namespace 就会吃 403。chart 里的 `{{ .Release.Namespace }}` 占位符让它保持正确；手搓的 Deployment 或已有的 ConfigMap 里，就把 release 的 namespace 写成字面值。

`cmdStop` 接受与 `cmd` 相同的宏，外加 `${PID}`，所以 `${MODEL_ID}` 在那里也管用。没有宏持有 namespace，所以它保持字面值。

关键 flags：

- `--listen 127.0.0.1:${PORT}` — wrapper 代理的地方；`${PORT}` 是 llama-swap 分配的端口。
- `--command <binary>` — 覆盖镜像 entrypoint、运行选定的服务器二进制。统一镜像的 entrypoint 运行 llama-swap 本身（前端），所以 kubeswap 模型需要这个：`llama-server`、`sd-server`、`whisper-server`、`audiocpp_server`。
- `--health-path <path>` — 引擎真实的健康端点，驱动 pod 内的就绪探针（默认 `/health`；sd-server 用 `/v1/models`）。
- `--startup-timeout <dur>` — 启动探针在重启 pod 之前容忍模型加载多久（默认 10m）；它同时把就绪/存活探针把关到第一次应答为止。llama-swap 的全局 `healthCheckTimeout` 保持至少那么长。
- `--request name=quantity` / `--limit name=quantity` — 通用的资源覆盖；`--gpu key=1` 为一个独占设备同时设 request 与 limit。
- `--service-port name:port` — 额外的容器与 Service 端口（比如一个 metrics 端口）。
- `--annotation K=V` — pod 及其 Deployment 上的任意 annotation，可重复（比如 `prometheus.io/scrape: "true"`）；值里可以含 `=`。`llama-swap.io/model-id` 是保留的——kubeswap 用它找自己管理的对象。`kubernetes.io` 与 `k8s.io` 域里的键被 `--strict` 无视（保留给 Kubernetes，比如 rollout 控制器的 `deployment.kubernetes.io/revision`），所以带这种键的 annotation 会被应用、但从不参与漂移检查。
- `--service-account name` — 让后端 pod 跑在 namespace 默认之外的 service account 下（比如为了读 Secrets）。这个名字在 flag 解析时按 API 服务器的对象名规则检查。
- `--pod-security-context '<JSON>'` / `--container-security-context '<JSON>'` — 在后端 pod 及其 `server` 容器上设 Kubernetes security context。前端的 Helm security context 是另一回事。例如：

  ```bash
  --pod-security-context '{"runAsUser":1000,"runAsGroup":1000,"runAsNonRoot":true,"fsGroup":1000,"supplementalGroups":[44,109],"seccompProfile":{"type":"RuntimeDefault"}}'
  --container-security-context '{"allowPrivilegeEscalation":false,"readOnlyRootFilesystem":true,"capabilities":{"drop":["ALL"]}}'
  ```

  为镜像与节点选 UID/GID 与设备组。只读根文件系统需要为引擎缓存与临时文件留可写的挂载（比如 `--volume emptydir:tmp:/tmp`）。未知的字段、错的 JSON 类型、`null` 与尾随 JSON 在 flag 解析时失败；Kubernetes 在创建资源时校验字段值与策略。`--strict` 完整比较每份提供的 context，包括显式的 `{}`；省略的 context 放行 admission 注入的现有设置。提供的 context 必须与 mutating admission 一致，以免被反复替换。
- `--volume pvc:name:/mount[:ro]` 与 `--volume emptydir:name:/mount[:ro]` — 模型缓存、scratch、slot 状态。要有界的 scratch 就用 `--volume emptydir:tmp:/tmp:size=128Mi`。共享内存就用 `--volume emptydir:shm:/dev/shm:medium=Memory:size=8Gi`。size 必须为正；省略的选项保留默认存储、不设显式上限。磁盘上限可能引发 kubelet 逐出，而内存后端的文件计入容器内存。后端 emptyDir 的 medium 或 size 变化时，`--strict` 会替换它。
- `--volume nfs:server/export:/mount[:ro]` — 把一个 NFS 导出直接挂进 pod，不用 PersistentVolume、PVC 或 CSI 驱动，比如 `--volume nfs:nas.lan/export/models:/models:ro`。由节点挂载，所以每个可能跑后端的节点都需要 NFS 客户端支持与对该导出的访问权，且导出的权限必须放行 pod 的 uid。
- `--strict` — spec 与配置漂移了的 Deployment 被删掉重建，而不是被收养。删之前，kubeswap 在同一 namespace/名字下对创建做 dry-run；校验、admission 或 API 错误让现有后端保持原样。admission 仍把旧 Deployment 算进去，所以满额的 Deployment 数量配额可能挡住预检。检查通过后的删/建仍非原子。替换会打断后端：旧 pod 在新 pod 就绪之前就没了，所以在途请求被丢、模型从头重载。只在预期会有漂移时启用（比如镜像升级），并为停机做好打算。

## GPU 与 CPU 资源

GPU 在哪里都**不是**必需品：前端不需要，不带 `--gpu` 的模型就是一个普通 CPU pod、调度到任何节点（示例文章里的 whisper 与 TTS 模型就是这么跑的）。`--gpu key=count` 在 requests 与 limits 里都设这个资源——一个由调度器分派的独占设备。

| 硬件 | `--gpu` | `--node-selector` |
| --- | --- | --- |
| NVIDIA | `nvidia.com/gpu=1` | NVIDIA 节点标签，或每个节点都有 GPU 时省略 |
| AMD | `amd.com/gpu=1` | 比如 `feature.node.kubernetes.io/amd-gpu=true` |
| 仅 CPU | 省略 | 省略（RWO 存储要求时钉一个节点） |

其他厂商的设备插件注册自己的资源名——从 `kubectl describe node` 的 `Capacity` 下读真实的那个，别猜。

在经 Dynamic Resource Allocation（DRA）而不是设备插件暴露 GPU 的集群上，`Capacity` 下没有 GPU 资源，`--gpu` 会让 pod 永远 Pending。在 namespace 里创建一个 `ResourceClaim` 并用 `--resource-claim name=claim` 附上（可重复）：kubeswap 把它加进 pod 的 `resourceClaims` 与容器的 `resources.claims`，调度器把 pod 放到持有已分派设备的节点上。claim 必须在模型加载前存在（缺失的 claim 同样让 pod Pending；`kubeswap status` 显示原因），且每个引用它的 pod 共享那个设备。kubeswap 从不创建或删除 claim，所以它的 RBAC 不需要改。

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: single-gpu
  namespace: llama-swap
spec:
  devices:
    requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.nvidia.com
```

然后用 `--resource-claim gpu=single-gpu` 代替 `--gpu`。在 CPU 上，也去掉仅限 GPU 的引擎 flag（llama-server 的 `-ngl` 是空操作，sd-server 的 `--diffusion-fa` 需要 GPU；CPU 图像生成能跑但慢）。

## 引擎

任何带端口的引擎都行。验证过的例子：

| 引擎 | 二进制 | 健康 | API |
| --- | --- | --- | --- |
| llama.cpp | `llama-server --port 8080` | wrapper 应答的 `/health` | OpenAI chat/completions |
| stable-diffusion.cpp | `sd-server --listen-port 8080 --listen-ip 0.0.0.0` | wrapper 应答的 `/health`（探针：`--health-path /v1/models`） | `/v1/images/generations` |
| whisper.cpp | `whisper-server --host 0.0.0.0 --port 8080 --inference-path /v1/audio/transcriptions`（默认绑定是 127.0.0.1） | wrapper 应答的 `/health` | `/v1/audio/transcriptions` |
| audio.cpp | `audiocpp_server --config server.json` | 原生 `/health` | `/v1/audio/speech` |

对 audio.cpp，服务器读一份 JSON 配置（模型 id、family、GGUF 路径、声音预设）；配置里的模型 id 必须等于 llama-swap 模型 id，因为服务器拒绝未知的 `model` 请求字段。声音克隆需要一个参考 WAV 加它的转写文本（`reference_text`），声明为一个声音预设，且请求里的 `voice` 值必须点名这些预设之一。

## 生命周期语义

- `kubeswap serve` **收养**：如果模型的一个活着的 Deployment 已经存在（崩溃的前端留下的），它被复用——不重载模型。
- **两种干净关停行为，按模型选。**带 `cmdStop`（常规做法）时，一次干净的 llama-swap 关停或配置重载经 `kubeswap delete` 停掉每个已加载的模型——后端被卸载，什么都不留。不带 `cmdStop` 时，wrapper 只是退出并保留 Deployment，于是后端在一次干净的重启/重载中*存活*下来，被收养且不重载模型。同一条保留并收养的路径在两种情况下也覆盖非正常死亡（SIGKILL、节点丢失）。
- **崩溃的后端快速失败。**pod 的容器崩溃时（Terminated 或 CrashLoopBackOff），`serve` 冲刷 pod 日志尾部、删掉模型的 Deployment 与 Service，并以后端的退出码退出。llama-swap 于是在几秒内报告加载失败（"upstream command exited prematurely"），而不是等 `healthCheckTimeout` 过期；一个本来在跑的模型转入停止。崩溃输出在转发的 pod 日志里；修好根因，下一个请求重建后端。
- 前端启动时一个 `kubeswap gc` init container 清掉模型 id 已不在配置里的工作负载。
- slot 状态（`--slot-save-path`）可以放在 `emptyDir`（默认）或 `pvc:` 卷上；见第二阶段的 slot 路由工作。

## 用 Helm 部署

chart 端到端地部署前端。它发布在一个 OCI registry 上（每个 llama-swap 发行版一个版本——tag `vNNN` 发布 chart `NNN.0.0`、appVersion `NNN`；发布的 chart 不带 `image.tag`，从 app 版本推出默认镜像 `unified-vulkan-<appVersion>`，其带版本的 docker tag 由发布 workflow 铸成浮动 manifest 的别名）：

```bash
helm install llama-swap oci://ghcr.io/mostlygeek/charts/llama-swap \
  -n llama-swap --create-namespace \
  --version 256.0.0    # 发行版 v256 对应的 chart 版本；省略则最新
```

开发时改从一份 checkout 安装（chart 在 `cmd/kubeswap/chart/`，默认用浮动镜像 tag）：

```bash
helm install llama-swap ./cmd/kubeswap/chart \
  -n llama-swap --create-namespace
```

它渲染 ServiceAccount、RBAC Role/RoleBinding、由 `config.inline` 生成的 ConfigMap（模板化的，所以 `{{ .Release.Namespace }}` 在模型命令里可用；或用 `config.existing` 给一份现成的）、带一次性 `kubeswap gc` init container 的前端 Deployment，以及一个 Service。选项（完整 values 表在 chart README）：

- `ingress.enabled` / `gateway.enabled` — 暴露端点（Ingress v1 或 Gateway API；TLS 用标准的 ingress 级 `tls` 列表）。
- `service.type` — 默认 ClusterIP；`LoadBalancer`（配 `loadBalancerIP`/`loadBalancerSourceRanges`）或 `NodePort` 照样工作。
- `extraResources` — 一份原样渲染的完整 manifest 列表；预置的模型缓存 PVC 的惯常归宿。

默认 values 完全不需要 PVC：一个 llama-server 从 Hugging Face 拉进 per-pod emptyDir 的小模型。完整的多引擎 `config.inline` 在下面的示例文章里。

前端 pod 还带着一个覆盖渲染后 ConfigMap 的 `checksum/config` annotation：pod 本来就经 `-watch-config` 热重载，但一次失败的重载只记一条警告并继续用旧配置服务，所以这个 annotation 让配置漂移以一次 rollout 的形式显形。

### Matrix 路由器构建器

对一个模型机群，`config.matrix` 从 `config.models` 名单生成 llama-swap 的 `routing` 段，于是 matrix DSL 永远不用手写。它替换 `config.top` 下的一个 `routing:` 块（两个都定义会让渲染失败），并要求 `config.models`——配 `config.inline` 或 `config.existing` 时不可用。生成的路由器怎么运作见 groups-and-matrix 那篇；本节讲构建器生成什么。

池成员来自每个模型的 `gpu` 列表，所以给 pod 定尺寸的那套 flag 同时决定路由池：合并后 `gpu` 列表非空的模型（常规的 `defaults.gpu`）是一个 **GPU 模型**；`gpu: []` 把模型标为**仅 CPU**，它跑在任何节点、从不计入 GPU 预算。

```yaml
config:
  matrix:
    builder: gpu-budget        # gpu-budget | pools | manual
    budget: 1                  # 允许同时运行的 GPU 模型数
    evict_costs:               # 可选：模型 id -> 成本（默认 1）；
      krea2-turbo: 10           # 高成本让路由器先逐出别的模型
      ideogram4: 10
    exclusive: []              # 可选：预算之外独自运行的模型
```

**`gpu-budget`** 渲染"GPU 模型中任意 *N* 个可同时运行；CPU 模型不限"：

```yaml
routing:
  router:
    use: matrix
    settings:
      matrix:
        sets:
          gpu_pool: (lfm25-230m | krea2-turbo | ideogram4)
          cpu_pool: (distil-whisper-lgv3 & qwen3-tts-06b)
          all: +gpu_pool & +cpu_pool
```

每个 `+gpu_pool` 是一个槽位，所以 `budget: 1` 允许恰好一个 GPU 模型，外加所有 CPU 模型。预算是硬上限——一个 set 里绝不多于 *N* 个 GPU 模型，CPU 模型绝不为 GPU 模型腾地方而被逐出——且每个模型自动落进一个池（不在任何 set 里的模型只能独自运行）。

**`pools`** 把它推广到任意多个具名池，每池有自己的 per-pool `budget`（成员共存的池省略它）；于是每个模型条目都需要一个 `pool:` 键。它覆盖"1 个大 LLM、1 个 TTS、最多 2 个图像模型"这类按类别的铺开——每类别一个池。池*之间*的细粒度置换规则超出构建器的能力。

**`manual`** 是逃生口：它原样渲染 `vars`/`evict_costs`/`sets`，与你写在 `config.top.routing` 下的完全一样。

`exclusive:` 里的模型被排除在生成的池外、得到自己的单成员 set，于是它们逐出一切、也被一切逐出。生成的构建器用到的模型 id 必须匹配 matrix 标识符字符集（`[A-Za-z0-9._-]`）；别的会让渲染带着一条消息失败，而不是在运行时弄坏路由器。完整的 values 表（包括 `pools` 与 `manual` 的形状）在 chart README 里。

发布的 chart 不带 `image.tag`，从 app 版本推默认镜像（`unified-vulkan-<appVersion>`），而不是把版本写死进 tag 串。发布 workflow 把带版本的 docker tag `unified-<variant>-NNN` 铸成当前浮动 `unified-<variant>` tag 的 manifest 别名（digest 记入日志），让 chart 引用的名字存在；checkout 安装默认用浮动 tag。要用别的 variant 或手建的镜像，就覆盖 `image.repository`/`image.tag`。

## 手搓 RBAC

chart 渲染一个 ServiceAccount + Role + RoleBinding；下面是同一对的原文，给不用 chart 的部署。规则是 namespace 级且最小的——刻意不带任何 `update`/`patch`：kubeswap 只创建与删除（spec 漂移由 `--strict` 的删建处理），所以更紧的 role 不是代价。

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: llama-swap
  namespace: llama-swap
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: llama-swap
  namespace: llama-swap
rules:
  - apiGroups: ["apps"]
    resources: [deployments]
    verbs: [create, get, list, watch, delete]
  - apiGroups: [""]
    resources: [services]
    verbs: [create, get, list, watch, delete]
  - apiGroups: [""]
    resources: [persistentvolumeclaims]
    verbs: [get, create, delete]
  - apiGroups: [""]
    resources: [pods]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [pods/log]
    verbs: [get, list]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: llama-swap
  namespace: llama-swap
subjects:
  - kind: ServiceAccount
    name: llama-swap
    namespace: llama-swap
roleRef:
  kind: Role
  name: llama-swap
  apiGroup: rbac.authorization.k8s.io
```

把前端 Deployment 绑到这个 ServiceAccount（`serviceAccountName: llama-swap`），并让每个模型命令里的 `--namespace` 与它一致——role 是 namespace 级的，别的都会吃 403。

## 相关

- `examples/kubeswap-kubernetes` — 完整的多引擎配置（四个引擎家族全都可抄）
- `guides/operations/debugging-backends` — status → logs → kubectl 的失败链与症状表
- `guides/operations/storage-options-kubernetes` — 模型缓存的 RWX、RWO、emptyDir 之别与钉节点的 escape
- `guides/operations/building-unified-image` — 构建镜像、添加引擎、验证 kubeswap 在里面
- `cmd/kubeswap/chart/` — Helm chart（values 参考、ingress/gateway/LoadBalancer/extraResources 选项）
- `guides/model-runtime/writing-cmd` — `cmd`、`${PORT}`、`proxy`、`checkEndpoint`
- `guides/configuration/macros` — 从长命令列表里去掉重复
- `guides/model-runtime/ttl-and-unloading` — 空闲卸载与 `cmdStop`
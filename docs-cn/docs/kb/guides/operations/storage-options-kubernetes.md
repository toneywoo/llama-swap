---
title: 为 kubeswap namespace 里的模型权重选存储
summary: 为什么共享的模型缓存 PVC 想要 ReadWriteMany、哪些驱动提供它，以及没有它时 RWO / emptyDir 的 escapes。
category: guides
tags: [kubeswap, kubernetes, pvc, rwx, storage, longhorn, ceph, efs, azure-files, model-cache, node-selector]
updated: 2026-09-12
---

> 译自 [docs/kb/guides/operations/storage-options-kubernetes.md](../../../../../docs/kb/guides/operations/storage-options-kubernetes.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 为 kubeswap namespace 里的模型权重选存储

模型按需加载，被 TTL 或换入逐出：一个模型的 pod 今天被删、在*下一次*请求时重建，可能落在一个**不同的节点**上。因此共享的模型缓存 PVC 必须能在后端可能落到的每个节点上挂载——实际上就是意味着 `ReadWriteMany`。用 `ReadWriteOnce` 的 claim，一个被逐出的模型可能重排到一个 mount 不了这个卷的节点上，pod 卡在 `ContainerCreating` 带着卷错误，而路由器在等 `healthCheckTimeout` 过期。

## 提供 RWX 的驱动

| 驱动 | 备注 |
| --- | --- |
| Longhorn | 示例里的默认；经它的 NFS/replica 模式提供 RWX，对 homelab 友好 |
| CephFS（Rook） | RWX；集群已经跑 Rook 时的自然选择 |
| Azure Files | RWX；AKS 上的托管选项 |
| AWS EFS | RWX；EKS 上的托管选项 |
| NFS 服务器 | 经 NFS CSI 驱动或静态 PV 提供 RWX，或用 `--volume nfs:` 直接挂载（不用 PV 或 PVC） |

云块存储（EBS、PD、managed disks）只有 `ReadWriteOnce`——共享缓存别伸手去拿它。

GPU 在这套布置里哪里都不是必需的：前端不需要 GPU，不带 `--gpu` 的模型得到一个普通 CPU pod，调度到任何节点（示例文章里的 whisper 与 TTS 模型就是这么跑的）。存储规则对纯 CPU 机群同样成立——一个被逐出、之后重载的模型可能落到任何节点，所以跨多个 CPU 节点共享的缓存和 GPU 的一样想要 RWX。单节点的 CPU 布置可以用 RWO 或本地卷，配上下面的 pin。

## RWO 的 escape：把 pod 钉到一个节点

如果集群只有一个 GPU 节点（homelab 的常见形状），RWO 块存储完全够用，**前提是每个后端都落在那里**——把它们钉住：

```yaml
cmd: >-
  kubeswap serve
  --listen 127.0.0.1:${PORT}
  --model lfm25-230m
  --namespace llama-swap
  --image ghcr.io/mostlygeek/llama-swap:unified-vulkan
  --gpu amd.com/gpu=1
  --node-selector kubernetes.io/hostname=gpu-node      # 每个后端，同一个节点
  --volume pvc:llama-swap-models:/models:ro
  -- --model /models/model.gguf --port 8080
```

pin 到位之后，`ReadWriteOnce` 的 PVC（EBS、PD、Longhorn RWO）在 pod 跑到的任何地方都可挂载。去掉 pin，你就又回到需要 RWX 了。

## 零存储的 escape：emptyDir + 拉取

小模型可以完全跳过 PVC：每个 pod 在首次加载时把权重下载进一个 `emptyDir`（chart 的默认 demo 用 `-hf repo:file` 就是这么干的），每次重载都付一遍下载的钱。对 135MB 的 demo 模型没事，对 16GB 的图像模型就是折磨。

```
--volume emptydir:model-cache:/models
-- --model /models/SmolLM2-135M-Instruct-Q4_0.gguf
   -hf QuantFactory/SmolLM2-135M-Instruct-GGUF:Q4_0
```

## kubeswap 怎么对待 PVC

- **缺失的** PVC 由 `kubeswap serve` 创建，带 `--pvc-size`（默认 1Gi）、`--pvc-class`（集群默认）与 `--pvc-access-mode`（`rwo` 或 `rwx`）——预计缓存在节点之间移动时就传 `--pvc-access-mode rwx`。
- **已存在的** PVC 被原样收养、绝不重新打标签；把它声明在 chart 的 `extraResources` 下，好让 helm 跟踪它。对访问模式服务不了读写挂载（比如只读 claim）的 claim 做读写挂载（`--volume pvc:name:/path`），`kubeswap serve` 会带着点名该 claim 与修法的错误失败，而不是让 pod 卡住。
- `:ro` 挂载与任何访问模式都兼容——把共享缓存挂成只读，scratch/slot 状态放在 `emptyDir` 上。

```yaml
# chart values 里的 extraResources——缓存 PVC 的惯常归宿
extraResources:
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
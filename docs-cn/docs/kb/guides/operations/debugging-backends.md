---
title: 模型加载失败时调试 kubeswap 后端
summary: 从 kubeswap status 的原因到后端 pod 日志的失败链，以及每种症状（Pending、CrashLoopBackOff、始终不 Ready）通常意味着什么。
category: guides
tags: [kubeswap, kubernetes, debugging, logs, pod, gpu, pending, crashloopbackoff, ready, troubleshooting]
config_keys: [models.*.cmd, models.*.cmdStop, healthCheckTimeout, unloadTimeout]
updated: 2026-11-04
---

> 译自 [docs/kb/guides/operations/debugging-backends.md](../../../../../docs/kb/guides/operations/debugging-backends.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 模型加载失败时调试 kubeswap 后端

本指南只适用于经 kubeswap 跑在 Kubernetes 上的模型。对 llama-swap 自己用 `cmd` 启动的模型，它的输出在 `curl http://localhost:8080/logs` 或 Logs 页上；见 `guides/model-runtime/troubleshooting-model-wont-load`。

wrapper 的工作是让后端 pod 变 Ready；它没做到时，诊断沿一条链往下走，每一步都缩小嫌疑：

```
kubeswap status      →  哪个模型，以及为什么（REASON 列）
kubeswap logs        →  引擎自己的输出（加载错误就在这里）
kubectl describe pod →  调度器的裁决、事件、卷错误
kubectl logs         →  与 kubeswap logs 相同，适用于你不想问 wrapper
                        （或者你已经在 kubectl 里）的时候
```

```bash
kubeswap status --namespace llama-swap
kubeswap logs --model lfm25-230m --namespace llama-swap --tail 200
```

`kubeswap logs` 按 deployment 标签找模型的 pod，所以 ID 规整后变成同一个字符串的模型不会搞混。前端自己的日志带着 wrapper 的日志转发（前缀 `[pod/<name>]`），是同一份后端输出的第三个视图；如果 RBAC 拒绝了日志流，转发会在那里带一条警告被关掉一次。

## 症状

| 症状（status REASON / pod 状态） | 常见原因 | 修法 |
| --- | --- | --- |
| `unscheduled: 0/N nodes are available: N Insufficient amd.com/gpu` | 要了 GPU 但没有空闲的，或资源名对这个集群不对 | 腾出一块 GPU，或把 `--gpu <resource>=1` 改成 `kubectl describe node` 在 `Capacity` 下显示的名字 |
| 带 taint 消息的 `unscheduled` | 节点有 pod 不容忍的 taint | 加 `--toleration key:Equal::NoSchedule`（格式 `key:operator:value:effect`） |
| `Pending`，卡在 `ContainerCreating` | 节点 mount 不了的卷（RWO PVC 落错了节点、claim 缺失） | 对照 pod 能落到的地方检查存储模式（见存储那篇）；kubeswap 也会在 `serve` 时拒绝对只读 PVC 做读写挂载 |
| `CrashLoopBackOff` | 引擎在加载时死了 | `kubeswap logs`——模型路径错、OOM、缺 Vulkan/CUDA 库、flag 错 |
| `starting`，过了启动窗口（默认 10m）后变成 `running Xm, still not ready (probe failing?)` | 服务器绑在 127.0.0.1（缺 `--host 0.0.0.0` / `--listen-ip 0.0.0.0`——引擎日志会写 `listening on http://127.0.0.1:…`）、`--health-path` 错、或加载拖过了启动窗口 | 窗口内的 `starting` 是正常的慢加载；这条消息一出现窗口就过了——查后端日志的 listening 行、绑到 0.0.0.0、修健康路径，或调高 `--startup-timeout`（`healthCheckTimeout` 保持至少那么长） |
| `ImagePullBackOff` | 标签错、私有 registry、没有 pull secret | `kubectl describe pod` 显示 pull 错误 |
| Ready 但请求挂起 | 一块卡住的 GPU：引擎应答 `/health` 但推理停滞 | 集群里没有任何东西能重置它；杀掉 pod（`kubeswap delete` 然后重新请求） |

两个容易绊倒人的语义：

- **失败的模型按设计会一直重启。**启动探针不断重启 pod 直到引擎应答，所以一次暂时的存储或镜像抖动能自行恢复——但坏的模型路径会永远重启。读日志，别干等。
- **Adoption 保留旧 spec。**`kubeswap serve` 会收养已存在的 deployment，除非设了 `--strict`。要把配置修复应用到一个已经加载（或已经失败）的模型上，先 `kubeswap delete --model <id>`（或者带 `--strict` 跑 serve），再让它用新命令行重载。

## 嫌疑指向前端时

前端的 readiness/liveness 探针打的是 llama-swap 自己的 `/health`，只要进程活着它就无条件应答——慢的模型加载永远不会让前端 crash-loop。如果前端 pod 自己重启，看它的日志（配置解析、对 namespace 的 RBAC 403、配置重载循环），而不是去看后端。
---
title: 容器安全
summary: 在 root 与非 root 的 llama-swap 容器镜像之间选择，只保留部署所需的宿主访问。
category: guides
tags: [containers, docker, podman, security, non-root]
config_keys: []
updated: 2026-08-29
---

> 译自 [docs/kb/guides/operations/container-security.md](../../../../../docs/kb/guides/operations/container-security.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 容器安全

默认容器镜像在容器内以 `root` 运行。这让卷挂载与 `/dev/dri` 这类硬件设备用起来方便，但也加大了容器逃逸或提权漏洞的影响。

部署不需要 root 时，用带 `non-root` 标签的镜像。例如 `llama-swap:cpu-non-root` 以非特权的 `app` 用户运行。检查挂载的文件与需要的设备节点对该用户可读；你可能需要调整宿主上的归属，或把需要的宿主组加进容器。

root 容器躲不开时，Docker 的 [user namespace 重映射](https://docs.docker.com/engine/security/userns-remap/)可以把容器用户映射到一个非特权的宿主用户。Podman 通过 [user namespaces](https://docs.podman.io/en/latest/markdown/podman-run.1.html#set-uid-gid-mapping-in-a-new-user-namespace)支持等价的按容器 UID/GID 映射。

把模型文件与周边工具也当作安全边界的一部分。LLM 生态出过[不安全的模型序列化问题](https://huggingface.co/docs/hub/security-pickle)；非 root 镜像能减小未知漏洞的影响，但替代不了对镜像、挂载与权限的仔细审查。
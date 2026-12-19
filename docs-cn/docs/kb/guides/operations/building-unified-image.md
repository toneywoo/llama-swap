---
title: 构建统一的 llama-swap 镜像
summary: 统一镜像如何由各项目的 Dockerfile 拼装而成，如何构建它并钉住源码版本（LS_VERSION）、添加一个引擎，以及验证 kubeswap 在里面。
category: guides
tags: [kubeswap, unified-image, docker, build, llama-server, sd-server, whisper, audiocpp, ls-version, custom-engine]
updated: 2026-12-18
---

> 译自 [docs/kb/guides/operations/building-unified-image.md](../../../../../docs/kb/guides/operations/building-unified-image.md)｜基线 commit `79e06dc`（2026-12-19 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 构建统一的 llama-swap 镜像

统一镜像是示例里每个 kubeswap 模型都指向的那一个镜像：每种引擎一个后端服务器，加上 llama-swap 前端与 `kubeswap` 本身，全在 `/usr/local/bin` 里。构建你自己的那份，就是添加引擎或匹配你的硬件花色的途径。

## 三种花色

在 `docker/unified/` 下：

```bash
./build-image.sh --vulkan    # AMD 与其他 Vulkan 硬件（amd64）
./build-image.sh --cuda      # NVIDIA Pascal-Ada，CUDA 12（amd64）
./build-image.sh --cuda13    # NVIDIA Turing-Blackwell，CUDA 13（amd64、arm64）
```

选你的 GPU 需要的花色；纯 CPU 的机群哪个都能跑（Vulkan 最精简）。完整的构建机制（缓存、CI 阶段、多架构 manifest）在 `docker/unified/README.md`。

`ik-llama-server` 目前在统一镜像里是禁用状态（issue #1514），所以它的二进制不包含在内。ik-llama 的 Dockerfile、安装器与构建配方保留在 `docker/unified/`；要重新启用，就从 `build-image.sh` 的 `DISABLED_PROJECTS` 里去掉 `ik-llama`，并把它恢复到 CI 的项目列表里。

## Go 版本：LS_VERSION

镜像带着三个 Go 二进制——llama-swap、vllm-wrapper 与 kubeswap——全部构建自**同一个** llama-swap 版本。把 `LS_VERSION` 设成你要的版本；它解析到一个 commit，并作为构建参数传给全部三个构建：

```bash
LS_VERSION=<commit-or-tag> ./build-image.sh --vulkan
```

不设它时，构建对 llama-swap 用 `latest`，对 kubeswap 用 `runtime.Dockerfile` 里钉住的版本（钉住是因为还没有发行版带 `cmd/kubeswap`——见文件里的注释）。安装脚本拒绝没有 `cmd/kubeswap` 的版本，所以不匹配会让构建失败，而不是悄悄产出一个没有 wrapper 的镜像。

## 布局：每块一个 Dockerfile

| 文件 | 产出 |
| --- | --- |
| `base-<backend>.Dockerfile` | 构建器基底（编译器、CUDA/Vulkan SDK） |
| `<project>.Dockerfile` + `install-<project>.sh` | 一个上游项目，作为 `/install` 的 `scratch` 镜像 |
| `runtime.Dockerfile` | 最终镜像，把那些 `/install` 树拷进 `/usr/local/bin` |

`runtime.Dockerfile` 是拼装点：每个项目得到一个 `FROM ${PROJECT_IMAGE}` 阶段，runtime 段把二进制 `COPY` 出来。被禁用的项目走空的 `/install` 兜底并被跳过。kubeswap 阶段从 `golang` 容器里用 `LS_VERSION` 的源码构建，落在 `/usr/local/bin/kubeswap`。

### 添加一个引擎

1. 写 `<project>.Dockerfile`（把上游编译进一个带 `/install/bin/<server>` 的 `scratch` 镜像）。
2. 写 `install-<project>.sh`（clone/钉版本/构建——这两个文件就是该项目的全部构建输入；想看最小的例子就看 `whisper`）。
3. 在 `runtime.Dockerfile` 里：加 `FROM ${PROJECT_IMAGE} AS project-src` 阶段与 `COPY --from=project-src /install/bin/<server> /usr/local/bin/` 行。
4. 在 `build-image.sh` 里注册这个阶段（用 CI 的话也注册进 CI workflow）。

在模型的 `cmd` 里，新二进制随后用 `--command <server>` 选中——kubeswap 的其他概念都不变。

## 验证镜像

镜像的 entrypoint 运行 llama-swap（前端），所以要覆盖它来测试工具：

```bash
docker run --rm --entrypoint kubeswap <image> version
docker run --rm --entrypoint llama-server <image> --version
docker run --rm --entrypoint sd-server <image> --version
docker run --rm --entrypoint whisper-server <image> --version
```

`kubeswap version` 打印出你的 `LS_VERSION`（带着经 ldflags 传入的构建时间），就确认了 wrapper 在你要求的那个版本上位于 `/usr/local/bin`——chart 与各模型 `cmd` 期望的路径。
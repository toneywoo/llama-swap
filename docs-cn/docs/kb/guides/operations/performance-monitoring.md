---
title: 性能监控与 GPU 统计
summary: 选择哪些 monitor 收集 CPU、RAM 与 GPU 统计，为混合 GPU 组合工具，并停止对空闲 GPU 的轮询。
category: guides
tags: [performance, gpu, nvidia-smi, rocm-smi, lact, mactop, xpu-smi, sysfs, intel, metrics, prometheus, power, testdata-smi]
config_keys: [performance, performance.disabled, performance.every, performance.disableIdlePause, performance.monitors]
updated: 2026-11-29
---

> 译自 [docs/kb/guides/operations/performance-monitoring.md](../../../../../docs/kb/guides/operations/performance-monitoring.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 性能监控与 GPU 统计

llama-swap 为 Performance 页与 Prometheus `/metrics` 端点收集 CPU、RAM 与 GPU 统计。每个来源是一个 **monitor**。没有 `monitors` 列表时，llama-swap 替你挑，所以大多数布置不需要配置。

GPU monitor 报告功率上限时，Performance 页把功率读数与当时采样的上限一起显示，比如 `4 / 300W`。monitor 只报告读数时，页面只显示瓦数、不带上限。

## 自动检测

`performance.monitors` 为空（默认）时，llama-swap 运行 `sysmon`（CPU、RAM、swap、负载、网络）加上它找到的每个 GPU monitor，按偏好顺序：

| OS | monitors，偏好在先 |
| --- | --- |
| Linux | sysmon, xpu-smi, sysfs, nvidia-smi, rocm-smi, lactd |
| Windows | sysmon, nvidia-smi, d3dkmt |
| macOS | sysmon, mactop, ioreg |

`sysfs` 直接从 Linux 内核读 GPU 统计（hwmon、amdgpu 计数器、Intel xe/i915 的 DRM fdinfo），所以 AMD GPU 不需要额外工具。它看不见专有驱动上的 NVIDIA GPU；随那个驱动来的 `nvidia-smi` 覆盖它们。GPU 名字来自 libdrm 的 `amdgpu.ids`（随 Mesa 安装）或 `pci.ids`（hwdata）。

在 Strix Halo 这类 AMD APU 上，sysfs 把 GPU 内存报告为 boot carveout 加 GPU 可用的系统 RAM（GTT）：模型实际能装进去的内存，而不只是 512 MB 的 carveout。GTT 上限由内核选项 `amdgpu.gttsize` 或 `ttm.pages_limit` 设定。`rocm-smi` 与 `lactd` 只报告 carveout。

在 Windows 上，`d3dkmt` 经显示驱动读所有厂商的 GPU，而 `nvidia-smi`（随 NVIDIA 驱动安装）接管 NVIDIA 卡。对独显 d3dkmt 报告它的 VRAM。对核显，比如 Ryzen 笔记本里的 Radeon，它报告 carveout 加 Windows 让 GPU 共享的系统 RAM，像上面的 APU 情形：任务管理器的专用加共享 GPU 内存。它跳过 Microsoft Basic Render Driver 与虚拟显示适配器，它们会把别的 GPU 的数字报成自己的。d3dkmt 不报告功率：Windows 给的是对一个它不报告的最大值的百分比。

每个值来自第一个报告它的 monitor；后面的 monitor 只添加前面没报告的值。头三次读数之后，llama-swap 停掉每个没添加任何东西的 monitor：

```
performance: auto detected monitors: sysmon, sysfs, rocm-smi, lactd
performance: pruned rocm-smi: everything it reports comes from sysfs
performance: pruned lactd: everything it reports comes from sysfs
performance: running monitors: sysmon, sysfs
```

llama-swap 在被报告的 GPU 变化时（比如插上了外置 GPU，或某个 monitor 开始失败）以及每 10 分钟再检查一次。你自己列出的 monitor 永远运行。

## 选择 monitors

列出 monitors 来精确挑选运行什么。每个条目有 `use` 与可选的 `settings`：

```yaml
performance:
  every: 5s
  monitors:
    - use: sysmon
    - use: rocm-smi
      settings:
        path: /opt/rocm/bin/rocm-smi
    - use: nvidia-smi
      settings:
        every: 15s
```

每个 monitor 都接受 `every` 与 `disableIdlePause`，它们覆盖全局值。额外设置：`nvidia-smi`、`rocm-smi`、`xpu-smi` 与 `mactop` 的 `path`；`lactd` 的 `socket`。未知的 monitor 或设置会让配置无法加载。

## Intel GPU

- `xpu-smi` 报告一切，但温度需要 root。
- `sysfs` 不需要工具或 root。它只在有进程持有 GPU 时读传感器，且只统计 llama-swap 那个用户的进程的 VRAM，所以其他用户共享 GPU 时它会读低。

两者都按 PCI 地址识别 GPU，所以能一起跑。自动检测在装了 xpu-smi 时偏好它，因为它报告整个设备，同时保留 sysfs 来读 xpu-smi 没有 root 读不了的温度。在你自己的列表里，把 `sysfs` 放前、`xpu-smi` 放后，让 xpu-smi 的值获胜。xpu-smi 从 `xpu-smi discovery -j` 拿 PCI 地址。那步失败时，它的 GPU 按 UUID 识别，与其他 monitor 分开展示。

## 混合 GPU 与合并

列出的所有 monitor 一起运行。GPU 按 PCI 地址匹配，所以两个工具看到的同一张卡只出现一次，AMD 卡与 NVIDIA 卡即使两个工具都把各自的叫 GPU 0 也绝不合并。你的列表里两个 monitor 对同一个 GPU 报告同一个值时，**列在后面的获胜**；只有其中一个报告的值被保留。把你偏好的来源放最后。（自动检测正相反：它的列表偏好在前。）

在 Apple Silicon 上，`mactop` 给温度、功率与风扇但没有 GPU 内存；`ioreg` 给内存。自动检测两个都跑。

## 空闲 GPU 与功率

轮询一块 GPU 可能阻止它进入低功耗状态（有些笔记本与 ROCm 主机上约 7–15 W），所以默认在没有模型正在启动、就绪或停止时 GPU monitor 暂停。什么都没加载时，GPU 的值从 `/metrics` 里消失，Performance 页把这些 GPU 的最后读数调暗，而不是当作当前值显示。

设 `disableIdlePause: true` 让 GPU 在空闲时继续被轮询，比如为了盯温度，代价是它们的空闲功率。可以全局设，也可以在单个 monitor 的 settings 里设：

```yaml
performance:
  monitors:
    - use: sysmon
    - use: nvidia-smi
      settings:
        disableIdlePause: true
```

`sysmon` 默认从不暂停，且无视全局的 `disableIdlePause`：它只从 `/proc` 读内核计数器，那永远不会唤醒 GPU，所以 CPU、RAM 与网络统计在空闲时保持。想在 sysmon 自己的 settings 里设 `disableIdlePause: false` 也能让它暂停。

要关掉 GPU 统计但保留系统统计，只列 `sysmon`：

```yaml
performance:
  monitors:
    - use: sysmon
```

`disabled: true` 关掉一切、隐藏 Performance 页，并让 `/metrics` 返回 503。

## 没有 GPU 时测试

`testdata-smi` 模拟在跑推理的 GPU，用于在没有 GPU 的机器上试 Performance 页或 `/metrics` 抓取器。它永远不会被自动检测。它在启动时填满过去一小时的历史，所以图表立刻就是满的。

```yaml
performance:
  monitors:
    - use: sysmon
    - use: testdata-smi
      settings:
        gpus: 4                # 1 到 16
        name: "NVIDIA GeForce RTX 3090"
        vramGiB: 24
        scenario: mixed        # idle、single、split 或 mixed
        omit: [gpu.power.limit] # 测试只报告功率读数的 GPU
```

`single` 在 GPU 0 上加载一个模型，`split` 把一个模型分到所有 GPU，`mixed` 每个 GPU 一个不同的模型。模型每隔几分钟加载卸载一次，请求一阵一阵地来。它的 GPU 用域 `00ff` 里的 PCI 地址，所以绝不与真的合并。

## 会出的错

- **一块 GPU 显示 0 或缺一张图表。**工具没有报告那个值（比如 GB10 上 nvidia-smi 的 `N/A`，或 Windows 上 d3dkmt 的功率）。缺失的值被留空，不会当 0 发送。加一个报告它的 monitor，比如 `lactd`。
- **`every` 低于 5s**通不过配置校验，全局值与 monitor 自己的 `every` 都是。
- **列出的 monitor 的工具缺失。**它记一条警告并继续重试；其他 monitor 照常工作。跑 `go run ./cmd/monitor-test -use <name>` 看一个 monitor 读到什么。
- **一个自动检测出来的 monitor 被修剪了但你想要它的值。**自动列表里更靠前的 monitor 报告了相同的值。想偏好被修剪的那个，就自己列出 monitors 并把它放最后。
- **在容器里**，厂商工具必须在镜像里、设备必须透进去，否则 monitor 什么都报不出。
- **一块 GPU 的名字形如 `AMD amdgpu 0x7551`。**sysfs 既没找到 `/usr/share/libdrm/amdgpu.ids` 也没找到 `pci.ids`，这在精简容器镜像里常见。安装 `libdrm-common`（Debian/Ubuntu）或 `libdrm`（Fedora、Arch）。
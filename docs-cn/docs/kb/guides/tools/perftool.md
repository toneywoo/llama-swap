---
title: 用 perftool 调试 GPU 与系统统计
summary: perftool 单独运行 llama-swap 的 performance monitors 并打印合并后的统计，用来看一台机器的 GPU 工具报告什么，或测试一份性能配置。
category: guides
tags: [perftool, performance, gpu, monitors, debugging, tools]
config_keys: [performance, performance.every, performance.monitors]
updated: 2026-11-28
---

> 译自 [docs/kb/guides/tools/perftool.md](../../../../../docs/kb/guides/tools/perftool.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 perftool 调试 GPU 与系统统计

`perftool` 是 llama-swap 仓库里的一个小程序。它运行与 llama-swap 相同的 performance monitors，合并方式与配置也相同，但不启动服务器或任何模型。当 Performance 页或 `/metrics` 显示缺失或错误的 GPU 值时用它。

```sh
go build -o build/perftool ./cmd/perftool
```

## 用法

```sh
./build/perftool                      # 自动检测的 monitors，每 5s
./build/perftool -every 10s           # 另一个间隔（最小 5s）
./build/perftool -config config.yaml  # 配置的 performance 段
./build/perftool -count 3             # 打印 3 个快照后退出
```

它先打印将要运行的 monitors，然后每个间隔打印一份合并读数的快照，直到 Ctrl-C，或直到打印够 `-count` 个快照。每个值显示报告它的 monitor：

```
monitors (auto detected, unneeded ones are pruned after a few readings):
  sysmon       every 5s
  sysfs        every 5s
  rocm-smi     every 5s
  lactd        every 5s

=== 00:00:49
  running: sysmon, sysfs; pruned: rocm-smi, lactd
  [pci:0000:05:00.0] AMD Radeon AI PRO R9700
    gpu.temp       22.0°C       sysfs
    gpu.power      1.0 W        sysfs
```

统计进 stdout，调试日志进 stderr，所以 `./build/perftool 2>/dev/null` 只显示统计。

## 会出的错

- **`-config` 不能与 `-every` 同用**：用 `-config` 时，改在文件里设 `performance.every`。
- **某个 monitor 列出了但什么都不报**：它的工具缺失或失败。原因在 stderr 日志里，比如 `executable file not found`。
- **同一块 GPU 出现两次**：两个 monitor 给了它不同的 ID。GPU 正常显示为 `pci:<address>`；像 `uuid:...` 或 `xpu-smi:0` 这样的 ID 意味着那个 monitor 找不到 PCI 地址。
- **一个自动检测的 monitor 显示为被修剪**：它报告的每个值也来自列表里更靠前的 monitor，所以 llama-swap 也把它停掉。想用带 `monitors` 列表的 `-config` 让它照样跑。
- **空闲时会暂停的 monitors** 照样运行，因为 perftool 没有模型。

monitors 及其设置见[性能监控](../operations/performance-monitoring.md)。
---
title: 用 vllm-wrapper 在 systemd 下运行 vLLM
summary: 经 vllm-wrapper 把 vLLM 启动为一个瞬态 systemd 用户服务，让它在 llama-swap 停模型之后存活，并把它的 journal 转发进 llama-swap 的日志。
category: guides
tags: [vllm-wrapper, vllm, systemd, systemd-run, journal, linux, tools]
config_keys: [models.*.cmd, models.*.cmdStop]
updated: 2026-10-23
---

> 译自 [docs/kb/guides/tools/vllm-wrapper-systemd.md](../../../../../docs/kb/guides/tools/vllm-wrapper-systemd.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 vllm-wrapper 在 systemd 下运行 vLLM

用 `vllm-wrapper serve` 时，vLLM 通常是 wrapper 的子进程，在 llama-swap 控制的进程组里。用 `systemd-run --user` 启动它则把它放到 systemd 之下，于是 llama-swap 重启或强停模型时它还活着。基础用法见 `guides/tools/vllm-wrapper`。

这里假设 llama-swap 以名为 `llama` 的系统服务用户运行。

## 让服务用户能运行 systemd 单元

启用 user manager，并把它的 D-Bus 会话暴露给 `llama.service`：

```bash
sudo loginctl enable-linger llama
uid=$(id -u llama)
sudo systemctl start "user@${uid}.service"

sudo mkdir -p /etc/systemd/system/llama.service.d
sudo tee /etc/systemd/system/llama.service.d/user-bus.conf >/dev/null <<EOF
[Unit]
Wants=user@${uid}.service
After=user@${uid}.service

[Service]
Environment=XDG_RUNTIME_DIR=/run/user/${uid}
Environment=DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/${uid}/bus
EOF

sudo systemctl daemon-reload
sudo systemctl restart llama.service
```

## 配置

```yaml
models:
  qwen:
    cmd: |
      vllm-wrapper serve
      --vllm-url http://127.0.0.1:18000
      --listen :${PORT}
      --wait-timeout 5m
      --journal-unit vllm-qwen.service
      --
      systemd-run
      --user
      --unit=vllm-qwen
      --collect
      --property=Restart=no
      --property=StandardOutput=journal
      --property=StandardError=journal
      --setenv=HF_HOME
      --
      vllm serve /models/qwen
      --port 18000
      --enable-sleep-mode
    cmdStop: vllm-wrapper sleep --vllm-url http://127.0.0.1:18000 --stop-pid ${PID}
    proxy: http://127.0.0.1:${PORT}
```

`--journal-unit` 把该单元的新 journal 行拷进 wrapper 的输出，于是 vLLM 的日志出现在 llama-swap 的日志流里。

## 会出的错

- **vLLM 里缺环境变量。**单元不继承环境。用 `--setenv=NAME` 逐个传。
- **`Failed to connect to bus`。**上面那个 `llama.service` drop-in 缺失，或加它之后没重启 `llama.service`。
- **单元名已存在。**每个模型用不同的 `--unit`。
- **llama-swap 里没有 vLLM 日志。**`--journal-unit` 必须是带 `.service` 的单元名，且单元必须把输出送进 journal（`StandardOutput=journal`）。

## 查看这个服务

```bash
uid=$(id -u llama)
sudo -u llama env XDG_RUNTIME_DIR="/run/user/${uid}" \
  DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/${uid}/bus" \
  systemctl --user status vllm-qwen.service
```

把 `systemctl --user status vllm-qwen.service` 换成 `journalctl --user -u vllm-qwen.service -f -o cat` 即可跟随日志。
---
title: 用 wol-proxy 唤醒挂起的 llama-swap 服务器
summary: wol-proxy 坐在 llama-swap 前面，请求到达而服务器在睡觉时发一个 Wake-on-LAN 包，并把请求 hold 到服务器回来。
category: guides
tags: [wol-proxy, wake-on-lan, wol, suspend, power, energy, broadcast, tools]
updated: 2026-12-18
---

> 译自 [docs/kb/guides/tools/wol-proxy.md](../../../../../docs/kb/guides/tools/wol-proxy.md)｜基线 commit `c19d635`（2026-12-18 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 wol-proxy 唤醒挂起的 llama-swap 服务器

GPU 机器空闲时也能抽掉几百瓦。`wol-proxy` 让你把 llama-swap 机器挂起还照样用它：客户端跟 wol-proxy 说话，它跑在同一局域网一台常开的机器上。请求到达而 llama-swap 够不着时，wol-proxy 发一个 Wake-on-LAN 包，把请求 hold 到 llama-swap 起来，然后转发它。

从仓库根构建它：

```bash
go build -o wol-proxy ./cmd/wol-proxy
```

## 运行它

```bash
./wol-proxy -mac BA:DC:0F:FE:E0:00 -upstream http://192.168.1.13:8080
```

| flag | 默认 | 含义 |
| --- | --- | --- |
| `-mac` | 必填 | llama-swap 机器的 MAC 地址 |
| `-upstream` | 必填 | llama-swap 的 URL |
| `-listen` | `:8080` | wol-proxy 监听的地方 |
| `-timeout` | `60` | 请求等服务器多少秒后以 `408` 失败 |
| `-api-key` | 无 | llama-swap `apiKeys` 的 key；也从 `LLAMA_SWAP_API_KEY` 读 |
| `-broadcast` | `255.255.255.255` | Wake-on-LAN 包发往的 IPv4 地址 |
| `-require-confirm` | 关 | 唤醒前先问（见下） |
| `-log` | `info` | `debug`、`info`、`warn` 或 `error` |

## 它怎么知道服务器起来了

wol-proxy 对 llama-swap 的 `/api/events` 保持一条 server-sent-events 连接。连着就是就绪；任何失败或断连就是未就绪。它还每 10 秒检查一次 `/wol-health`，所以一台没关连接就挂起的机器也能被发现。wol-proxy 上的 `GET /status` 显示当前状态。

## 浏览器与确认

对 `/` 与 `/ui/` 的请求得到一个带进度条的加载页，而不是被 hold 住。用 `-require-confirm` 时，没有任何东西自动唤醒服务器：浏览器看到一个 "Start server" 按钮，API 调用立刻以 `503 Service Unavailable` 失败。如果后台客户端（健康监视器、编辑器插件）会不停唤醒机器，就用它。

## 会出的错

- **服务器永远醒不过来。**Wake-on-LAN 必须在 BIOS 与网卡上启用。这个包是 UDP 广播，所以 wol-proxy 必须在同一网段；它穿不过路由器。
- **服务器永远醒不过来，wol-proxy 跑在路由器上。**多网口的主机上，`255.255.255.255` 跟随默认路由，通常从 WAN 口出去。传 LAN 的定向广播地址，比如 `-broadcast 192.168.1.255`，让包从面向服务器的那个接口出去。
- **永远"未就绪"、请求超时（`408`）。**如果 llama-swap 设了 `apiKeys`，就传 `-api-key`。没有它 wol-proxy 读不了 `/api/events`。
- **请求在 `-timeout` 后失败。**机器恢复加 llama-swap 启动花的时间超过了超时。调高 `-timeout`，并确认 llama-swap 开机自启。
- **客户端在第一个请求上仍看到错误。**自带短超时的客户端在服务器醒来之前就放弃了。调高客户端超时，或用 `-require-confirm` 先从浏览器唤醒服务器。
---
title: 用 Tailcat 连接 llama-swap
summary: 经 Tailcat 私下暴露推理，并用 Tailcat 连接令牌路由对等节点。
category: guides
tags: [tailcat, peers, remote, networking, security]
config_keys: [grants, tailcat, tailcat.allow, tailcat.models, tailcat.admin, tailcat.debug, peers, peers.*.proxy, peers.*.tailcatKey, peers.*.timeouts]
updated: 2026-12-18
---

> 译自 [docs/kb/guides/operations/tailcat.md](../../../../../docs/kb/guides/operations/tailcat.md)｜基线 commit `8b453f3`（2026-12-21 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 Tailcat 连接 llama-swap

Tailcat 提供端到端加密的连接，不需要 Tailscale 账户或控制平面。Tailcat 连接令牌区分大小写，作用像一个 capability：拿到它的任何人都能尝试连到服务器。像保管 API 凭据一样保管和分享它。

## 创建稳定的密钥

安装 `tailcat` CLI，然后用固定的中继区域创建一个持久的服务器身份。固定区域让它的连接令牌在重启之间保持稳定：

```bash
tailcat genkey --key=/path/to/server.private.json --fixed-region
```

要取回一个已有客户端身份的公钥，在 `printpub` 之前用根 `--key` 选项：

```bash
tailcat --key=/path/to/client.private.json printpub
```

这会打印完整的 `nodekey:...` 公钥。把那个值原样放进服务器的 `tailcat.allow` 列表。

只有在有意创建或轮换客户端私钥时，才用 `tailcat genkey --client --key=/path/to/client.private.json`。轮换之后，先更新 `tailcat.allow` 与每个受影响对等节点的 `tailcatKey` 值，再使用新身份。

```yaml
tailcat:
  allow:
    - nodekey:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
  models:
    - chat
    - coding-model # 一个 selectors 条目
    - gpu-box/embeddings
  admin: false
  debug: false
```

用配置加持久的服务器密钥一起启动 llama-swap：

```bash
llama-swap -config /path/to/config.yaml \
  -listen-tailcat /path/to/server.private.json
```

`-listen-tailcat` 要求一个有效的 Tailcat 服务器 PrivateKey JSON 文件，以及一个非空的 `tailcat.models` 列表。要暴露所有可调用的本地与对等 ID，就显式用 `models: ["*"]`。

`tailcat.models` 接受任何公开的模型 ID：模型自己的 ID、它的某个 `aliases`、一个 `selectors` 条目、一个 profile pin，或某个对等节点的 `peerID/model` 名字。列出一个 selector 时，它的暴露方式与普通模型 ID 相同，请求仍经 selector 的常规路由逻辑解析。

`allow` 默认拒绝。llama-swap 在每个 HTTP 请求上检查它，用的是 Tailcat 为这条连接认证出的节点密钥。密钥不在列表里的客户端仍能完成 Tailcat 握手（那需要连接令牌），但它发的每个请求都得 `403 Forbidden`。空的或缺失的 `allow` 拒绝每个客户端，llama-swap 在启动与重载时对此记一条警告。

要放任何拿着连接令牌的人进来、包括临时客户端，就用通配符：

```yaml
tailcat:
  allow: ["*"]
  models: [chat]
```

对持久地址强烈建议用显式的密钥列表。如果你预期的某个客户端吃了 403，检查它的 `printpub` 输出是否原样在 `allow` 里，以及它用的是保存的密钥而不是临时的。

`admin: false`（默认）时，Tailcat 只提供 `/health`、过滤后的模型列表，以及白名单内按模型分派的推理路由。只有当远程调用者还需要 UI、`/api`、日志、metrics、操作类端点或上游直通时，才设 `admin: true`。admin 模式下模型白名单仍然适用。

设 `debug: true` 把 Tailcat 传输诊断包含进代理日志。它默认 `false`，让日常代理日志保持简洁。

配置重载（`-watch-config` 或 `SIGHUP`）对 `allow`、`models`、`admin` 与 `debug` 的改动不用重启监听器就生效，所以已连接的客户端保持连接、令牌不变。从 `allow` 里移除的密钥在它下一个请求上失去访问权，即使在打开的连接上。只有监听器密钥（`-listen-tailcat`）需要重启 llama-swap。

## 找到服务器令牌

监听器启动时，llama-swap 把连接令牌写进它的控制台日志。抄下冒号后面的值；它区分大小写：

```text
[INFO] Tailcat listening on virtual TCP port 80: tcREPLACE_WITH_CONNECTION_TOKEN
```

你也可以打开 llama-swap UI 里的 **Tailcat** 页，抄下 **Tailcat connection token** 下面显示的令牌。这个页只在监听器运行时可用。

如果 llama-swap 要求 key——经 `apiKeys` 或不带 `allow` 或 `anonymous` hook 的 `auth` 链——Tailcat 调用者还必须发送常规的头，比如 `Authorization: Bearer <key>` 或 `x-api-key: <key>`。带 `allow` 或 `anonymous` hook 的链接受不带 key 的 Tailcat 请求。Tailcat 节点授权与 HTTP API-key 认证相互独立：节点授权怎么都适用。

要按节点 key 给 Tailcat 客户端授予权限，用 `tailcatNode` [grant hook](../api-integration/api-keys-and-auth.md)。它给 `auth` 链已放行的请求追加 grants。带着 `anonymous` hook 时，Tailcat 客户端可以不带 key 用一个模型，而常规监听器上的无 key 请求什么都得不到。带 key 的请求保留自己的访问权，经 Tailcat 还额外得到 `tailcatNode` 追加的：

```yaml
tailcat:
  allow: ["*"]
  models: ["*"]

auth:
  - use: authFile
    settings:
      path: /etc/llama-swap/auth.yaml
  - use: anonymous          # 自己没有 grants

grants:
  - use: tailcatNode
    settings:
      nodes: ["*"]          # 或 nodekey:... 值
    grants: [inference, {model: small-model}]
```

`tailcat.admin` 与 `tailcat.models` 仍在检查 grants 之前限定 Tailcat 客户端能到达什么。

## 连接一个客户端

用控制台日志或 Tailcat 页里的令牌。临时客户端只在服务器的 `allow` 是 `"*"` 时才管用：

```bash
tailcat socks <token> curl http://server.tailcat/v1/models
```

否则用一个公钥在服务器 `allow` 列表里的稳定客户端密钥：

```bash
tailcat --key=/path/to/client.private.json socks <token> curl http://server.tailcat/v1/models
```

需要时给 curl 命令加 API-key 头：

```bash
tailcat --key=/path/to/client.private.json socks <token> \
  curl -H 'Authorization: Bearer <api-key>' http://server.tailcat/v1/models
```

Tailcat 为 llama-swap 用虚拟 TCP 端口 80；不要往连接 URL 或 `server.tailcat` 主机名上加别的端口。

一个未加载的远程模型可能花一分钟以上才发出应答头。Tailcat 对等节点默认最多等 300 秒；其他对等节点等 60 秒。冷启动更久时，按秒设 `peers.<name>.timeouts.responseHeader`。带 `timeout awaiting response headers` 的 `502` 意味着这个等待在远程服务器还在加载或准备应答时过期了。

```yaml
peers:
  friend:
    proxy: tailcat://tcREPLACE_WITH_CONNECTION_TOKEN
    models: [large-model]
    timeouts:
      responseHeader: 600
```

## 用 curl 列模型

要列出一个 llama-swap 服务器的 Tailcat 监听器暴露的模型，让 curl 经 Tailcat 的 SOCKS 包装器跑。把令牌换成 Tailcat 页上显示的确切值；它区分大小写。这个临时示例只在服务器的 `allow` 是 `"*"` 时才管用。

```bash
tailcat socks tcREPLACE_WITH_CONNECTION_TOKEN \
  curl --fail --silent http://server.tailcat/v1/models
```

用保存在服务器 `allow` 里的客户端密钥、外加 HTTP API key 时，带上常规的 llama-swap 认证头：

```bash
tailcat --key=/path/to/client.private.json socks tcREPLACE_WITH_CONNECTION_TOKEN \
  curl --fail --silent \
    -H 'Authorization: Bearer <api-key>' \
    http://server.tailcat/v1/models
```

## 配置一个 Tailcat 对等节点

`tailcat://` 后面原样使用目的地的令牌。令牌区分大小写；不要把它们改成小写。

```yaml
peers:
  gpu-box:
    proxy: tailcat://tcREPLACE_WITH_CONNECTION_TOKEN
    tailcatKey: /path/to/client.private.json
    models: [chat, embeddings]
```

省略 `tailcatKey`（或把它设为 `ephemeral`），就会在 llama-swap 进程的寿命内为那个对等节点创建一个客户端身份。这只有在目的地的 `allow` 是 `"*"` 时才管用；否则用保存的客户端密钥，并把它的 `printpub` 输出加进目的地的 `allow` 列表。

避免环形的对等图。如果主机 A 把一个模型路由到 B、B 又把同一个请求路由回 A，请求会打转直到失败，还可能反复启动或占住模型。
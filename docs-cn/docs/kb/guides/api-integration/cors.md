---
title: CORS 与浏览器访问
summary: llama-swap 如何决定发送哪些 Access-Control 头，以及如何放行某个特定的仪表盘来源。
category: guides
tags: [cors, browser, origin, dashboard, litellm, preflight]
config_keys: [security.cors.allowedOrigins, security.cors.allowCredentials, security.cors.allowedMethods, security.cors.allowedHeaders, security.cors.exposedHeaders, security.cors.maxAge]
updated: 2026-09-21
---

> 译自 [docs/kb/guides/api-integration/cors.md](../../../../../docs/kb/guides/api-integration/cors.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# CORS 与浏览器访问

## 两种模式

`security.cors.allowedOrigins` 是开关。不写它，llama-swap 允许任何来源——这个选项存在之前就是这样，所以没写它的配置不受影响。

写了它，访问就由你掌控：只有你列出的来源得到 CORS 头，没有任何东西回落到全部允许。

```yaml
# 哪里都没有 allowedOrigins  -> 允许任何来源
```

```yaml
security:
  cors:
    allowedOrigins: ["https://dashboard.example.com"]
# -> 只有那个来源；其他任何浏览器来源什么都得不到
```

只有 `allowedOrigins` 是这样工作的。`allowedMethods`、`allowedHeaders` 与 `maxAge` 描述的是预检机制而不是访问控制，所以其中每一个不写时仍取它的默认值，上面那份最小配置也能正确应答浏览器的预检。

有两种形态在启动时就被拒绝，而不是回落到全部允许，因为对一个本意是要收紧什么东西的配置来说，悄悄放宽访问是这个设置能做的最坏的事。

设了那些其他字段之一、却没指名它要应用到的来源：

```console
error: security.cors: allowedOrigins is required when any other cors setting
is present; remove the security.cors block to keep the permissive default
```

以及把列表写成空的，它说的恰恰与"允许一切"相反：

```console
error: security.cors: allowedOrigins must list at least one origin, or "*" to
allow any; remove the key to keep the permissive default
```

所以省略这个键和写 `allowedOrigins: []` 是两回事。想允许任何来源就省略它；想把这一点落在纸面上就写 `["*"]`。

两种模式下都适用两条规则：

1. **只有请求带着 `Origin` 时才发送这些头。**只有浏览器会发这个头。curl、litellm 与大多数 SDK 不发，所以它们拿到的应答根本没有任何 `Access-Control-*` 头。
2. **llama-swap 是这些头的唯一来源。**上游设的任何 CORS 头——`llama-server` 与 vLLM 都设自己的——在转发的应答里被剥掉。

## 限制到单个来源

```yaml
security:
  cors:
    allowedOrigins:
      - "https://dashboard.example.com"
      - "http://localhost:5173"
    allowCredentials: true
    maxAge: 600
```

每个来源是一个裸的 `scheme://host[:port]`。末尾的斜杠或路径永远匹配不上浏览器发送的东西，所以 llama-swap 在启动时就拒绝这份配置，而不是以后悄悄失败。

匹配到的来源被原样回显，并设置 `Vary: Origin`。

来自未列出来源的请求仍被正常处理——llama-swap 运行它并返回完整应答，只是不带 CORS 头。然后浏览器拒绝把那个应答交给发起请求的页面。强制完全在浏览器一侧，所以 `allowedOrigins` 不是访问控制：curl、脚本和任何非浏览器客户端都无视它、照样拿到应答。要限制访问，就要求 key，用 `apiKeys` 或不带 `allow` hook 的 `auth` 链：`allow` hook 放行每个请求。见 `guides/api-integration/api-keys-and-auth`。

对会走预检的请求（比如带 JSON 体的 `POST`），浏览器停在失败的 `OPTIONS` 上，从不发送真正的请求，所以不会加载模型。普通的跨源 `GET` 没有预检，所以活儿照干、结果被扔掉。

`allowCredentials: true` 让浏览器附上 cookie 与 `Authorization` 头。它不能与 `"*"` 组合：Fetch 规范禁止这个搭配，所以 llama-swap 拒绝启动，而不是悄悄无视其中一项设置。

## 会出的错

**litellm 报 `Illegal header value b'*, '`，或 curl 报 HTTP 000。**这是 [issue #85](https://github.com/mostlygeek/llama-swap/issues/85)。后端设了自己的 `Access-Control-Allow-Origin`，Go 的反向代理是*追加*上游的头而不是替换它们，客户端把两个折成一个无效值。llama-swap 剥掉上游的副本来防止这个。如果再见到它，检查你链路里的其他东西——反向代理、ingress——是不是在加第二套。

**浏览器仪表盘得到 CORS 错误但 curl 正常。**检查页面的来源在不在 `allowedOrigins` 里，拼写要与浏览器发的一模一样，包括端口。`http://localhost:5173` 与 `http://127.0.0.1:5173` 是不同的来源。

**curl 应答里没有 `Access-Control-*` 头。**符合预期——curl 不发 `Origin`。加 `-H 'Origin: http://example.com'` 就能看到浏览器得到什么：

```console
$ curl -sD- -o/dev/null -H 'Origin: http://example.com' \
    http://localhost:8080/running | grep -i access-control
Access-Control-Allow-Origin: *
```

这样的行必须恰好有一条。

## 预检请求

浏览器在跨源、带 JSON 体的 `POST` 之前先发 `OPTIONS`。llama-swap 在认证运行之前自己用 `204 No Content` 应答它们，因为浏览器从不给预检附凭据——在那里要求 API key 会弄坏每一个跨源请求。

`allowedHeaders` 默认回显浏览器自己的 `Access-Control-Request-Headers`，并丢掉任何不是有效 HTTP token 的名字。想钉死这个列表，就显式设置它。

## 通过局域网地址访问 llama-swap

Chrome 阻止公共来源上的页面到达更私密的地址，所以一个 HTTPS 仪表盘去连 `192.168.1.50:8080` 上的 llama-swap，即便来源已被放行也会失败。浏览器发送一个带 `Access-Control-Request-Private-Network: true` 的预检，需要拿回 `Access-Control-Allow-Private-Network: true`。

llama-swap 只在你要求时才发送它：

```yaml
security:
  cors:
    allowedOrigins:
      - "https://dashboard.example.com"
    allowPrivateNetwork: true
```

它默认关闭，且不能与 `allowedOrigins: ["*"]` 组合——这个搭配会让任何打开的标签页里的任何页面驱动你自己网络上的 llama-swap，这正是 Private Network Access 要阻止的攻击。这个头只在索要了它的预检上发送，从不在普通应答上发送。

Chrome 正在把这个移到 **Local Network Access**，它改为向用户要许可，而不是读服务器的头。在它适用的地方，上面的设置是必要的但不充分：浏览器前的人必须接受那个提示，llama-swap 发送什么都换不来这个许可。Firefox 与 Safari 从未实现过哪种握手，所以今天它们都不拦这些请求。
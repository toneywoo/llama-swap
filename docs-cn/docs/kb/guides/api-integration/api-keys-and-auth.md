---
title: API key、访问控制，以及把秘密挡在配置之外
summary: 用 apiKeys 或 auth hook 链要求 API key，用 authFile grants 限制 key，用 anonymous 放行无 key 请求，把 key 存成哈希，按来源 IP、key 名字或 Tailcat 节点追加 grants。
category: guides
tags: [security, api-keys, auth, authfile, anonymous, grants, roles, grant-hooks, source-ip, tailcat, lan, no-capture, skip-capture, secrets, env, rate-limit, users, permissions, access-control, hash, sha256]
config_keys: [apiKeys, auth, grants, macros, peers.*.apiKey, peers.*.enablePassthroughAuth, models.*.env, models.*.disablePassthroughAuth, ui.session, ui.session.ttl, ui.session.maxLifetime, ui.session.secret]
updated: 2026-12-18
---

> 译自 [docs/kb/guides/api-integration/api-keys-and-auth.md](../../../../../docs/kb/guides/api-integration/api-keys-and-auth.md)｜基线 commit `8b453f3`（2026-12-21 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# API key，以及把秘密挡在配置之外

## 要求一个 key

默认情况下 llama-swap 允许不带凭据的请求。要为 API 请求要求 key，加上 `apiKeys`：

```yaml
apiKeys:
  - "sk-hunter2"
```

API 客户端可以把它作为 `Authorization: Bearer <key>`、`x-api-key: <key>`，或 HTTP Basic 里的密码来出示。

打开 `/ui/`，在登录表单里输入你的 API key。你的密码管理器可以把 key 当密码填写。浏览器保存一个加密的会话 cookie。llama-swap 在每个请求上对照当前配置检查这个 key。如果 key 被移除，就要重新登录。UI 可以在认证之前加载它的登录页与静态资产。如果登录提示尝试次数太多，稍等一下再试。

会话一旦闲置满一周就结束，最迟在登录 30 天后结束。加载 UI、在里面点击或打字会续期会话，每分钟至多一次；页面在后台发的请求不算，所以一个一直开着的标签页仍会被签出，它的实时日志与事件视图那时也停止。只经 llama-swap 使用某个上游自己的网页界面（比如 ComfyUI 或 llama-server 的）也不续期。有人使用 UI 时，它的实时日志与事件视图大约每 `ttl` 重连一次，会把所在页面短暂刷新；`ttl` 短时这会发生得很频繁。重启会把所有人签出，除非设了 `ui.session.secret`：

```yaml
ui:
  session:
    ttl: 168h                                 # 闲置超时；0s 为不限
    maxLifetime: 720h                         # 从登录起算；0s 为无上限
    secret: "${env.LLAMA_SWAP_UI_SECRET}"     # 32 个字符以上
```

`ttl` 与 `maxLifetime` 要么是 `0s`，要么至少 `5m`，不带单位的裸 `0` 会被拒绝。两个都设时，`maxLifetime` 不能比 `ttl` 短——168h 的默认值也算在内——所以单独设 `maxLifetime: 24h` 会被拒绝：要配一个 24h 或更短的 `ttl`。`secret` 设了但为空（比如 env 宏的变量是空的）是错误，而不是"没有秘密"；宏要像上面那样带引号，因为不带引号的空值会被读作根本没有秘密。相同 secret 与相同 key 的实例，在浏览器经同一主机名与路径访问它们时（比如在一个负载均衡器后面）共享登录——cookie 属于那个主机与 UI 的路径。调低 `ttl` 或 `maxLifetime` 对已登录的会话也生效：一个会话闲置满新的 `ttl` 就结束，或登录满新的 `maxLifetime` 就结束。

侧边栏底部的退出按钮结束该浏览器里的会话。先关掉 UI 的其他标签页：恰好在那一刻续期会话的标签页能把浏览器重新签回登录，如果发生了，就再签出一次。会话不存储在服务器上，所以签出结束不了之前被拿走的 cookie 副本——它会一直有效到过期，或者在 `ttl` 与 `maxLifetime` 都是 `0s` 时，直到 secret 或 key 变化。要结束所有会话，就改 `secret`（或者不设它重启）；要结束某个 key 的会话，就把那个 key 移除。

生成一个真的：

```console
$ printf "sk-%s\n" "$(head -c 48 /dev/urandom | base64)"
```

允许多个 key，这就是不停机轮换的办法：加新 key，把客户端挪过去，移除旧的。

`apiKeys` 里的每个 key 都有全部访问权。要把一个 key 限制到一些模型，或把它挡在网页界面之外，用 [`authFile`](#有限访问权限的键authfile)。llama-swap 没有按 key 的速率限制，也没有用户账户；需要那些时，在它前面放一个反向代理或 API 网关。

**`apiKeys` 不是防火墙的替代品。**llama-swap 会在你的机器上启动进程。不要只凭一个 bearer token 就把它暴露到互联网上。

## auth 链

`auth` 是 `apiKeys` 的长形式。它是一个有序的 hook 列表。llama-swap 按顺序运行它们，直到有一个允许这个请求。如果都没有，请求得到 `401`。

```yaml
auth:
  - use: apiKeys
    settings:
      keys: ["${env.LLAMA_SWAP_KEY}"]
```

这些 hook：

- `apiKeys`：允许 key 在 `settings.keys` 里的请求，带全部访问权。
- `authFile`：允许 key 在一个独立 YAML 文件里的请求，带那个 key 的 grants。见下文。
- `allow`：允许每个请求，带全部访问权。它必须是最后一个 hook。只设它一个与干脆不设 auth 相同。
- `anonymous`：允许不带 `Authorization` 或 `x-api-key` 头的请求，只带 `settings.grants`（不写就没有）。发送了任一头（哪怕是空的或带着错的 key）的请求就不是 anonymous：没有别的 hook 接受它时，它得到 401。

要让不带 key 的请求能用一个模型、而带 key 的请求保留自己的访问权：

```yaml
auth:
  - use: authFile
    settings:
      path: /etc/llama-swap/auth.yaml
  - use: anonymous
    settings:
      grants: [inference, {model: small-model}]
```

不带 `operator` 的 `anonymous` 不能用网页界面，所以 UI 仍会要 key。没有 grants 时，anonymous 请求在哪里都得到 403，除非某个 grant hook 给它追加——比如给 Tailcat 监听器上的客户端用 `tailcatNode`。

**警告：加 `anonymous` 之前先检查你的 `grants` 列表。**grant hook 对 anonymous 请求同样生效。带一个授予 `operator` 的 `sourceIP` hook 时，那个网段里的任何人都能不带 key 用网页界面并卸载模型。要把这种 grant 只留给带 key 的请求，用一条同时要求 key 名字的 `rules` hook：`sourceIP(192.168.1.0/24) & keyName(*)`。

顶层的 `apiKeys: [...]` 与带一个 `apiKeys` hook 的 `auth` 列表含义完全相同。你不能两个都设：配置加载会以 `apiKeys and auth cannot both be set` 失败。两个都不设时，每个请求都被允许。

用 `-config-dir` 时，多个文件的 `auth` 列表按文件名顺序拼接。所以早文件里的 `allow` 后面跟着晚文件里的 hook 会以 `must be the last hook` 失败。

设 `logLevel: debug` 可以看到每个请求是被哪个 hook 允许、拒绝或放行的，以及用到的 `authFile` key 的名字。被拒的请求以 info 级别记日志。

被拒的 key 继续走到下一个 hook。**不要把 `allow` 放在 `apiKeys` 或 `authFile` 后面**：那样一个错的或已吊销的 key 就会得到全部访问权。

## 有限访问权限的键：authFile

`authFile` 从一个独立的文件读 key。每个 key 得到一些 grants，说明它可以做什么。文件变化时会被重读，所以你可以增、删 key 而不重载配置，正在跑的模型继续跑。

```yaml
# config.yaml
auth:
  - use: authFile
    settings:
      path: /etc/llama-swap/auth.yaml   # 必须是绝对路径
  - use: apiKeys                         # 可选：文件坏掉时它仍然管用
    settings:
      keys: ["${env.ADMIN_KEY}"]
```

```yaml
# /etc/llama-swap/auth.yaml
roles:
  - name: chat
    grants:
      - inference
      - model: "qwen**"
  - name: admin
    grants:
      - inference
      - operator
      - upstream
      - model: "**"

keys:
  - name: laptop
    # key sk-laptop-... 的哈希，见下文"哈希化的 key"
    key: sha256:e1cdd657f6ab8a651e522c5c778af8b584b32f3a4bebd49bdec10d7f5fbc0ee9
    roles: [chat]
  - name: assistant
    key: sk-assistant-...
    roles: [chat]
    grants:
      - model: "openrouter/deepseek-*"
  - name: ops
    key: sk-ops-...
    roles: [admin]
```

一个 key 的 grants 是它自己的 `grants` 加上 `roles` 里每个角色的 grants。grants 只做加法：一个 key 永远不会比它的角色少权限。

| Grant | 允许什么 |
|---|---|
| `inference` | 模型端点（`/v1/chat/completions`、`/v1/embeddings`……）与 `/v1/models` |
| `model: <pattern>` | 经 `inference` 或 `upstream` 使用这个模式匹配的模型 |
| `upstream` | `/upstream/<model>/`、`/comfyui/` 与 `/audiocpp/` |
| `operator` | 网页界面、`/api/*`、`/logs`、`/metrics`、`/running` 与 `/unload`，对所有模型 |
| `allowHeaderFlag: <pattern>` | 发送这个模式匹配的 `x-llama-swap-<flag>` 头（见[grant hook](#按请求追加-grantgrants)） |
| `skipCapture` | 没有额外的：这个 key 的请求与响应绝不存为 capture |

- 没有覆盖一切的 grant。完全访问是 `inference`、`operator`、`upstream` 与 `model: "**"`，如果这个 key 还应发送 header flag，再加 `allowHeaderFlag: "*"`。旧的 `root` grant 已被移除，llama-swap 带着它会拒绝启动。
- 没有 `model` grant 时，`inference` 与 `upstream` 什么都不做。`/v1/models` 只列出这个 key 的 `model` grants 匹配的模型。
- 在 `model` 模式里，`*` 在一个以 `/` 分隔的段内匹配，`**` 跨段匹配。它在别名、selector 与 profile 应用之后对照模型的真实 ID 检查。对等模型按 `<peer>/<model>` 检查。`qwen*` 匹配 `qwen-7b` 但不匹配 `gpu-box/qwen-7b`。
- 登录网页界面需要 `operator`。登录表单以 "Access denied" 拒绝其他 key。
- 网页界面里的 Playground 需要 `operator`、`inference` 与一个 `model` grant。
- 每个 `name` 都是必填的、在其列表内唯一，且可以用字母、数字、`.`、`_` 与 `-`。日志显示 key 的名字，绝不是 key 本身。
- `key` 是客户端发送的原样的 key，或[它的哈希](#哈希化的-key)。`${env.*}` 不展开。包含 `:` 的 key 写成 `plain:<key>`，例如 `abc:def` 写成 `plain:abc:def`。
- 让这个文件只有 llama-swap 可读，比如 `chmod 600`。即便用哈希，它也说明了存在哪些 key、每个能做什么。

### 哈希化的 key

`key` 接受 `sha256:` 加 key 的 SHA-256 十六进制串来代替 key 本身，于是文件里不存 key。客户端仍发送 key 本身。

```sh
KEY="sk-$(head -c 48 /dev/urandom | base64)"    # 这个交给客户端
printf %s "$KEY" | openssl dgst -sha256 -r | sed 's/^/sha256:/; s/ .*//'
```

第二行打印 `key` 的值。会出的错：

- **用 `printf %s`，别用 `echo`。**`echo` 会加一个换行，于是哈希对应的是另一个 key，真 key 被以 401 拒绝。
- **生成 key，别自己挑。**哈希只藏得住猜不到的 key：能读到文件的人可以不联系 llama-swap 就拿猜测去对它验。
- **哈希一个未设置的 `$KEY`**得到的是空 key 的哈希，或者用 `echo` 时是一个单独换行的哈希。两者都让文件无效。
- **保留 `sha256:` 前缀。**没有它，哈希会被当作普通 key：真 key 被拒绝，而哈希自己成了一个能用的 key。

文件变化时：

- **启动时**，文件缺失或无效是错误，llama-swap 不启动。
- **运行中**，变化在大约 2 秒内被拾取。如果新文件缺失或无效，会记一条警告，并且**其中的每个 key 都被拒绝**，直到它被修好。警告给出行号而不是文本，所以放错位置的 key 不会进入日志。上一份好的 key 不被保留，所以你刚移除的 key 不能继续管用。`authFile` 之后的 hook，比如上面的 `apiKeys`，仍然运行。

以下任何一条都让文件无效：未知的字段或 grant；没有名字的 key 或角色；重复的名字或 key（key 与它的哈希之间也算）；`key` 的第一个 `:` 之前的部分不是 `sha256` 或 `plain`；`sha256:` key 不是 64 个十六进制数字、或是空 key 的哈希；没有 grants 的角色；`grants` 与 `roles` 都给不出任何 grant 的 key；或者不存在的角色名。`keys: []` 是有效的，且不放任何 key 进来。

这些错误的意思：

- `401 unauthorized`：key 不在文件里，或文件无效。去日志里找那条警告。
- `403 forbidden: inference not granted`（或 `upstream`、`operator`）：key 有效但缺那个 grant。
- `403 forbidden: model not allowed: <id>`：没有 `model` grant 匹配 `<id>`。对对等模型，模式必须包含对等节点的名字。

## 按请求追加 grant：grants

顶层 `grants` 列表根据请求自身的事实——从哪来、用了哪个 key、带了什么头——给 `auth` 已经放行的请求追加 grant。每个 hook 都会运行，每个匹配的都加上它的 `grants`。grant hook 绝不会放行 `auth` 已拒绝的请求。

```yaml
grants:
  # the LAN may use the web UI
  - use: sourceIP
    settings:
      cidrs: ["192.168.1.0/24", "fd00::/8"]
    grants: [operator]

  # CI keys may opt out of captures
  - use: keyName
    settings:
      names: ["ci-*"]
    grants:
      - allowHeaderFlag: no-capture

  # set by a trusted proxy, see the warning below
  - use: header
    settings:
      name: X-Team
      values: [research]          # omit to match any value
    grants:
      - model: "research/**"

  # several conditions together; each rule has its own grants
  - use: rules
    settings:
      rules:
        - when: "sourceIP(10.0.0.0/8) & (keyName(ci-*) | header(X-CI, yes))"
          grants: [inference, {model: "**"}]
```

- `sourceIP` 检查直接连接的地址。`X-Forwarded-For` 被忽略，所以在反向代理后面每个请求都来自代理的地址。
- `keyName` 匹配放行这个请求的 `authFile` key 的名字。`*` 匹配任意一段字符。`apiKeys` 与 `allow` 不指名 key，所以永远不匹配它们的请求。
- `tailcatNode` 匹配经 [Tailcat](../operations/tailcat.md) 监听器、来自 `nodes` 之一的请求——`nodes` 是 `tailcat printpub` 展示的客户端节点 key。`"*"` 匹配任何 Tailcat 客户端。Tailcat 只是传输：`auth` 链仍须放行这个请求，带 key 或经 `anonymous`。
- `header` 在头存在时匹配，或它的值与 `values` 之一完全相等时匹配。`Host` 也可以。MCP 工具展示的 config 里头的值是被隐藏的。
- `rules` 自己没有 `grants`。每条规则里，`when` 用 `&`（与）、`|`（或）与括号组合同样的条件。参数是纯文本。参数里含 `,`、`(`、`)` 或 `"` 时用 `"..."` 括起来。没有"非"。
- `grants` 用 `authFile` 的语法。
- `apiKeys` 与 `allow` 给的是完全访问（`inference`、`operator`、`upstream`、`model: "**"`、`allowHeaderFlag: "*"`），所以 grant hook 对它们的请求只在追加 `skipCapture` 时才有意义。其余情况把它们与 `authFile` 搭配使用。

**警告：客户端自己决定头。**任何能访问 llama-swap 的人都能发送 `X-Team: research`。只有当 llama-swap 前面的代理会设置或剥掉那个头时才用 `header`，并让 llama-swap 不出现在任何其他网络路径上。

### Header flag

请求可以用 `x-llama-swap-<flag>` 头改变 llama-swap 处理它的方式，但前提是有那个 flag 的 `allowHeaderFlag` grant。没有 grant 时，头在请求被转发给模型或对等节点之前被移除。`allowHeaderFlag: "*"` 允许所有 flag。`apiKeys` 与 `allow` 给的就是它。

| Header | 效果 |
|---|---|
| `x-llama-swap-no-capture: true` | 请求与响应不存为 capture |

想在客户端不发头的情况下跳过 capture，就改为授予 `skipCapture`。`apiKeys` 与 `allow` 不给它，所以除非 grant hook 追加，它们仍会存 capture。下面这个匹配 `authFile` 里名为 `ci-*` 的 key；`apiKeys` 与 `allow` 的请求没有 key 名，对它们用 `sourceIP`：

```yaml
grants:
  - use: keyName
    settings:
      names: ["ci-*"]
    grants: [skipCapture]
```

网页界面在 **Settings > Privacy > Incognito** 打开时，对推理请求发送 `x-llama-swap-no-capture`。被跳过的 capture 以 debug 级别记日志。

被允许的 flag 会转发给[对等节点](../connectivity/remote-peers.md)，但每个对等节点用它自己对收到的 key 的 grants 来决定。跑着旧版 llama-swap 的对等节点，或没给那个 key `allowHeaderFlag` grant 的对等节点，仍会存它自己的 capture。

会出的问题：

- **llama-swap 起不来**：坏的 CIDR、不是完整 `nodekey:`（小写十六进制）的 `tailcatNode` 条目、`when` 里不认识的条件、已被移除的 `root` grant、没有 `grants` 的 hook，或 `rules` hook 上带 `grants`。错误会给出 hook 的位置，例如 `grants[1] (rules): settings.rules[0].when: col 12: ...`。
- **某个 grant 不生效**：对照 llama-swap 实际看到的地址检查 `sourceIP`，那个地址在未授权请求的日志行里。debug 日志对每次匹配都会打印 `grants[0]:sourceIP: match ...`。

## Basic auth 在跨站请求上被拒绝

浏览器可能自动把缓存的 HTTP Basic 凭据附到请求上。llama-swap 拒绝这类请求：浏览器 fetch 元数据把它标为跨源的；或者在没有 fetch 元数据的浏览器发来的非 GET 请求上，`Origin` 主机与 `Host` 不同。

Bearer 与 `x-api-key` 凭据不受影响，非浏览器客户端也不受影响。如果另一个源上的浏览器应用拿到那个 403，让它改发 `Authorization: Bearer <key>`，别依赖浏览器的 Basic 登录。

## 把 key 挡在文件之外

用 env 宏，让配置文件本身可以放心提交：

```yaml
apiKeys:
  - "${env.LLAMA_SWAP_KEY}"
  - "${env.LLAMA_SWAP_KEY_ROTATE}"
```

`${env.VAR}` 在其他一切之前被替换。**如果变量没有设置，配置加载会以错误失败**——这正是你想要的。一个拼写错误变成一次启动失败，而不是一个带着空 key 列表运行的实例。

任何出现秘密的地方都一样：

```yaml
peers:
  openrouter:
    proxy: https://openrouter.ai/api
    apiKey: ${env.OPENROUTER_API_KEY}
    models: [z-ai/glm-4.7, moonshotai/kimi-k2-0905]

models:
  hf-model:
    env:
      - "HF_TOKEN=${env.HF_TOKEN}"
    cmd: llama-server --port ${PORT} -hf some/repo
```

## 对等节点的 key 怎么被使用

`peers.*.apiKey` 被注入到发往那个对等节点的出站请求里，作为 **`Authorization: Bearer <key>` 与 `x-api-key: <key>` 两者**。留空就不加 key。它接受宏，所以用 `${env.*}`。

这是 llama-swap 出示*给*对等节点的 key。它与客户端出示*给* llama-swap 的 `apiKeys` 无关。

## 发往上游的客户端 key

客户端发给 llama-swap 的 `Authorization` 与 `x-api-key` 头**在请求发往对等节点之前被剥掉**，所以对等节点永远看不到你 llama-swap 的 key。要转发它们（比如对等节点也检查同一套 key 时）：

```yaml
peers:
  gpu-box:
    proxy: http://gpu-box:8080
    enablePassthroughAuth: true
```

**这很危险。**每个客户端 key，包括完全访问的，都会被送到对等节点，任何能读它的日志或流量的人都能看到。绝不要为第三方 API 开启它。对等节点的 `apiKey` 如果设了，仍会替换被转发的头。

本地模型默认拿到客户端的头，有些上游（比如 `llama-server --api-key`）依赖这一点。要为某个模型剥掉它们：

```yaml
models:
  qwen:
    cmd: llama-server --port ${PORT} -m qwen.gguf
    disablePassthroughAuth: true
```

如果某个对等节点升级后开始回答 `401`，那是因为它依赖客户端的 key：给它设 `apiKey`，或者你信得过它就设 `enablePassthroughAuth: true`。

## 你的配置文件里最终有什么

值得留意，因为配置文件常被贴进 issue 与聊天：

- `apiKeys` — 明文 key，除非你用了 env 宏
- `peers.*.apiKey` — 明文对等节点 key，同上
- `models.*.env` — 明文 `NAME=value` 对
- `models.*.cmd` / `cmdStop` — 完整命令行，里面常带 `--api-key` flag 与绝对路径
- `macros` — **在** env 替换已经跑过**之后**

最后一个是反直觉的：像 `llama: "llama-server --api-key ${env.KEY}"` 这样的宏，在配置加载后就已经存着解析出来的秘密。

分享配置之前，把这些剥掉。用打码而不是删除，这样问题的形状还在。

## 相关

- `reference/config/apiKeys`、`reference/config/peers`
- `guides/configuration/macros` — env 宏怎么解析
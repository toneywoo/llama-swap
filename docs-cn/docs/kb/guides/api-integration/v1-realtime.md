---
title: 用 /v1/realtime 做实时语音聊天
summary: 把 OpenAI Realtime API 的 websocket 代理到 llama-server，服务于 LFM3 Audio 这类语音到语音模型，并从 Playground 与它们对话。
category: guides
tags: [realtime, websocket, transcription, session.update, voice, speech, audio, lfm, liquid, llama-server, playground, microphone, https, secure context]
config_keys: [models.*.cmd, models.*.ttl, models.*.useModelName, models.*.compat.ignoreWebsockets, models.*.concurrencyLimit, globalConcurrencyLimit]
updated: 2026-11-06
---

> 译自 [docs/kb/guides/api-integration/v1-realtime.md](../../../../../docs/kb/guides/api-integration/v1-realtime.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用 /v1/realtime 做实时语音聊天

`/v1/realtime?model=<id>` 是一个 OpenAI Realtime API 风格的 websocket。llama-swap 从查询里读出模型，像其他请求一样启动或切换它，然后把 websocket 原样直通。llama-server 为音频模型提供它，比如 [LFM3-Audio-2B](https://huggingface.co/LiquidAI/LFM3-Audio-2B)——它们听语音，用文本加语音一起回答。

## 模型放在 session.update 里而不是 URL 里

OpenAI 的实时转写客户端连的是 `/v1/realtime?intent=transcription`，URL 里没有模型，而是在第一个 `session.update` 事件里点名。llama-swap 支持这个：URL 没有 `model` 时，它接受 websocket 本身，等一个点名模型的 `session.update`，然后启动或切换那个模型、把会话接到它上面。模型按以下顺序读取：

- `session.model`
- `session.audio.input.transcription.model`
- `session.input_audio_transcription.model`（beta 的 `transcription_session.update`）

等待期间收到的事件原样传给模型。URL 查询的其余部分（比如 `intent=transcription`）被保留，`model` 被加进去。因为 websocket 已经打开，失败（没点名模型、模型未知、模型启动失败）以一个 OpenAI 风格的 `error` 事件加一个关闭帧发送，而不是一个 HTTP 错误。客户端有 30 秒发送 `session.update`。

模型在这条连接的一生里是固定的，不管它来自 `?model=` 还是第一个点名模型的 `session.update`。之后带着不同模型的 `session.update` 不会切换模型：它被原样传给正在跑的模型。要用另一个模型，就开一条新连接。

## 配置

```yaml
models:
  liquidfm-2B:
    cmd: >
      llama-server --host 127.0.0.1 --port ${PORT}
      -ngl 999
      --model /models/LFM3-Audio-2B-F16.gguf
      --mmproj /models/mmproj-LFM3-Audio-2B-F16.gguf
      --repeat-penalty 1.1 --repeat-last-n 2048
    ttl: 600
```

`--mmproj` 文件是必需的：音频编码器与语音生成器都在里面。用带 `/v1/realtime` 的 llama-server 构建（本指南用的是 b12063）。

采样来自两个地方：

- 音频采样（`temp 1.0`、`top_k 128`、重复惩罚 `1.1` 作用于 `4096`）存在 mmproj 文件里，正如模型卡推荐的。没有什么要设。
- 文本解码默认是贪心、无重复惩罚，可能在一个短语上打转。`--repeat-penalty 1.1 --repeat-last-n 2048` 修这个。

`filters.setParams` 两样都设不了：filters 改写的是 POST 体，而 realtime 会话的设置是之后作为 websocket 消息发来的。同样出于这个原因，`useModelName` 在这里什么都不做——websocket upgrade 被转发时没有自己的请求体，而会话在 `session.update` 里点名的模型被原样传上游。

## 跟它说话

打开 Playground 的 **Realtime** 页签，选模型，点 Connect。按住说话（按住按钮或空格键），或免提——停顿结束你的一轮；它的灵敏度与时机在页签的设置里。

任何 Realtime API 客户端都行。llama-server 期望的：

- 进音频是 16 kHz 的 PCM16 单声道，出音频是 24 kHz；`session.created` 里两者都写明。发 `input_audio_buffer.append`，然后 `input_audio_buffer.commit` 与 `response.create`。没有服务器侧的轮次检测，所以由客户端决定一轮何时结束。
- 要求 `output_modalities: ["text", "audio"]`。模型写出文本并把它说出来。
- 指令以 `Respond with interleaved text and audio.` 开头，这是模型口语聊天的提示词。Playground 的默认就是这样。

## 在普通 http 上用麦克风

Playground 用 `ws://` 或 `wss://` 连接以匹配页面，但浏览器只在安全上下文里给它麦克风：https 页面，或以 `localhost`、`127.0.0.1`、`*.localhost` 打开的页面。在 `http://<host>:8080` 上麦克风是缺的。绕开的办法：

- **SSH 隧道：**`ssh -L 8080:localhost:8080 <host>`，然后打开 `http://localhost:8080`。没有别的要配置。
- **Chrome 或 Edge：**在 `chrome://flags/#unsafely-treat-insecure-origin-as-secure` 里加入 `http://<host>:8080`，启用并重启浏览器。
- **Firefox：**在 `about:config` 里把 `media.devices.insecure.enabled` 与 `media.getusermedia.insecure.enabled` 设为 `true`。
- **https：**给 llama-swap 一张浏览器信任的证书，来自 [mkcert](https://github.com/FiloSottile/mkcert)、`tailscale cert`，或它前面的某个反向代理比如 Caddy。Safari 只有这一种办法。

浏览器 flag 是按浏览器配置文件生效的，会为该来源降低它的防护，所以只对你信任的主机用它们。

## 切换与 ttl

一个打开的会话在它的一生里都算一个在途请求。模型保持加载与忙碌，所以需要它内存的切换会等到会话关闭，`ttl` 从关闭时起算。用完就断开。手动卸载模型不会等：它停掉模型并结束会话。

会话还占着 `models.*.concurrencyLimit` 与 `globalConcurrencyLimit` 各一个名额，直到它关闭，不管闲不闲。全局上限很小，几个打开的会话就能让其他请求吃 HTTP 429。

不要在 realtime 模型上设 `compat.ignoreWebsockets`：那样 websocket 就可能启动不了一个已停的模型，而且模型可能在通话中途被切走。

每个会话是一行 Activity，在它关闭时写入。见 `guides/operations/observability-storage-and-activity`。

## 会出的错

- **Playground 里 "microphone unavailable"。**浏览器只在 https 或 `localhost` 上允许麦克风；websocket 本身在普通 http 上就能用。见上文"在普通 http 上用麦克风"。
- **第一个回复是在描述或重复你说的话。**指令里缺 `Respond with interleaved text and audio.`，于是模型把音频当成要描述的东西。
- **纯音频输出是一秒嘈杂声。**模型需要写出文本来引导它的语音。永远要求文本加音频。
- **一个回复重复一个短语直到被切断。**加上上面的 `--repeat-penalty` flag。`max_output_tokens` 默认是 `"inf"`，所以在 `session.update` 里设它来给跑飞的回复封顶。
- **连接马上断。**upgrade 被拒了，比如模型未知或启动失败。浏览器只报告关闭码 1006；Activity 页与 llama-swap 的日志显示错误。
- **`error` 事件 "no model: name it in the session.update event"。**URL 没有 `?model=`，第一个 `session.update` 也没点名，或者 30 秒内什么都没到。等 `session.created` 再发 `session.update` 的客户端需要在 URL 里带 `?model=`。
- **直连能用，过了反向代理就失败。**代理必须转发 websocket upgrade：把 `Upgrade` 与 `Connection` 头传过去（nginx：`proxy_http_version 1.1`，并给这两个头各配一个 `proxy_set_header`）。路径前缀见 `guides/connectivity/reverse-proxy-subpath`。

## 相关

- `guides/model-runtime/capabilities-and-model-listings`：音频输出是从 llama-server 的 `/v1/models` 检测出来的
- `guides/upstreams/comfyui`：相反的情况，一个不许占住模型的 websocket
---
title: 用宏复用配置
summary: 全局与每模型宏、环境变量宏，以及那些绊倒人的顺序规则。
category: guides
tags: [macros, env, dry, substitution]
config_keys: [macros, models.*.macros]
updated: 2026-08-25
---

> 译自 [docs/kb/guides/configuration/macros.md](../../../../../docs/kb/guides/configuration/macros.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 用宏复用配置

宏是字符串替换，让长的 `cmd` 行不必反复重写自己。

```yaml
macros:
  "latest-llama": >
    /path/to/llama-server --port ${PORT}
  "default_ctx": 4096
  "default_args": "--ctx-size ${default_ctx}"

models:
  model1:
    cmd: |
      ${latest-llama}
      -m /models/a.gguf
      ${default_args}
  model2:
    cmd: |
      ${latest-llama}
      -m /models/b.gguf
      ${default_args}
```

## 两个作用域

顶层 `macros:` 键下的**全局**宏可以用于任何配置值。

模型自己的 `macros:` 键下的**模型**宏作用域限于该模型，并**覆盖**同名的全局宏：

```yaml
macros:
  default_ctx: 4096

models:
  big-context:
    macros:
      default_ctx: 32768      # 只对这个模型生效
    cmd: llama-server --port ${PORT} -m /models/a.gguf --ctx-size ${default_ctx}
```

## 会咬人的规则

- **名字**：64 字符以内，匹配 `^[a-zA-Z0-9_-]+$`。不能用 `PID`、`PORT` 或 `MODEL_ID`——那些是保留的。
- **值**可以是字符串、数字或布尔。
- **宏可以引用其他宏，但只能引用排在它们前面定义的。**引用后面定义的宏不会解析。这是最常见的宏 bug——把定义重新排序。

## 类型被保留

*恰好*只是一个宏的值保留它的类型。被插值进更大字符串里的宏变成字符串：

```yaml
macros:
  temp: 0.7

models:
  m1:
    metadata:
      temperature: ${temp}                    # 数字 0.7
      note: "running at temp=${temp}"         # 字符串 "running at temp=0.7"
```

这对 `metadata` 与 `filters.setParams` 很重要——被字符串化的数字可能不是上游期望的东西。

## 环境变量宏

`${env.VAR_NAME}` 从进程环境读取：

```yaml
macros:
  model_dir: "${env.MODEL_DIR}"

apiKeys:
  - "${env.LLAMA_SWAP_KEY}"
```

要知道两件事：

- 环境宏被**最先**替换，先于普通宏。
- **如果变量没有设置，配置加载会带着一个错误失败。**这是故意的——它在启动时大声失败，而不是带着一个空的 API key 悄悄启动。

这是把秘密挡在你想提交的配置文件之外的推荐做法。见 `guides/api-integration/api-keys-and-auth`。

## 宏几乎处处可用

不只是 `cmd`——`cmdStop`、`proxy`、`checkEndpoint`、`metadata`、`filters`、`apiKeys` 与对等模型设置都接受宏。在 `metadata` 里它们甚至替换进嵌套的列表与对象。

## 相关

- `reference/config/macros` — 带注释的参考
- `guides/model-runtime/writing-cmd` — 宏通常放的地方
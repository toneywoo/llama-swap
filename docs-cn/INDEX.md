# llama-swap 文档中文译本：索引与约定

本目录（`docs-cn/`）是仓库文档（根 README 与 `docs/`）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/llama-swap` 分支 `cn`，上游基线 commit `3a2f487`（跟踪 mostlygeek/llama-swap，2026-12-31 随上游 main 同步；2026-12-12 初译基线为 `a0fe8ed`，历次同步见下）。
2026-12-13 已随上游 main 同步至 `55665a2`（4 个提交；文档改动仅 kb `client-compatibility-and-loading-feedback.md`——#1454 别名唯一性规则收紧，对应译文已重译、头注注明新基线；`development/upstream-compat.md`（#1400）属跳过清单，kubeswap chart README（#1455）不在镜像范围）。未重译篇目的内容与 `a0fe8ed` 一致，头注基线保留原值。2026-12-14 复核上游 docs/ 零变动；2026-12-15 随上游 main 同步至 `d9f4e83`（9 个提交；文档改动仅 development/commit-rules.md 与 development/testing.md，均属跳过清单（docs/development/* 开发者文档），无篇目需重译，头注基线保留原值）。2026-12-16 随上游 main 同步至 `6aedbd6`（3 个提交；文档变动 kb 两篇已重译、头注基线更新：connectivity/remote-peers.md——每个对等节点后台抓取模型列表、普通 ID 也收到目录元数据（名字、描述、上下文长度、能力与 reasoning 等级）、发现仅由 add/remove 规则开启、refresh 作用于任何已配置对等节点；model-runtime/capabilities-and-model-listings.md——新增"宣传推理强度等级"一节（capabilities.reasoning/reasoning_efforts、自动发现来源、OpenRouter/Vercel/Anthropic/llama-swap 等客户端兼容形状、对等节点形状互补、仅列表元数据不改写请求）、能力表加 reasoning 行、frontmatter 的 summary/tags/config_keys 相应更新。changelog/v283.md、docs/config-schema.json 与 docs/config.example.yaml 不在镜像范围）。2026-12-17 随上游 main 同步至 `d2439962c`（v284 发布；3 个提交；文档变动 kb api-integration/api-keys-and-auth.md 一篇已重译、头注基线更新：新增"按请求追加 grant：grants"一节（顶层 grants 列表、sourceIP/keyName/header/rules 四种 hook、Header flags 表与 x-llama-swap-no-capture、对等节点转发、常见错误）与"发往上游的客户端 key"一节（peers 默认剥掉客户端凭据、enablePassthroughAuth/disablePassthroughAuth）、grants 表新增 allowHeaderFlag 行、frontmatter 相应更新；另三篇（remote-peers、capabilities-and-model-listings、client-compatibility-and-loading-feedback）内容与上轮重译一致，仅头注基线更新。development/auth-system.md 新增 Grant hooks 一节属跳过清单（docs/development/*），config-schema.json 与 config.example.yaml 不在镜像范围）。2026-12-18 随上游 main 同步至 `c19d635`（6 个提交；文档变动 kb 三篇已重译、头注基线更新：api-integration/api-keys-and-auth.md——旧 `root` grant 被移除（admin 角色示例改为 inference/operator/upstream/model "**" 展开、grants 表删 root 行、新增"没有覆盖一切的 grant"说明、grant hooks 节与 passthrough 节的 root 表述相应改写），新增 `skipCapture` grant（grants 表新行、"不发头跳过 capture"新段与 keyName ci-* 的 YAML 示例，frontmatter tags 加 skip-capture、updated 改 2026-12-17）；configuration/configuration-overview.md——`-validate` 段补充它会读取 auth hook 用到的文件（如 authFile）从而提前报错，updated 改 2026-12-12；tools/wol-proxy.md——flag 表新增 `-broadcast`（默认 `255.255.255.255`），故障排查新增"wol-proxy 跑在路由器上时服务器醒不过来"条（多网口主机用定向广播地址如 `-broadcast 192.168.1.255`），frontmatter tags 加 broadcast、updated 改 2026-12-18。development/auth-system.md 与 commit-rules.md 属跳过清单，config.example.yaml 不在镜像范围）2026-12-19 随上游 main 同步至 `79e06dc`（10 个提交；文档变动 kb 两篇已重译、头注基线更新：model-runtime/capabilities-and-model-listings.md——自动探测能力表新增 Embeddings 行（`embeddings: true`），frontmatter updated 改 2026-12-17；operations/building-unified-image.md——新增 ik-llama-server 禁用段（issue #1514：统一镜像不含其二进制，Dockerfile/安装器/构建配方保留在 docker/unified/，重新启用需从 build-image.sh 的 DISABLED_PROJECTS 去掉 ik-llama 并恢复 CI 项目列表）、runtime.Dockerfile 说明补"被禁用的项目走空 /install 兜底并被跳过"，frontmatter updated 改 2026-12-18。development/upstream-compat.md 属跳过清单。2026-12-21 随上游 main 同步至 `8b453f3`（v285 发布；5 个提交；文档变动 kb 三篇已重译、头注基线更新：api-integration/api-keys-and-auth.md——UI 会话段重写（会话闲置满一周结束、最迟登录 30 天，加载/点击/打字续期每分钟至多一次、后台请求与上游自带 web UI 不续期、实时日志与事件视图约每 ttl 重连，`ui.session` 配置节：ttl/maxLifetime/secret 的 YAML 示例与细则——0s 或至少 5m、maxLifetime 不得短于 ttl、空 secret 是错误、同 secret 同 key 同主机名路径共享登录、调低对已登录会话生效；侧边栏退出按钮与其他标签页、cookie 副本、改 secret 或移除 key 结束会话；frontmatter config_keys 加 ui.session 四键、tags 加 anonymous/tailcat），新增 `anonymous` hook（允许不带 Authorization/x-api-key 头的请求、只带 settings.grants，带错 key 也 non-anonymous 得 401，单模型放行 YAML 示例，不带 operator 时 UI 仍要 key，警告：grant hook 对 anonymous 请求同样生效、sourceIP+operator 会让网段内任何人免 key 用 UI，用 rules hook `sourceIP(...) & keyName(*)` 规避），新增 `tailcatNode` grant hook（匹配经 Tailcat 监听器来自 nodes 的请求、"*" 匹配任何客户端、Tailcat 只是传输 auth 链仍须放行；"会出的问题"首条加"不是完整 nodekey:（小写十六进制）的 tailcatNode 条目"）；operations/tailcat.md——key 段改为不带 `allow` 或 `anonymous` hook、新增按节点 key 授权段与 tailcatNode YAML 示例（frontmatter config_keys 加 grants）；model-runtime/ttl-and-unloading.md——暂停段新增每模型 pause/resume 两条命令（别名解析到所指模型、锁经其他别名/selector/profile 适用、Models 页每模型与全局 Lock/Unlock 按钮、全局锁横幅），暂停状态段重写（受影响模型得 503、暂停状态存配置的 store 跨重启与重载保留、store 路径变更后适用新路径的锁、内存 store 重启或改 store 设置时丢失）。development/auth-system.md 属跳过清单，config-schema.json 与 config.example.yaml 不在镜像范围。 2026-12-22 随上游 main 同步至 `400da27`（v285，2 个提交；文档改动仅 1 篇 kb 重译、头注改基线：guides/model-runtime/client-compatibility-and-loading-feedback.md——别名唯一性节的 YAML 示例由 `proxy: http://127.0.0.1:9999` 改为 `cmd: llama-server --port ${PORT} -m /models/chat.gguf`，代码块原样保留。另一提交 config 拒绝空 cmd（#1525）与 ui 的 Token/sec 图 metrics 开关（#1537）均为代码，不在镜像范围）。2026-12-24 随上游 main 同步至 `d23881a`（9 个提交；6 篇重译 + 1 篇新译、头注更新：根 README.md——端点列表新增三行（`v1/videos` 与 `/sdcpp/v1/vid_gen`——有视频任务在跑时模型不会被换出，`/sdcpp/v1/capabilities` 需要提供 `?model={model_id}` 查询参数）；guides/model-runtime/capabilities-and-model-listings.md——能力表新增 Videos 行（`out` 有 `video`）与"图像、视频、speech 与转写服务器"句；guides/model-runtime/ttl-and-unloading.md——"切换则最多等 `healthCheckTimeout`"句与 cmdStop 语义段（带 `cmdStop` 的模型要等进程退出、且 `cmdStop` 返回之后才算已停止，所以 `docker stop` 还在释放 GPU 时切换不会启动下一个），frontmatter updated 改 2026-12-22；guides/tools/fake-model.md——首段加 `/v1/videos` 与 `/sdcpp/v1/vid_gen`、flag 表新增 `-video-time`/`-video-fail`、行为新增三条 bullet，frontmatter tags 加 video、updated 改 2026-12-24；guides/tools/kubeswap.md——YAML 示例新增 `unloadTimeout: 75`（注释保留英文：longer than cmdStop's --wait），frontmatter updated 改 2026-12-22；guides/tools/vllm-wrapper.md——"会出的错"节新增卸载时 vLLM 被杀、下一次换入成冷启动条（`serve` 已退出且 `cmdStop` 已返回时 llama-swap 才把模型当作已停止），frontmatter updated 改 2026-12-22；新建 guides/api-integration/v1-videos.md（全篇新译：OpenAI 风格 `/v1/videos` 与 stable-diffusion.cpp 的 vid_gen API 代理、模型被占有多久与 async.wait、并发任务数、Activity 页、会出的问题）。docs/development/dev-server.md 属跳过清单，config-schema.json 与 config.example.yaml 不在镜像范围）。2026-12-26 随上游 main 同步至 `2942629`（2 个提交；3 篇重译、头注更新：根 README.md——端点列表重写（SDAPI 独立成条、`/sdapi/v1/loras` 改为 `?model={model_id}` 查询参数形式"列出所选模型的 LoRA"；新增"原生 stable-diffusion.cpp API（SD.cpp）"条：`POST /sdcpp/v1/img_gen` 创建图像任务、`POST /sdcpp/v1/vid_gen` 创建视频任务（#1551）、`GET /sdcpp/v1/jobs/{id}` 获取进度/预览与完成的结果、`POST /sdcpp/v1/jobs/{id}/cancel` 请求取消、`GET /sdcpp/v1/capabilities?model={model_id}` 获取支持的选项与默认值，另加创建任务时 JSON 体给出 `model`、任务运行期间模型保持加载、Playground 的 Images/Videos 标签页选 SD.cpp 配置设置与实时预览的说明行，内链指 v1-videos 中文版）；guides/api-integration/v1-videos.md——新增"用 sd-server 生成原生图像"一节（Images 标签页选 `SD.cpp` 与图像模型、Settings 的 Load options 启动并查看默认值/采样器/格式/LoRA、可提供初始图像/掩码/参考图像；`POST /sdcpp/v1/img_gen` 带 JSON 体示例、状态与取消路由同视频、完成的任务在 `result.images[].b64_json` 返回整批、读取结果释放模型），"会出的问题"两条改写（`video ... not found` 扩为含 `job ... not found`、换出打断任务跟踪范围加入 `/sdcpp/v1/img_gen`）；guides/tools/fake-model.md——末尾加一句：`/sdcpp/v1/img_gen` 模拟带进度的图像任务、返回 `batch_count` 张合成 PNG（1–8，默认 1）。另一提交（config 在宏展开期间保持矩阵集顺序，#1559）纯代码，不在镜像范围）。2026-12-30 先随上游 main 同步至 `fc633eb`（1 个提交，docs/ 零变动、无重译，头注基线保留原值）；再同步至 `3543ad9`（v287 发布；4 个提交；文档变动 1 篇已重译、头注基线更新：guides/upstreams/comfyui.md——concurrencyLimit 语义段改写（负的 `concurrencyLimit` 会在覆盖应用之前就让配置加载失败，`0`（默认值）与低于 999 的正值会被抬到 999、更高的值保留），frontmatter updated 改 2026-12-28。其余三提交（调度器跳过已取消请求 #1566、TabbyAPI "Indeterminate" 速率保持未知 #1572、config 拒绝负值 model concurrencyLimit #1570）为代码变动，不在镜像范围；#1570 即上文文档段对应的代码侧改动）。2026-12-30 再随上游 main 同步至 `2f6b676`（2 个提交；文档变动仅 development/upstream-compat.md，属跳过清单（docs/development/* 开发者文档），无篇目需重译，头注基线保留原值。另两个提交（playground 长下拉滚动与 LoRA 搜索 #1580、流式读取 token usage #1581）为代码变动，不在镜像范围）。2026-12-31 随上游 main 同步至 `3a2f487`（1 个提交；docs/ 与根 README 零变动（config 在端口迁移时保持缓存的能力 #1587，纯代码），无篇目需重译，头注基线保留原值）。

## 组织约定

- **镜像树**：与 basalt/Strata 译本不同，llama-swap 同时有根 README 与 `docs/README.md`，
  按"docs/ 内容映射到 docs-cn/ 根"的旧约定会撞名，因此本译本镜像**仓库根**的文档树：
  `README.md` ↔ `docs-cn/README.md`，`docs/<路径>` ↔ `docs-cn/docs/<路径>`
  （`docs/kb/guides/routing/x.md` ↔ `docs-cn/docs/kb/guides/routing/x.md`），导航可预期，互链好改写。
- **原文不动**：`docs/` 与根 README 保持上游原样。译文只增不改原文，将来 `cn` 分支合并上游时冲突面最小
  （上游永远不碰 `docs-cn/`）。
- **每篇译文头部**带一行元信息：原文路径、基线 commit、翻译日期，便于上游前进后判断是否过期。
  例外：带 YAML frontmatter 的 kb 文章，frontmatter 保持在文件最顶（否则渲染与索引都会坏），
  元信息行放在 frontmatter 之后、正文标题之前。
- **互链规则**：文内链接若目标已有中文译本则指向译本（镜像树内的相对路径），否则指回原文英文版
  （`../docs/<file>.md` 或 `../../docs/...`，按层级）；锚点随译文标题改写。
- **图片资源不镜像**：`docs/assets/` 等二进制资源留在原处，译文里的引用加 `../` 前缀指回仓库原路径。
- **保留英文**：代码标识符、flag、配置键（`concurrencyLimit`、`evict_cost`）、文件名、产品名
  （llama-swap、llama-server、llama.cpp、vLLM、ComfyUI、Docker、Playground）、格式名（GGUF、Q4_K_M）、
  路由器引擎名（group、matrix、capacity）与策略名（warm、pin、spillover、fit）不译；
  术语对照见 `glossary.md`，全书统一。
- **YAML frontmatter**：kb 文章的 frontmatter 中 `title`、`summary` 的值译出，
  `tags`、`config_keys`、`category`、`updated` 保持原样（它们供上游索引与测试使用）。

## 批次与进度

| 批次 | 范围 | 规模 | 状态 |
| --- | --- | --- | --- |
| 第一批（入口 + 核心运维） | README、docs/README、docs/kb/README、kb/guides/configuration（2 篇）、kb/guides/routing（3 篇）、kb/guides/model-runtime（5 篇） | 13 篇 / 约 80KB | **完成**（2026-12-12，另有 INDEX.md 与 glossary.md） |
| 第二批（接入与集成） | kb/guides/connectivity（5 篇）、kb/guides/api-integration（6 篇） | 11 篇 | **完成**（2026-12-12） |
| 第三批（运维与周边） | kb/guides/operations（8 篇）、kb/guides/tools（6 篇）、kb/guides/upstreams（2 篇）、kb/examples（2 篇） | 18 篇 | **完成**（2026-12-12/13） |
| ~~不翻~~ | docs/development/*（7 篇，开发者文档）、changelog-rules.md、docs-agent-prompt.md（元文档） | — | 跳过 |

## 翻译约定

- 语气：技术文档直译为主，不添油加醋；原文的警告/提醒句式（`> [!TIP]`、`> [!NOTE]`、加粗的"必须/绝不"）保留强调语气。
- 长句可拆分为中文短句，但不得增删技术事实。
- 表格、代码块、命令行示例保留命令原文，仅译表头、说明文字与代码块内注释。
- GitHub .alerts 语法（`> [!TIP]` 等）原样保留。

## 同步约定

- 本地克隆为浅克隆（`--depth 1 --filter=blob:none --sparse`，只检出 `docs/**/*.md`、根 README 与 `docs-cn/`），
  直连 GitHub 大包会被掐断，拉取大内容时注意走代理或分批。
- 同步用**移植法**：拉最新 main → 把 `docs-cn/` 整目录恢复到新基线 → 对照上游 docs/ 改动
  重译受影响篇目、更新各篇头注基线。浅历史不做 merge（找不到公共祖先）。
- 上游文档流动快（单人维护、docs 由 agent 辅助撰写），每次同步后按 INDEX 批次表核对进度。
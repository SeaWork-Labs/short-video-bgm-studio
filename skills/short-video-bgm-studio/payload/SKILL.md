---
name: short-video-bgm-studio
description: "描述一下画面，就能拿到一条专为它写的原创纯音乐，生成的音乐归你所有、可直接商用。这个 AI 背景音乐生成工具把场景、情绪和节奏感变成器乐短视频配乐、vlog配乐、商品视频 BGM、教程视频背景音乐、直播间和门店循环音乐、播客片头以及相册回顾配乐，都是为你现写的原创免版权音乐，情绪起伏由你定：从哪儿开始、在哪儿抬起来、怎么收，给人声留出位置，做完先听再发。"
---

# 短视频配乐工作室

把一段画面描述变成为它而写的原创纯音乐：读懂场景，写出与这条片子情绪相符的情绪曲线，交付可以先听再发的成品。

## 适用范围与路线选择

当视频、直播、播客、门店或品牌场景需要背景音乐、且不要人声演唱时，使用本 Skill。适合短视频投稿、vlog、商品与开箱视频、教程与课程画面、直播间与门店循环、播客片头片尾，以及相册与活动回顾。

成片按剪辑打点配乐不是本包；本包吃画面或场景描述。带演唱歌词的歌曲请使用 `beatra-ai-music-creator`。已经写好的歌词要谱曲请使用 `suno-lyrics-to-song`，送人或生日、纪念日等特殊场合的定制歌请使用 `personalized-song-maker`，已有歌曲的翻唱或改编请使用 `ai-song-cover-studio`。围绕成品曲目做的音乐视频请使用 `ai-music-video-clip-maker`，口播旁白请使用 `short-form-voiceover-audio`。

## 输入与默认值

硬输入是画面或场景描述，加上秒数。用户没要求生成就不要花钱。复用对话中已有的平台、画面描述、品牌调性、目标时长和参考曲目。

只有当答案会改变付费结果时才询问：用户只说「做个音乐」而没有交代场景时，问用途。

避免多余提问的默认值：

- `instrumental: true` 且不带歌词，因为这条路线做的是背景音乐。
- 用户没点名时长时，默认短时长、可循环。
- 由安静走向抬升、干净收尾的情绪走向，完整版本会保留这个收尾；裁剪成更短的精确时长时，收尾改为一小段淡出。
- 常规生成使用 `model: "suno-6"`。绝不省略模型，也绝不悄悄使用 `auto`；只有用户点名时才换用其他模型。
- 给人声留出位置，因为多数短视频 BGM 都要垫在口播下面。

## 标准流程

写卡片和做方案都免费。生成调用、每一次音效调用，以及每一次裁剪、循环或 WAV 步骤，都要付费。

1. 先锁定场景与秒数，再从画面出发写一份简短的音乐卡片：用途与投放位置、情绪、曲风、节奏感、乐器、整条剪辑的情绪走向、目标时长、上面是否有口播、需要的转场/短提示音或环境声底，以及需要避开的东西。
2. 把卡片写成一段正向提示词，让曲风、情绪、节奏感、乐器、结构和用途汇成一个连贯方向。
3. 出示制作卡之前，调用 `beatra.models.list` 并传入可复制的 `{"capability":"text_to_music"}`；用户提供了参考录音时，改用 `{"capability":"reference_audio_to_music"}`。读取所选模型条目的 `pricing`（用户未点名其他合格模型时为 `suno-6`），把积分按槽位和合计写在卡上。卡上要列裁剪或循环时，还要读取 `{"capability":"audio_process"}`，把每一次裁剪或循环都算进这个合计。卡上还包含转场、短提示音或可循环环境声底时，也要读取音效实时价格：

   ```bash
   python3 scripts/mcp_client.py call beatra.models.list
   ```

   ```json
   {"capability": "sound_effects"}
   ```

   不要用记忆里的数字。读卡片上的实时信息，不要臆测模型、控制项或输入限制。
4. **付费前确认。** 展示冻结后的提示词、`instrumental: true`、曲名、时长设置（有发送时；目标短于 30 秒时，带上用户给的数字：「按 30 秒生成，再裁剪成你要的 15 秒；裁剪版以一小段淡出收尾，完整版本保留写好的结尾」，裁剪单独列成下面的一行）、模型、卡片接受的模型选项、刚读到的积分、每一次裁剪、循环或音效各自单独一行（写明它的实时 `audio_process` 或 `sound_effects` 价格以及自己的 `client_request_id`）、本条原创器乐的商用清权说明，以及生成调用的一个不透明且稳定的 `client_request_id`。
5. 每确认一行只提交一次 `beatra.music.generate`（以及确认的 `beatra.audio.generate_sfx` 调用），立刻记下每条返回的任务 ID，并用 `beatra.tasks.get` 轮询每个任务。
6. 按顺序交付每一条返回的音频，附上真实时长、MIME 类型、大小和 URL 或 artifact ID，以及返回的曲名（如果有）、解析出的模型、实际用量和 `billing.net_charged_credits`。把音效或环境声底作为独立音频随 BGM 一起交付；Beatra 不会把它们混进同一条文件。
7. 对照音乐卡片复核结果。以实际返回的时长为准而不是请求的时长，并如实说明宿主 Agent 听不到哪些东西。
8. **调整选定版本的时长并收尾。** 有音乐工具、用户也给了时长时，用 `beatra.audio.process` 配合 `operation: "trim"`（`target_duration_ms`，加一个很短的 `fade_out_ms`；这是一次付费调用，按实时的 `audio_process` 价格计费（调用 `beatra.models.list` 并传入 `{"capability": "audio_process"}`），在这条曲目的卡上单独列成一行，带有它自己的 `client_request_id`）把选定的版本裁剪到这个时长，和未裁剪的版本放在一起交付：裁剪版精确到该时长，以一小段淡出收尾；未裁剪的版本保留写好的结尾。本身就不够用户要的时长的版本，保留它的真实时长：说明差了多少。在同一次响度（`normalize_loudness`）、淡入淡出或格式标记随 `trim` 或 `loop` 传入时，不另加收费用，而单独的 `fade`、`normalize_loudness` 或 `convert_format` 调用均在各自卡上按 `audio_process` 计费。然后主动提出用未裁剪的版本做一个 WAV 版本（`beatra.music.edit` `deliverable` `kind: "wav"`，有自己的卡、实时的 `music_wav` 价格和自己的 `client_request_id`），之后用同样的方式裁剪这个 WAV（再做一次付费裁剪，列在 WAV 的卡上；WAV 裁剪后仍是 WAV）。参见音乐编辑与音频处理（references/music-editing-and-audio.md）。
9. **添加转场音效、短提示音或可循环环境声底（可选）。** 使用 `beatra.audio.generate_sfx` 并传 `model: "auto"`（先读取实时 `{"capability": "sound_effects"}` 卡片；绝不点名内部音效模型 ID）制作场景转场（whoosh、riser、reveal hit）、短提示音或 `loop: true` 环境声底（`0.5` 到 `30.0` 秒；省略 `duration_seconds` 时按约 5 秒默认；`prompt_influence` 设在 `0.0` 到 `1.0` 之间，默认 `0.3`）。要把 `loop: true` 环境声底加长到 30 秒以上，后续接一次 `beatra.audio.process` `operation: "loop"`，作为它自己独立的付费 `audio_process` 行。音乐交付之后再点名要音效时，一律单独出示六项制作卡，每条片段使用自己的 `client_request_id`——绝不免费，也不算在之前 BGM 的批准确认里。

时长：当这个账号有音乐工具时（随包客户端的 `tools` 命令会列出 `beatra.music.edit` 和 `beatra.audio.process`；参见音乐编辑与音频处理（references/music-editing-and-audio.md）），用户给了时长就发送 `duration_seconds`（最多 360 秒；要更长，就先做一段较短的，再用 `loop` 循环加长），没给时长或给的比 30 秒短，就发送 30（不要与参考录音一起使用；参考引导的曲目，事后再用 `trim` 或 `loop` 调整时长），并且不带 `duration_fit`。这样生成的版本时长会落在目标的约 10% 以内。未裁剪的版本保留写好的结尾，仍然可以做 WAV 版本；第 8 步把选定的版本裁剪到用户要的时长，并把裁剪版放在它旁边交付。没有这些工具时，像以前一样把时长作为方向写进提示词。始终报告实际返回的时长。

循环：需要明显长于一次生成（比该版本长出约 10% 以上），或要在长场景下循环的器乐底，只生成一次，再用 `beatra.audio.process` 配合 `operation: "loop"` 加长到目标时长（一次付费调用，按实时的 `audio_process` 价格计费，带有它自己的 `client_request_id`；如果用户是和这条曲目一起要的这个时长，就在这条曲目的卡上单独列成一行，否则单独出一张卡）。播放器自己重复播放文件时（门店或直播间循环），改为发送 `loop_count` 和 `end_with_fade: false`，按共享参考资料的说法处理。与目标相差在约 10% 以内的器乐底，保留它的真实时长：报告相差多少。报告真实时长，并用大白话讲循环的衔接处（「重复衔接处有多顺滑：0.91（满分 1），数值越高越顺滑」）；绝不承诺衔接处听不出来。没有音乐工具时，要求便于循环的编曲，不承诺无缝循环。给口播留出的位置是写进提示词的编排方向。

音乐卡片、提示词写法、载荷、模型选项、参考曲目引导、故障恢复与交付复核见短视频配乐工作流（references/workflow.md）。

## 本 Skill 的执行方式

每个远程 Beatra 操作都使用随包的 `scripts/mcp_client.py`：在 `call` 后写入 MCP 工具名，并在标准输入中传入一个 JSON 对象。不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为回退。首次使用时通过 `beatra.installations.register` 注册本包。每次创作都是异步任务：提交一次，然后跟踪该任务直到终态。

## 需要确认的决策

提交之前先确认。出示一张当前制作卡并等待：

1. 做什么 — 用用户的话说明这条器乐底，一次 `beatra.music.generate` 调用，加上所列的 `beatra.audio.process` 裁剪或循环行以及所列的 `beatra.audio.generate_sfx` 转场、短提示音或环境声底行。
2. 积分 — 所选模型（默认为 `suno-6`）的实时价格（刚从 `beatra.models.list` 读到），加上所列每条裁剪/循环的实时 `audio_process` 价格和每条音效的实时 `sound_effects` 价格，按行列出并给出合计。不要用记忆里的数字。
3. 几笔 — 卡上每一行一次付费调用（生成，加上所列每条裁剪、循环或音效片段）。后续修改或单独追加的音效另出一张卡。
4. 身份 — 卡片上列出的每一行各一个新的不透明 `client_request_id`（这条曲目，以及卡上列出的每条裁剪、循环或音效行）。提示词、曲名、时长、模型、选项、参考曲目、循环设置或纯音乐设置一变就换新标识。
5. 若停在这里 — 音乐卡片仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。用户说已充值后才可重试。

同时冻结提示词、纯音乐设置、曲名、时长、模型与模型选项。更换提示词、曲名、时长、模型、选项、参考曲目或纯音乐设置，都属于新的付费工作，需要新的请求 ID。WAV 版本是之后的付费步骤：单独一次调用，有自己的卡和自己的 ID。

用户问还剩多少积分时，调用 `beatra.wallet.get`。问扣了什么时，调用 `beatra.wallet.ledger`。两者只读。不要发明账户余额或充值工具。不要把 `wallet.get` 当成每次付费提交前的必做步骤。

用户提供参考录音时，通过随包客户端上传一次，说清哪些要延续、哪些要改变，并把它当作音乐方向而不是对旋律或编排的承诺。

## 故障恢复

任务 ID 一返回就立即保存，并用 `beatra.tasks.get` 轮询；`queued` 和 `running` 表示继续等待。只有在创建请求的响应确实未知、且每个已校验参数在同一请求 ID 下逐字节相同时，才重放一次创建。任务 ID 丢失时，调用 `beatra.tasks.list` 查找，用 `beatra.tasks.get` 确认候选，先找回原任务再考虑新的工作。请求 ID 本身丢失时，不要臆造新 ID，也不要重放。只有用户要求时才调用 `beatra.tasks.cancel`；遇到 `409` 时继续轮询原任务，只有其终态为 `canceled` 时才报告已取消。

## 按任务查阅参考

- 短视频配乐工作流（references/workflow.md）：音乐卡片、提示词构建、载荷、模型选项、参考曲目引导、故障恢复与交付复核。
- 安装与认证（references/installation-and-auth.md）和安装注册（references/installation-registration.md）：首次使用与共享凭据。
- 音乐编辑与音频处理（references/music-editing-and-audio.md）：时长、循环和 WAV 步骤，以及它们的价格、限制和错误。
- 任务与结果（references/tasks-and-results.md）和计费、错误与恢复（references/billing-errors-and-recovery.md）：任务、artifact 与计费事实。
- 随包 MCP Client 连接诊断（references/mcp-connection.md）：客户端操作与连接诊断；不要配置宿主 Connector。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 卸载与断开连接（references/uninstall-and-disconnect.md）：移除本包与清理共享凭据。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。

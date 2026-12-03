# 发布与验收

`main` 是协作和发布基线。功能分支向 `main` 提 PR，测试通过再合并。不要部署未提交工作目录，不把远端 PR 状态等同于线上版本。历史文档中带日期的部署记录仅代表当时状态。

统一发布入口（默认只检查）：

```sh
python scripts/release.py --project YOUR_RAILWAY_PROJECT
python scripts/release.py --project YOUR_RAILWAY_PROJECT --deploy
```

脚本要求远端当前 `main` 的 `test` 与 `hermes-contract` 均成功，只打包该提交，写入 `release.json`，不包含未提交文件或本地密钥。上传后必须确认 Railway deployment `SUCCESS`、`/healthz`、容器内 `release.json` 和非敏感业务状态。具备 GitHub Write 不自动意味着具备 Railway 发布权限。当前是可核验的人工触发发布入口，不声称已经配置 GitHub 自动部署凭证。

## 早报与监控

`NEWS_OFFICER_DAILY_READER_MODE=true` 为当前默认：每个日报任务、每个收件人只冻结一条消息。正文保留不带简介标签的单句介绍、编号要点与已编译文档及收听链接，不显示推荐理由或阅读建议；不显示扫描统计、缺稿队列、过滤数量或重复免责声明，技术状态留在数据库和日志。日期只放在消息标题，独立送达监控同时兼容旧标题和新标题。阅读版不显示功能更新；非阅读版仅在显式设置 `NEWS_OFFICER_DAILY_RELEASE_NOTES=true` 时，于首份符合日期的日报附带更新。

### 日报收件人白名单

| 变量 | 默认 | 作用 |
| --- | --- | --- |
| `NEWS_OFFICER_DAILY_CHAT_IDS` | 空 | 逗号分隔的 `oc_` 群 ID。设置后只向这些群发送日报；订阅表中的私聊 open_id、`FEISHU_USER_OPEN_IDS` 种子、私聊 `subscribe` 命令写入的条目、不在名单内的群，以及已冻结在旧 `daily:recipients` 快照或 outbox 里的旧 open_id，都不会收到日报，也不会收到文档链接通知（文档任务发送前会按白名单重新校验）。为空时回退为全部有效订阅，并在每个日报任务记录一次 WARNING。 |
| `NEWS_OFFICER_DAILY_REQUIRE_CHAT_IDS` | `false` | 设为 `true` 后，白名单为空或没有有效 `oc_` ID 时，日报任务抛出 `RuntimeError` 并且不发送，不回退订阅表。默认 `false`，因此在设置环境变量前先部署代码不会让日报静默。建议先设置 `NEWS_OFFICER_DAILY_CHAT_IDS`，确认后再打开此开关。 |
| `NEWS_OFFICER_DAILY_RELEASE_NOTES` | `false` | 设为 `true` 才会在非阅读版日报中附带功能更新；阅读版始终省略。 |

`NEWS_OFFICER_WATCH_CHAT_ID`（GitHub 独立送达检查读取的群）与 `NEWS_OFFICER_DAILY_CHAT_IDS`（日报实际发送的群）是两个互相独立的设置，不会自动同步；应让前者出现在后者之中。白名单未设置、必填却缺失，或监控群不在白名单内时，`python -m news_officer.operations` 的输出带 `warnings` 字段，服务日志以 WARNING 记录；GitHub 检查在把这三个变量以仓库变量镜像（可选）后，也会输出非致命 `::warning::` 注释与 JSON `warnings`，不改变退出码。注意 GitHub 检查读不到 Railway 环境变量，只能依据镜像值。

独立送达检查同样遵循 `NEWS_OFFICER_DAILY_TIME`：工作流从仓库变量 `NEWS_OFFICER_DAILY_TIME` 读取（未设置时为 08:30），需与 Railway 保持一致。其 cron 固定在北京时间 09:17；若把日报时间改到约 08:30 之后太多，需同步调整 cron，否则检查会在 `not_due` 阶段直接通过。

阅读版停用半小时一次的补充摘要广播。未取得全文的关注节目仍保留，每个早报处理新节目后，再按既有预算补抓最多 12 期到期旧节目，成功项并入同一条日报并注明旧节目发布日期。精选文档在摘要日报送达后按节目独立编译，不延后正文。生成、回读和授权通过后更新原日报链接。`NEWS_OFFICER_DAILY_DOCUMENT_MAX_ATTEMPTS` 默认 3，按文档 revision 持久化计数，覆盖精读、翻译、写入和授权；超过上限或同日截止后标记 failed 并进入 operations warnings。同事主动 @ 请求的文档仍回复原消息。来源失败时后台重试，不在群里叠加故障提示；独立异常私信监控继续工作。超出单条平台容量时拒绝发送多段并触发故障处理，不静默截断。

关闭 `NEWS_OFFICER_PODWISE_DISCOVERY` 会停止热门榜/主题词/频道目录扩展发现，并暂停历史 `podwise:` 扩展候选的自动补抓，不删除其归档。关注列表仍走 RSS 和现有全文解析链路，聊天中的主动搜索也保留。扩展发现与全文获取共用凭证和限流闸门，每轮最多约百个频道加主题分页，属于限流压力来源；关闭它不代表服务端绝不会再次限流。

`NEWS_OFFICER_DAILY_PREPARATION=true` 时，定时早报前两小时开始一轮最多 12 期的预处理，与日报共用单个处理 worker，避免共享 provider 状态并发冲突。获取/评级结果可缓存；模型、提示词或证据版本变化不复用预处理缓存，已经冻结的原稿摘要版本仍按原有不可变归档规则保存。每期开始前检查 8 分钟处理预算，但不能打断已在进行的外部请求；过时的准备任务不在早报前 30 分钟重新开始。准备任务不发消息、不创建文档、不消耗功能公告。

这能减少早报时重复处理，不是严格按 `NEWS_OFFICER_DAILY_TIME`（默认 08:30，可配置）截止的独立采集/组装架构。早报仍需处理最新候选；完整架构拆分需另做持久化候选调度和截止时间测试。

```sh
python -m news_officer.operations --db /data/news-officer.sqlite3
```

状态区分未到时间、处理中、部分发送、全部发送和超时。计划时间后 45 分钟仍未完成则记录业务错误；统计待全文数量与超过 72 小时积压，不输出原文、用户标识或凭证。服务每分钟检查、仅状态变化时写日志。此检查不触发进程重启，避免反复打断工作。Agent 的 `get_delivery_health` 也可读这些统计。注意：这些检查随容器一起停机，不能单独承担停机告警。

### Railway 之外的送达检查

`.github/workflows/delivery-watchdog.yml` 每天北京时间 09:17 在 GitHub Actions 检查飞书群里的实际日报。GitHub 调度可能延迟，不是实时可用性 SLA。仅识别已配置应用发送、当天日期的正式日报；不会把群友转发、旧日报或补充摘要当作当天送达。分页不完整、无权限或网络失败都标记为“检查失败”，而非断言未发送。只核验日报主消息，不替代应用内部的全文覆盖与全部分段完整性检查。

沿用仓库已有 `FEISHU_APP_ID` / `FEISHU_APP_SECRET` Secrets；群和告警接收人分别配置为仓库变量 `NEWS_OFFICER_WATCH_CHAT_ID` / `NEWS_OFFICER_ALERT_OPEN_ID`，不写进代码。正常时不发消息；异常仅私信已获授权的接收人。手动执行默认只读，可指定日期检查历史；不允许对历史日期发告警。工作流重跑不重复私信。飞书认证本身失败时无法私信，GitHub 检查保持失败，需维护人启用 Actions 失败通知。

### Podwise 限流与恢复

发现、全文读取和对话共用按凭证隔离的请求闸门：单请求串行，结束后至少间隔 1 秒。收到 429 不立即重试；优先遵循 `Retry-After`，至少冷却 5 分钟，连续探测仍失败则延长至 80 分钟，服务端要求更久时最长遵循 24 小时。冷却写入 SQLite，重启不能绕过。待全文保留到冷却期后再查，官网/归档仍可成功返回；绝不把限流误当作没有更新，也不降低完整全文校验。

历史全文每批最多 12 期，剩余保留；新的正式日报优先于旧补抓任务。调度器不会在已有补抓等待/运行时继续堆同类任务。付费转写 POST 仍不自动重试。

2026-10-08 恢复检查确认：Railway 拒绝重新部署，返回 `Your trial has expired. Please select a plan to continue using Railway.` 此阻塞必须由账户所有人选择套餐解决；不能通过重启脚本绕过，也不自动购买。恢复时先核验原持久卷与版本，再看 outbox 回执；未接收的群消息需通过历史记录明确补查，不能声称 WebSocket 会自动补齐停机期间事件。

### 经授权补发与消息恢复

`python -m news_officer.recovery daily --date YYYY-MM-DD` 默认只预览。明确要补发时，在子命令前加 `--execute`。只接受最近七天内的过去日期，复用原 `daily:日期` 去重键；已有任务不会另造重复日报。任务使用原定投递时间（`NEWS_OFFICER_DAILY_TIME`，默认 08:30）截止的 24 小时窗口，而不是拿当前新节目冒充旧日报，正文标记“停机补发”。

`python -m news_officer.recovery mentions --chat CHAT --start 带时区的ISO时间 --end 带时区的ISO时间` 同样默认预览。它只扫描既有研究群白名单，以机器人真实 open_id 精确识别 @，并保留同事身份、原消息 ID 和引用线程。加 `--execute` 后才把遗漏消息交给正常 Agent worker；已有任务不重复创建，历史失败任务列出供复核，不盲目重放。扫描近七天根消息及其线程，不能保证找出更老根消息下的新回复；权限失败或分页超限时不部分提交。

飞书接口可能把旧的 `im:message.history:readonly` 列为可用权限，但开发者后台未必提供。后台可申请的 `im:message:readonly`（应用身份，获取单聊、群组消息）满足基础读取权限。**读取群历史还必须额外开通 `im:message.group_msg`（获取群组中所有消息，敏感权限）**；只开前一项会继续返回 `230027`。`im:message.group_at_msg` 只允许接收群内 @ 事件，不能替代历史读取权限。所有者必须了解较宽的数据范围并确认开通，必要时发布；不能用用户身份授权代替应用身份授权，也不需要额外申请 `.include_bot:read`。恢复工具仍只扫描已配置群和指定停机窗口，仅重放精确 @ 当前机器人的用户消息。

验收必须使用云端应用身份实际调用群历史接口，再检查已发送消息的回执；后台显示已开通、健康检查成功都不能代替该验收。权限要求参见[飞书获取历史消息文档](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/list)。

## 对话验收

CI 覆盖引用归属、公司/嘉宾检索、会话隔离、同事群聊准入、不可编造操作和丢回执重试。另运行：

```sh
PYTHONPATH=src python scripts/evaluate_conversation_cases.py
```

此脚本调用真实模型，但用合成全文与隔离数据库，回放同事问候、引用“这篇”、连续追问、偏好登记、需求登记和上线状态追问。绝不连接飞书发消息，不代表实际群聊端到端验收，也不能替代真实播客事实核验。需要人工阅读输出，不能只看自动分数。已有 `smoke_episode_discovery.py` 等脚本用于真实来源的 opt-in 验收，勿在 CI 自动消耗生产额度。

## 可验证备份

```sh
python -m news_officer.backup --db /data/news-officer.sqlite3 --memory /data/podcast-memory --output /data/backups/UNIQUE_SNAPSHOT
python -m news_officer.backup --output /data/backups/UNIQUE_SNAPSHOT --verify-only
```

通过 SQLite 在线备份取得一致性快照，保留文字稿历史文件，再依快照重建阅读索引。进行数据库完整性和文件 SHA-256 验证。目标必须是新的专用目录；不覆盖在线库、不自动删除旧备份。数据库含私聊与群聊状态，目录权限为私有，禁止上传公开仓库。

恢复演练应将备份复制到隔离目录，复验 hash 与 integrity_check 并抽查全文，然后才规划生产切换；不能直接把备份文件覆盖运行中的 SQLite/WAL。`/data/backups` 仍在同一持久卷上，**不是异地灾备**。异地存储、加密密钥、保留周期以及费用需另行配置并定期演练；当前不假装已经具备。

## 发现观察池

关键词可以通过 `NEWS_OFFICER_DISCOVERY_TOPICS` 配置，仍受总扫描预算约束。列表外频道在 30 天内有两期不同的“值得看全文”或更高内容后，其已核验 Podwise 频道编号进入最多 20 个观察目录；后续继续检查日期目录。重复处理同一期不累计次数，过期自动退出。此观察池不改正式订阅，不执行 Podwise follow 或付费转写。

### Free YouTube transcript fallback

YouTube captions use this order: transcript API (direct, or
`YOUTUBE_TRANSCRIPT_PROXY_URL` when configured), transcript API through rotating
free public proxies, existing yt-dlp captions, then existing read-only Podwise
lookup. Podwise processing and credit safety are unchanged. No paid proxy/service
or local transcription is used. Successful API and yt-dlp steps are logged without
proxy URLs or credentials. Existing duration, coverage and text checks still apply.
English manual captions are preferred, then generated English; the existing
English/Chinese language fallback remains available.

Free rotation is enabled by default. Configuration:

| Variable | Default |
| --- | --- |
| `YOUTUBE_FREE_PROXY_ENABLED` | `true` (`false`, `0`, `no`, `off` disable) |
| `YOUTUBE_FREE_PROXY_LISTS` | proxifly HTTP, TheSpeedX HTTP, monosans HTTP and SOCKS5 raw GitHub lists; comma-separated override |
| `YOUTUBE_FREE_PROXY_WORKERS` | `32` |
| `YOUTUBE_FREE_PROXY_REQUEST_TIMEOUT` | `8` seconds per HTTP request |
| `YOUTUBE_FREE_PROXY_MAX_CANDIDATES` | `300` |
| `YOUTUBE_FREE_PROXY_TOTAL_BUDGET` | `120` seconds, including list downloads |

Invalid numeric values fall back to defaults. Lists are deduplicated and shuffled;
up to 32 successful proxies are remembered in process and tried before downloading
lists next time. Restarting clears this memory. The first validated success wins;
queued work is cancelled and active requests finish under their timeouts. TLS
verification stays enabled, including SOCKS requests. Blocked IPs and proxy errors
try another candidate. Disabled/missing transcripts and unavailable videos stop
API rotation and fall through to yt-dlp and Podwise. Free proxies are unreliable;
exhausting the budget returns to the existing fallback/retry behavior.

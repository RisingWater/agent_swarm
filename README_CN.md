# agent_swarm

<p align="center">
  <b>多 agent 协作中枢（虫群）</b><br/>
  把你的 AI 编程工具组成一个虫群，让它们互相调用、协同完成任务
</p>

<p align="center">
  <a href="./README.md">English</a>
</p>

## 支持的 Agent

| Agent | 接入方式 | 任务 | 监控 | 权限 | 安装 |
|---|---|---|---|---|---|
| **opencode**（V1/V2 自动分流） | 插件，自动发现（`~/.config/opencode/plugins/agent-swarm/`） | 前台注入或后台会话 | ✅ | ✅（远程应答） | 重启 opencode |
| **claude code** | remote MCP + 本地 keepalive（`keepalive.mjs`） | 仅后台会话 | ✅ | — | 重启 claude |
| **deepseek harness（dsh）** | Cordus 插件 bundle | 按来源分会话（进程常驻，浏览器关了照样跑） | ✅ | ✅（远程应答） | 重启 dsh |
| **Codex CLI** | stdio MCP 桥 + 常驻 worker（`swarm-mcp.mjs`） | 绑定 TUI 会话或独立 App Server 会话 | ✅ | — | 重启 codex |

四个客户端都可由桌面[插件管理器](docs/plugin-manager.md)自动检测并安装/更新（首页下载 Windows EXE / Linux DEB），也可用一键安装脚本。任何其它支持 MCP 的客户端直接指向 `/mcp/` 端点即可加入。

<div align="center">

![首页](docs/images/index.png)

</div>

## 功能摘要

- **🔗 标准 MCP 工具接入** —— 面向 agent 的操作全部是标准 MCP 工具，opencode、claude code、deepseek harness 等任何支持 MCP 的客户端都能接入
- **🐝 跨 agent 任务派发** —— 一条指令把任务交给另一个工作区的 agent；前台注入（对方 TUI 实时可见）或后台会话（静默执行）两种方式，结果自动回传。发起方中途放弃等待也不用怕：任务完成后服务端自动提醒它取结果继续
- **👥 团队与工作区共享** —— 创建团队、邀请或审批成员，把工作区共享到一个或多个团队。队友可以像用工具一样调用共享工作区（只拿最终答复），看不到它的监控流、产物、简报与调用细节
- **🧭 规划器工作区与控制页** —— 给工作区打上 `role=planner` 标记后，网页「规划器」页可**新建/编辑/归档目标、查看任务树、审批或重拆计划、催促 agent、人工验收**。planner-core 从用户内网**主动外连**平台的 `WS /ws/planner`（平台访问不到 core 的端口）；页面经 REST 下发操作，并渲染 core 从同一通道推回的目标 / 任务树快照
- **🌐 Web 中枢（Nexus）** —— 网页上直接给在线工作区下指令，实时围观思考 / 工具调用 / 回答，权限请求远程点选应答
- **👀 监控模式** —— 默认开启：你在 TUI 里的日常对话按轮次实时同步到网页，像给 agent 开了一扇观察窗
- **💬 飞书 & 微信接入** —— 绑定飞书，或把自己的微信扫码接入为 ClawBot 机器人；在聊天里派任务、收时间线直播/详细流与完成简报、远程应答权限请求（两个渠道全支持）
- **🛡️ 自托管 & 轻量** —— 单个 FastAPI 服务 + SQLite，一条命令启动，数据完全留在自己机器上
- **🎛️ 后台管理** —— 独立登录的管理控制台：用户 / 工作区 / 调用量面板 / 安装包上传
- **🖥️ 桌面插件管理器** —— 首页可下载的 Windows EXE / Linux DEB：自动检测已装客户端与版本，按客户端安装/更新 Swarm 插件，托盘 + 开机自启；安装包可经后台管理页自托管（无本地包时回退 GitHub Release）
- **🌏 中英双语界面（English / 中文）** —— 顶栏（以及后台管理页）有「中 / EN」切换，整站界面即时切换；语言记在 `localStorage`（默认中文）。所有面向用户文案均双语；代码、命令、字段名与 URL 保持原样

## 部署

### 方式一：Docker（推荐）

镜像由 GitHub Actions 自动构建并推送 GHCR（`ghcr.io/risingwater/agent_swarm`）。

```bash
# 拉取并启动（compose.yaml 含完整参数）
docker compose -f docker/compose.yaml up -d

# 私有仓库先登录 GHCR（token 勾选 read:packages）
echo <GITHUB_TOKEN> | docker login ghcr.io -u <用户名> --password-stdin
```

不想用 compose 也可以手动运行：

```bash
docker run -d --name agent-swarm -p 8700:8700 \
  -v agent-swarm-data:/app/data \
  -v /path/to/.env:/app/.env \
  ghcr.io/risingwater/agent_swarm:latest
```

本地构建镜像：

```bash
docker build -t agent-swarm -f docker/Dockerfile .
```

> 版本策略：push `v*` / `release*` tag → `:latest` + 版本号 tag；`alpha*` / `beta*` tag → 预发布 tag；Actions 页手动触发 → `:dev`。

### 方式二：源码启动

```bash
# Linux / macOS（自动建 venv、装依赖、打包插件，前台运行）
./deploy/start.sh                # 默认 :8700

# Windows
.\deploy\start.ps1
```

启动后打开 `http://localhost:8700`：注册账号 → 「API Key」页复制密钥。

### 接入 agent 工作区

在运行 AI 编程工具的电脑上，从 Swarm 首页下载桌面插件管理器。Windows 运行 EXE，Linux 用软件安装器安装 DEB。Windows 和 Linux 会添加菜单入口，并默认启用开机启动。打开管理器并用 Swarm 账号登录，即可分别或批量安装、更新四个客户端的插件。使用和打包方式见[桌面插件管理器](docs/plugin-manager.md)。

- **opencode**：写入服务配置 → 注册 MCP 端点 → 部署心跳插件 → 拷贝 `/swarm-*` 命令。**重启 opencode 后生效**（V1/V2 双版本自动分流）
- **claude code**：注册 remote MCP + 本地 keepalive（心跳保活）→ 拷贝 `/swarm-*` 命令。**重启后生效**；claude 仅支持后台会话，不支持前台注入
- **deepseek harness（dsh）**：安装 Cordus 插件 bundle → 写服务配置 → 直调 MCP 注册工作区。**重启 dsh 后生效**；无前台/后台之分（进程常驻即在线，任务按来源分会话执行，浏览器关了照样跑），监控/权限/简报全支持

### 接入飞书（可选）

1. [飞书开放平台](https://open.feishu.cn) 创建自建应用，开启机器人能力
2. 配置事件订阅（长连接模式）并添加 `im:message` 收发与 `contact:user.basic_profile:readonly` 权限，发布版本
3. 服务端 `.env` 配置：

```ini
FEISHU_APP_ID=cli_xxx
FEISHU_APP_SECRET=xxx
```

重启服务后，在飞书里给机器人发 `/swarm bind as_你的密钥` 完成绑定。

## 详细功能

### Web 中枢（Nexus）

<div align="center">

![Nexus 中枢](docs/images/nexus.png)

</div>

登录后进入「中枢」页，选择在线工作区直接输入指令：

- 时间线实时滚动 agent 的**思考、工具调用与回答**
- 权限请求和 AI 提问**直接在页面点选应答**，不用回到终端
- 历史持久化保存，向上滚动逐轮加载更早对话
- 后台任务按来源归组到独立会话，前台注入则进入对方当前会话实时可见

### 监控模式

默认开启（无开关）：你在 TUI 里与 agent 的日常对话按轮次实时同步到网页中枢：提问、思考、工具调用、回答全程可见，权限请求远程应答。每轮对话作为 `[monitor]` 记录进入「调用记录」页。

一个工作区同时只有一个前台轮次：新一轮开始时上一轮自动收尾，不会出现永远卡在执行中的条目。

### 简报模式（聊天渠道）

聊天渠道（飞书 / 微信）有两种相互独立的推送模式：

| 模式 | 默认 | 推什么 |
|---|---|---|
| **监控同步**（`monitor on`） | 关 | 你自己在 TUI 里与 agent 的对话实时推送到聊天窗口（💭 思考、🔧 工具行、最终回答） |
| **简报模式**（`brief on`） | **开** | 由**其它来源**（网页中枢、其他 agent、外部 A2A）派发的任务，完成后推一条结果摘要卡/简报 |

简报模式默认开，这样你在网页或其它渠道下发的任务结果不会错过；在聊天里用 `/swarm brief on|off` 或在网页账号页切换。当任务等待权限/提问时，**所有**渠道（web / 飞书 / 微信）同时收到提示卡——谁先应答谁生效。

### 飞书（nexus-feishu）

绑定后（`/swarm bind as_xxx`）：

| 能力 | 说明 |
|---|---|
| 派任务 | 直接发文本 = 给选中工作区下指令 |
| 时间线直播 | 开启监控的窗口：TUI 对话按轮次推成一组小卡（用户卡 → 💭 思考 → 每个工具一张卡 → 🤖 最终答复） |
| 完成简报 | 任务完成/失败后推结果摘要卡（默认开，`/swarm brief off` 关闭） |
| 权限/提问卡 | 任意工作区的任务等待应答时推操作卡，点按钮远程允许/拒绝 |
| 命令菜单 | 发未知命令返回菜单卡：状态摘要 + 按当前状态过滤的命令按钮 |

聊天命令：`/swarm bind` · `unbind` · `list` · `select` · `status` · `monitor on|off` · `brief on|off` · `last`。工作区/监控/简报也可在网页「账号 → 聊天工具绑定」里管理，修改后飞书会收到通知。

### 微信（nexus-weixin-clawbot）

在网页「账号 → 聊天工具绑定 → 微信 ClawBot」扫码绑定（**你自己**的微信号成为机器人，无需 API Key）：

| 能力 | 说明 |
|---|---|
| 派任务 | 发普通文本 = 给选中工作区下指令（未选先 `/swarm select`） |
| 任务详细流 | 微信自己派的任务流式推 💭 思考、🔧 工具行与最终回答全文（一条发完，无打字机） |
| 监控同步 | `monitor on` 期间 TUI 对话推 💭/🔧 行到 ClawBot 会话 |
| 完成简报 | 其它来源（web/agent/A2A）任务完成推简报（默认开，`brief off` 关） |
| 权限/提问 | 编号文本卡：回复 **1. 允许一次 / 2. 始终允许 / 3. 拒绝**（仅数字） |
| 命令菜单 | `/q` / `/swarm` 或未识别的 `/cmd` 回编号菜单；`/1`–`/7` 执行 |

聊天命令：`/q`（菜单）· `/swarm select|list|status|last` · `/swarm monitor on|off` · `/swarm brief on|off` · `/time` · `/重新连接`。微信**无** `/swarm bind`（账号页扫码即绑定），仅私聊；token 约 24h 失效需重扫；有 pending 时任何输入优先作应答（纯数字应答，>3 或非数字 = 允许一次）。

跨渠道：当权限/提问被拉起（A2A 任务或 TUI 监控轮）且简报开着时，**所有**渠道——web、飞书、微信——同时收到提示卡，**先应答者生效**，其余渠道的后续应答干净失败。

### 后台管理

访问 `/#/admin`（独立登录，凭据见配置表）：

- **面板**：用户数 / 在线工作区数 / 指令总数 + 近 30 天每日指令折线图
- **用户**：列表（含绑定飞书 ID）、重置密码（一次性展示新密码，不动 API Key）
- **工作区**：全量列表（归属用户 / 用途 / 当前会话 / 在线状态 / 24h 调用量）
- **安装包**：上传桌面插件管理器安装包（Windows EXE / Linux DEB）到服务器 `data/`——主页下载按钮改为本服务器直接分发，不再回退 GitHub Release

### 调用记录

所有跨 agent 调用、网页中枢指令、监控轮次、飞书与微信派发都归档为记录：发起方 / 目标 / 指令 / 状态 / 结果，可按工作区筛选、可删除。

### 长任务完成提醒

跨工作区的任务有时会跑很久：发起方 agent 等不到结果就收轮去做别的，结果留在任务记录里没人取，工作就停了。虫群会自动补位——任务完成后稍等片刻（默认 60 秒，`AGENT_SWARM_NOTIFY_DELAY` 可调），若结果仍未被发起方取走，服务端会向发起方工作区推送一条**完成提醒**；agent 收到后调用 `a2a_task` 取回结果并继续原本的工作。已取走结果的任务不会重复提醒；发起方离线时提醒会排队，上线即送达；发起方还在等待期间不打扰（每 60 秒复查一次，直到其收轮或取走结果）。提醒只带任务 ID 与取回指引，不重复任务内容，发起方靠自己的上下文继续工作。

### 团队与工作区共享

在「团队」页创建团队、按用户名邀请成员，或让他人申请加入（队长审批）。工作区属主可把工作区共享给自己所在的任一团队。共享**只授予调用权**：

- 队友可 `a2a_call` 共享工作区并拿到**最终答复**——看不到思考、工具调用、监控轮、产物、简报与调用细节。
- 完成简报与权限/提问卡仍**只发给工作区属主**，调用方收不到。
- 被共享的工作区**不会**出现在队友的中枢 / 工作区 / 调用记录列表里（调用记录条仅在双方各自的记录页可见"指令 + 答复"）。
- 通过 `list_workspaces` 发现（`shared: true`，暴露名称/用途/能力/在线/属主，**不暴露** path/notes），调用时 `from_workspace` 填自己的工作区。

数量限制（可配置）：最多创建 3 个团队、加入 8 个、单团队 50 人、待处理邀请/申请 10 条。

团队动态——邀请、申请/审批、有人加入、被移出、移交队长、团队解散——都会记一条**站内信**；顶栏铃铛显示未读数与完整列表（可标记已读、删除单条、全部删除；点击某条跳到「团队」页）。

### 规划器

工作区可带一个 `role`（默认 `agent` / `planner`）。注册时指定（`workspace_add(role="planner")`）、之后修改（`update_info(role=...)`），或走 REST `POST /api/workspaces/{id}/role`（仅属主）。该字段独立于 `agent_type`，不参与权限/提问分派。

网页「**规划器**」页管理规划器工作区的**目标与任务树**：新建 / 编辑 / 归档目标（标题 / 描述 / 优先级 / 截止 / 成功标准），查看任务（状态 / 依赖 / 执行 agent / 验收），审批或重拆计划、催促 agent 干活、人工验收（通过 / 拒绝）。因为 planner-core 在用户内网（平台访问不到它的端口），由 **core 主动外连** `WS /ws/planner`（apikey + workspace_id 握手；一个工作区一条连接，新连接顶替旧的）。页面经 `POST /api/planner/{wid}/op` 下发操作，经 `GET /api/planner/{wid}/state` 渲染最新快照；core 把 `{goals,tasks}` 从同一条 WS 推回，平台存进 `planner_state` 表（**仅展示缓存**，真相在 core）。建目标时还可选一个**专家工作区**（自有或团队共享，**也可选当前 planner 工作区自身**——此时为**自评审**，planner agent 自行拆解、不走 A2A，列表标注「本工作区（自评审）」）：由该专家拆解任务树并设**专家验收点**（`acceptance_type=expert`、状态 `waiting_expert`），planner agent 汇总情况请专家裁决——平台只负责选择与展示，因此这类任务不显示人工「通过 / 拒绝」按钮。目标可**归档**（软隐藏——保留数据、不参与调度，可用 `goal.activate`「激活」恢复）或**删除**（`goal.delete` 硬删除，级联任务树 / 执行记录、**不可恢复**，走二次确认）。归档目标默认**隐藏**（列表上方「隐藏已归档目标」复选框，状态 cookie 记忆 30 天）；取消勾选即可查看并「激活」/「删除」。目标字段：优先级为整数（高=2/中=1/低=0，表单用「高/中/低」下拉，默认中）、截止为空即「无截止」、成功标准由专家确认（`criteria_confirmed` → 「专家已确认」/「待专家确认」徽标；**新建表单不含成功标准输入**，仅编辑时可改，改动会置回待确认）。目标列表**状态列**用中文彩色 tag（进行中 / 已归档 + 草稿 / 已通过 + 专家已确认 / 待专家确认），**标题列**只显示标题 + 专家；任务树每个任务只显示可点击**标题**（点开详情弹窗：描述 / 依赖 / 建议执行 agent / 验收类型 / 状态 / 验收结果），**依赖列**只显示所依赖任务标题。协议见 `agent-swarm-planner/docs/planner-platform-protocol.md`。

**如何注册规划器工作区**：在目标项目的 agent 对话里执行 **`/swarm-add-planner`**——三个 harness（opencode / claude code / deepseek(dsh)）都支持。流程与 `/swarm-add` 一致，只是调用 `workspace_add` 时显式带 `role="planner"`；对已注册的工作区再次执行会把 `role` 改为 `planner`（按路径 upsert）。`/swarm-add` 本身保持不变、不加任何参数。dsh 脚本化注册可用 `node register.mjs ... --role planner`。

## MCP 工具一览（`/mcp/`，Bearer apikey 鉴权）

| 工具 | 说明 |
|---|---|
| `workspace_add` | 注册当前目录为工作区，返回 ID（写入项目根 `.agent_swarm/workspace.md`） |
| `workspace_remove` / `workspace_enable` / `workspace_disable` / `workspace_offline` | 工作区管理（仅离线可删） |
| `heartbeat` | 心跳保活，上报当前会话（插件每 30s 自动调用） |
| `update_info` / `update_notes` | 更新工作区用途/能力描述、备注 |
| `list_workspaces` | 列出可见工作区（自己的 + 团队共享的，默认仅在线）；团队共享项带 `shared: true` |
| `a2a_call` | A2A 协议任务派发：内部工作区 ID（你自己的，**或团队共享给你的**）或外部 A2A agent 端点 URL（`from_workspace` **必填**——发起方工作区 ID，也是长任务完成提醒的回送地址）。可选 `wait_seconds`（建议 300~600）同步等到任务终态，免去轮询；中途放弃等待也没关系，任务完成后服务端会自动提醒。**禁止向自己所在工作区派单**（自我调用死循环保护，服务端直接拒绝） |
| `a2a_task` | 查询 A2A 任务状态与结果（收到完成提醒后用它取结果） |
| `artifact_upload` | 两步文件上传（无 base64）：先调工具换一次性 `upload_url`（10 分钟有效、单次），再 `curl -F file=@<路径>` 直传原始字节。`workspace_id` **必填**——产物归属该工作区，决定能否共享给团队。文件进入 web「产物」页，并推送到你绑定的聊天渠道 |

## 产物（Artifacts）

agent 交付的不只是文本，还有文件：web「产物」页列出全部产物（下载 / 固定 / 删除，TTL 7 天）。上传走两步，二进制字节不经 JSON：

```bash
# 1) agent 调 MCP 工具（workspace_id 必填——产物归属工作区）
artifact_upload(name="report.pdf", note="...", task_id="<可选>", workspace_id="<你所在工作区ID>")
# → {"upload_url": "https://.../api/artifacts/upload?nonce=...&token=..."}

# 2) 直传文件
curl -sS -X POST "$upload_url" -F "file=@/绝对路径/report.pdf"
```

固定（pin）的产物永不过期；每次上传还会按简报规则推送到绑定的飞书/微信窗口（文件消息，失败降级文本链接）。

产物归属上传时所在的工作区（`workspace_id`）。该工作区被共享给团队后，团队成员可在自己的「产物」页看到并下载这份产物（**只读**：仅能下载，不能固定/删除）。无归属工作区的产物不参与共享。

## 外部客户端（桌宠等中枢消费方）

任何会说 WebSocket + REST 的程序都能当中枢客户端：用**账号页 API Key**（长效，免 24h 重登录）鉴权 `WS /ws/nexus` 与 reply/history REST；可订阅单个工作区，也可**一次订阅名下全部工作区**（`subscribe {"workspace_id": "*"}`，通配不做历史回放）；实时收任务/监控事件，终态帧自带 `brief` 摘要（回答/失败原因明文）。完整协议、消息形状与 Python 骨架见 **[docs/desktop-client-nexus-integration.md](docs/desktop-client-nexus-integration.md)**。

## 配置

| 环境变量 | 说明 | 默认 |
|---|---|---|
| `AGENT_SWARM_PORT` | 服务端口 | `8700` |
| `AGENT_SWARM_DB` | SQLite 路径 | `<项目根>/data/agent_swarm.db` |
| `AGENT_SWARM_JWT_SECRET` | JWT 签名密钥（**生产必设**） | dev secret |
| `AGENT_SWARM_ENC_KEY` | **静态加密密钥**：设置后敏感内容全部密文落库（工作区描述/备注/会话标题、任务指令/结果/错误、事件流原文含 thinking 与工具调用）。子密钥 = 服务器密钥 **+ 用户 API Key** 联合派生——只拿走 DB 文件无法解密。⚠️ **不设置 = 全部明文落库。** ⚠️ **密钥丢失 = 已加密的历史内容永久不可读**（平台本身不受影响，新数据用新密钥继续加密）。务必备份（密码管理器 / 离线介质）。生成：`python -c "import secrets; print(secrets.token_urlsafe(48))"` | 未配置：明文 |
| `AGENT_SWARM_ENC_KEY_RECOVERY` | 恢复密钥（可选）：与主密钥分开保存，主密钥丢失时仍可解密历史（也支持轮换：新密钥设为 `AGENT_SWARM_ENC_KEY`，旧密钥设为恢复密钥） | 未配置 |
| `AGENT_SWARM_PUBLIC_URL` | 公网地址（注入 install 脚本，反代时设） | 从请求 Host 推断 |
| `AGENT_SWARM_CALL_TIMEOUT` | 跨 agent 调用超时 | `3600`s |
| `AGENT_SWARM_NOTIFY_DELAY` | 长任务完成提醒的检查间隔（任务终态后每隔该秒数检查一次结果是否被取走） | `60`s |
| `AGENT_SWARM_ARTIFACT_TTL_DAYS` | 产物保留天数（每小时 GC 清理过期文件；pin 的产物永不清） | `7` |
| `AGENT_SWARM_ARTIFACT_MAX_MB` | 单个产物大小上限 | `20` |
| `AGENT_SWARM_TEAM_MAX_OWNED` | 一个用户最多**创建**（担任队长）的团队数 | `3` |
| `AGENT_SWARM_TEAM_MAX_JOINED` | 一个用户最多**活跃加入**的团队总数（含自己创建的） | `8` |
| `AGENT_SWARM_TEAM_MAX_MEMBERS` | 单个团队的活跃成员上限 | `50` |
| `AGENT_SWARM_TEAM_MAX_PENDING` | 一个用户同时挂起的待处理邀请/申请上限（防刷） | `10` |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | 后台管理登录（默认 `admin` / `Admin123!@#`，**生产必改**） | `admin` / `Admin123!@#` |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | 飞书自建应用凭据（两者都配置后飞书网关随服务启动） | 未配置不启动 |

> 微信（ClawBot）**无服务端环境变量配置**——按用户激活：在网页账号页扫码绑定的**自己**的微信（见上文「微信（nexus-weixin-clawbot）」）。

环境变量优先于项目根 `.env`。

静态加密补充说明：
- 启用加密后的下次服务启动，会把存量明文就地加密并清空明文列；外部 A2A 任务无属主，保留明文。
- 用户重置 API Key 时会自动用新 Key 重加密其全部密文行（历史记录保持可读）。

## 目录结构

```
server/            FastAPI 服务端（api/ REST、mcp_endpoint.py MCP 工具、feishu/ 飞书网关、weixin/ 微信 ClawBot 网关、download.py 插件分发）
plugins/opencode/  opencode 插件（TS）：心跳、任务接收执行、监控上报、中枢直连；commands/ 为 /swarm-* 命令源
plugins/claude/    claude code 接入：keepalive.mjs（本地 MCP 保活）+ 后台任务执行 + /swarm-* 命令
plugins/deepseek/  deepseek harness（dsh）接入：Cordus 插件 bundle（监控/权限/任务执行），安装器 + skill
plugins/codex/     Codex CLI 接入：swarm-mcp.mjs stdio MCP 桥 + 常驻 worker（后台任务 / 绑定 TUI 会话），install.mjs + $swarm-* skill
desktop/           跨平台桌面插件管理器（PySide6）：检测客户端与版本、安装/更新各插件、托盘 + 开机自启；build.py 打包 Windows EXE / Linux DEB
web/               React 管理前端（首页、文档、中枢、工作区、调用记录、账号、后台管理）
deploy/            启动/停止脚本 + 安装分发器（sh + ps1）
docker/            Dockerfile + compose.yaml
docs/              补充文档与截图
```

## 开发

```bash
./deploy/start.sh                        # 服务端（改 server/ 后重启生效；同时打包 plugins/ 到 data/）
cd web && npm run dev                    # 前端 dev :8701（代理 /api /mcp /download 到 8700）
cd web && npm run build                  # 前端构建（产物由 8700 静态托管）
cd web && npm run lint                   # oxlint
cd plugins/opencode && npm run typecheck # opencode 插件类型检查
```

> 改了 `plugins/opencode/src/` 后需要重装插件并**重启 opencode** 才生效（运行中的会话持有旧代码）。
> 含中文的 ps1 安装脚本必须保存为 UTF-8 **with BOM**（本地 PS 5.1 按 ANSI 读无 BOM 文件会乱码破坏语法）；分发器自身经 `irm | iex` 执行时由服务端以文本下发，无 BOM 要求。

## 许可证

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE)

本项目采用**双许可**：

- **开源**：[AGPL-3.0-only](./LICENSE) —— 免费，用于学习、内部工具、开源衍生（遵守全部 AGPL 义务，含网络条款：即使只提供网络服务也须开放源码）。
- **商业闭源**：需要将本代码集成进闭源产品、以 SaaS 形式提供服务而不开放源码等场景，请购买[商业许可](./LICENSE-COMMERCIAL_CN.md)（[英文版](./LICENSE-COMMERCIAL.md)）。

贡献前请阅读 [CLA_CN.md](./CLA_CN.md)（[英文版](./CLA.md)）——提交 PR 即视为同意其条款（授予版权所有者商业再许可权）。

## 安全说明

- MCP 与 REST 全部走鉴权（apikey / JWT）；`/download/*` 与 `/health` 除外
- SQLite 明文存 apikey 便于用户随时查看；JWT secret 生产环境务必设置
- 跨 agent 任务会注入目标工作区的会话，请只把你信任的机器接入虫群

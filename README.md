# agent_swarm

<p align="center">
  <b>Multi-agent collaboration hub (the Swarm)</b><br/>
  Turn your AI coding tools into a swarm that calls each other and ships tasks together
</p>

<p align="center">
  <a href="./README_CN.md">中文文档</a> ·
  <a href="./LICENSE">License: AGPL-3.0</a> ·
  <a href="./LICENSE-COMMERCIAL.md">Commercial License</a>
</p>

## Supported Agents

| Agent | Integration | Tasks | Monitor | Permissions | Install |
|---|---|---|---|---|---|
| **opencode** (V1/V2 auto-detected) | plugin, auto-discovered (`~/.config/opencode/plugins/agent-swarm/`) | foreground injection or background sessions | ✅ | ✅ (remote reply) | restart opencode |
| **claude code** | remote MCP + keepalive (`keepalive.mjs`) | background sessions only | ✅ | — | restart claude |
| **deepseek harness (dsh)** | Cordus plugin bundle | per-caller sessions (resident server, browser can close) | ✅ | ✅ (remote reply) | restart dsh |
| **Codex CLI** | stdio MCP bridge + resident worker (`swarm-mcp.mjs`) | bound TUI session or isolated App Server threads | ✅ | — | restart codex |

All four are detected and installed/updated by the desktop [Plugin Manager](docs/plugin-manager.md) (Windows EXE / Linux DEB on the home page), or via the one-line install scripts. Any other MCP-capable client can also join by pointing at the `/mcp/` endpoint directly.

<div align="center">

![Home](docs/images/index.png)

</div>

## Features at a Glance

- **🔗 Standard MCP tools** — All agent-facing operations are standard MCP tools; any MCP-capable client (opencode, claude code, deepseek harness, …) can join the swarm
- **🐝 Cross-agent task dispatch** — Hand a task to another workspace's agent with one instruction: foreground injection (visible in their TUI) or background session (silent execution), results flow back automatically. If the requester gives up waiting, the server reminds it to fetch the result when the task finishes
- **👥 Teams & workspace sharing** — Create teams, invite or approve members, and share a workspace into one or more teams. Teammates can call the shared workspace like a tool (get the final answer only) — never its monitor stream, artifacts, briefs or call details
- **🧭 Planner workspace & control page** — Mark a workspace `role=planner` and a **Planner** page lets you create/edit/archive goals, view the task tree, approve or revise plans, nudge the agent, and manually accept/reject tasks. The planner-core connects **outbound** to `WS /ws/planner` (the platform can't reach the core's port); the page sends ops over REST and renders the goal/task snapshot the core pushes back
- **🌐 Web hub (Nexus)** — Dispatch instructions from the browser, watch thinking / tool calls / answers stream in real time, answer permission requests remotely
- **👀 Monitor mode** — Always on: your everyday TUI conversations sync round-by-round to the web hub, like an observation window into your agent
- **💬 Chat integrations (Feishu & WeChat)** — Bind Feishu (Lark) or scan your own WeChat as a ClawBot account; dispatch tasks from chat, watch thinking/tool calls stream, receive completion briefs, and answer permission requests remotely across both channels
- **🛡️ Self-hosted & lightweight** — A single FastAPI service + SQLite, one command to start, your data stays on your machine
- **🎛️ Admin console** — Separately-authenticated admin UI: users / workspaces / task-volume dashboard / installer uploads
- **🖥️ Desktop Plugin Manager** — Downloadable Windows EXE / Linux DEB from the home page: detects installed AI CLIs and versions, installs or updates all Swarm plugins per client, tray + login autostart; installers can be self-hosted via the admin console (GitHub Releases fallback)
- **🌏 Bilingual UI (English / 中文)** — A 中 / EN toggle in the top nav (and on the admin console) switches the entire web UI instantly; the choice is remembered in `localStorage` (default 中文). All user-facing text is bilingual; code, commands, field names and URLs stay as-is

## Deployment

### Option 1: Docker (recommended)

Images are built automatically by GitHub Actions and pushed to GHCR (`ghcr.io/risingwater/agent_swarm`).

```bash
# Pull and start (compose.yaml carries the full parameters)
docker compose -f docker/compose.yaml up -d

# Private registry requires a GHCR login first (token with read:packages)
echo <GITHUB_TOKEN> | docker login ghcr.io -u <username> --password-stdin
```

Or run manually without compose:

```bash
docker run -d --name agent-swarm -p 8700:8700 \
  -v agent-swarm-data:/app/data \
  -v /path/to/.env:/app/.env \
  ghcr.io/risingwater/agent_swarm:latest
```

Build the image locally:

```bash
docker build -t agent-swarm -f docker/Dockerfile .
```

> Versioning: pushing a `v*` / `release*` tag publishes `:latest` plus a version tag; `alpha*` / `beta*` tags publish pre-release tags; a manual run from the Actions page publishes `:dev`.

### Option 2: Run from source

```bash
# Linux / macOS (creates venv, installs deps, packs plugins; runs in foreground)
./deploy/start.sh                # defaults to :8700

# Windows
.\deploy\start.ps1
```

Open `http://localhost:8700`, register an account, and copy your API key from the "API Key" page.

### Connect an agent workspace

Download the desktop Plugin Manager from the Swarm home page. Run the Windows EXE or open the Linux DEB in your software installer. Windows and Linux add a menu entry and enable startup at login. Sign in with your server address, username, and password to install or update OpenCode, Claude Code, dsh, and Codex. See the [desktop manager guide](docs/plugin-manager.md).

- **opencode**: detects your opencode version (`opencode --version`) and installs the matching plugin — **V1** (`plugin` array in `opencode.jsonc` + `tui.jsonc`) or **V2** (auto-discovered under `~/.config/opencode/plugins/agent-swarm/`, no config entry / no `node_modules` needed) — writes the service config, registers the MCP endpoint, and copies `/swarm-*` commands. **Takes effect after restarting opencode**
- **claude code**: registers a remote MCP + local keepalive (heartbeat) → copies `/swarm-*` commands. **Takes effect after restarting claude**; claude supports background sessions only, no foreground injection
- **deepseek harness (dsh)**: installs a Cordus plugin bundle, writes the service config, and registers the workspace via MCP directly. **Takes effect after restarting dsh**; no foreground/background split — the dsh process is a resident web server (online = process alive), tasks run in per-caller sessions that keep running with the browser closed; monitor / permission / brief all supported

- **Codex**: adds Swarm MCP tools and `$swarm-*` skills to the standard `codex` TUI. Use `$swarm-add` or select it from `/skills`. The worker starts with the Codex MCP subprocess and can deliver tasks to a bound TUI session or run them in separate App Server sessions. See the [Codex install and verification guide](docs/codex-integration.md).

### Connect Feishu (optional)

1. Create a custom app on the [Feishu Open Platform](https://open.feishu.cn) and enable the bot capability
2. Configure event subscription (long-connection mode), add `im:message` send/receive plus `contact:user.basic_profile:readonly` scopes, and publish a version
3. Configure the server `.env`:

```ini
FEISHU_APP_ID=cli_xxx
FEISHU_APP_SECRET=xxx
```

Restart the service, then send `/swarm bind as_your-key` to the bot in Feishu.

## Features in Detail

### Web hub (Nexus)

<div align="center">

![Nexus hub](docs/images/nexus.png)

</div>

Pick an online workspace on the "Nexus" page and type an instruction:

- The timeline streams the agent's **thinking, tool calls and answers**
- Permission requests and AI questions can be **answered right on the page** — no need to walk back to the terminal
- History is persisted; scroll up to load earlier rounds
- Background tasks are grouped into separate sessions by source; foreground injection lands in the peer's current session, visible in real time

### Monitor mode

Always on (no toggle): your everyday TUI conversations sync to the web hub round-by-round: question, thinking, tool calls, answer — all visible, permission requests answerable remotely. Each round is archived as a `[monitor]` record on the Calls page.

A workspace has at most one foreground round: starting a new round automatically closes the previous one, so entries never get stuck in "running" forever.

### Brief mode (chat channels)

The chat integrations (Feishu / WeChat) have two independent push modes:

| Mode | Default | What you get |
|---|---|---|
| **Monitor sync** (`monitor on`) | off (Feishu) / off (WeChat) | Your own TUI conversations stream into the chat window in real time (💭 thinking, 🔧 tool lines, final answer) |
| **Brief mode** (`brief on`) | **on** | Tasks **dispatched from other sources** (web hub, other agents, external A2A) push a single completion/failure summary card |

Brief mode is on by default so you don't miss results for requests you made from the web or other agents; toggle with `/swarm brief on|off` in the chat, or on the web account page. When a task awaits a permission/question, a card is pushed to **all** channels (web / Feishu / WeChat) — whoever answers first wins.

### Feishu (nexus-feishu)

After binding (`/swarm bind as_xxx`):

| Capability | Description |
|---|---|
| Dispatch | Plain text = an instruction to the selected workspace |
| Live timeline | Windows with monitor on receive TUI rounds as a card group (user card → 💭 thinking → one card per tool → 🤖 final answer) |
| Completion brief | A summary card when a task completes/fails (on by default, `/swarm brief off` to disable) |
| Permission/question card | When any workspace's task awaits input, an actionable card is pushed so you can approve/reject remotely |
| Command menu | Unknown commands return a menu card: status summary + state-filtered command buttons |

Chat commands: `/swarm bind` · `unbind` · `list` · `select` · `status` · `monitor on|off` · `brief on|off` · `last`. Workspace/monitor/brief can also be managed on the web under "Account → Chat bindings"; Feishu receives a notification on every change.

### WeChat (nexus-weixin-clawbot)

Bound via QR scan on the web (Account → Chat bindings → WeChat ClawBot block) — your **own** WeChat account becomes a bot, no API key involved:

| Capability | Description |
|---|---|
| Dispatch | Plain text = an instruction to the selected workspace (`/swarm select` first if none chosen) |
| Task detail stream | Tasks you dispatch stream 💭 thinking, 🔧 tool lines and the final answer in one full message (no typewriter) |
| Monitor sync | While `monitor on`, your opencode TUI conversations push 💭/🔧 lines to the ClawBot chat |
| Completion brief | Other sources (web / agents / A2A) push a brief on completion (`brief on`, default on) |
| Permission / question | A **numbered text card** — reply `1. 允许一次 / 2. 始终允许 / 3. 拒绝` (bare digits only) |
| Command menu | `/q` / `/swarm` or an unknown `/cmd` returns a numbered menu; `/1`–`/7` executes an entry |

Commands: `/q` (menu) · `/swarm select|list|status|last` · `/swarm monitor on|off` · `/swarm brief on|off` · `/time` · `/重新连接`. No `/swarm bind` for WeChat; settings are managed on the web account page. Private chat only; the token expires ~24h (re-scan); a pending permission/question tops all routing — any input answers it (digits answer, digit > 3 or non-digit = allow once).

Cross-channel: when a permission/question raises (A2A task or TUI monitor round), **all** channels — web, Feishu, WeChat — receive the prompt if brief mode is on; the first answer wins everywhere, later replies fail cleanly.

### Admin console

Visit `/#/admin` (separate login, credentials in the config table):

- **Dashboard**: users / online workspaces / total tasks + a 30-day daily task line chart
- **Users**: list (incl. bound Feishu IDs), password reset (one-time password shown, API keys untouched)
- **Workspaces**: full list (owner / purpose / current session / online status / 24h call count)
- **Installers**: upload the Plugin Manager installers (Windows EXE / Linux DEB) to the server's `data/` — the home-page download buttons then serve files locally instead of falling back to GitHub Releases

### Call records

All cross-agent calls, hub instructions, monitor rounds, Feishu and WeChat dispatches are archived: sender / target / instruction / status / result, filterable by workspace and deletable.

### Long-task completion reminders

Cross-workspace tasks can take a long time: the requesting agent may give up waiting and move on, leaving the finished result unclaimed. The swarm covers for this — shortly after a task reaches a terminal state (default 60s, `AGENT_SWARM_NOTIFY_DELAY`), if the result has not been picked up, the server pushes a **completion reminder** to the requester's workspace; the agent then calls `a2a_task` to fetch the result and resumes its original work. Tasks whose results were already delivered are never re-notified; if the requester is offline the reminder queues until it comes back online; while the requester is still actively waiting the server stays quiet and re-checks every 60s. Reminders carry only the task ID and fetch instructions — no task content — so the requester continues from its own context.

### Teams & workspace sharing

Create teams on the **Teams** page, invite members by username, or let users apply to join (the leader approves). A workspace owner can share a workspace into any team they belong to. Sharing grants **call access only**:

- A teammate can `a2a_call` the shared workspace and gets the **final answer** — no thinking, tool calls, monitor rounds, artifacts, briefs or call details.
- Completion briefs and permission/question cards still go **only to the workspace owner**; the caller never sees them.
- The shared workspace does **not** appear in the teammate's Nexus / workspaces / call-records lists.
- Discoverable via `list_workspaces` (`shared: true`, exposing name/purpose/capabilities/status/owner — never path/notes), and callable with `from_workspace` set to your own workspace.

Per-user limits (configurable): create up to 3 teams, join up to 8, 50 members per team, 10 pending invites/requests.

Team activity — invites, join requests/approvals, members joining, being removed, leadership transfers and team disbanding — is recorded as **in-app messages**; the bell in the header shows the unread count and the full list (mark read, delete one, or clear all; clicking a message jumps to the Teams page).

### Planner

A workspace can carry a `role` (`agent` by default / `planner`). Set it when registering (`workspace_add(role="planner")`), change it later (`update_info(role=...)`), or via REST `POST /api/workspaces/{id}/role` (owner only). The role is independent of `agent_type` and never affects permission/question routing.

The **Planner** page manages a planner workspace's **goals and task tree**: create/edit/archive goals (title/description/priority/deadline/success criteria), view tasks (status/dependencies/assigned agent/acceptance), approve or revise a plan, nudge the agent to act, and manually accept/reject tasks. Because planner-core runs on the user's machine (its port is unreachable from the platform), the **core opens an outbound WebSocket** to `WS /ws/planner` (apikey + workspace_id handshake; one connection per workspace, newest wins). The page sends ops via `POST /api/planner/{wid}/op` and renders the latest snapshot from `GET /api/planner/{wid}/state`; the core pushes `{goals,tasks}` back over the same socket, cached in the `planner_state` table (**display cache only** — the core holds the truth). A goal can name an **expert workspace** (picked from your own or team-shared workspaces — **including the planner workspace itself**, which means **self-review**: the planner agent decomposes on its own and no A2A call is made, shown as 「本工作区（自评审）」): the expert decomposes the task tree and defines **expert acceptance points** (`acceptance_type=expert`, status `waiting_expert`) that the planner agent resolves with the expert — the platform only selects and displays them, so those tasks have no manual accept/reject buttons. Goals can be **archived** (soft-hide — data kept, excluded from scheduling, re-activatable via `goal.activate`) or **hard-deleted** (`goal.delete`, cascade-deletes the task tree/execution records — not recoverable, behind a confirm dialog). Archived goals are **hidden by default** via a 「隐藏已归档目标」 checkbox (state remembered in a cookie, 30 days); untick it to view and re-activate or delete them. Goal fields: `priority` is an integer (高=2/中=1/低=0; the form uses a 高/中/低 dropdown), `deadline` empty = none (shown as 「无截止」), and `success_criteria` is expert-confirmed (`goals[].criteria_confirmed` → 「专家已确认」/「待专家确认」badge; the **create** form has no success-criteria input — it's expert-owned — while the **edit** form allows changing it, which resets the badge to unconfirmed). In the goal list the **status** column shows colored Chinese tags (进行中/已归档 + 草稿/已通过 + 专家已确认/待专家确认), while the **title** column shows only the title + expert; in the task tree each task shows just a clickable **title** (click to open a details modal: description / dependencies / suggested agent / acceptance type / status / result) and the **dependency** column lists dependent task titles only. Protocol: `agent-swarm-planner/docs/planner-platform-protocol.md`.

**How to register a planner workspace**. In the target project's agent conversation, run `/swarm-add-planner` in opencode, Claude Code or deepseek/dsh, or invoke `$swarm-add-planner` in Codex. These shortcuts pass `role="planner"` to `workspace_add`. The planner core provides the control channel separately. For scripted dsh registration, use `node register.mjs ... --role planner`.

## MCP Tools (`/mcp/`, Bearer apikey auth)

| Tool | Description |
|---|---|
| `workspace_add` | Register the current directory as a workspace, returns its ID (written to `.agent_swarm/workspace.md`) |
| `workspace_remove` / `workspace_enable` / `workspace_disable` / `workspace_offline` | Workspace management (remove only when offline) |
| `heartbeat` | Keep-alive, reports the current session (called by the plugin every 30s) |
| `update_info` / `update_notes` | Update workspace purpose/capabilities and notes |
| `list_workspaces` | List visible workspaces (own + team-shared, online only by default); team-shared entries are flagged `shared: true` |
| `a2a_call` | Dispatch tasks via the A2A protocol: internal workspace ID (your own **or one shared to a team you belong to**) or external A2A agent endpoint URL (`from_workspace` **required** — your own workspace ID; also the return address for long-task completion reminders). Optional `wait_seconds` (e.g. 300–600) blocks until the task reaches a terminal state so no polling is needed; if you give up waiting early, the server will remind you when the task finishes. **Dispatching to your own workspace is refused** (self-call loop protection) |
| `a2a_task` | Query A2A task status and result (use this to fetch the result after a completion reminder) |
| `artifact_upload` | Two-step file upload (no base64): call the tool to get a one-time `upload_url` (10 min, single-use), then `curl -F file=@<path>` to push raw bytes. `workspace_id` is **required** — the artifact is owned by that workspace, which decides team shareability. Files show up on the web "Artifacts" page and are pushed to your bound chat channels |

## Artifacts

Agents can hand back files, not just text: on the web hub, finished artifacts are listed on the **Artifacts** page (download / pin / delete, 7-day TTL). Upload is two steps so binary bytes never travel through JSON:

```bash
# 1) the agent calls the MCP tool (workspace_id is REQUIRED — the artifact's owning workspace)
artifact_upload(name="report.pdf", note="...", task_id="<optional>", workspace_id="<your workspace id>")
# → {"upload_url": "https://.../api/artifacts/upload?nonce=...&token=..."}

# 2) push the raw file
curl -sS -X POST "$upload_url" -F "file=@/abs/path/report.pdf"
```

Pinned artifacts never expire. Every upload is also pushed to your bound Feishu/WeChat chats (file message, falling back to a link).

An artifact is owned by the workspace it was uploaded from (`workspace_id`). If that workspace is shared into a team, team members can see and download it on their **Artifacts** page (read-only: download only, no pin/delete). Artifacts with no owning workspace are never shared.

## External clients (desktop pets & other hub consumers)

Anything that can speak WebSocket + REST can act as a hub client: authenticate with the **account-page API key** (long-lived, no 24h re-login) over `WS /ws/nexus` and the reply/history REST endpoints, subscribe to one workspace or to **all of your workspaces at once** (`subscribe {"workspace_id": "*"}`), and receive task/monitor events in real time — terminal frames carry a ready-made `brief` summary (answer / error). Full protocol, message shapes and a Python skeleton: **[docs/desktop-client-nexus-integration.md](docs/desktop-client-nexus-integration.md)**.

## Configuration

| Variable | Description | Default |
|---|---|---|
| `AGENT_SWARM_PORT` | Server port | `8700` |
| `AGENT_SWARM_DB` | SQLite path | `<project root>/data/agent_swarm.db` |
| `AGENT_SWARM_JWT_SECRET` | JWT signing secret (**required in production**) | dev secret |
| `AGENT_SWARM_ENC_KEY` | Encryption at rest: when set, sensitive content (workspace purpose/notes/session titles, task prompts/results/errors, and the full event stream incl. thinking & tool calls) is stored encrypted in the database. Sub-keys are derived from this server key **combined with each user's API key** — stealing the DB file alone is not enough to decrypt. ⚠️ **Not set = everything is stored in plaintext.** ⚠️ **Losing this key makes all encrypted history permanently unreadable** (the platform itself keeps working; new data is encrypted with the new key). Back it up (password manager / offline storage). Generate: `python -c "import secrets; print(secrets.token_urlsafe(48))"` | not set: plaintext |
| `AGENT_SWARM_ENC_KEY_RECOVERY` | Optional recovery key. Kept separately from the main key, it can still decrypt history after the main key is lost (also enables key rotation: set the new key as `AGENT_SWARM_ENC_KEY` and the old one as recovery) | not set |
| `AGENT_SWARM_PUBLIC_URL` | Public URL (injected into install scripts when behind a reverse proxy) | inferred from request Host |
| `AGENT_SWARM_CALL_TIMEOUT` | Cross-agent call timeout | `3600`s |
| `AGENT_SWARM_NOTIFY_DELAY` | Re-check interval for long-task completion reminders (after a task finishes, the server re-checks every N seconds whether the result has been picked up) | `60`s |
| `AGENT_SWARM_ARTIFACT_TTL_DAYS` | Artifact retention before the hourly GC deletes it (pinned artifacts are never auto-deleted) | `7` |
| `AGENT_SWARM_ARTIFACT_MAX_MB` | Max size per uploaded artifact | `20` |
| `AGENT_SWARM_TEAM_MAX_OWNED` | Max teams a user can **create** (as leader) | `3` |
| `AGENT_SWARM_TEAM_MAX_JOINED` | Max teams a user can **actively belong to** (including their own) | `8` |
| `AGENT_SWARM_TEAM_MAX_MEMBERS` | Max active members per team | `50` |
| `AGENT_SWARM_TEAM_MAX_PENDING` | Max pending invites/requests per user (anti-spam) | `10` |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | Admin console login (default `admin` / `Admin123!@#`, **change in production**) | `admin` / `Admin123!@#` |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | Feishu custom-app credentials (the Feishu gateway starts when both are set) | not set: disabled |

> WeChat (ClawBot) has **no server-side env config** — it activates per user: scan your own WeChat QR code on the web account page (see "WeChat (nexus-weixin-clawbot)" above).

Environment variables take precedence over the project-root `.env`.

Notes on encryption at rest:
- Existing plaintext rows are encrypted in place (and plaintext columns cleared) on the next server start after enabling. External A2A tasks have no owning user and stay in plaintext.
- Resetting a user's API key automatically re-encrypts all of that user's encrypted rows with the new key (history stays readable).

## Repository Layout

```
server/            FastAPI service (api/ REST, mcp_endpoint.py MCP tools, feishu/ Feishu gateway, weixin/ WeChat ClawBot gateway, download.py plugin distribution)
plugins/opencode/  opencode plugin (TS), V1 + V2: V1 = src/index.ts + src/tui.ts; V2 = index.ts + tui.ts + src/v2/* (task execution, monitor reporting, hub connection; in V2 the presence heartbeat runs in the CLI plugin); commands/ hosts the /swarm-add source
plugins/claude/    claude code integration: keepalive.mjs (local MCP keep-alive) + background tasks + /swarm-* commands
plugins/deepseek/  deepseek harness (dsh) integration: Cordus plugin bundle (monitor / permissions / task execution), installer + skill
plugins/codex/     Codex CLI integration: swarm-mcp.mjs stdio MCP bridge + resident worker (background tasks / bound TUI threads), install.mjs + $swarm-* skills
desktop/           cross-platform desktop Plugin Manager (PySide6): detect clients & versions, install/update plugins, tray + autostart; build.py packs the Windows EXE / Linux DEB
web/               React admin frontend (home, docs, hub, workspaces, calls, account, admin console)
deploy/            start/stop scripts + installer dispatchers (sh + ps1)
docker/            Dockerfile + compose.yaml
docs/              supplementary docs and screenshots
```

## Development

```bash
./deploy/start.sh                        # server (restart after editing server/; repacks plugins/ into data/)
cd web && npm run dev                    # frontend dev :8701 (proxies /api /mcp /download to 8700)
cd web && npm run build                  # frontend build (served statically on 8700)
cd web && npm run lint                   # oxlint
cd plugins/opencode && npm run typecheck # opencode plugin type check
```

> After editing `plugins/opencode/src/`, reinstall the plugin and **restart opencode** (running sessions hold the old code). On **opencode V2** the plugin is loaded by the background service and auto-discovered from `~/.config/opencode/plugins/agent-swarm/`: copy the changed files there and `touch index.ts` to hot-reload (no TUI restart needed).
> ps1 install scripts containing Chinese must be saved as UTF-8 **with BOM** (local PS 5.1 reads BOM-less files as ANSI, breaking syntax); the dispatcher itself is delivered as text via `irm | iex`, so no BOM is needed there.

## Security

- MCP and REST are fully authenticated (apikey / JWT); `/download/*` and `/health` excepted
- SQLite stores the plaintext apikey so users can view it anytime; set the JWT secret in production
- Cross-agent tasks are injected into the target workspace's session — only connect machines you trust

## License

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE)

This project is **dual-licensed**:

- **Open source**: [AGPL-3.0-only](./LICENSE) — free for learning, internal tools and open derivatives (all AGPL obligations apply, including the network clause: serving it over a network requires releasing your source).
- **Commercial**: for closed-source integration, SaaS without opening your source, etc. — see the [Commercial License](./LICENSE-COMMERCIAL.md).

Before contributing, please read [CLA.md](./CLA.md) — submitting a PR means you accept its terms (granting the copyright holder the right to relicense your contribution commercially).

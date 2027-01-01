# 会话看板 · Session Board

一块看板管住你所有的 Mira 会话：哪些在等你、哪些在跑、哪些出错、哪些完成了还没看。点一行直接打开那个会话。1.2 起还能一键出「今日 / 本周」工作报告，会话等你超过 10 分钟会进收件箱提醒你。

## 亮点

- **看板页** —— 四个计数（等你处理 · 运行中 · 出错 · 未读，点一下就筛选）、搜索、按智能体筛选，按紧急程度 / 文件夹 / 智能体分组。每行有助手头像和状态点、已等 / 已跑多久、运行中的会话正在做什么；等了 10 分钟以上会高亮。可以置顶会话。
- **今日 / 本周报告**（1.2 新增）—— 看板顶部切到「报告」：开始、完成、出错次数，估算运行时长，按智能体、按文件夹的统计，等待最久的会话，完成的会话列表。一键「复制 Markdown」或「填入输入框」，日报 / 周报直接用。
- **等你太久就提醒**（1.2 新增）—— 会话等你处理超过 10 分钟，且看板或快速查看开着时，收件箱里会出现一条待办提醒；点开它会打开看板并定位到那个会话，一点就进。会话不再等你（你回复了、它结束了或被删了）时提醒自动撤掉。
- **状态变化提示** —— 看板开着时，会话开始等你、出错或完成都会弹出提示。和收件箱提醒一起由右上角的铃铛开关控制。
- **收件箱快速查看** —— 收件箱顶部的按钮打开一张小卡片，只列需要你的（等待、出错、未读、置顶），角标显示数量。
- **右栏状态行** —— 看板的状态行显示 `R<运行中> U<未读>`。
- **键盘** —— `/` 搜索，`↑` `↓` 选择，`Enter` 打开，`P` 置顶，`Esc` 清空搜索；报告页的标签用 `←` `→` 切换。

筛选、分组、置顶、提醒开关、上次停在看板还是报告都会记住（插件存储，只属于你自己）。

## 更新 1.2.0

- 新增「报告」视图：今日 / 本周的开始、完成、出错、估算运行时长、按智能体与按文件夹统计、等待最久、完成的会话；可复制为 Markdown 或填入输入框。
- 新增收件箱提醒：会话等你超过 10 分钟（看板或快速查看开着时）发一条 `todo` 通知，每个会话一条，不再等待时自动撤掉；点开直达看板里的该会话。每小时最多 20 条新通知，24 小时以前开始的旧等待不提醒。铃铛关掉就不再发新提醒。
- 多个页面同时开着（看板 + 快速查看）时只由一个页面记账和发提醒，不会重复计时、重复通知。
- 修复：快速查看里本应隐藏的铃铛按钮和空白的「显示更多」框会露出来；快速查看的四个计数改为一行。
- 新增图标和封面。

## 三步使用

1. **安装** —— Mira：插件 › Mira 插件 › 添加自己的 › 从 Git 添加，粘贴 `vfnanou/session-board`（或从本地文件夹添加）。从 1.1 升级时，Mira 会请你批准新增的 `inbox:post` 权限。
2. **打开** —— 按 ⌘K / Ctrl+K 选「会话看板」，或右栏 › 应用 › 插件页面，建议固定到右栏。快速查看在收件箱顶部。
3. **使用** —— 先看「等你处理」，点任意一行进会话；下班前切到「报告」，复制今天的工作报告。

## 权限

| 权限 | 为什么需要 |
|---|---|
| `session:read` | 读取会话摘要：标题、智能体、状态、文件夹名、是否未读、助手头像 |
| `session:activity` | 运行中的会话正在做哪类事（一个词），只在页面显示时读取 |
| `inbox:post`（1.2 新增） | 会话等你超过 10 分钟时，在**你自己的**收件箱里放一条提醒，不再等待时撤掉。不发给任何其他人 |

## 隐私

- 不联网，不读文件，不发送任何提示词，不碰任何密钥。
- 报告只记录会话的标题、智能体、文件夹名和状态变化次数 / 时长，存在插件的个人存储里（`user` 范围），保留 21 天，别人看不到。
- **运行时长是估算值**：插件没有自己的时钟，只统计看板或快速查看开着时观察到的「运行中」时间；页面关着时发生的完成 / 出错会在下次打开时按会话当前状态补记（只补当天的），但那段时间的运行时长不计。
- 需要 Mira `>=0.0.931`；较老的 Mira 没有收件箱接口时，提醒功能自动不启用，其余照常。

## 文件

- `plugin.json` —— 清单（`extensions["pro.mira"]`，apiVersion 1）
- `pro.mira/ui/board.html` —— 看板页（含报告视图）
- `pro.mira/ui/quick.html` —— 收件箱快速查看（与看板同一份代码，紧凑模式，只差 `<body class>`）
- `pro.mira/assets/icon.png`、`cover.png` —— 图标和封面

两个页面都自包含：没有 CDN，没有外部资源。

---

## English

A Mira plugin: one board of your sessions — what needs you, what is running, what failed, and what finished unread. Click a row to open that session.

- **Board** — counters (Needs you · Running · Error · Unread; click to filter), search, agent filter, grouping by urgency / folder / agent, waiting and running times, pins, keyboard (`/`, `↑` `↓`, `Enter`, `P`, `Esc`).
- **Today / this week report** (new in 1.2) — started, finished and failed counts, approximate run time, per-agent and per-folder tables, longest waits and finished sessions. Copy as Markdown or put it in the composer.
- **Waiting reminder** (new in 1.2) — when a session has waited on you for more than 10 minutes while the board or the quick view is open, a `todo` notice lands in your Inbox (one per session, taken away once it stops waiting, at most 20 new an hour). Opening it opens the board on that session. The bell switches both the toasts and these notices.
- **Inbox quick view** and a **right-bar status line** (`R<running> U<unread>`).

### Changes in 1.2.0

Report view; Inbox reminders for sessions waiting over 10 minutes (new permission `inbox:post`); only one open page records and notifies; fixed the bell and an empty "show more" box showing in the quick view; icon and cover.

### Three steps

1. **Install** — Plugins › Mira plugins › Add your own › Add from Git, paste `vfnanou/session-board`.
2. **Open** — ⌘K / Ctrl+K › "Session Board", or right bar › Apps › plugin pages; the quick view sits in the Inbox head.
3. **Use** — Start from "Needs you"; switch to "Report" at the end of the day.

### Permissions

| Permission | Why |
|---|---|
| `session:read` | Session summaries: title, agent, status, folder name, unread, assistant avatar |
| `session:activity` | One word for what a running session is doing, only while a page is on screen |
| `inbox:post` | A reminder in your own Inbox when a session has waited on you for over 10 minutes; removed when it stops waiting |

No network, no files, no prompts sent, no secrets. Report data stays in your own plugin storage for 21 days; run time is approximate (only time seen while a page is open counts). Requires Mira `>=0.0.931`.

## Local checks

```sh
mirasim-publish plugin check .
```

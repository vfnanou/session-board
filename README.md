# Session Board · 会话看板

A read-only Mira plugin: one board of your sessions — what needs you, what is running, what failed, and what finished unread. Click a row to open that session.

## What's in it

- **Board page** — four counters (Needs you · Running · Error · Unread; click one to filter), search, agent filter, and grouping by urgency, folder or agent. Each row shows the assistant's avatar with a status dot, how long it has been waiting or running, and what a running session is doing. Waiting longer than 10 minutes is highlighted. Pin sessions to keep them on top.
- **Alerts** — while the board is open, a toast tells you when a session starts waiting, fails, or finishes. Toggle with the bell.
- **Inbox quick view** — a button in the Inbox head opens a small card with only what needs you (waiting, failed, unread, pinned); its badge shows how many.
- **Right bar** — the board's status line reads `R<running> U<unread>`.
- **Keyboard** — `/` search, `↑` `↓` select, `Enter` open, `P` pin, `Esc` clear search.

Filters, grouping, pins and the alert switch are remembered (plugin storage, this person only).

## Three steps

1. **Install** — In Mira: Plugins › Mira plugins › Add your own › Add from Git, paste `vfnanou/session-board`.
2. **Open** — Press ⌘K / Ctrl+K and pick "Session Board" (会话看板), or right bar › Apps › plugin pages, and pin it to the bar. The quick view sits in the Inbox head.
3. **Use** — Start from "Needs you", click any row to jump in.

## Permissions

| Permission | Why |
|---|---|
| `session:read` | Read session summaries: title, agent, status, folder name, unread, assistant avatar |
| `session:activity` | One word for what a running session is doing, only while a page is on screen |

No network, no files, no prompts sent, no secrets. Requires Mira `>=0.0.931`.

## Files

- `plugin.json` — manifest (`extensions["pro.mira"]`, apiVersion 1)
- `pro.mira/ui/board.html` — the board page
- `pro.mira/ui/quick.html` — the Inbox quick view (same code, compact mode)

Both pages are self-contained: no CDN, no external assets.

## Local checks

```sh
mirasim-publish plugin check .
mirasim-publish plugin pack .
```

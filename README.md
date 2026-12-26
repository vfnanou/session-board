# Session Board · 会话看板

A read-only Mira plugin page: one board of your sessions — what is running, what waits for you, what failed, and what finished unread. Click a row to open that session. A status line on the right bar shows running and unread counts.

## Three steps

1. **Install** — In Mira: Plugins › Mira plugins › Add your own › Add from Git, paste `vfnanou/session-board`. (Or install from the local folder after `mirasim-publish plugin pack`.)
2. **Open** — Press ⌘K / Ctrl+K and pick "Session Board" (会话看板), or right bar › Apps › plugin pages, and pin it to the bar.
3. **Use** — Read the four counters (click one to filter by it), filter by agent or status (remembered next time), click any row to open that session. The right bar shows `Run N · Unread M`.

## Permissions

| Permission | Why |
|---|---|
| `session:read` | Read session summaries: title, agent, status, folder name, unread |
| `session:activity` | One word for what a running session is doing, only while this page is on screen |

No network, no files, no prompts sent, no secrets. Requires Mira `>=0.0.931`.

## Files

- `plugin.json` — manifest (`extensions["pro.mira"]`, apiVersion 1)
- `pro.mira/ui/board.html` — the page (self-contained, no CDN, no external assets)

## Local checks

```sh
mirasim-publish plugin check .
mirasim-publish plugin pack .
```

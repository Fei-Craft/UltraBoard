# UltraBoard

**A review board for humans and coding agents.** Agents hand their UI changes to the board. The board keeps every preview alive and opens it right on the change. You look, point at elements to comment, and decide — **Pass / Needs changes / Reject**. Your verdict goes straight back to the agent session that made the change.

[中文说明](README.zh.md) · [Design doc (zh)](docs/design.zh.md) · [Interactive prototype](prototype/index.html)

> Status: design stage. The prototype is a clickable mock with fake data; the core is not built yet.

## Why

When agents ship ten front-end changes in an afternoon, review becomes the bottleneck:

- Each change needs its own preview, started by its own agent session.
- Previews die when the session goes idle, so you ask again.
- You have to click around to find what changed.
- Describing "that button, in dark mode, after you open the menu" in chat is slow.
- Feedback has to be copied back into the right session by hand.
- PR status lives somewhere else.

## How it works

UltraBoard is **one local app plus a thin plugin per agent platform**.

```
 agent session (DS Bot, Claude Code, Codex, Devin, Antigravity, any MCP client)
       │ ub_submit
       ▼
 ┌──────────────── UltraBoard (local, long-running) ────────────────┐
 │ review store · preview manager · inspector proxy · demo replay     │
 │ PR status sync · MCP server · web board · reply router             │
 └────────────────────────────────────────────────────────────────┘
       │ you review on the board
       ▼
 verdict back to the same session: ub_wait (any MCP agent) → platform push (plugin) → PR comment / copy
```

- **Previews never expire.** The board stores a *recipe* (how to start the preview, pinned to a commit), not a URL. Opening an item wakes it. If the agent's worktree is gone, the board checks out the commit itself.
- **Opens on the change.** Agents submit demo steps and focus points. The board replays them, highlights what changed, and captures a snapshot matrix (light/dark × locales × desktop/phone). If the demo fails, the item goes back to the agent instead of to you.
- **Point and comment.** A proxy injects an inspector into the preview, so the app under review needs no changes. Each comment carries a selector, element name, styles, variant, the steps to reach that state, and a crop.
- **PR status on every item.** Checks, review, and merge state are shown inline. After you pass an item, the board follows the PR until it is merged.

### Getting the verdict back to the session

| Path | Works with | How |
|---|---|---|
| **Wait for verdict** | Any agent that speaks MCP | The agent calls `ub_wait(item)` after submitting. The call stays open until you decide; your verdict and comments return as the tool result, inside the same session and turn. |
| **Platform push** | Agents with an UltraBoard plugin | The agent moves on after submitting. When you decide, the plugin pushes the verdict into the original session: DS Bot / DSH (native), Claude Code (channels or Stop hook), Codex (app-server `turn/start` or hooks), Devin cloud (session message API), ACP clients. |
| **Fallback** | Everyone | Post the review as a GitHub PR review, or copy it as Markdown + screenshots. |

Every delivery shows its state: sent, received, or failed with a retry.

## Hosts

DS Bot is the first and deepest host: the board is embedded in the app and verdicts land directly in the Bot conversation. Other hosts get a plugin that bundles the MCP server, a skill that teaches the agent how to write a good demo, and the push adapter for that platform.

## Roadmap

1. Core: recipes (`command` / `static` / `url`), web board, inspector, PR status, `ub_wait`. Any MCP agent can use it.
2. DS Bot plugin: native push, embedded board, review card in chat.
3. Submit-time self-check, snapshot matrix, before/after, incremental re-review.
4. Plugins for Claude Code, Codex, Devin, DSH; PR-comment fallback.
5. Review from your phone.

## License

[Apache-2.0](LICENSE)

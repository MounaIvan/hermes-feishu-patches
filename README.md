# Hermes Agent — Feishu/Lark Patches

> Make your [Hermes Agent](https://github.com/NousResearch/hermes-agent) bot behave in Feishu (Lark) group chats. Four small patches, each individually reversible, verified in production.

[![Plugin: Claude Code](https://img.shields.io/badge/Claude_Code-plugin-7c5cff?style=flat-square)](https://github.com/MounaIvan/hermes-feishu-patches)
[![Verified on](https://img.shields.io/badge/Verified_on-Hermes_v0.14.0-blue?style=flat-square)](https://github.com/NousResearch/hermes-agent)
[![Upstream issue](https://img.shields.io/badge/Upstream-%2330990-orange?style=flat-square)](https://github.com/NousResearch/hermes-agent/issues/30990)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

---

## What problem does this solve?

The Hermes Feishu adapter works fine in 1-on-1 DMs. In **shared group chats**, four behaviors get rough:

| # | Symptom (before) | What you actually want (after) |
|---|---|---|
| 1 | Bot replies dump straight into the main chat, drowning everyone | Replies auto-create a **topic thread (话题)**; main chat only shows your question + a "N 条回复" entry |
| 2 | Any group message mentioning bot's name **by text** triggers a reply (even casual chatter like "MyBot真好用") | Bot only responds to **explicit `@-mentions`** |
| 3 | Long reports split into "short summary in group + full report via DM" — surprises users who wanted in-channel | Full report stays **in the thread**, no DM push |
| 4 | Every tool call shows `🐍 execute_code: ...` and `⚡ Interrupting iteration 12/60` mid-conversation | Only the **final answer** appears; tool-call chatter hidden |

### Before vs After (schematic)

**Before** — main chat is a mess:
```
[Group: Team Channel]
─────────────────────────────────────────
Alice  @MyBot show last month's metrics
MyBot   🐍 execute_code: "import requests..."        ← noise
MyBot   ⚡ Interrupting current task ... iteration 7/60  ← noise
MyBot   ⚡ session_search ... iteration 13/60          ← noise
MyBot   ✅ Approved permanently                        ← noise
MyBot   Done — analysis ready, full version pushed to your DM    ← summary only
                                                    ← (full report → DM, unsolicited)
```

**After** — main chat clean, full answer in the topic:
```
[Group: Team Channel]
─────────────────────────────────────────
Alice  @MyBot show last month's metrics
       └─ 💬 12 条回复  ← click to expand the topic

       (inside the topic thread:)
       MyBot  📊 Weekly Metrics Report
             Overall +18.4%, weekend effect -3.7%,
             ... (full multi-paragraph report) ...
```

<!-- TODO: 截两张飞书实际界面图替换上面的 ASCII art，放到 docs/images/ 下：
     - docs/images/before.png  (主流刷屏的样子)
     - docs/images/after.png   (主流只剩话题入口的样子)
-->

---

## Quick Start (3 minutes if you use Claude Code)

```bash
# 1. Add this repo as a plugin marketplace
claude plugin marketplace add MounaIvan/hermes-feishu-patches

# 2. Install
claude plugin install hermes-feishu-patches
```

Claude will then auto-trigger the right skill when you describe a matching problem (e.g. "my Feishu bot keeps spamming the channel" → triggers `hermes-feishu-suppress-progress`).

You can also invoke them explicitly:

- `/hermes-feishu-patches:hermes-feishu-thread-patch`
- `/hermes-feishu-patches:hermes-feishu-suppress-progress`

---

## Quick Start (manual, ~10 minutes)

Pick the symptom you have, follow the doc:

| Symptom | Doc |
|---|---|
| Bot replies clutter main chat & no topic thread is created | [`skills/hermes-feishu-thread-patch/SKILL.md`](./skills/hermes-feishu-thread-patch/SKILL.md) |
| Bot replies even without `@` (responds to name-only mentions) | Same doc, **Part 1.5** |
| Bot splits long reports into group summary + DM detail | Same doc, **Part 2 (SOUL.md rule)** |
| `🐍 execute_code` and `⚡ Interrupting` flood the channel | [`skills/hermes-feishu-suppress-progress/SKILL.md`](./skills/hermes-feishu-suppress-progress/SKILL.md) |

Each doc is self-contained: backup → patch → diff → restart → verify → rollback.

---

## How it works (5-minute mental model)

```mermaid
flowchart TD
    A[User sends message in group] --> B{Has @-mention of bot?}
    B -- No --> C[Drop silently<br/>fix #2: requires<br/>FEISHU_BOT_OPEN_ID in .env]
    B -- Yes --> D[Adapter receives event]
    D --> E[Agent runs<br/>thinks, calls tools]
    E --> F{Send progress<br/>messages?}
    F -- "Default: yes" --> G[execute_code + Interrupting<br/>flood main chat]
    F -- "fix #4:<br/>display.platforms.feishu" --> H[Silent during work]
    H --> I[Final answer ready]
    G --> I
    I --> J{How to reply?}
    J -- "Default" --> K[Post to main chat<br/>via Feishu create endpoint]
    J -- "fix #1:<br/>reply_in_thread = bool(reply_to)" --> L[Post via reply endpoint<br/>with reply_in_thread=true]
    L --> M[Feishu auto-creates<br/>topic thread]
    K --> N[Main chat cluttered]
    M --> O[Main chat shows<br/>only 'N replies' entry]
```

The four fixes target **four distinct points in the inbound→outbound pipeline**:

1. **Fix #2** (mention gating) — gates inbound at the adapter's `_should_accept_group_message`
2. **Fix #4** (suppress progress) — config-level switch in `display.platforms.feishu`
3. **Fix #3** (no DM push) — agent-level rule in `SOUL.md` (LLM behavior, not code)
4. **Fix #1** (topic thread) — outbound API call in `_send_raw_message`

That's why **the four fixes are orthogonal**: any combination works. Most people want all four.

---

## What's actually changed (code-level summary)

| Fix | File | Change |
|---|---|---|
| #1 Topic thread | `gateway/platforms/feishu.py` line ~3658 | `reply_in_thread = bool((metadata or {}).get("thread_id"))` → `reply_in_thread = bool(reply_to)` |
| #2 Strict @-gate | `~/.hermes/.env` | Add `FEISHU_BOT_OPEN_ID="ou_..."` + `FEISHU_BOT_NAME="..."` |
| #3 No DM push | `~/.hermes/SOUL.md` | Append a rule block |
| #4 Suppress progress | `~/.hermes/config.yaml` | Add `display.platforms.feishu.{tool_progress: 'off', interim_assistant_messages: false}` |

Total source-code patch surface: **1 line**. Everything else is config/persona.

---

## FAQ

### Q: Will `hermes update` overwrite these patches?

| Fix | Survives `hermes update`? |
|---|---|
| #1 (source patch) | ❌ No — re-apply after update (~30 sec) |
| #2 (`.env`) | ✅ Yes |
| #3 (`SOUL.md`) | ✅ Yes |
| #4 (`config.yaml`) | ✅ Yes |

The thread-patch doc explains exactly how to re-apply #1 after an update.

### Q: Does fix #1 break anything?

No measurable regression. Specifically:
- **Scheduled pushes** (daily reports via cron) use `delivery.py` → `create` endpoint with `reply_to=None`. They never hit the patched branch. Still post to main chat.
- **In-thread replies** (you @ bot from inside an existing thread) keep working — Feishu's reply API routes by `message_id` regardless.
- **Multi-chunk long responses** share one `reply_to`, so the first chunk creates the thread and subsequent chunks join it (Feishu API behavior).

### Q: My Feishu bot is on a different version. Will this still work?

Verified on snapshot `c681687` (~v0.14.0, May 2026). The line numbers in the docs are approximate — use `grep -n "reply_in_thread = bool" gateway/platforms/feishu.py` to find the right spot in your version. The fix's *content* (`bool(reply_to)`) is stable.

### Q: How do I roll back?

Each doc has a Rollback section. TL;DR:

```bash
# Fix #1 (source)
ssh hermes 'cd ~/.hermes/hermes-agent && git checkout gateway/platforms/feishu.py'

# Fix #2-4 (config-level)
# Restore the .bak file each step creates (timestamped).
```

### Q: Does this work with other Hermes-supported platforms (Slack, Telegram)?

- **Fix #4 (suppress progress)** — yes, swap `feishu` for `slack`/`telegram` under `display.platforms.*`
- **Fix #1 (topic thread)** — no, that's Feishu-specific (`reply_in_thread` is a Lark API parameter)
- **Fix #2 (strict @-gate)** — Hermes already does this by default for most platforms; only Feishu has the name-fallback issue

---

## Why I built this

I run a small Feishu bot (MyBot) in a a community workspace for daily data reporting. Default Hermes behavior worked for the bot's DM use, but the moment I put it in a shared group, it flooded the channel. After a long debugging session (full timeline in upstream issue [#30990](https://github.com/NousResearch/hermes-agent/issues/30990)), these four patches converged. Sharing in case anyone else has the same pain.

---

## Upstream status

Fix #1 corresponds to upstream issue [NousResearch/hermes-agent#30990](https://github.com/NousResearch/hermes-agent/issues/30990) (Open, labels: `P3`, `comp/gateway`, `duplicate`, `platform/feishu`, `type/feature`).

The `duplicate` label appears to be a triage mis-judgment — the cited duplicate (#29466) is about the **opposite** direction (DM replies *incorrectly* in threads). They're symmetric but distinct.

A 1-line PR is drafted and ready; will attach if/when a maintainer indicates interest.

---

## License

MIT — use, fork, adapt freely. PRs welcome if you extend the patch set or find better fixes.

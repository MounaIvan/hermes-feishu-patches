# Hermes Agent — Feishu/Lark Patches

A handful of small, battle-tested patches and config tweaks that make a [Hermes Agent](https://github.com/NousResearch/hermes-agent) bot behave well in Feishu (Lark) group chats:

- **Reply into a topic thread (话题) instead of cluttering the main chat** — one-line source patch
- **Only respond when explicitly @-mentioned** — `.env` config (no patch)
- **Don't push duplicate reports to DMs** — `SOUL.md` rule (no restart needed)
- **Suppress in-progress / tool-call chatter** — `config.yaml` platform override (no patch)

All changes are minimal, reversible, and verified on snapshot `c681687` (~v0.14.0) as of 2026-05.

---

## Install (Claude Code Plugin)

This repo is packaged as a Claude Code plugin marketplace. If you use Claude Code, install the skills with:

```bash
# Add this repo as a marketplace
claude plugin marketplace add MounaIvan/hermes-feishu-patches

# Install the plugin (brings in both skills)
claude plugin install hermes-feishu-patches
```

Or in one shot (skip the marketplace step):

```bash
claude plugin install MounaIvan/hermes-feishu-patches
```

After install, the two skills become available as:

- `/hermes-feishu-patches:hermes-feishu-thread-patch`
- `/hermes-feishu-patches:hermes-feishu-suppress-progress`

Claude will also auto-trigger them when you describe a matching problem (e.g. "my Feishu bot is cluttering the main chat").

---

## Manual install (without Claude Code)

Just read the docs and apply the steps yourself:

| You want | Read |
|---|---|
| Bot 回复自动建话题 + 严格 @ + 不推送 DM | [`skills/hermes-feishu-thread-patch/SKILL.md`](./skills/hermes-feishu-thread-patch/SKILL.md) |
| 关掉 `execute_code` / `Interrupting` 心跳的刷屏 | [`skills/hermes-feishu-suppress-progress/SKILL.md`](./skills/hermes-feishu-suppress-progress/SKILL.md) |

Each doc has a self-contained walkthrough with backup → patch → verify → rollback steps.

---

## Why this exists

The Hermes Feishu adapter's default behavior in busy shared channels is rough:

1. Bot replies to `@-mentions` go straight into the main chat, including any `🐍 execute_code` previews and `⚡ Interrupting iteration N/60` heartbeats — quickly drowning everyone else.
2. If bot identity env vars (`FEISHU_BOT_OPEN_ID`, `FEISHU_BOT_NAME`) aren't set, a name-match fallback accepts *any* message mentioning the bot's name by text — so casual chatter triggers the agent.
3. The agent itself sometimes splits long responses into a short "summary in group + full report via DM" pattern, which surprises users who just wanted an in-channel answer.

None of these are upstream bugs exactly — they're defaults that work for low-volume direct-message use but break down in shared channels. The patches here solve each one with the smallest possible change.

---

## Status

Working in production for one bot since 2026-05-23. The thread-patch piece corresponds to upstream issue [#30990](https://github.com/NousResearch/hermes-agent/issues/30990).

---

## License

MIT — use, fork, adapt freely.

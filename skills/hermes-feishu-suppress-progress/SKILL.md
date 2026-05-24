---
name: hermes-feishu-suppress-progress
description: Suppress in-progress / tool-call chatter from a Hermes Agent (NousResearch) bot in Feishu/Lark so the channel only shows the final answer. Adds a platform-level config override under display.platforms.feishu to turn off tool_progress (the "🐍 execute_code: ..." previews) and interim_assistant_messages (the "⚡ Interrupting current task ... iteration N/60" heartbeats). Trigger when the user runs Hermes Agent with Feishu and complains that the bot is "刷屏" / cluttering the channel / spamming process messages / showing too much execution detail / showing thinking process. Pure config change, no source patch, survives `hermes update`.
---

# Hermes Agent — 关掉飞书 bot 的过程消息刷屏

## 这个文档解决什么

**症状**：你的 Hermes Agent bot 在飞书群里回复时，主流会出现一堆"过程消息"，比如：

```
🐍 execute_code: "import requests\nresp = requests.get(...)"
⚡ Interrupting current task ... iteration 12/60 ... session_search
```

你只想看 bot 的**最终答案**，不想看它的思考过程和工具调用细节。

**根因**：Hermes 默认在所有平台都开 `tool_progress: all` 和 `interim_assistant_messages: true`——这套在 CLI 终端里有用（看 bot 实时干啥），但在 IM 平台是灾难。

**修法**：用官方支持的**平台级覆盖**配置项，只在 Feishu 这一个平台关掉，CLI 终端等其他地方不变。

**为什么这个方案好**：
- ✅ 纯 config 改动，**不改源码**
- ✅ `hermes update` **不会被覆盖**
- ✅ 风险等级 = 改个 yaml + 重启，随时 `.bak` 回滚
- ✅ 通用：同样的覆盖可用于其他平台（Slack/Telegram/Discord 等都支持）

**配套阅读**：如果你还想让 bot 在被 @ 时把回复**全部收进话题**（主流连 bot 那条最终答案气泡都不留），看姐妹文档 `hermes-feishu-thread-patch.md`。两个 patch 可叠加。

---

## 两类刷屏，两个开关

| 现象 | 控制它的配置项 |
|---|---|
| `🐍 execute_code: "..."`（工具调用预览） | `display.tool_progress` |
| `⚡ Interrupting current task ... iteration N/60`（中途助手心跳）| `display.interim_assistant_messages` |

两个都支持 `display.platforms.<platform>.<key>` 形式的**平台级覆盖**。

**走过的弯路**（避坑）：
- ❌ 只改全局 `display.tool_progress`，飞书不生效——必须用平台级覆盖
- ❌ 值写成 `none`——正确值是 `'off'`（注意带引号，yaml 里 `off` 会被解析成 boolean `False`，而该字段要字符串）
- ❌ 改 CLI 终端相关项——跟 IM 平台是两套机制，对飞书无效

---

## 前置条件

1. SSH 能进装了 Hermes 的服务器（如果只用云控制台网页终端，先配 SSH——见 `hermes-feishu-thread-patch.md` 附录 A）
2. Hermes 配置文件在 `~/.hermes/config.yaml`（默认路径）
3. 你能接受 bot 短暂中断（重启约 10 秒）

---

## 操作流程

> **通用纪律**（任何线上改 config 都遵守）：
>
> 1. **看** — `sed -n` 看清楚当前 display 块结构和缩进层级
> 2. **备份** — `cp` 一份带时间戳的 `.bak`
> 3. **改** — yaml 缩进极敏感（2/4/6 空格），改后必须验证层级
> 4. **看 diff** — `diff` 或重新 `sed -n` 看结果，给用户确认
> 5. **重启** — `--replace` 平滑替换旧进程
> 6. **验证** — 进程 + 飞书连接日志 + 实际功能

### 第 1 步：看当前 display 块结构

```bash
ssh hermes   # 或 ssh ubuntu@<your-ip>

grep -n "^display:\|tool_progress\|platforms:" ~/.hermes/config.yaml
sed -n '110,135p' ~/.hermes/config.yaml   # 行号按上一条输出微调
```

**判断后续怎么改**：
- (a) 如果已经有 `platforms:` 块、`feishu:` 子块、两个键都在 → 你已经做过了，直接跳到[第 5 步](#第-5-步重启-bot)实测
- (b) 如果有 `display:` 但没有 `platforms:` 子块 → 走下面[第 3 步 路径 A](#路径-a全新插入)
- (c) 如果有 `platforms:` 但没 `feishu:` → 在 `platforms:` 下加 `feishu:` 子块
- (d) 如果有 `platforms.feishu:` 但缺其中一个键 → 只追加缺的那行

### 第 2 步：备份

```bash
cp ~/.hermes/config.yaml ~/.hermes/config.yaml.bak.$(date +%Y%m%d_%H%M%S)
```

### 第 3 步：改

#### 路径 A（全新插入）— 当前没有 `display.platforms` 块

最稳的做法是用 Python 而不是 sed（嵌套引号容易翻车），通过 stdin 喂脚本：

```bash
python3 <<'PYEOF'
import re

path = "/home/ubuntu/.hermes/config.yaml"
with open(path) as f:
    content = f.read()

# 找到 display.tool_progress: all 这一行
needle = "  tool_progress: all"
assert content.count(needle) == 1, f"unexpected count: {content.count(needle)}"

insertion = """  platforms:
    feishu:
      tool_progress: 'off'
      interim_assistant_messages: false
"""

new_content = content.replace(
    needle + "\n",
    needle + "\n" + insertion,
    1
)
with open(path, "w") as f:
    f.write(new_content)
print("inserted platforms.feishu override")
PYEOF
```

如果你的全局 `tool_progress` 不是 `all`（比如是 `tools_only`、`'off'`），把 `needle` 那行字符串相应改一下。

#### 路径 B（追加单个键）— `platforms.feishu` 已存在但缺某个键

手动编辑（`nano` 或 `vim` 都行），找到 `platforms.feishu:` 这块，在下面 6 空格缩进追加缺的那行：

```yaml
      tool_progress: 'off'                 # 如果缺这个就加
      interim_assistant_messages: false    # 如果缺这个就加
```

### 第 4 步：验证缩进（**关键**）

```bash
sed -n '110,135p' ~/.hermes/config.yaml
```

**目标结构**（缩进精确到空格数，每一级 2 空格）：

```yaml
display:                                   # 0 空格
  compact: false                           # 2 空格
  tool_progress: all                       # 2 空格 — 全局默认，不动
  platforms:                               # 2 空格
    feishu:                                # 4 空格
      tool_progress: 'off'                 # 6 空格 — 关 execute_code
      interim_assistant_messages: false    # 6 空格 — 关 Interrupting/iteration
  interim_assistant_messages: true         # 回到 2 空格 — 全局值保持不变
  busy_input_mode: interrupt               # 2 空格
  # ...其他 display.* 全局键
```

**检查点**：
- `platforms:` 是 2 空格
- `feishu:` 是 4 空格
- 两个覆盖键是 6 空格
- 下一行全局键（如 `interim_assistant_messages: true`）**回到 2 空格** → 这说明 `feishu:` 块正确闭合

**如果对不上**：用[回滚命令](#回滚)恢复 `.bak`，重新走第 3 步。

### 第 5 步：重启 bot

```bash
nohup ~/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run --replace \
    > ~/.hermes/restart.log 2>&1 < /dev/null &

sleep 12

# 验证新进程（应该只有一个 gateway 进程）
ps aux | grep "hermes_cli.main gateway" | grep -v grep

# 验证飞书连接（grep 必须带 -a，日志含控制字符）
grep -a -i "lark\|connected\|error\|traceback" ~/.hermes/restart.log | tail -15
```

成功标志：
- `ps` 显示**新 PID**，且只有**一个**（旧的被 `--replace` 替换）
- 日志有 `[Lark] ... connected to wss://msg-frontier.feishu.cn`
- 无 `Traceback` 或 `ERROR`

### 第 6 步：飞书实测

在 bot 所在群里发**全新**消息：

> **@<bot名> 跑一下能触发工具调用的提问**

（或任何能触发工具调用 + 多步骤的提问）

预期效果：
- ✅ 只剩你的提问 + bot 的最终答案
- ❌ 无 `🐍 execute_code: "import ..."`
- ❌ 无 `⚡ Interrupting current task ... iteration N/60`

---

## 排查

| 现象 | 排查顺序 |
|---|---|
| **两样都没了** | 完成 ✅ |
| **execute_code 没了，但 `⚡ Interrupting` 还在** | 该心跳可能不归 `interim_assistant_messages` 管，而是 `busy_input_mode`（取值 `interrupt` / `queue` / `reject`，查官方文档）或更底层的任务中断/排队提示。先试把 `display.platforms.feishu.busy_input_mode` 设成别的值看看 |
| **两样都还在** | ① 确认 config 被新进程加载（重启那条命令真的跑了、有 `[N] PID` 回显） ② 缩进验证 ③ 连对了机器吗（看 `hostname`） ④ `ps` 是不是真的只剩一个 gateway 进程，旧的被 `--replace` 替换了 |

---

## 回滚

```bash
ls -t ~/.hermes/config.yaml.bak.*   # 找最近的备份
cp ~/.hermes/config.yaml.bak.<时间戳> ~/.hermes/config.yaml
# 然后重启（第 5 步）
```

---

## 其他平台通用

同样的平台级覆盖适用于其他平台，把 `feishu` 换成对应键。有效平台键：

```
telegram, discord, slack, signal, whatsapp, matrix, mattermost,
email, sms, homeassistant, dingtalk, feishu, wecom, weixin,
bluebubbles, qqbot
```

例如只想在 Slack 共享频道里安静：

```yaml
display:
  platforms:
    slack:
      tool_progress: 'off'
      interim_assistant_messages: false
```

全局 `display.tool_progress` 和 `display.interim_assistant_messages` 控制**未设覆盖**的平台。CLI 终端始终用全局值，不受 `platforms.*` 影响。

---

## 跟「自动建话题」补丁组合使用

这两个 patch 解决的是**同一类目标的两个不同层次**：

| 你想要 | 做这个 |
|---|---|
| 只关刷屏（保留 bot 的最终答案气泡） | 本文档 |
| 进一步把 bot 答案也收进话题（主流只剩"N 条回复"入口）| 配套的 `hermes-feishu-thread-patch.md` |
| 全套最干净 | **两个都做** |

叠加顺序无所谓，互不影响。

---

## 怎么把这个文档复用出去

### 直接发给朋友
markdown 文件，丢微信/Slack/邮件，按步骤照抄。

### 给 Claude Code 当 skill

```bash
mkdir -p ~/.claude/skills/hermes-feishu-suppress-progress
cp hermes-feishu-suppress-progress.md ~/.claude/skills/hermes-feishu-suppress-progress/SKILL.md
```

之后聊"我的 hermes 飞书 bot 老在群里发 execute_code 刷屏"，Claude 会自动触发这个 skill。

### 给 Anthropic Claude API / 网页版 Claude 当系统提示
整个文档贴进 system prompt。

---

## 致谢与背景

- 官方配置文档：<https://hermes-agent.nousresearch.com/docs/user-guide/configuration>
- 飞书 setup：<https://hermes-agent.nousresearch.com/docs/user-guide/messaging/feishu>
- 验证日期：2026-05-14（首次实测）、2026-05-23（再次确认仍生效）
- 作者：归纳自 NousResearch hermes-agent v0.14.0 (v2026.5.16) 的实战配置经验。

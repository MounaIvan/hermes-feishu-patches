---
name: hermes-feishu-thread-patch
description: One-line patch to Hermes Agent's Feishu/Lark adapter so bot replies to @-mentions in a group automatically create a topic thread (话题) instead of cluttering the main chat. Trigger when the user runs Hermes Agent (NousResearch) with Feishu as the messaging gateway and asks how to make the bot reply inside a topic / 话题, or complains about bot replies cluttering the Feishu main chat. Also handles SSH bootstrap and an optional SOUL.md tweak to prevent unsolicited DM pushes of long reports.
---

# Hermes Agent — 让飞书 bot 在被 @ 时自动建话题

> **真的就 1 行**——前一版教程把这事复杂化了，本版基于实测真相重写。

## 解决什么

**三类典型症状**（一套方案全治）：

1. **bot 回复灌主流刷屏** → 想要：自动建话题，主流只剩「N 条回复」入口
2. **bot 群发摘要 + 私聊推详细分两份** → 想要：完整内容直接在群话题里发，不要私聊推
3. **bot 在没 @ 的情况下也响应**（比如群里别人说"MyBot真好用"，bot 就开始回复）→ 想要：必须明确 @ 才响应

**修法**：1 行源码 patch + 1 段 SOUL.md 规则 + 2 个 `.env` 变量。

---

## 适用版本

- Hermes Agent ~v0.14.0+（NousResearch/hermes-agent）
- feishu.py 行号大概在 3640-3680 范围
- 其他版本先 `grep -n "reply_in_thread = bool"` 找位置

---

## Part 1：源码 patch（解决"主流刷屏"）

### 前置：能 SSH 进服务器

如果你只用云控制台网页终端，先看 [附录 A](#附录-a从零配置-ssh)。

### Step 1：备份

```bash
ssh hermes   # 或 ssh ubuntu@<your-ip>
cd ~/.hermes/hermes-agent
cp gateway/platforms/feishu.py gateway/platforms/feishu.py.bak.$(date +%Y%m%d_%H%M%S)
```

### Step 2：改 1 行

找到 `_send_raw_message` 函数里的这一行：

```python
reply_in_thread = bool((metadata or {}).get("thread_id"))
```

改成：

```python
reply_in_thread = bool(reply_to)
```

用 Python 精确替换（比 sed 稳）：

```bash
python3 <<'PYEOF'
path = "gateway/platforms/feishu.py"
old = '        reply_in_thread = bool((metadata or {}).get("thread_id"))'
new = '        reply_in_thread = bool(reply_to)'
with open(path) as f: c = f.read()
assert c.count(old) == 1, f"unexpected match count: {c.count(old)}"
with open(path, "w") as f: f.write(c.replace(old, new))
print("OK")
PYEOF
```

### Step 3：验证 + 重启

```bash
git --no-pager diff gateway/platforms/feishu.py   # 应该只有这一行变化
venv/bin/python -m py_compile gateway/platforms/feishu.py && echo "syntax OK"
nohup venv/bin/python -m hermes_cli.main gateway run --replace \
    > ~/.hermes/restart.log 2>&1 < /dev/null &
sleep 12
ps aux | grep "hermes_cli.main gateway" | grep -v grep
grep -a -i "lark\|connected" ~/.hermes/restart.log | tail -5
```

### 它为什么够

- 飞书 reply API 的 `reply_in_thread=true` 参数，对**不在任何 thread 里**的源消息，会**自动创建新话题**
- Hermes 的 dispatcher 在 [base.py:1921](file) 调 `self._send_with_retry(reply_to=event.message_id, ...)`——`reply_to` 一直被传到 `_send_raw_message`
- 改完这一行，所有 dispatcher 触发的 reply 都会带 `reply_in_thread=true` → 话题自动建立
- bot 主动推送（如定时日报）走 `create` 端点，没有 `reply_to`，**不受影响**，照常发主流

---

## Part 1.5：配 bot identity（解决"没 @ 也回复"）

`feishu.py` 里有一段 fallback 逻辑——当 `_bot_open_id`、`_bot_user_id`、`_bot_name` **三个都未设**时，群消息只要文本含"@<botname>"或裸 botname 就接受。结果就是 bot 听任何含名字的闲聊。

**修法**：去 `~/.hermes/.env` 把 bot 真实身份补上，fallback 就不触发。

### 拿 bot identity

```bash
ssh hermes 'set -a && source ~/.hermes/.env && set +a && \
TOK=$(curl -s -X POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal \
  -H "Content-Type: application/json" \
  -d "{\"app_id\": \"$FEISHU_APP_ID\", \"app_secret\": \"$FEISHU_APP_SECRET\"}" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)[\"tenant_access_token\"])") && \
curl -s -H "Authorization: Bearer $TOK" https://open.feishu.cn/open-apis/bot/v3/info \
  | python3 -m json.tool'
```

输出含 `open_id` 和 `app_name`。

### 写入 .env

```bash
ssh hermes 'cat >> ~/.hermes/.env <<EOF
FEISHU_BOT_OPEN_ID="ou_xxxxxxxxxxxxxxx"
FEISHU_BOT_NAME="你的bot名字"
EOF'
```

### 重启使生效

`.env` 在启动时读，要重启：

```bash
ssh hermes 'nohup ~/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run --replace > ~/.hermes/restart.log 2>&1 < /dev/null &'
```

### 怎么验证

群里发一条**不带 @** 的"MyBot测试"消息——应该被忽略，agent.log 里出现 `Dropping group message that failed mention/policy gate`。

---

## Part 2：SOUL.md 规则（解决"私聊推一份"）

如果 bot 还会在群里 @ 后**额外私聊推送一份详细报告**（LLM 自主决策的行为），加这条规则到 `~/.hermes/SOUL.md`。该文件每条消息热加载，**不需要重启**。

```bash
cp ~/.hermes/SOUL.md ~/.hermes/SOUL.md.bak.$(date +%Y%m%d_%H%M%S)

python3 - <<'PYEOF'
path = "/home/ubuntu/.hermes/SOUL.md"
with open(path) as f: c = f.read()
new_rule = """
【完整报告就在话题里发,不要私聊推送】
- 数据报告、分析结果、长内容,完整版直接在群话题里发,不要拆成"群里发摘要 + 私聊发详细"。
- 飞书话题支持长消息(上限 3 万字),不存在"群里塞不下"的情况。
- 不要主动给用户私聊推送任何东西。群里被 @ 就在群话题里完整回复,在私聊被问就在私聊回复,不要交叉。
- 例外:用户在群里明确说"私聊发我一份",才推送私聊。
"""
marker = "\n-->"
assert c.count(marker) == 1
c = c.replace(marker, new_rule + marker, 1)
with open(path, "w") as f: f.write(c)
print("OK rule added inside SOUL.md comment block")
PYEOF
```

---

## 验证 patch 是否生效

最准确的方式：去飞书 @ bot 发消息，然后查 bot 实际发出消息的 `thread_id`：

```bash
ssh hermes 'set -a && source ~/.hermes/.env && set +a && \
TOK=$(curl -s -X POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal \
  -H "Content-Type: application/json" \
  -d "{\"app_id\": \"$FEISHU_APP_ID\", \"app_secret\": \"$FEISHU_APP_SECRET\"}" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)[\"tenant_access_token\"])") && \
curl -s -H "Authorization: Bearer $TOK" \
  "https://open.feishu.cn/open-apis/im/v1/messages/<MESSAGE_ID>" \
  | python3 -m json.tool | grep thread_id'
```

`<MESSAGE_ID>` 替换为飞书消息 ID（长按消息可复制）。返回 `"thread_id": "omt_..."` 就在话题里；返回 `null` 就在主流。

---

## 回滚

```bash
# 源码
cd ~/.hermes/hermes-agent && git checkout gateway/platforms/feishu.py
# SOUL.md
cp ~/.hermes/SOUL.md.bak.<timestamp> ~/.hermes/SOUL.md
# 然后用 Step 3 重启
```

---

## 升级（`hermes update`）后

`hermes update` 会覆盖 feishu.py，patch 丢失。重做 Step 2 + Step 3 即可。SOUL.md 不在 hermes-agent 仓库里，不会被覆盖。

---

## 附录 A：从零配置 SSH

如果你只通过云控制台网页终端进服务器：

**在你电脑上**：
```bash
ssh-keygen -t ed25519 -f ~/.ssh/hermes_key -C "$(hostname)-to-hermes" -N ""
cat ~/.ssh/hermes_key.pub
```

**在云控制台网页终端里**（替换 `<上一步公钥>`）：
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo '<上一步公钥>' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 755 ~   # ← 关键：home 不能 group/others 可写
```

**本地建别名**：
```bash
cat >> ~/.ssh/config <<EOF

Host hermes
    HostName <server-ip>
    User <user>
    IdentityFile ~/.ssh/hermes_key
    ServerAliveInterval 60
EOF
chmod 600 ~/.ssh/config
```

---

## 怎么复用这个文档

- **发给朋友**：markdown 文件，丢微信/Slack
- **给 Claude Code 当 skill**：`mkdir -p ~/.claude/skills/hermes-feishu-thread-patch && cp hermes-feishu-thread-patch.md ~/.claude/skills/hermes-feishu-thread-patch/SKILL.md`
- **给 Claude API / 网页版 Claude**：粘进 system prompt

---

## 致谢与背景

- 相关上游 issue：[NousResearch/hermes-agent#9916](https://github.com/NousResearch/hermes-agent/issues/9916)、[#30990](https://github.com/NousResearch/hermes-agent/issues/30990)
- 飞书 reply API（`reply_in_thread` 参数）：<https://open.larksuite.com/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/reply>
- 飞书话题模型：<https://open.larksuite.com/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/thread-introduction>
- 验证日期：2026-05-24（v0.14.0 snapshot c681687，含直接 API 测试 + 飞书 UI 截图双重确认）

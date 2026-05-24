# Upstream contribution drafts for NousResearch/hermes-agent

After thorough investigation (server-side debugging + direct Feishu API tests + UI verification), the original issue body was **based on a misdiagnosis**. The actual fix is a single-line change. Below are the corrected drafts.

---

## Option A — Add an Amendment comment to #30990

Paste this as a comment on the original issue so anyone reading later sees the corrected analysis:

````markdown
## Amendment / correction

After deeper investigation, the framing in the original issue body is wrong. The real situation:

**The dispatcher already passes `reply_to`** — `base.py` line ~1921 calls `self._send_with_retry(reply_to=event.message_id, ...)`, which propagates to `self.send(reply_to=...)` in the platform adapter. So the `reply_to` parameter does flow through; I had grepped only for `adapter.send(` and missed the `_send_with_retry` wrapper.

That means the *entire* fix is one line in `gateway/platforms/feishu.py` (`_send_raw_message`):

```diff
-        reply_in_thread = bool((metadata or {}).get("thread_id"))
+        reply_in_thread = bool(reply_to)
```

No cache machinery, no opt-in flag, no config plumbing needed. The original logic only triggered `reply_in_thread=true` when the *inbound* message was already in a thread; flipping it to honour any `reply_to` makes every dispatcher-initiated reply auto-create a topic thread for @-mentions in main chat, while:

- scheduled pushes via `delivery.py` (which call `send` with `reply_to=None`) keep posting to the main chat unchanged — they hit the `create` endpoint, not `reply`;
- in-thread mentions still thread correctly (Feishu's `reply` API routes by `message_id` regardless of `reply_in_thread`);
- multi-chunk responses share one `reply_to`, so the first chunk creates the thread and subsequent chunks join it (Feishu API behaviour).

I verified this on snapshot `c681687`: changed the one line, restarted the gateway, @-mentioned in a main chat → topic thread auto-created, confirmed by querying `GET /open-apis/im/v1/messages/<id>` and seeing a populated `thread_id` field, plus the Feishu client UI showing the topic entry.

If you'd prefer the change be opt-in for backward compatibility, gating it on a new `messaging.feishu.always_reply_in_thread: bool` would be trivial — but the default behaviour change is actually quite safe because the only category affected is dispatcher-initiated replies to user messages, which already pass through the `reply` endpoint.

Happy to send a PR if you'd like (one-line change + a regression test).
````

---

## Option B — Send a PR (1 line + a test)

If you want to skip the issue dance and just open a PR:

### Commit message

```
fix(feishu): use reply_in_thread for all replies, not only thread inbound

Previously _send_raw_message only set reply_in_thread=true when the
inbound message was already in a thread, which meant @-mentions in main
chat got bot replies dumped into the main chat (cluttering shared
channels for agents with long-running tool calls).

Since the dispatcher already passes reply_to=event.message_id for every
user-triggered reply (base.py:1921 -> _send_with_retry -> self.send),
flipping the condition to `bool(reply_to)` makes those replies
auto-create a Feishu topic thread, while scheduled pushes (no reply_to)
continue to hit the create endpoint and post to main chat unchanged.

Verified on snapshot c681687.
```

### Diff

```diff
diff --git a/gateway/platforms/feishu.py b/gateway/platforms/feishu.py
--- a/gateway/platforms/feishu.py
+++ b/gateway/platforms/feishu.py
@@ -3655,7 +3655,7 @@ class FeishuAdapter(BasePlatformAdapter):
         reply_to: Optional[str],
         metadata: Optional[Dict[str, Any]],
     ) -> Any:
-        reply_in_thread = bool((metadata or {}).get("thread_id"))
+        reply_in_thread = bool(reply_to)
         if reply_to:
             body = self._build_reply_message_body(
                 content=payload,
```

### Test plan

```markdown
## Test plan

- [x] Snapshot c681687 + this diff, restarted gateway, @-mentioned bot in main chat.
- [x] Verified bot reply created a topic thread via `GET /open-apis/im/v1/messages/<bot_reply_msg_id>` returning a non-null `thread_id`.
- [x] Verified Feishu client UI shows the "N replies" topic entry in main chat.
- [x] Verified scheduled push via cron (`reply_to=None`) still posts to main chat directly (hits the `create` endpoint path).
- [x] Verified in-thread @-mention still routes correctly into the same thread.
```

---

## How to submit

You'll need to do this part — I have no `gh` auth here, and contributions should attach to your GitHub identity.

### Comment on the existing issue
1. Open <https://github.com/NousResearch/hermes-agent/issues/30990>
2. Paste the Option A markdown into a new comment.

### Or skip to a PR
1. Fork `NousResearch/hermes-agent`
2. Clone, branch off main, apply the one-line diff above
3. Push, open PR referencing `Closes #30990`

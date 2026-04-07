# Agent Send CLI (`openclaw agent`)

**Last Updated**: 2026-04-07 (Session 9 — agent send CLI from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/agent-send

---

## Overview

`openclaw agent` runs a single agent turn from the command line without needing an inbound chat message. Use it for scripted workflows, testing, and programmatic delivery of messages to the agent.

This is distinct from the `sessions_spawn` tool (sub-agents inside a session) — `openclaw agent` is a CLI command for external scripting.

---

## Quick Start

```bash
# Simple agent turn
openclaw agent --message "What is the weather today?"

# Target a specific agent or session
openclaw agent --agent ops --message "Summarize logs"

# Target a phone number (derives session key)
openclaw agent --to +15555550123 --message "Status update"

# Reuse an existing session
openclaw agent --session-id abc123 --message "Continue the task"

# Deliver reply to a channel
openclaw agent --to +15555550123 --message "Report ready" --deliver

# Deliver to a specific channel
openclaw agent --agent ops --message "Generate report" \
  --deliver --reply-channel slack --reply-to "#reports"
```

---

## Flags Reference

| Flag | Description |
|------|-------------|
| `--message <text>` | Message to send (required) |
| `--to <dest>` | Derive session key from a target (phone, chat id) |
| `--agent <id>` | Target a configured agent (uses its main session) |
| `--session-id <id>` | Reuse an existing session by id |
| `--local` | Force local embedded runtime (skip Gateway) |
| `--deliver` | Send the reply to a chat channel |
| `--channel <name>` | Delivery channel (whatsapp, telegram, discord, slack, etc.) |
| `--reply-to <target>` | Delivery target override |
| `--reply-channel <name>` | Delivery channel override |
| `--reply-account <id>` | Delivery account id override |
| `--thinking <level>` | Set thinking level (off, minimal, low, medium, high, xhigh) |
| `--verbose <on\|full\|off>` | Set verbose level |
| `--timeout <seconds>` | Override agent timeout |
| `--json` | Output structured JSON |

---

## Behavior Details

- **Default**: CLI goes **through the Gateway**. Add `--local` to force the embedded runtime on the current machine.
- **Fallback**: If the Gateway is unreachable, the CLI automatically falls back to the local embedded run.
- **Session selection**: `--to` derives the session key (group/channel targets preserve isolation; direct chats collapse to `main`).
- **Thinking and verbose flags** persist into the session store.
- **Output**: plain text by default, or `--json` for structured payload + metadata.

---

## Examples

```bash
# Simple turn with JSON output
openclaw agent --to +15555550123 --message "Trace logs" --verbose on --json

# Turn with thinking level
openclaw agent --session-id 1234 --message "Summarize inbox" --thinking medium

# Deliver to a different channel than the session
openclaw agent --agent ops --message "Alert" \
  --deliver --reply-channel telegram --reply-to "@admin"

# Scripted check — useful in cron jobs
openclaw agent --agent main --message "Check disk usage and alert if over 90%" \
  --deliver --reply-channel whatsapp
```

---

## Common Use Cases

**Cron-driven messages:**
```bash
# In a crontab — send morning briefing
0 8 * * * openclaw agent --message "Good morning. Summarize today's agenda." --deliver
```

**Scripted testing:**
```bash
# Test a specific agent
openclaw agent --agent ops --message "ping" --json
```

**Multi-channel routing:**
```bash
# Session is Telegram, but deliver response to Slack
openclaw agent --agent main --message "Generate weekly report" \
  --deliver --reply-channel slack --reply-to "#reports"
```

---

## Related

- [CLI Reference](https://docs.openclaw.ai/cli/agent)
- [Sub-Agents Guide](../06-models/subagents-guide.md) — background sub-agent spawning from within a session
- [Session History Management](../05-memory-optimization/session-history-management.md) — how session keys work
- [Cron and Automation](cron-and-automation.md) — using `openclaw agent` in cron jobs

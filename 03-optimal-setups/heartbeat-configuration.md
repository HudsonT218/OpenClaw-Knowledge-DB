# Heartbeat Configuration

**Last Updated**: 2026-04-06 (Session 5 — full rewrite from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/heartbeat (primary — scraped directly)
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting
- https://openclaw.ai (community testimonials)

## Overview

Heartbeat runs **periodic agent turns** in the main session so the model can surface anything that needs attention without spamming you. It does **not** create background task records — it is a scheduled main-session turn, not a detached job.

Community quote (@davemorin): "The first time it sends you a proactive message" is cited as the "aha moment" for most users.

---

## Defaults

- Interval: **`30m`** (or `1h` when Anthropic OAuth/token auth is detected, including Claude CLI reuse)
- Default `target`: `"none"` — heartbeat runs but does **not** deliver externally unless configured
- Default prompt: `Read HEARTBEAT.md if it exists (workspace context). Follow it strictly. Do not infer or repeat old tasks from prior chats. If nothing needs attention, reply HEARTBEAT_OK.`

---

## Quick Start

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last", // deliver to last active channel (default is "none")
        lightContext: true, // only inject HEARTBEAT.md from bootstrap files
        isolatedSession: true, // fresh session each run (reduces cost)
      },
    },
  },
}
```

---

## Full Config Reference

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",                    // interval (default: 30m; 0m disables)
        model: "anthropic/claude-opus-4-6", // optional model override for heartbeat runs
        target: "last",                  // none | last | <channel-id>
        to: "+15551234567",              // optional recipient override (channel-specific)
        accountId: "ops-bot",            // optional: for multi-account channels
        prompt: "Read HEARTBEAT.md...",  // custom prompt body (not merged, replaces default)
        lightContext: false,             // true: only inject HEARTBEAT.md from bootstrap
        isolatedSession: false,          // true: fresh session per heartbeat (no history)
        includeReasoning: false,         // true: also deliver a separate "Reasoning:" message
        directPolicy: "allow",           // allow | block (DM delivery control)
        ackMaxChars: 300,                // max chars after HEARTBEAT_OK before delivery
        suppressToolErrorWarnings: false,// suppress tool error payloads during heartbeat
        activeHours: {                   // optional: restrict to a time window
          start: "09:00",
          end: "22:00",
          timezone: "America/New_York",  // IANA tz; omit to use userTimezone or host tz
        },
      },
    },
  },
}
```

### Field Reference

| Field | Default | Description |
|-------|---------|-------------|
| `every` | `30m` | Heartbeat interval. Duration string (`30m`, `1h`, `2h`). Set `0m` to disable. |
| `model` | agent default | Model to use for heartbeat runs (`provider/model`). |
| `target` | `"none"` | Where to deliver: `"none"` (run but don't send), `"last"` (last channel), or a channel id. |
| `to` | — | Recipient override for the target channel (E.164 for WhatsApp, Telegram chat id, etc.). For Telegram threads: `<chatId>:topic:<threadId>`. |
| `accountId` | — | Account id for multi-account channels (e.g., Telegram with multiple bots). |
| `prompt` | (default prompt) | Replaces the default heartbeat prompt body. Not merged with defaults. |
| `lightContext` | `false` | When true: only inject `HEARTBEAT.md` from bootstrap files, skip others. Reduces tokens. |
| `isolatedSession` | `false` | When true: each heartbeat runs in a fresh session (no conversation history). Dramatically cuts cost. |
| `includeReasoning` | `false` | When true: also deliver a separate `Reasoning:` message when available. |
| `directPolicy` | `"allow"` | `"allow"` (default) or `"block"` (suppress DM/direct delivery). |
| `ackMaxChars` | `300` | Max chars allowed after `HEARTBEAT_OK` before reply is delivered instead of dropped. |
| `activeHours` | — | Time window for heartbeat runs. Outside window: heartbeat is skipped. |

---

## HEARTBEAT_OK Contract

When nothing needs attention, the agent should reply with **`HEARTBEAT_OK`**:
- If it appears at the **start or end** of the reply, it is stripped and the reply is dropped if remaining content is ≤ `ackMaxChars`.
- If it appears in the **middle** of a reply, it is not treated specially.
- For alerts: do **not** include `HEARTBEAT_OK` — return only the alert text.

---

## Active Hours

Restrict heartbeats to a time window to avoid off-hours runs:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last",
        activeHours: {
          start: "09:00",   // inclusive; "00:00" for start-of-day
          end: "22:00",     // exclusive; "24:00" for end-of-day
          timezone: "America/New_York",
        },
      },
    },
  },
}
```

**Important**: Do not set `start` and `end` to the same value (e.g., `08:00` to `08:00`) — this is treated as a zero-width window and heartbeats will always be skipped.

**24/7 operation**: Simply omit `activeHours` entirely (no time restriction).

---

## Per-Agent Heartbeats

If **any** `agents.list[]` entry includes a `heartbeat` block, **only those agents** run heartbeats. The per-agent block merges on top of `agents.defaults.heartbeat`.

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last",
      },
    },
    list: [
      { id: "main", default: true },  // no heartbeat block = uses defaults
      {
        id: "ops",
        heartbeat: {
          every: "1h",
          target: "whatsapp",
          to: "+15551234567",
          prompt: "Read HEARTBEAT.md if it exists. Follow it strictly. If nothing needs attention, reply HEARTBEAT_OK.",
        },
      },
    ],
  },
}
```

---

## Visibility Controls

Control how heartbeat results appear per-channel. These settings live under `channels`, not `agents`:

```json5
{
  channels: {
    defaults: {
      heartbeat: {
        showOk: false,       // hide HEARTBEAT_OK acks (default)
        showAlerts: true,    // show alert messages (default)
        useIndicator: true,  // emit indicator events (default)
      },
    },
    telegram: {
      heartbeat: {
        showOk: true,        // show OKs on Telegram only
      },
    },
    whatsapp: {
      accounts: {
        work: {
          heartbeat: {
            showAlerts: false, // suppress alerts for this account
          },
        },
      },
    },
  },
}
```

**Precedence**: per-account → per-channel → channel defaults → built-in defaults.

**If all three are false** (`showOk: false`, `showAlerts: false`, `useIndicator: false`), the heartbeat run is skipped entirely (skip reason: `alerts-disabled`).

| Pattern | Config |
|---------|--------|
| Silent (no messages, no indicator) | `channels.defaults.heartbeat: { showOk: false, showAlerts: false, useIndicator: false }` |
| Indicator only | `channels.defaults.heartbeat: { showOk: false, showAlerts: false, useIndicator: true }` |
| OKs in one channel only | `channels.telegram.heartbeat: { showOk: true }` |
| Default behavior (alerts only) | _(no config needed)_ |

---

## HEARTBEAT.md

If a `HEARTBEAT.md` exists in the workspace, the default prompt tells the agent to read it. Keep it small — it's injected every heartbeat run.

**If `HEARTBEAT.md` exists but contains only blank lines and markdown headers, the run is skipped** with skip reason `empty-heartbeat-file`.

```markdown
# Heartbeat checklist

- Quick scan: anything urgent in inboxes?
- If it's daytime, check in if nothing else is pending.
- If a task is blocked, write down what is missing and ask next time.
```

### `tasks:` Blocks in HEARTBEAT.md

For interval-based checks inside heartbeat, use a `tasks:` block:

```yaml
tasks:
- name: inbox-triage
  interval: 30m
  prompt: "Check for urgent unread emails and flag anything time sensitive."
- name: calendar-scan
  interval: 2h
  prompt: "Check for upcoming meetings that need prep or follow-up."
- name: pr-review-check
  interval: 4h
  prompt: "Check for GitHub PRs awaiting my review for more than 24h."
```

Behavior:
- OpenClaw checks each task against its `interval` — only **due** tasks are included in the heartbeat prompt.
- If no tasks are due, the run is skipped (`reason=no-tasks-due`).
- Non-task content in `HEARTBEAT.md` is preserved as additional context after due tasks.
- Task last-run timestamps are stored in session state (`heartbeatTaskState`); intervals survive restarts.
- Timestamps only advance after a completed (non-skipped) run.

---

## Skip Reasons

| Skip Reason | Cause | Fix |
|-------------|-------|-----|
| `active-hours` | Current time is outside the `activeHours` window | Adjust `activeHours` or omit entirely |
| `empty-heartbeat-file` | `HEARTBEAT.md` exists but has only blank lines/headers | Add task content to `HEARTBEAT.md` |
| `no-tasks-due` | Task mode active but no tasks have reached their interval | Wait, or manually wake with `openclaw system event` |
| `alerts-disabled` | `showOk`, `showAlerts`, and `useIndicator` are all false | Enable at least one output option per channel |

---

## Manual Wake (On-Demand)

Trigger an immediate heartbeat without waiting for the next interval:

```bash
# Wake immediately (mode: now)
openclaw system event --text "Check for urgent follow-ups" --mode now

# Enqueue for next scheduled tick
openclaw system event --text "Reminder: invoice is due" --mode next-heartbeat
```

---

## Multi-Account Channel Example

```json5
{
  agents: {
    list: [
      {
        id: "ops",
        heartbeat: {
          every: "1h",
          target: "telegram",
          to: "12345678:topic:42", // optional: route to specific topic/thread
          accountId: "ops-bot",
        },
      },
    ],
  },
  channels: {
    telegram: {
      accounts: {
        "ops-bot": { botToken: "YOUR_TELEGRAM_BOT_TOKEN" },
      },
    },
  },
}
```

---

## Cost Reduction

Heartbeats run full agent turns — every run costs tokens. To reduce cost:

| Technique | Savings | How |
|-----------|---------|-----|
| `isolatedSession: true` | ~95% token reduction | No conversation history (~2-5K vs ~100K tokens) |
| `lightContext: true` | 20-50% reduction | Only injects `HEARTBEAT.md`, skips other bootstrap files |
| Custom `model` (cheaper model) | 70-90% cost reduction | e.g., `ollama/llama3.2:1b` for simple checks |
| Keep `HEARTBEAT.md` short | Proportional | Fewer tokens = lower cost per run |
| `tasks:` blocks | Significant | Only due tasks are included; skips run if nothing due |
| `target: "none"` | Indirect | Runs turn but no delivery overhead |

**Combine `isolatedSession: true` + `lightContext: true`** for maximum savings on high-frequency heartbeats.

---

## Creative Heartbeat Use Cases

### Daily Morning Briefing

```markdown
tasks:
- name: morning-brief
  interval: 24h
  prompt: "Summarize today's calendar, weather forecast, and top 3 pending tasks."
- name: pr-check
  interval: 4h
  prompt: "Check for GitHub PRs awaiting my review. List them."
```

Config: `every: "30m"`, `activeHours: { start: "07:00", end: "20:00" }` — morning brief fires once, PR checks every 4 hours during the day.

### System Monitor

```markdown
# Monitor

tasks:
- name: disk-check
  interval: 30m
  prompt: "Check disk usage on all partitions. Alert if any > 85%."
- name: service-ping
  interval: 5m
  prompt: "Ping home server and NAS. Alert if unreachable."
```

Use a shorter `every: "5m"` if you need near-real-time monitoring.

### Tiered Alerts

```markdown
# HEARTBEAT.md

tasks:
- name: critical-check
  interval: 15m
  prompt: "Check for security alert emails or service outages. Report immediately if found."
- name: daily-review
  interval: 24h
  prompt: "Summarize open issues, pending PRs, and unread DMs."
```

---

## Debugging Heartbeat

```bash
# Check current heartbeat config
openclaw config get agents.defaults.heartbeat

# View heartbeat logs (skip reasons, delivery, errors)
openclaw logs --follow | grep -i "heartbeat"

# Check HEARTBEAT.md content
cat ~/.openclaw/workspace/HEARTBEAT.md

# Manual wake for testing
openclaw system event --text "Test heartbeat" --mode now

# Overall agent status (includes next heartbeat time)
openclaw status
```

---

## Heartbeat vs Cron

| Situation | Use Heartbeat | Use Cron |
|-----------|:------------:|:--------:|
| "Check if anything needs attention" | ✓ | |
| "Run at exactly 8:02am" | | ✓ |
| "Alert only if something is wrong" | ✓ | |
| "Send a report every Friday at 5pm" | | ✓ |
| "Monitor continuously" | ✓ | Either |
| "Weekly newsletter generation" | | ✓ |
| "Morning briefing (rough timing ok)" | ✓ | Either |
| "Isolated, fresh session per run" | ✓ (isolatedSession) | ✓ (default for cron) |

---

## Related Topics
- [cron-and-automation.md](cron-and-automation.md) — Cron scheduling, hooks, standing orders
- [software-config.md](software-config.md) — Full config patterns
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Heartbeat error fixes
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns

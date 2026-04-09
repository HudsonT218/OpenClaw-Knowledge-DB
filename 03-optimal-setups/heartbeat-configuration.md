# Heartbeat Configuration

**Last Updated**: 2026-04-08 (Cycle 3 — full config field reference added from live docs)
**Confidence**: Verified (skip reasons, config keys, HEARTBEAT.md tasks: block, live doc field reference) + Community-reported (creative patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/heartbeat (live — complete config field reference)
- https://docs.openclaw.ai/help/faq (heartbeat skip reasons)
- https://docs.openclaw.ai/gateway/troubleshooting (heartbeat debugging)
- https://blink.new/blog/openclaw-heartbeat-soul-memory-configuration-guide-2026
- https://openclaw.ai (community testimonials)

## Overview

The heartbeat is OpenClaw's proactive check-in system. On a defined interval, the agent wakes up, evaluates its `HEARTBEAT.md` task file, and sends a message to the owner if anything needs attention. This is what makes OpenClaw "proactive" rather than purely reactive — it can notify you of pending tasks, run scheduled checks, and act as a background monitor.

Community quote (@davemorin): "The first time it sends you a proactive message" is cited as an "aha moment" for most users.

---

## How Heartbeat Works

1. On each interval tick, the Gateway triggers a heartbeat run for the configured agents
2. The agent reads its `HEARTBEAT.md` file from the workspace
3. It evaluates which tasks/checks are due
4. If conditions warrant output (based on `showOk`, `showAlerts` settings), it sends a message to the paired channel
5. If the run is skipped (see skip reasons below), no message is sent and task due-times do NOT advance

---

## Basic Configuration

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "2h",              // run every 2 hours
        quiet: "22:00-07:00",    // skip during these hours (quiet hours)
      },
    },
  },
}
```

### Interval Format

Intervals use a simple duration string:

| Value | Meaning |
|-------|---------|
| `"30m"` | Every 30 minutes |
| `"1h"` | Every hour |
| `"2h"` | Every 2 hours (recommended default) |
| `"4h"` | Every 4 hours |
| `"1d"` | Daily |
| `"0"` or omitted | Disabled |

---

## Quiet Hours

The `quiet` field defines a window during which heartbeat runs are skipped entirely. This prevents the agent from waking you up at 3am with a status update.

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "1h",
        quiet: "22:00-07:00",   // 10pm to 7am — skip this window
      },
    },
  },
}
```

Format: `"HH:MM-HH:MM"` in 24-hour local time. Spans midnight are handled correctly (e.g., `"23:00-06:00"` works).

---

## HEARTBEAT.md File

The `HEARTBEAT.md` file lives in the agent's workspace (`~/.openclaw/workspace/HEARTBEAT.md`) and defines what the agent checks on each heartbeat run.

### Format

```markdown
# Heartbeat Tasks

## Daily checks
- Check email for urgent items
- Review any open GitHub PRs
- Check for calendar events in the next 3 hours

## Every 4h
- Summarize any new Slack messages
- Check weather for tomorrow

## Continuous
- Alert if disk usage > 90%
- Alert if any monitored service is down
```

### Modes

**Check mode** (default): Agent evaluates each item and only reports if something needs attention.

**Task mode**: Agent tracks specific tasks with due timestamps. Tasks only advance their due time after a successful (non-skipped) run.

---

## Skip Reasons

When a heartbeat run is skipped, the logs show a skip reason. No message is sent and task timers do not advance.

| Skip Reason | Cause | Fix |
|-------------|-------|-----|
| `quiet-hours` | Current time is within the configured quiet window | Normal — adjust `quiet` range if needed |
| `empty-heartbeat-file` | `HEARTBEAT.md` exists but contains only blank lines or the default scaffold | Add actual task content to `HEARTBEAT.md` |
| `no-tasks-due` | Task mode active but no tasks have reached their due time | Wait, or manually advance (edit due timestamps in HEARTBEAT.md) |
| `alerts-disabled` | All output options are off: `showOk: false`, `showAlerts: false`, `useIndicator: false` | Enable at least one output option |

---

## Output Configuration

Control how heartbeat results are communicated:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "2h",
        quiet: "23:00-07:00",
        showOk: false,           // don't report when everything is fine
        showAlerts: true,        // DO report when something needs attention
        useIndicator: true,      // use a visual status indicator in the message
      },
    },
  },
}
```

**Recommended**: `showOk: false` + `showAlerts: true` — you only get pinged when something needs attention.

---

## Per-Agent Heartbeat Configuration

Different agents can have different heartbeat schedules:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        heartbeat: {
          every: "1h",
          quiet: "20:00-08:00",   // work hours only
          showAlerts: true,
          showOk: false,
        },
      },
      {
        id: "personal",
        heartbeat: {
          every: "4h",
          quiet: "23:00-07:00",
          showOk: false,
          showAlerts: true,
        },
      },
      {
        id: "background-monitor",
        heartbeat: {
          every: "30m",           // frequent check for critical monitoring
          quiet: "01:00-05:00",   // minimal quiet window
          showAlerts: true,
          showOk: false,
        },
      },
    ],
  },
}
```

---

## Debugging Heartbeat

```bash
# Check current heartbeat config
openclaw config get agents.defaults.heartbeat

# View heartbeat skip reasons in logs
openclaw logs --follow | grep -i "heartbeat"

# Check HEARTBEAT.md content
cat ~/.openclaw/workspace/HEARTBEAT.md

# Force a heartbeat run (if supported)
openclaw heartbeat run

# Check overall agent status including next heartbeat
openclaw status
```

---

## Changing Heartbeat Interval Without Restart

The Gateway hot-reloads heartbeat config:

```bash
# Change interval via CLI (no restart needed)
openclaw config set agents.defaults.heartbeat.every "1h"

# Or add quiet hours
openclaw config set agents.defaults.heartbeat.quiet "23:00-07:00"
```

---

## Creative Heartbeat Use Cases

### Daily Briefing

`HEARTBEAT.md`:
```markdown
## Morning briefing (daily at 8am)
- Summarize today's calendar events
- Check weather forecast
- List any pending GitHub reviews assigned to me
- Report any unread urgent messages
```

With config: `quiet: "20:00-07:00"`, `every: "1h"` — runs at 8am, 9am, etc., but only briefs when things are due.

### System Monitor

```markdown
## Continuous monitoring
- Check disk usage on all partitions — alert if > 85%
- Ping monitored services (home server, NAS) — alert if unreachable
- Check for system updates — alert if security patches pending
```

### Project Manager

```markdown
## Daily standup (weekdays)
- Summarize open PRs and their status
- List any issues with no assignee
- Check CI pipeline status
```

---

## Advanced HEARTBEAT.md Patterns

### Tiered Alert System

Structure tasks by urgency tier so the agent only escalates genuinely critical items:

```markdown
# HEARTBEAT.md

## CRITICAL (always alert immediately)
- Check if any monitored service returns non-200 — alert with service name and error
- Check disk usage — alert if any partition > 95%
- Check for security alert emails in inbox — alert with subject

## IMPORTANT (alert if actionable)
- Check for GitHub PRs awaiting my review for > 24h
- Check for unread DMs that appear to require a response
- Scan for calendar conflicts tomorrow

## INFORMATIONAL (daily digest only)
- Summarize new issues opened in my repos
- Summarize Slack channel activity
- List any tasks that have been pending > 3 days

## Daily morning summary (run once at 8am)
- Today's calendar events
- Weather forecast for today
- Top 3 priorities from task list
```

### Conditional Channel Routing

Route heartbeat output to different channels based on urgency:

```json5
{
  agents: {
    list: [
      {
        id: "monitor",
        heartbeat: {
          every: "30m",
          quiet: "02:00-06:00",
          showAlerts: true,
          showOk: false,
          // Critical alerts go to phone (Telegram), non-critical to desktop (Discord)
          alertChannel: "telegram",
          summaryChannel: "discord",
        },
      },
    ],
  },
}
```

### Weekday vs Weekend Schedules

Use quiet hours asymmetrically to create effective weekday/weekend schedules:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        heartbeat: {
          every: "1h",
          // Weekdays: 8am-7pm active. Weekends: silent (handled by HEARTBEAT.md conditions)
          quiet: "19:00-08:00",
        },
      },
    ],
  },
}
```

In the `HEARTBEAT.md`, check day of week:
```markdown
## Work tasks (skip if weekend)
- Check for urgent emails from my team

## Always active
- Alert if disk > 90%
```

---

## HEARTBEAT.md: Full Format Reference

```markdown
# HEARTBEAT.md

# Standard section headers the agent checks:

## Daily checks
Tasks checked once per day (tracked by due timestamp)

## Hourly checks  
Tasks checked every run interval

## Morning only
Tasks with time-of-day awareness (agent evaluates current time)

## Weekday only
Tasks that reference weekdays

## Continuous / Always
Tasks checked on every run regardless of schedule

## Alerts
Conditions that trigger immediate messages (not batched)
```

The agent interprets section headings naturally — you don't need to follow a rigid schema. The agent reads the file as instructions and uses judgment about timing. For strict scheduling, cron jobs are more reliable.

---

## Complete Config Field Reference

From the live docs at `https://docs.openclaw.ai/gateway/heartbeat` (verified 2026-04-08):

### Interval and Timing Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `every` | Duration string | `"30m"` (or `"1h"` with Anthropic OAuth) | Run interval. `"0m"` disables. |
| `activeHours` | Object | — | Time window: `start` (HH:MM, inclusive), `end` (HH:MM, exclusive), optional `timezone` |

`activeHours` replaces the simpler `quiet` field with explicit timezone support:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "1h",
        activeHours: {
          start: "08:00",
          end: "22:00",
          timezone: "America/New_York",
        },
      },
    },
  },
}
```

### Model and Processing Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `model` | `provider/model` string | — | Override model for heartbeat runs only |
| `includeReasoning` | boolean | `false` | Deliver reasoning steps as separate messages |
| `lightContext` | boolean | `false` | Inject only `HEARTBEAT.md`; skip full conversation history |
| `isolatedSession` | boolean | `false` | Fresh session per run — no conversation history |
| `suppressToolErrorWarnings` | boolean | `false` | Suppress tool errors during runs |

### Delivery Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `target` | `"last"` \| `"none"` \| channel ID | `"last"` | Destination: last contact, no send, or specific channel |
| `to` | string | — | Optional recipient override (channel-specific format) |
| `accountId` | string | — | Multi-account channel targeting |
| `directPolicy` | `"allow"` \| `"block"` | `"allow"` | Allow or block DM delivery |
| `prompt` | string | — | Custom prompt body (replaces default, not merged) |
| `ackMaxChars` | number | `300` | Max characters after `HEARTBEAT_OK` before delivery |
| `session` | string | `"main"` | Session key for the heartbeat run |

### Extreme Cost Optimization

Combine `isolatedSession: true` and `lightContext: true` to reduce tokens from ~100K to ~2–5K per run:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        isolatedSession: true,    // no conversation history loaded
        lightContext: true,       // only HEARTBEAT.md injected
        showOk: false,            // no output when nothing is wrong
      },
    },
  },
}
```

This is the recommended setup for high-frequency heartbeats (every 30 minutes) where cost is a concern.

---

## HEARTBEAT.md tasks: Block (Structured Interval Tasks)

The `tasks:` block enables precise per-task intervals within a single heartbeat file. Only tasks that are due on the current tick are included in the prompt — if no tasks are due, the heartbeat is skipped entirely (`reason=no-tasks-due`).

```markdown
# HEARTBEAT.md

## Always check
- Alert if disk usage > 90% on any mount

tasks:
  - name: inbox-triage
    interval: 30m
    prompt: "Check for urgent unread emails and flag anything time-sensitive."

  - name: calendar-scan
    interval: 2h
    prompt: "Check for upcoming meetings in the next 4 hours that need prep or follow-up."

  - name: github-review
    interval: 4h
    prompt: "List any PRs awaiting my review for more than 2 hours."

  - name: daily-standup
    interval: 1d
    prompt: "Summarize yesterday's git commits and today's open issues."
```

Task state (last-run timestamps) persists in session state under `heartbeatTaskState`.

The non-tasks content above the `tasks:` block is appended as additional context after the due-task list.

---

## Updated Skip Reasons (From Live Docs)

| Skip Reason | Cause |
|-------------|-------|
| `alerts-disabled` | All visibility controls disabled (showOk, showAlerts, useIndicator all false) |
| `empty-heartbeat-file` | `HEARTBEAT.md` contains only whitespace/headers |
| `no-tasks-due` | Tasks block present but no tasks are due this tick |
| `dm-blocked` | `directPolicy: "block"` is set |
| `quiet-hours` | Run falls outside `activeHours` window |

---

## Response Contract

The agent signals a clean run by including `HEARTBEAT_OK` at the start or end of its reply. OpenClaw:
1. Strips the `HEARTBEAT_OK` token from the message
2. Drops messages that are ≤ 300 characters (the `ackMaxChars` threshold) — these are silent OK acknowledgments
3. Delivers non-OK replies (alerts) to the configured `target`

This means: if the agent finds nothing wrong and says only `HEARTBEAT_OK All clear`, you receive no message. Only substantive alerts get through.

---

## Heartbeat vs Cron: When to Use Each

| Situation | Use Heartbeat | Use Cron |
|-----------|--------------|----------|
| "Check if anything needs attention" | Yes | No |
| "Run at exactly 8:02am" | No | Yes |
| "Alert only if something is wrong" | Yes (`showOk: false`) | No |
| "Send a report every Friday at 5pm" | No | Yes |
| "Monitor disk usage continuously" | Yes | Either |
| "Weekly newsletter generation" | No | Yes |
| "Morning briefing (rough timing ok)" | Yes | Either |

---

## Heartbeat Token Cost

Each heartbeat run consumes tokens (the agent reads HEARTBEAT.md + current context + evaluates tasks). Approximate costs:

| Setup | Tokens Per Run | Cost at $3/M |
|-------|---------------|--------------|
| Minimal HEARTBEAT.md (10 lines) | ~2,000-4,000 | ~$0.006-0.012 |
| Medium (30 tasks, some tool calls) | ~10,000-20,000 | ~$0.03-0.06 |
| Heavy (50 tasks, multiple tool calls) | ~30,000-50,000+ | ~$0.09-0.15 |

**At `every: "1h"` with medium setup**: ~$0.72-1.44/day per agent. Use `every: "4h"` or `every: "1d"` for cost-sensitive setups.

**Tip**: Use `showOk: false` — when nothing needs attention, the agent can skip or return a short response rather than a full summary, reducing token usage.

---

## Related Topics
- [config-schema-reference.md](config-schema-reference.md) — Full heartbeat config field reference in schema context
- [software-config.md](software-config.md) — Full config patterns
- [cron-and-automation.md](cron-and-automation.md) — Cron scheduling (complement to heartbeat)
- [task-flow.md](task-flow.md) — Durable multi-step task orchestration (v2026.4.2+)
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Heartbeat error fixes
- [../05-memory-optimization/memory-system.md](../05-memory-optimization/memory-system.md) — HEARTBEAT.md lives in the workspace alongside MEMORY.md
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns
- [../10-tips-and-tricks/power-user-tips.md](../10-tips-and-tricks/power-user-tips.md) — CLI tips

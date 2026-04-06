# Automation with OpenClaw

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/heartbeat (referenced)
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/help/faq

## Overview

OpenClaw has built-in cron scheduling, heartbeat tasks, and event-driven automation. This makes it a true always-on autonomous assistant — not just a chatbot you ping when you need something.

## Heartbeat (Always-On Background Tasks)

The heartbeat is OpenClaw's internal scheduler. Configure it to run regular tasks:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "2h",           // run every 2 hours
        quiet: "22:00-07:00",  // quiet hours (no runs)
      },
    },
  },
}
```

### HEARTBEAT.md File

Create a `HEARTBEAT.md` in your workspace to define what the heartbeat does:

```markdown
# Heartbeat Tasks

## Daily (every 24h)
- Check for new GitHub notifications and summarize
- Review calendar for tomorrow and send me a prep message
- Check email inbox for anything urgent

## Every 2 hours
- Monitor Sentry for new errors
- Check if any background tasks need follow-up
```

**Note**: An empty or scaffolding-only HEARTBEAT.md causes the heartbeat to skip with reason `empty-heartbeat-file`. Add actual tasks.

### Heartbeat Skip Reasons

| Reason | Meaning | Fix |
|--------|---------|-----|
| `quiet-hours` | Outside active window | Adjust `quiet` config |
| `empty-heartbeat-file` | HEARTBEAT.md has no tasks | Add actual task content |
| `no-tasks-due` | Task mode — no intervals due yet | Wait or adjust intervals |
| `alerts-disabled` | All visibility disabled | Enable `showOk` or `showAlerts` |

---

## Cron Jobs

Schedule one-off or recurring tasks with cron syntax:

```bash
# Add a cron job via CLI
openclaw cron add --schedule "0 9 * * 1-5" --message "Send me a morning briefing"

# List cron jobs
openclaw cron list

# Remove a cron job
openclaw cron remove <id>
```

Via config:
```json5
{
  gateway: {
    cron: {
      jobs: [
        {
          id: "morning-briefing",
          schedule: "0 9 * * 1-5",      // 9am weekdays
          message: "Good morning! Give me today's briefing: calendar, tasks, and top priorities.",
          channel: "telegram",
        },
        {
          id: "weekly-review",
          schedule: "0 18 * * 5",        // Friday 6pm
          message: "It's Friday! Give me a weekly review and set up next week's priorities.",
        },
      ],
    },
  },
}
```

---

## Webhook-Based Automation

Connect external services to trigger OpenClaw:

### Sentry Integration

Automatically handle errors as they come in:
```
Sentry error → webhook → OpenClaw agent → analyze error → fix code → open PR
```

Community quote (@nateliason):
> "Autonomously running tests on my app and capturing errors through a sentry webhook then resolving them and opening PRs."

---

## Background Task Execution

The agent can run long background tasks using the `exec` tool and `process` management:

```
# In chat:
"Monitor my server logs for the next hour and alert me if you see any errors"

"Run the test suite in the background and let me know when it finishes"

"Download and process all my starred GitHub repos — let me know when done"
```

---

## Multi-Agent Automation Pipelines

Chain agents for complex workflows:

```json5
{
  agents: {
    list: [
      {
        id: "monitor",
        description: "Monitors for events and delegates work",
        heartbeat: { every: "15m" },
      },
      {
        id: "executor",
        description: "Executes tasks assigned by monitor agent",
        tools: { allow: ["exec", "github", "message"] },
      },
    ],
  },
}
```

Sub-agent orchestration via the `subagents` / `sessions_*` tools.

---

## Practical Automation Examples

### Daily Standup

```markdown
# HEARTBEAT.md
## Daily at 9am
- Check GitHub for any open PRs, reviews needed, or failed CI
- Check calendar for today's meetings
- Send me a standup message to Telegram with: yesterday's git commits, today's schedule, and any blockers
```

### Autonomous Code Review

Use a cron job + GitHub skill:
```json5
{
  cron: {
    jobs: [{
      schedule: "0 */2 * * *",
      message: "Check for any new PRs on my repos that need review. If there are any, do a detailed code review and leave comments."
    }]
  }
}
```

### Log Monitoring

```
Tell the agent once: "Every hour, check /var/log/nginx/error.log for new errors. 
If you find any new 500 errors, message me on Telegram with a summary."
```

---

## Related Topics
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations
- [development-workflows.md](development-workflows.md) — Dev automation
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Heartbeat error fixes
- [../03-optimal-setups/software-config.md](../03-optimal-setups/software-config.md) — Config reference

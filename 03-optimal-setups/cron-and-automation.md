# Cron Jobs and Automation

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/concepts/automation (pending scrape)
- https://docs.openclaw.ai/gateway/configuration
- https://openclaw.ai (community testimonials — cron/proactive features cited)
- https://docs.openclaw.ai/help/faq

## Overview

OpenClaw supports scheduled automation beyond the heartbeat system via cron-style jobs. The agent can be configured to run specific tasks on a schedule, making it a true background assistant — not just reactive to messages.

This is cited as one of OpenClaw's key differentiators: the agent acts proactively, not just when you ping it.

Community quote (@jonahships_):
> "It's the fact that claw can just keep building upon itself just by talking to it in discord is crazy."

---

## Two Automation Systems

OpenClaw has two related but distinct automation systems:

| System | Purpose | Config Key |
|--------|---------|------------|
| **Heartbeat** | Periodic check-ins, status monitoring, proactive alerts | `agents.defaults.heartbeat` |
| **Cron jobs** | Scheduled task execution on a fixed schedule | `cron` config block or gateway `cron` tool |

---

## Cron Jobs via Config

Cron jobs can be defined in the config file:

```json5
{
  cron: {
    jobs: [
      {
        id: "daily-briefing",
        schedule: "0 8 * * 1-5",    // 8am weekdays (standard cron syntax)
        agent: "main",
        prompt: "Give me a morning briefing: today's calendar, open PRs, and weather.",
        channel: "telegram",
      },
      {
        id: "weekly-review",
        schedule: "0 17 * * 5",     // 5pm Friday
        agent: "work",
        prompt: "Summarize this week's git activity, completed tasks, and what's pending for Monday.",
        channel: "discord",
        account: "work-bot",
      },
      {
        id: "system-check",
        schedule: "*/30 * * * *",   // every 30 minutes
        agent: "monitor",
        prompt: "Check disk, CPU, and memory. Alert only if any metric exceeds threshold.",
      },
    ],
  },
}
```

### Cron Schedule Format

Standard 5-field cron syntax:
```
┌─────── minute (0-59)
│ ┌───── hour (0-23)
│ │ ┌─── day of month (1-31)
│ │ │ ┌─ month (1-12)
│ │ │ │ ┌ day of week (0-7, Sunday=0 or 7)
│ │ │ │ │
* * * * *
```

Common patterns:

| Schedule | Cron Expression |
|----------|----------------|
| Every 15 minutes | `*/15 * * * *` |
| Every hour | `0 * * * *` |
| 8am daily | `0 8 * * *` |
| 8am weekdays | `0 8 * * 1-5` |
| 9am Monday | `0 9 * * 1` |
| Midnight daily | `0 0 * * *` |
| 5pm Friday | `0 17 * * 5` |

---

## Cron Jobs via Self-Configuration (Conversational)

One of OpenClaw's most powerful features: you can ask it to add cron jobs for you through conversation. The agent has access to the `cron` tool when `gateway` access is enabled for the owner:

```
User: "Add a daily briefing at 8am on weekdays. Include calendar, weather, and pending PRs."
Agent: Creates the cron job, confirms the schedule, no restart needed.
```

This works because the agent can use the `gateway` tool (owner-only) to modify its own configuration and add cron entries.

---

## Automation via HEARTBEAT.md (Simpler Option)

For less precision-critical automation, HEARTBEAT.md is easier to configure than raw cron:

```markdown
# HEARTBEAT.md

## Daily tasks
- Check email for urgent items needing response today
- Review calendar for tomorrow's events and prep notes
- Check open GitHub issues I'm assigned to

## Morning only (7am-9am)
- Fetch weather for commute
- Read daily news digest

## Evening only (5pm-7pm)
- Summarize Slack messages from today
- Log any tasks I completed
```

With heartbeat set to `every: "1h"` and appropriate quiet hours, this gives effective scheduling without precise cron syntax.

---

## Real Automation Examples from the Community

### Sentry → GitHub (via @nateliason)

```json5
{
  cron: {
    jobs: [
      {
        id: "sentry-monitor",
        schedule: "*/10 * * * *",   // every 10 minutes
        agent: "coding",
        prompt: "Check for new Sentry errors. For any new error, attempt to resolve it and open a GitHub PR with the fix.",
      },
    ],
  },
}
```

### IoT Air Quality Manager (via @antonplex)

```json5
{
  cron: {
    jobs: [
      {
        id: "air-quality-check",
        schedule: "0 * * * *",      // every hour
        agent: "home",
        prompt: "Check current air quality readings. Adjust Winix purifier to optimal setting based on my biomarker optimization goals.",
      },
    ],
  },
}
```

### Daily Writing Prompt

```json5
{
  cron: {
    jobs: [
      {
        id: "writing-prompt",
        schedule: "0 9 * * *",     // 9am daily
        agent: "creative",
        prompt: "Generate a thoughtful writing prompt based on my recent Obsidian notes. Post to Telegram.",
        channel: "telegram",
      },
    ],
  },
}
```

---

## CLI Commands for Cron Management

```bash
# List active cron jobs
openclaw cron list

# Disable a cron job
openclaw cron disable daily-briefing

# Enable a cron job
openclaw cron enable daily-briefing

# Run a cron job immediately (test mode)
openclaw cron run daily-briefing

# View cron execution history
openclaw cron history
```

---

## Combining Cron + Skills

The most powerful automations combine cron scheduling with skills:

```json5
{
  agents: {
    list: [
      {
        id: "automation-agent",
        skills: ["github", "calendar", "obsidian", "web-research"],
        tools: { allow: ["web_search", "apply_patch", "message"] },
      },
    ],
  },
  cron: {
    jobs: [
      {
        id: "weekly-research-digest",
        schedule: "0 18 * * 5",    // Friday 6pm
        agent: "automation-agent",
        prompt: "Research the top 5 AI developments this week. Write a summary to my Obsidian vault as 'Weekly AI Digest [DATE]'. Then send me a brief message with the key highlights.",
      },
    ],
  },
}
```

---

## Troubleshooting Cron Jobs

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Job never runs | Schedule syntax error | Validate cron expression with an online tester |
| Job runs but no message | Channel not configured or `showOk: false` | Add `channel` to job config |
| Job output goes to wrong agent | `agent` field mismatch | Check `agent` ID matches an `agents.list[].id` |
| Gateway restart clears jobs | Jobs added via `cron` tool not persisted | Ensure gateway `cron` tool writes to persistent config |

---

## Related Topics
- [heartbeat-configuration.md](heartbeat-configuration.md) — Heartbeat scheduling
- [software-config.md](software-config.md) — Full config patterns
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations for automation
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Detailed automation examples

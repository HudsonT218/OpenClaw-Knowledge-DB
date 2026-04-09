# Notification Systems

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/session
- https://docs.openclaw.ai/automation/hooks.md

## Overview

OpenClaw does not have a dedicated notification subsystem — instead, notifications are implemented by composing existing primitives: channels as delivery mechanisms, heartbeats for monitoring-triggered alerts, hooks for event-triggered alerts, and agent tools for proactive messaging. This page documents patterns for building reliable notification workflows.

---

## Core Notification Mechanisms

| Mechanism | When to Use | Latency |
|-----------|------------|---------|
| Heartbeat tasks | Periodic monitoring (check X every N minutes and alert if Y) | Minutes |
| Hooks (message:received, etc.) | Respond to events in real time | Seconds |
| Agent tool (`agent_send`) | Agent proactively sends alerts across channels | Seconds |
| Webhook → agent → channel | External systems trigger alerts | Seconds |
| Cron → agent | Scheduled digest/summary notifications | Configurable |

---

## Pattern 1: Monitoring Alerts via Heartbeat

The most common notification pattern: heartbeat checks a condition and sends an alert when triggered.

### HEARTBEAT.md Example

```markdown
# Heartbeat Tasks

## Server Health Check
interval: 5m
Check if my web server at https://mysite.com is responding. 
If it returns non-200 or times out, send me a Telegram message with the status.

## Daily Digest
interval: 24h
activeHours: 9-17
Summarize today's GitHub notifications and pending PRs. Send the summary to my Telegram.

## Disk Space Alert
interval: 1h
Check disk usage on /. If over 85%, alert me immediately with current usage breakdown.
```

### Config for Alert Channel

```json5
{
  heartbeat: {
    isolatedSession: true,
    lightContext: true,
    showOk: false,        // only notify on action items, not on OK
    target: {
      channel: "telegram",
      account: "personal",
    },
  },
}
```

`showOk: false` is critical — it suppresses the "everything is fine" messages and only fires when the agent has something to report.

---

## Pattern 2: Event-Triggered Notifications via Hooks

Use hooks to fire notifications when specific events occur in the Gateway.

### Alert on Incoming Message from Unknown User

```typescript
// In a plugin: hooks/new-user-alert.ts
api.registerHook("message:received", async (event) => {
  if (!event.isPaired && event.channel !== "webhook") {
    await api.sendMessage({
      channel: "telegram",
      account: "personal",
      text: `New unpaired user on ${event.channel}: ${event.senderId}`,
    });
  }
  return { block: false }; // don't block — just notify
});
```

### Alert on Gateway Startup

```typescript
api.registerHook("gateway:startup", async () => {
  await api.sendMessage({
    channel: "telegram",
    account: "personal",
    text: "OpenClaw Gateway started successfully",
  });
});
```

### Available Hook Events for Notifications

| Event | When Fired |
|-------|-----------|
| `gateway:startup` | Gateway process starts |
| `message:received` | Any incoming message from a channel |
| `message:sent` | Agent sends a reply |
| `command:new` | New conversation started |
| `command:reset` | Conversation reset |
| `agent:bootstrap` | Agent session initialized |
| `session:compact:before` | About to compact session |

---

## Pattern 3: Cross-Channel Notifications via `agent_send`

The `agent_send` tool lets agents send messages to any channel without the user explicitly requesting it.

### Example: Alert to Different Channel

Scenario: You interact with your agent via Slack but want critical alerts also sent to your phone (Telegram).

In SOUL.md or AGENTS.md:
```markdown
## Notification Rules
- For urgent matters (system outages, security alerts, failed payments), ALWAYS send 
  a notification to my Telegram in addition to replying here.
- Use agent_send with channel: "telegram", account: "personal" for these alerts.
```

Or configure in a skill:
```markdown
---
name: alert_rules
---
# Alert Routing Rules

When you detect any of the following, use agent_send to notify my Telegram immediately:
- Server down or 5xx errors
- Budget exceeded ($50+ in one day)
- Unauthorized access attempt
- Scheduled task failure
```

---

## Pattern 4: Webhook → Agent → Channel Pipeline

External systems fire webhooks, agent processes them, sends notifications.

### Architecture

```
Monitoring tool (Datadog/UptimeRobot/PagerDuty)
    → POST /webhooks/monitoring
        → OpenClaw agent processes alert
            → Agent sends formatted notification via Telegram/Slack/Discord
```

### Config

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "monitoring",
          path: "/webhooks/monitoring",
          secret: "$MONITORING_SECRET",
          agent: "main",
        },
      ],
      dmPolicy: "open",
    },
    telegram: {
      accounts: [
        {
          id: "personal",
          token: "$TELEGRAM_BOT_TOKEN",
        },
      ],
    },
  },
}
```

In AGENTS.md or SOUL.md:
```markdown
When you receive a webhook from the monitoring endpoint, format the alert clearly 
and send it to my Telegram immediately. Include: severity, what failed, suggested action.
```

---

## Pattern 5: Escalation Chains

For critical alerts that require acknowledgment:

```markdown
# HEARTBEAT.md — Critical DB Check

## Database Health
interval: 2m
Check PostgreSQL at localhost:5432. 
If unhealthy:
1. Send Telegram alert with error details
2. Wait 10 minutes
3. If still unhealthy, send a second Telegram with "ESCALATION: DB still down"
4. Log to MEMORY.md with timestamp
```

Multi-channel escalation in AGENTS.md:
```markdown
## Alert Escalation Policy
Level 1 (first occurrence): Notify via Telegram
Level 2 (if still unresolved after 15 min): Also email via Gmail skill
Level 3 (if unresolved after 1 hour): Send to team Slack channel
```

---

## Pattern 6: Quiet Hours

Suppress non-critical notifications during sleep or focus time:

```json5
{
  heartbeat: {
    activeHours: "8-22",     // only run heartbeat between 8 AM and 10 PM
    timezone: "America/New_York",
  },
}
```

For dynamic quiet hours (e.g., suppress during meetings), use a condition in the heartbeat task:

```markdown
## Non-critical Alerts
interval: 30m
Check for new email summaries. But ONLY send an alert if it's between 9 AM and 5 PM 
on a weekday AND my calendar shows no meeting in the next 30 minutes.
```

---

## Pattern 7: Digest Notifications

Batch multiple notifications into a single daily/weekly digest instead of sending individually:

```markdown
## Morning Briefing
interval: 24h
activeHours: 8-9

Create a morning digest including:
- Unread GitHub notifications (PRs, issues assigned to me)
- Any failed cron jobs from last 24 hours
- Top 3 calendar events for today
- Any budget alerts from provider dashboards

Send as a single formatted Telegram message.
```

---

## Notification Formatting Best Practices

Agents can format notifications using Markdown (for channels that support it):

```markdown
## Alert Format
When sending notifications, use this format:
🚨 **[SEVERITY]** _Short title_
• What: [what happened]
• When: [ISO timestamp]  
• Action: [what to do]
[link if applicable]
```

> **Note:** Emoji usage in notifications is fine — this is a runtime instruction in agent files, not a codebase restriction. The system prompt instructs the agent, which generates the notification content.

---

## Debugging Notifications

```bash
# Watch for notification-related activity
openclaw logs --follow --grep "agent_send\|heartbeat\|hook"

# Test a heartbeat run manually
openclaw heartbeat run --once

# Check webhook delivery
openclaw logs --follow --grep "webhook"

# Verify channels are connected
openclaw status
```

### Common Notification Issues

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Heartbeat fires but no Telegram | Target channel not configured | Check `heartbeat.target.channel` matches channel account |
| `showOk: true` flooding messages | Default sends every heartbeat result | Set `showOk: false` |
| Alerts during off-hours | `activeHours` not set | Add `activeHours: "8-22"` to heartbeat config |
| Hook not firing | Plugin not loaded or hook event typo | `openclaw plugins list`, check event name spelling |
| Webhook alerts duplicated | Multiple webhook accounts routing to same agent | Check webhook path uniqueness |

---

## Related Topics

- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Full heartbeat setup
- [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — Hook events and handlers
- [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md) — Webhook channel config
- [../03-optimal-setups/cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) — Cron-based scheduling

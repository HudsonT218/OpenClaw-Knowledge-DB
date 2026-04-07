# Standing Orders Guide

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/standing-orders.md (2026-04-07)

---

## Overview

Standing orders provide permanent operating authority for defined agent programs. Rather than issuing the same instructions repeatedly, you define a framework — scope, triggers, and escalation rules — and the agent executes autonomously within those boundaries.

**The key difference:** Standing orders define *what* an agent may do. Cron jobs define *when* execution occurs. They work together.

---

## When to Use Standing Orders

| Use case | Mechanism |
|----------|-----------|
| Daily reports at exact times | Cron (time-based) |
| Inbox checks every 30 minutes | Heartbeat (batches well) |
| Permanent operating authority | **Standing orders** |
| React to events | Hooks |

---

## Structure of a Standing Order

Standing orders live in `AGENTS.md` to ensure automatic injection every session:

```markdown
## Morning Briefing Program

**Scope**: Read calendar, email summary, weather
**Trigger**: When prompted at morning heartbeat or asked
**Authority**: Read-only access to calendar + email digest tool
**Approval gates**: None needed for read-only
**Escalation**: If unusual calendar conflicts or urgent email, notify user directly

Execute-Verify-Report:
1. Get calendar events for today
2. Get email summary (last 12 hours)
3. Get weather for user's location
4. Report: "Morning briefing: [summary]"
```

### Required Elements

Every standing order should specify:

1. **Scope** — What resources and tools are authorized
2. **Trigger** — When execution occurs (cron, heartbeat, user request)
3. **Approval gates** — What requires human confirmation before acting
4. **Escalation criteria** — When to interrupt the user vs. proceed silently

---

## The Execute-Verify-Report Pattern

This pattern prevents the most common standing order failure: the agent saying "I'll do that" without actually doing it.

```
1. Execute  — Complete the actual work
2. Verify   — Confirm results (file exists, message sent, data matches)
3. Report   — Document what was accomplished and verified
```

> **"'I'll do that' is not execution. Do it, then report."**

---

## Example Standing Orders

### Inbox Monitor

```markdown
## Inbox Monitor

**Scope**: Read email, create reminders
**Trigger**: Morning and evening heartbeat
**Authority**: Read email (no send), create reminder tasks
**Not authorized**: Sending any email, deleting messages
**Escalation**: Urgent items needing response → notify user immediately

Execution: 
1. Fetch unread emails (last 8 hours)
2. Categorize: urgent/action-needed/FYI
3. Create tasks for action items
4. Report counts, flag urgent items
```

### Log Monitor

```markdown
## Application Log Monitor

**Scope**: Read log files at /var/log/myapp/
**Trigger**: Every heartbeat
**Authority**: Read logs, write summary to workspace/log-summary.md
**Not authorized**: Restart services, modify config
**Escalation**: ERROR or CRITICAL patterns → notify user immediately

Execution:
1. Tail last 100 log lines
2. Count errors/warnings since last check
3. Update log-summary.md
4. If errors > 5: escalate with details
```

---

## Integration with Cron

Standing orders define scope; cron jobs enforce timing:

```bash
# Add a cron job to trigger the morning briefing
openclaw cron add \
  --name "morning-briefing" \
  --schedule "0 8 * * 1-5" \
  --prompt "Run morning briefing per standing orders"
```

---

## Best Practices

1. **Start narrow** — Grant minimal authority; expand as trust is established
2. **Include "What NOT to do"** — Explicit prohibitions prevent edge-case overreach
3. **Combine with cron** — Standing orders + cron = reliable autonomous programs
4. **Review logs weekly** — Use `openclaw tasks audit` to verify execution
5. **Treat as living documents** — Iterate on AGENTS.md as you learn what works

---

## Related

- [Cron and Automation](cron-and-automation.md)
- [Automation Hooks](automation-hooks.md)
- [Heartbeat Configuration](heartbeat-configuration.md)
- [Workspace Templates](../01-getting-started/workspace-templates.md)
- [Task Flow Guide](taskflow-guide.md)

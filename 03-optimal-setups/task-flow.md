# Task Flow

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/taskflow
- https://www.openclawplaybook.ai/blog/openclaw-2026-4-2-release-task-flows-android-assistant/
- https://docs.openclaw.ai/automation
- https://aicybr.com/blog/openclaw-guide

## Overview

Task Flow is OpenClaw's durable workflow orchestration layer. It manages multi-step workflows with persistent state and revision tracking, coordinating background tasks across sequential or branching operations that survive gateway restarts.

**Introduced in**: v2026.4.2

> "Task Flow is the flow orchestration substrate that sits above background tasks."

**Decision rule**: Use plain background tasks for single operations; use Task Flow for multi-step pipelines that must survive restarts.

---

## Core Concepts

### Background Tasks vs. Task Flow

| Feature | Background Tasks | Task Flow |
|---------|----------------|-----------|
| Single operation | Yes | No (overkill) |
| Multi-step pipeline | Partial | Yes |
| Survives gateway restart | No | Yes |
| Revision tracking | No | Yes |
| Conflict detection | No | Yes |
| Inspect/recover CLI | `openclaw tasks` | `openclaw tasks flow` |

### Managed vs. Mirrored Sync Modes

**Managed Mode**
Task Flow controls the complete lifecycle — creating tasks as steps, monitoring completion, and advancing state automatically.

Example: A weekly report flow creates tasks in sequence:
1. `gather-data` → when complete, creates →
2. `generate-report` → when complete, creates →
3. `deliver-report`

**Mirrored Mode**
Task Flow observes externally-created tasks (from cron jobs, CLI commands, or other sources) without controlling their execution. Provides unified progress visibility for independent operations forming a collective workflow.

---

## State Management & Revision Tracking

Each flow persists its own state document. Revision tracking detects conflicts when concurrent sources attempt simultaneous flow advancement — preventing race conditions in parallel workflow execution.

**Gateway restart behavior**: Progress survives restarts. Flows that were mid-step resume from their last persisted state.

---

## Cancel Semantics

Cancelling a flow sets a **sticky cancel intent** that:
1. Terminates actively running child tasks
2. Blocks new steps from being scheduled
3. **Persists across gateway restarts** — cancelled flows stay suspended even after system recovery

```bash
# Cancel a running flow
openclaw tasks flow cancel <lookup>
```

This "managed child task spawning plus sticky cancel intent allows external orchestrators to stop scheduling immediately and let parent Task Flows settle to cancelled once active child tasks finish."

---

## CLI Commands

```bash
# List active and recent flows with status
openclaw tasks flow list

# Inspect a specific flow
openclaw tasks flow show <lookup>

# Cancel a flow and all child tasks
openclaw tasks flow cancel <lookup>

# Individual task inspection (flows coordinate tasks, not replace them)
openclaw tasks list
openclaw tasks show <task-id>
```

`<lookup>` accepts flow ID, name, or partial match.

---

## Plugin Integration

Plugins gain first-class Task Flow access through the `api.runtime.taskFlow` seam:

```typescript
// In a plugin handler
const flow = await ctx.api.runtime.taskFlow.create({
  name: 'weekly-report',
  mode: 'managed',
  steps: ['gather', 'generate', 'deliver']
});

// Advance to next step
await flow.advance({ step: 'generate', result: gatherResult });
```

This API was introduced in v2026.4.2.

---

## Automation Decision Framework

From the official docs — choose the right automation tool:

| Requirement | Tool |
|-------------|------|
| Exact timing (run at 9am Monday) | Cron jobs |
| Flexible periodic checks (every 30 min) | Heartbeat |
| Multi-step orchestration with durability | Task Flow |
| Lifecycle event reactions | Hooks |
| Persistent agent directives | Standing Orders (in AGENTS.md) |

---

## Standing Orders

Standing Orders are permanent agent directives stored in workspace files (recommended location: `AGENTS.md`). They define the *what* for agents; cron jobs define the *when*.

### Structure

Each standing order specifies:
1. **Scope** — authorized actions and domain
2. **Triggers** — execution timing or condition
3. **Approval gates** — actions requiring human sign-off
4. **Escalation rules** — conditions requiring human involvement

### Execute-Verify-Report Discipline

The recommended pattern for standing order execution:
1. **Execute** — complete the actual work
2. **Verify** — confirm correct results
3. **Report** — document completion and findings

This prevents agents from merely acknowledging tasks without completing them.

### Example Standing Orders in AGENTS.md

```markdown
## Standing Orders

### Weekly Content Pipeline
**Scope**: Blog post drafting and social scheduling
**Trigger**: Every Monday 9am via cron
**Authorization**: Draft content, schedule to buffer queue
**Approval gates**: Posts during first 30-day period; financial content always
**Escalation**: If draft quality score <70%, flag for human review
**Maximum retries**: 3 attempts, then escalate

### Financial Monitoring
**Scope**: Transaction analysis and budget variance reporting
**Trigger**: Daily 6am via cron + real-time on transactions >$500
**Authorization**: Read transactions, generate reports, send alerts
**Approval gates**: All actions above $500 or budget variances >20%
**Escalation**: If reconciliation fails twice, pause and alert immediately

### System Health
**Scope**: Service monitoring and automatic restart
**Trigger**: Continuous, every 5 minutes via heartbeat
**Authorization**: Check service status, restart failed services once
**Escalation**: If restart fails twice, alert via Telegram immediately
```

### Best Practices

- Begin with narrow authority, expand as trust develops
- Define explicit "What NOT to do" boundaries in the standing order
- Include maximum retry limits (prevent infinite loops — max 3 attempts)
- Review agent logs weekly to verify compliance
- Treat standing orders as living documents requiring periodic updates
- Put standing orders in `AGENTS.md` — it's auto-injected every session

---

## Use Case Examples

### Weekly Report Flow (Managed Mode)

```json5
// In cron config, trigger the weekly report
{
  cron: {
    jobs: [
      {
        id: "weekly-report",
        schedule: "0 9 * * MON",  // 9am Monday
        message: "Generate this week's performance report",
        agentId: "analytics-agent"
      }
    ]
  }
}
```

The analytics-agent uses a Task Flow to coordinate: data gathering → report generation → distribution — surviving any gateway restart mid-pipeline.

### n8n Integration (Mirrored Mode)

An n8n automation creates tasks in OpenClaw via webhook. A mirrored Task Flow provides unified visibility into n8n-driven + OpenClaw-native task progress through one CLI interface.

---

## Related Topics

- [03-optimal-setups/cron-and-automation.md](cron-and-automation.md) — Cron scheduling
- [03-optimal-setups/heartbeat-configuration.md](heartbeat-configuration.md) — Heartbeat monitoring
- [03-optimal-setups/hooks-system.md](hooks-system.md) — Event-driven hooks
- [01-getting-started/persona-files.md](../01-getting-started/persona-files.md) — AGENTS.md for standing orders
- [08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns

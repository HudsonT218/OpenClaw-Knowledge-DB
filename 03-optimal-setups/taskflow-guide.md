# Task Flow Guide

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/taskflow.md (2026-04-07)

---

## Overview

Task Flow is the flow orchestration substrate that sits above background tasks. It manages multi-step workflows with durable state, revision tracking, and survivability across gateway restarts.

**Use Task Flow for:** Multi-step pipelines requiring durable progress tracking.
**Use plain tasks for:** Single operations.
**Use cron for:** One-time reminders.

---

## Two Operating Modes

### Managed Mode

Task Flow creates and controls task lifecycle, automatically advancing through pipeline steps.

```
Flow: [Step 1] → [Step 2] → [Step 3]
       (done)     (running)  (pending)
```

### Mirrored Mode

Task Flow observes externally-created tasks (from cron jobs, CLI commands) without owning their creation. Useful for monitoring workflows you didn't initiate.

---

## Durable State

Flows maintain persistent state with **revision tracking**:

- State survives gateway restarts
- Revision numbers detect concurrent conflicts (optimistic locking)
- Cancellation intent is "sticky" — persists across restarts so new steps don't start after cancel

---

## CLI Commands

```bash
# List active and recent flows
openclaw tasks flow list

# Inspect a specific flow
openclaw tasks flow show <flow-id>

# Cancel a flow (sticky — survives restarts)
openclaw tasks flow cancel <flow-id>
```

---

## Relationship to Background Tasks

```
Task Flow (orchestration layer)
    └── Background Tasks (execution layer)
            ├── Task 1 (step 1 of flow)
            ├── Task 2 (step 2 of flow)
            └── Task 3 (step 3 of flow)
```

Task Flow tracks which steps are pending/running/complete. The tasks themselves run as standard background tasks (inspectable via `openclaw tasks list`).

---

## Decision Guide

| Scenario | Use |
|----------|-----|
| Pipeline: fetch → transform → publish | Task Flow (managed) |
| Monitor cron jobs | Task Flow (mirrored) |
| Single API call in background | Background task |
| Run every Monday at 9am | Cron job |
| React to message event | Hook |

---

## Notes

- Task Flow state is stored durably — flows survive gateway restarts.
- The `cancel` command sets a sticky flag; already-running steps complete, but no new steps start.
- Flow inspection via `openclaw tasks flow show` includes step status, revision history, and error details.

---

## Related

- [Background Tasks and Taskflow](background-tasks-and-taskflow.md)
- [Cron and Automation](cron-and-automation.md)
- [Automation Hooks](automation-hooks.md)
- [Standing Orders Guide](standing-orders-guide.md)

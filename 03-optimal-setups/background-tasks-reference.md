# Background Tasks Reference

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/tasks.md (primary — scraped directly)

## Overview

Background tasks track work that runs **outside your main conversation session**: ACP runs, subagent spawns, isolated cron job executions, and CLI-initiated operations.

Tasks do **not** replace sessions, cron jobs, or heartbeats — they are the **activity ledger** that records what detached work happened, when, and whether it succeeded.

> Not every agent run creates a task. Heartbeat turns and normal interactive chat do not. All cron executions, ACP spawns, subagent spawns, and CLI agent commands do.

---

## TL;DR

- Tasks are **records**, not schedulers — cron and heartbeat decide *when* work runs, tasks track *what happened*
- ACP, subagents, all cron jobs, and CLI operations create tasks. Heartbeat turns do **not**
- Each task moves through `queued → running → terminal` (succeeded, failed, timed_out, cancelled, or lost)
- Completion is **push-driven**: detached work notifies directly or wakes the requester session/heartbeat when it finishes
- Terminal records are kept for **7 days**, then automatically pruned

---

## Quick Start

```bash
# List all tasks (newest first)
openclaw tasks list

# Filter by runtime or status
openclaw tasks list --runtime acp
openclaw tasks list --status running

# Show details for a specific task (by ID, run ID, or session key)
openclaw tasks show <lookup>

# Cancel a running task (kills the child session)
openclaw tasks cancel <lookup>

# Change notification policy for a task
openclaw tasks notify <lookup> state_changes

# Run a health audit
openclaw tasks audit

# Preview or apply maintenance
openclaw tasks maintenance
openclaw tasks maintenance --apply

# Inspect TaskFlow state
openclaw tasks flow list
openclaw tasks flow show <lookup>
openclaw tasks flow cancel <lookup>
```

---

## What Creates a Task

| Source | Runtime type | When created | Default notify policy |
|--------|-------------|-------------|----------------------|
| ACP background runs | `acp` | Spawning a child ACP session | `done_only` |
| Subagent orchestration | `subagent` | Spawning a subagent via `sessions_spawn` | `done_only` |
| Cron jobs (all types) | `cron` | Every cron execution | `silent` |
| CLI operations | `cli` | `openclaw agent` commands via gateway | `silent` |
| Agent media jobs | `cli` | Session-backed `video_generate` runs | `silent` |

**What does NOT create tasks:**
- Heartbeat turns
- Normal interactive chat turns
- Direct `/command` responses

---

## Task Lifecycle

```
queued → running → succeeded / failed / timed_out / cancelled / lost
```

| Status | What it means |
|--------|--------------|
| `queued` | Created, waiting for the agent to start |
| `running` | Agent turn is actively executing |
| `succeeded` | Completed successfully |
| `failed` | Completed with an error |
| `timed_out` | Exceeded the configured timeout |
| `cancelled` | Stopped by the operator via `openclaw tasks cancel` |
| `lost` | Runtime lost authoritative backing state after a 5-minute grace period |

---

## Delivery and Notifications

When a task reaches a terminal state, OpenClaw notifies you. Two delivery paths:

**Direct delivery** — if the task has a channel target (`requesterOrigin`), the completion message goes straight to that channel (Telegram, Discord, Slack, etc.)

**Session-queued delivery** — if direct delivery fails or no origin is set, the update is queued as a system event in the requester's session and surfaces on the next heartbeat.

> Task completion triggers an **immediate heartbeat wake** so you see the result quickly — you do not have to wait for the next scheduled heartbeat tick.

### Notification Policies

| Policy | What is delivered |
|--------|------------------|
| `done_only` (default) | Only terminal state (succeeded, failed, etc.) |
| `state_changes` | Every state transition and progress update |
| `silent` | Nothing at all |

Change the policy while a task is running:

```bash
openclaw tasks notify <lookup> state_changes
```

---

## CLI Reference

### `tasks list`

```bash
openclaw tasks list [--runtime <acp|subagent|cron|cli>] [--status <status>] [--json]
```

Output columns: Task ID, Kind, Status, Delivery, Run ID, Child Session, Summary.

### `tasks show`

```bash
openclaw tasks show <lookup>
```

The lookup token accepts a task ID, run ID, or session key. Shows the full record including timing, delivery state, error, and terminal summary.

### `tasks cancel`

```bash
openclaw tasks cancel <lookup>
```

For ACP and subagent tasks, this kills the child session. Status transitions to `cancelled` and a delivery notification is sent.

### `tasks notify`

```bash
openclaw tasks notify <lookup> <done_only|state_changes|silent>
```

### `tasks audit`

```bash
openclaw tasks audit [--json]
```

Surfaces operational issues:

| Finding | Severity | Trigger |
|---------|---------|---------|
| `stale_queued` | warn | Queued for more than 10 minutes |
| `stale_running` | error | Running for more than 30 minutes |
| `lost` | error | Runtime-backed task ownership disappeared |
| `delivery_failed` | warn | Delivery failed and notify policy is not `silent` |
| `missing_cleanup` | warn | Terminal task with no cleanup timestamp |
| `inconsistent_timestamps` | warn | Timeline violation (e.g., ended before started) |

### `tasks maintenance`

```bash
openclaw tasks maintenance [--json]
openclaw tasks maintenance --apply [--json]
```

Preview or apply reconciliation, cleanup stamping, and pruning.

### `tasks flow list|show|cancel`

```bash
openclaw tasks flow list [--status <status>] [--json]
openclaw tasks flow show <lookup> [--json]
openclaw tasks flow cancel <lookup>
```

---

## Chat Task Board (`/tasks`)

Use `/tasks` in any chat session to see background tasks linked to that session. The board shows active and recently completed tasks with runtime, status, timing, and progress or error detail.

For the full operator ledger, use the CLI: `openclaw tasks list`.

---

## Status Integration

`openclaw status` includes an at-a-glance task summary:

```
Tasks: 3 queued · 2 running · 1 issues
```

---

## Storage

Task records persist in SQLite at: `$OPENCLAW_STATE_DIR/tasks/runs.sqlite`

### Automatic Maintenance

A sweeper runs every **60 seconds** and handles:
1. **Reconciliation** — checks whether active tasks still have authoritative runtime backing
2. **Cleanup stamping** — sets a `cleanupAfter` timestamp on terminal tasks (endedAt + 7 days)
3. **Pruning** — deletes records past their `cleanupAfter` date

**Retention**: terminal task records are kept for **7 days**, then automatically pruned.

---

## How Tasks Relate to Other Systems

| System | Relationship |
|--------|-------------|
| **Task Flow** | Orchestration layer above tasks. A single flow may coordinate multiple tasks. |
| **Cron** | Every cron execution creates a task record. Main-session cron tasks default to `silent`. |
| **Heartbeat** | Heartbeat runs do NOT create task records. Task completion can trigger heartbeat wake. |
| **Sessions** | A task may reference a `childSessionKey` (work location) and `requesterSessionKey` (who started it). |

---

## Related

- [taskflow-guide.md](taskflow-guide.md) — Flow orchestration above tasks
- [cron-and-automation.md](cron-and-automation.md) — Scheduling background work
- [background-tasks-and-taskflow.md](background-tasks-and-taskflow.md) — Combined tasks and taskflow overview

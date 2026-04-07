# Background Tasks and Task Flow

**Last Updated**: 2026-04-07 (Session 6 — scraped from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/tasks (primary — scraped directly)
- https://docs.openclaw.ai/automation/taskflow (primary — scraped directly)

## Overview

OpenClaw has two distinct but related systems for background work:

- **Background Tasks** — the activity ledger that records what detached work happened, when, and whether it succeeded. Tasks are records, not schedulers.
- **Task Flow** — the orchestration substrate above tasks. Manages durable multi-step flows with state tracking and sync semantics.

> Tasks track individual operations. Task Flow coordinates sequences of operations.

---

## Background Tasks

### TL;DR

- Tasks are **records**, not schedulers — cron and heartbeat decide _when_ work runs, tasks track _what happened_.
- ACP, subagents, all cron jobs, and CLI operations create tasks. Heartbeat turns do **not**.
- Each task moves through `queued → running → terminal` (succeeded, failed, timed_out, cancelled, or lost).
- Completion is push-driven: detached work notifies you or wakes heartbeat when finished — polling loops are the wrong shape.
- Terminal records are kept for **7 days**, then automatically pruned.

### What Creates a Task

| Source | Runtime type | When a task record is created | Default notify policy |
|--------|-------------|-------------------------------|----------------------|
| ACP background runs | acp | Spawning a child ACP session | done_only |
| Subagent orchestration | subagent | Spawning a subagent via sessions_spawn | done_only |
| Cron jobs (all types) | cron | Every cron execution (main-session and isolated) | silent |
| CLI operations | cli | openclaw agent commands that run through the gateway | silent |
| Agent media jobs | cli | Session-backed video_generate runs | silent |

**What does NOT create tasks:**
- Heartbeat turns (main-session; see Heartbeat docs)
- Normal interactive chat turns
- Direct `/command` responses

### Task Lifecycle

| Status | What it means |
|--------|--------------|
| queued | Created, waiting for the agent to start |
| running | Agent turn is actively executing |
| succeeded | Completed successfully |
| failed | Completed with an error |
| timed_out | Exceeded the configured timeout |
| cancelled | Stopped by the operator via `openclaw tasks cancel` |
| lost | The runtime lost authoritative backing state after a 5-minute grace period |

### Delivery and Notifications

Two delivery paths:

1. **Direct delivery** — if the task has a channel target (`requesterOrigin`), the completion message goes straight to that channel (Telegram, Discord, Slack, etc.).
2. **Session-queued delivery** — if direct delivery fails or no origin is set, the update is queued in the requester's session and surfaces on the next heartbeat.

Task completion **triggers an immediate heartbeat wake** so you see the result quickly — you do not have to wait for the next scheduled heartbeat tick.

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

The lookup token accepts a task ID, run ID, or session key. Shows full record including timing, delivery state, error, and terminal summary.

### `tasks cancel`

```bash
openclaw tasks cancel <lookup>
```

For ACP and subagent tasks, this kills the child session. Status transitions to `cancelled`.

### `tasks notify`

```bash
openclaw tasks notify <lookup> <done_only|state_changes|silent>
```

### `tasks audit`

```bash
openclaw tasks audit [--json]
```

Surfaces operational issues. Findings also appear in `openclaw status` when issues are detected.

| Finding | Severity | Trigger |
|---------|----------|---------|
| stale_queued | warn | Queued for more than 10 minutes |
| stale_running | error | Running for more than 30 minutes |
| lost | error | Runtime-backed task ownership disappeared |
| delivery_failed | warn | Delivery failed and notify policy is not silent |
| missing_cleanup | warn | Terminal task with no cleanup timestamp |
| inconsistent_timestamps | warn | Timeline violation (e.g. ended before started) |

### `tasks maintenance`

```bash
openclaw tasks maintenance [--json]
openclaw tasks maintenance --apply [--json]
```

Preview or apply reconciliation, cleanup stamping, and pruning.

---

## Chat Task Board (`/tasks`)

Use `/tasks` in any chat session to see background tasks linked to that session. Shows active and recently completed tasks with runtime, status, timing, and progress/error detail.

For the full operator ledger, use the CLI: `openclaw tasks list`.

## Status Integration (Task Pressure)

`openclaw status` includes an at-a-glance task summary:

```
Tasks: 3 queued · 2 running · 1 issues
```

## Storage

Task records persist in SQLite at:

```
$OPENCLAW_STATE_DIR/tasks/runs.sqlite
```

Terminal records are kept for **7 days**, then automatically pruned by the sweeper (runs every 60 seconds).

---

## Task Flow

Task Flow is the orchestration layer above background tasks. Use it when work spans multiple sequential or branching steps and you need durable progress tracking across gateway restarts.

### When to Use

| Scenario | Use |
|----------|-----|
| Single background job | Plain task |
| Multi-step pipeline (A then B then C) | Task Flow (managed) |
| Observe externally created tasks | Task Flow (mirrored) |
| One-shot reminder | Cron job |

### Sync Modes

#### Managed Mode

Task Flow owns the lifecycle end-to-end. It creates tasks as flow steps, drives them to completion, and advances the flow state automatically.

Example — a weekly report flow:
```
Flow: weekly-report
  Step 1: gather-data     → task created → succeeded
  Step 2: generate-report → task created → succeeded
  Step 3: deliver         → task created → running
```

#### Mirrored Mode

Task Flow observes externally created tasks and keeps flow state in sync without taking ownership of task creation. Useful when tasks originate from cron jobs, CLI commands, or other sources and you want a unified progress view.

Example: three independent cron jobs forming a "morning ops" routine. A mirrored flow tracks their collective progress without controlling when or how they run.

### Durable State

Each flow persists its own state and tracks revisions so progress survives gateway restarts. Revision tracking enables conflict detection when multiple sources attempt to advance the same flow concurrently.

### Cancel Behavior

`openclaw tasks flow cancel` sets a **sticky cancel intent** on the flow. Active tasks within the flow are cancelled, and no new steps are started. The cancel intent persists across restarts.

### Task Flow CLI

```bash
# List active and recent flows
openclaw tasks flow list

# Show details for a specific flow
openclaw tasks flow show <lookup>

# Cancel a running flow and its active tasks
openclaw tasks flow cancel <lookup>
```

| Command | Description |
|---------|-------------|
| `openclaw tasks flow list` | Shows tracked flows with status and sync mode |
| `openclaw tasks flow show <id>` | Inspect one flow by flow id or lookup key |
| `openclaw tasks flow cancel <id>` | Cancel a running flow and its active tasks |

---

## How Tasks Relate to Other Systems

| System | Relationship |
|--------|-------------|
| Task Flow | Coordinates tasks; one flow may drive multiple tasks |
| Cron jobs | Every cron execution creates a task record (both main-session and isolated) |
| Heartbeat | Heartbeat turns do NOT create tasks; task completion can trigger heartbeat wake |
| Sessions | Tasks reference `childSessionKey` (where work runs) and `requesterSessionKey` (who started it) |
| Agent runs | Task `runId` links to the agent run doing the work; lifecycle events auto-update task status |

---

## Related

- [cron-and-automation.md](cron-and-automation.md) — scheduling mechanisms that create tasks
- [heartbeat-configuration.md](heartbeat-configuration.md) — periodic turns (do not create tasks but are woken by task completion)
- [gateway-administration.md](gateway-administration.md) — gateway CLI including tasks commands
- [../06-models/subagents-guide.md](../06-models/subagents-guide.md) — sub-agents (each creates a subagent task record)

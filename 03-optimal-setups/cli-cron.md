# CLI: `openclaw cron`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/cron.md

---

## Overview

Manage cron jobs for the Gateway scheduler. Run `openclaw cron --help` for the full command surface.

Related: [Cron and Automation](cron-and-automation.md)

---

## Common Commands

```bash
openclaw cron list
openclaw cron add "0 9 * * *" "Morning briefing" --announce --channel telegram
openclaw cron edit <job-id> --announce --channel telegram --to "123456789"
openclaw cron remove <job-id>
openclaw cron run <job-id>
openclaw cron runs --id <job-id>
```

---

## Key Behaviors

### Delivery

- Isolated `cron add` jobs default to `--announce` delivery.
- Use `--no-deliver` to keep output internal (does **not** hand delivery back to the agent's message tool).
- One-shot (`--at`) jobs delete after success by default. Use `--keep-after-run` to keep them.

### Sessions

`--session` supports: `main`, `isolated`, `current`, `session:<id>`
- `current`: bind to the active session at creation time
- `session:<id>`: explicit persistent session key

### Timezones

Offset-less `--at` datetimes are treated as UTC unless you also pass `--tz <iana>`, which interprets the local wall-clock time in the given timezone.

### Retry

Recurring jobs use exponential retry backoff after consecutive errors:
`30s → 1m → 5m → 15m → 60m`, then return to normal schedule after the next successful run.

### Isolated Runs

- Isolated cron turns suppress stale acknowledgement-only replies. If the first result is just an interim status update with no descendant subagent run responsible for the eventual answer, cron re-prompts once for the real result before delivery.
- If an isolated cron run returns only the silent token (`NO_REPLY` / `no_reply`), cron suppresses both direct outbound delivery and the fallback queued summary path — nothing is posted to chat.

### Manual Runs

`openclaw cron run` returns as soon as the manual run is queued for execution.

```json
{ "ok": true, "enqueued": true, "runId": "..." }
```

Use `openclaw cron runs --id <job-id>` to follow the eventual outcome.

Use `--due` to keep the older "only run if due" behavior.

### Model Selection

`cron add|edit --model ...` uses that model for the job. If the model is not allowed, cron warns and falls back to the agent/default model selection.

**Model precedence (isolated cron):** Gmail-hook override first → per-job `--model` → stored cron-session override → normal agent/default selection.

### Failure Notifications

Uses `delivery.failureDestination` first, then global `cron.failureDestination`, then falls back to the job's primary announce target.

### Retention / Pruning

Controlled via config:
- `cron.sessionRetention` (default `24h`): prunes completed isolated run sessions
- `cron.runLog.maxBytes` + `cron.runLog.keepLines`: prune `~/.openclaw/cron/runs/<jobId>.jsonl`

---

## Common Edits

Update delivery settings without changing the message:

```bash
openclaw cron edit <job-id> --announce --channel telegram --to "123456789"
```

Disable delivery for an isolated job:

```bash
openclaw cron edit <job-id> --no-deliver
```

Enable lightweight bootstrap context for an isolated job:

```bash
openclaw cron edit <job-id> --light-context
```

---

## Upgrade Notes

If you have older cron jobs from before the current delivery/store format, run `openclaw doctor --fix`. Doctor normalizes legacy cron fields (`jobId`, `schedule.cron`, top-level delivery fields including legacy `threadId`, payload `provider` delivery aliases) and migrates simple `notify: true` webhook fallback jobs to explicit webhook delivery when `cron.webhook` is configured.

# Command Queue

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/queue.md

---

## Overview

OpenClaw serializes inbound auto-reply runs through a lane-aware in-process queue to prevent multiple agent runs from colliding, while still allowing safe parallelism across sessions.

**Why it exists:**
- LLM runs are expensive and can collide when multiple inbound messages arrive close together
- Serializing avoids competing for shared resources (session files, logs, CLI stdin) and reduces upstream rate limits

---

## How It Works

- A **lane-aware FIFO queue** drains each lane with a configurable concurrency cap
- Default concurrency: `1` for unconfigured lanes; `main` defaults to `4`; `subagent` defaults to `8`
- `runEmbeddedPiAgent` enqueues by **session key** (lane `session:<key>`) to guarantee only one active run per session
- Each session run is then queued into a **global lane** (`main` by default) so overall parallelism is capped by `agents.defaults.maxConcurrent`
- When verbose logging is enabled, queued runs emit a short notice if they waited more than ~2s
- Typing indicators still fire immediately on enqueue (when supported by the channel) so user experience stays responsive

---

## Queue Modes

Inbound messages can steer the current run, wait for a followup turn, or do both:

| Mode | Behavior |
|------|---------|
| `steer` | Inject immediately into the current run (cancels pending tool calls after the next tool boundary). Falls back to followup if not streaming. |
| `followup` | Enqueue for the next agent turn after the current run ends. |
| `collect` | **Default.** Coalesce all queued messages into a single followup turn. If messages target different channels/threads, they drain individually. |
| `steer-backlog` (aka `steer+backlog`) | Steer now **and** preserve the message for a followup turn. |
| `interrupt` (legacy) | Abort the active run for that session, then run the newest message. |
| `queue` (legacy alias) | Same as `steer`. |

> **Note:** `steer-backlog` can look like duplicate responses in streaming surfaces. Prefer `collect`/`steer` if you want one response per inbound message.

---

## Configuration

```json5
{
  messages: {
    queue: {
      mode: "collect",
      debounceMs: 1000,
      cap: 20,
      drop: "summarize",
      byChannel: { discord: "collect" },
    },
  },
}
```

### Queue Options

Options apply to `followup`, `collect`, and `steer-backlog` (and to `steer` when falling back to followup):

| Option | Default | Description |
|--------|---------|-------------|
| `debounceMs` | `1000` | Wait for quiet before starting a followup turn (prevents "continue, continue") |
| `cap` | `20` | Max queued messages per session |
| `drop` | `"summarize"` | Overflow policy: `old`, `new`, or `summarize` |

**`drop: "summarize"`** — keeps a short bullet list of dropped messages and injects it as a synthetic followup prompt.

---

## Per-Session Overrides

Send as a standalone command:

```
/queue collect
/queue steer debounce:2s cap:25 drop:summarize
/queue default    # clear override
/queue reset      # same as /queue default
```

---

## Lane Architecture

| Lane | Purpose |
|------|---------|
| `session:<key>` | Ensures only one active run per session |
| `main` | Process-wide lane for inbound + main heartbeats; capped by `agents.defaults.maxConcurrent` |
| `cron` | Background jobs run in parallel without blocking inbound replies |
| `subagent` | Subagent runs tracked as background tasks |

Additional lanes exist so background jobs run independently. These detached runs are tracked as [background tasks](background-tasks-and-taskflow.md).

---

## Per-Agent Concurrency

```json5
{
  agents: {
    defaults: {
      maxConcurrent: 4,  // global lane cap
    },
  },
}
```

---

## Scope and Guarantees

- Applies to auto-reply agent runs across all inbound channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, webchat, etc.)
- Per-session lanes guarantee only one agent run touches a given session at a time
- No external dependencies or background worker threads — pure TypeScript + promises

---

## Troubleshooting

- If commands seem stuck, enable verbose logs and look for `"queued for …ms"` lines to confirm the queue is draining
- To check queue depth, enable verbose logs and watch for queue timing lines (`openclaw gateway run --verbose`)

---

## Related Documents

- [Agent Loop](agent-loop.md)
- [Messages Guide](messages-guide.md)
- [Background Tasks](background-tasks-and-taskflow.md)
- [Cron and Automation](cron-and-automation.md)

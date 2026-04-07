# Session Store Reference

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/session-management-compaction.md (2026-04-07)

---

## Overview

OpenClaw manages sessions through two persistence layers:

1. **`sessions.json`** — Key-value store tracking metadata (session IDs, timestamps, toggles, token counters). Small, mutable, safe to edit or delete individual entries.
2. **`*.jsonl` transcripts** — Append-only files with tree structure containing messages, tool calls, and compaction summaries.

Both live in `~/.openclaw/agents/<agentId>/agent/`.

---

## Session Keys

Session keys are the routing identifiers for conversation buckets:

| Pattern | Example | Description |
|---------|---------|-------------|
| `agent:<agentId>:main` | `agent:default:main` | Main chat session |
| `agent:<agentId>:<channel>:group:<id>` | `agent:default:telegram:group:-123` | Channel group |
| `agent:<agentId>:<channel>:dm:<id>` | `agent:default:slack:dm:U123` | Channel DM |
| `cron:<job.id>` | `cron:morning-brief` | Cron job session |

---

## Session Reset Triggers

| Trigger | How |
|---------|-----|
| Manual reset | `/reset` command or `openclaw sessions reset` |
| Daily reset | Default 4:00 AM (configurable via `dailyReset`) |
| Idle expiry | After configured idle period |

---

## Store Maintenance

Automatic maintenance prevents disk bloat:

| Setting | Default | Description |
|---------|---------|-------------|
| `pruneAfter` | 30 days | Remove session entries older than this |
| `maxEntries` | 500 | Maximum session entries in store |
| `rotateAt` | 10 MB | Rotate `sessions.json` at this size |
| `maxDiskBytes` | (optional) | Hard disk budget with enforcement |

### Enforcement Modes

| Mode | Behavior |
|------|----------|
| `enforce` | Removes oldest artifacts when budget exceeded |
| `warn` | Reports budget exceeded but takes no action |

---

## Compaction

Compaction summarizes older conversation context into a persistent entry while preserving recent messages.

### Triggers

| Trigger | Condition |
|---------|-----------|
| Auto | Context tokens exceed `(contextWindow - reserveTokens)` |
| Error | Provider returns context overflow error |
| Manual | `/compact` command |

### `reserveTokens`

Default: `16,384`. Maintains headroom for system prompt and output when calculating compaction threshold.

### Pre-Compaction Memory Flush

Before auto-compaction, a silent background turn writes durable state to the agent workspace. This preserves critical context that would otherwise be lost. Skipped for read-only workspaces.

---

## Transcript Entry Types

| Type | Description |
|------|-------------|
| `message` | Normal conversation turn |
| `custom_message` | System-injected message |
| `compaction` | Compaction summary entry |
| `branch_summary` | Summary at a conversation branch point |

OpenClaw never modifies transcripts directly — all reads/writes go through `SessionManager`.

---

## NO_REPLY Token

Responses beginning with `NO_REPLY` (case-insensitive) suppress user-visible output. Used for:
- Background memory writes
- Silent internal operations
- Cron jobs that should not send notifications

As of version 2026.1.10, streaming is also suppressed when chunks begin with `NO_REPLY`.

---

## Inter-Session Provenance

When agents route prompts between sessions (e.g., via `sessions_send`), the inbound user turn is tagged with `message.provenance.kind = "inter_session"` and receives an in-memory marker. This distinguishes internal agent messages from external end-user instructions.

---

## Related

- [Session History Management](session-history-management.md)
- [Compaction Guide](compaction-guide.md)
- [Session Pruning](session-pruning.md)
- [CLI Sessions](../03-optimal-setups/cli-sessions.md)

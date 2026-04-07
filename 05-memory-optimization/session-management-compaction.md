# Session Management: Deep Dive

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/session-management-compaction.md

## Overview

OpenClaw manages sessions through a single **Gateway process** that is the authority for all session state. Client interfaces (macOS app, web UI, TUI) query the Gateway rather than reading local files directly.

This document covers the session architecture, persistence model, and compaction integration.

---

## Two-Layer Persistence

### 1. Session Store (`sessions.json`)

A key-value map tracking session metadata:
- Session IDs (pointers to transcript files)
- Activity timestamps
- Token counters
- Configuration toggles (idle threshold overrides, etc.)

> "Small, mutable, [and] safe to edit" — you can manually modify `sessions.json` for advanced management.

**Location**: `~/.openclaw/agents/<agentId>/sessions.json`

### 2. Transcripts (`.jsonl` files)

Append-only, tree-structured conversation logs containing:
- User messages and assistant responses
- Tool calls and their results
- Compaction summaries (used to rebuild model context)

**Location**: `~/.openclaw/agents/<agentId>/sessions/`

Transcripts are **append-only** — existing entries are never modified, only new entries appended.

---

## Session Keys and IDs

### Session Keys

Session keys route messages to conversation buckets. They follow a hierarchical format:

| Format | Used For |
|--------|---------|
| `agent:<agentId>:main` | Direct chat (main session) |
| `agent:<agentId>:<channel>:<chatId>` | Channel-specific conversations |
| `cron:<jobId>` | Scheduled cron job sessions |
| `webhook:<hookId>` | Webhook-triggered sessions |

### Session IDs

A **session ID** identifies the current `.jsonl` transcript file for a given session key. New session IDs are created by:
- Explicit `/reset` or `/new` commands
- Daily boundary crossing (midnight by default)
- Idle expiry threshold reached

Multiple session IDs can exist for the same session key over time, forming a history of conversation threads.

---

## Auto-Compaction

Compaction triggers automatically when:
1. Context usage exceeds `contextWindow - reserveTokens`
2. The model returns a context overflow error

### During Compaction

- Tool call/result pairs are **preserved** at compaction boundaries (never split)
- A compaction summary is appended to the transcript
- Future requests rebuild context using the summary + recent messages
- The Gateway coordinates compaction without interrupting the user experience

### `NO_REPLY` Sentinel

The exact token `NO_REPLY` (case-insensitive) at the start of a message suppresses user-visible output. Used for:
- Memory flush operations before compaction
- Background maintenance tasks
- Silent heartbeat completions

---

## Session Lifecycle

```
Create (first message or explicit start)
  → Active (messages flowing)
  → Idle (no activity for idle threshold)
  → Compaction (if context full)
  → Reset (daily boundary, /reset, or idle expiry)
  → Archive (pruned by maintenance)
```

### Configuration

```json5
{
  session: {
    idleTimeoutMs: 3600000,    // 1 hour (default)
    dailyReset: true,          // reset at midnight
    maxAgeDays: 30,            // keep transcripts for 30 days
    maintenance: {
      pruning: true,           // auto-prune old sessions
      rotation: true,          // rotate large transcripts
      budgetEnforce: false     // enforce disk budget
    }
  }
}
```

---

## Session Inspection

```bash
# List all sessions for an agent
openclaw sessions list --agent main

# Show session details
openclaw sessions info agent:main:main

# View session token usage
openclaw sessions usage --agent main

# Force manual cleanup
openclaw sessions cleanup --enforce

# Export a session transcript
openclaw sessions export agent:main:main --format json
```

---

## Multi-Client Coordination

Since the Gateway is the single authority for session state, multiple clients (macOS app + TUI + web) connecting simultaneously:
- Share the same session state
- See the same messages
- Cannot corrupt each other's view

The Gateway handles all writes; clients are read-mostly.

---

## Related

- [compaction-guide.md](compaction-guide.md) — Compaction mechanics and configuration
- [session-pruning.md](session-pruning.md) — Pruning old sessions and tool results
- [session-store-reference.md](session-store-reference.md) — Session store schema reference
- [session-history-management.md](session-history-management.md) — Managing conversation history
- [memory-overview.md](memory-overview.md) — Memory system (distinct from sessions)

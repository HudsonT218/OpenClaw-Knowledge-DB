# Conversation Management

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/session
- https://docs.openclaw.ai/reference/session-management-compaction
- https://docs.openclaw.ai/concepts/context-engine

## Overview

OpenClaw manages conversations through a session system: each active conversation is a session with its own message history, token counter, and compaction state. Sessions are stored as append-only JSONL transcripts and a metadata store. This page covers the complete lifecycle — from session creation through compaction, search, export, and cleanup.

---

## Session Storage Structure

```
~/.openclaw/agents/<agentId>/sessions/
├── sessions.json              ← key-value store: metadata, toggles, token counters
├── <sessionId>.jsonl          ← transcript: append-only message history
└── <sessionId>.jsonl          ← (one file per session)
```

**sessions.json** tracks per-session metadata:
- Session ID
- Agent ID
- Active model
- Token usage counters
- Flags (active, compacted, pruned)
- First/last message timestamps

**Transcript files** (`.jsonl`) use an append-only JSONL format with a tree structure storing:
- Conversation turns (user/assistant/tool messages)
- Compaction summaries (replacing older turns inline)
- Tool call / tool result pairs (kept together during compaction)

---

## Session Lifecycle

### 1. Session Creation

A new session is created when:
- The user sends the first message after a daily reset (default: 4:00 AM local time on the gateway host)
- The user runs `/new` or `/reset`
- An idle timeout fires (if `session.reset.idleMinutes` is configured)
- A cron job runs (each cron run gets its own fresh session)
- A webhook fires (each webhook path gets its own isolated session)

### 2. Active Session

While active, every user/assistant turn is appended to the transcript. The context engine assembles the token window from this history before each model call.

### 3. Compaction

When the transcript grows large, compaction summarizes older turns. See the Compaction section below.

### 4. Session Reset

Daily reset (default 4:00 AM), idle expiry, or manual `/new` creates a new session. The old session remains on disk and is searchable via CLI.

### 5. Pruning / Cleanup

Old sessions are pruned according to maintenance settings. Pruned sessions are removed from disk.

---

## Reset Mechanisms

Three independent reset triggers — whichever fires first wins:

| Trigger | Config Key | Default |
|---------|-----------|---------|
| Daily at 4:00 AM (gateway local time) | `session.reset.dailyResetHour` | `4` |
| After N minutes of inactivity | `session.reset.idleMinutes` | (disabled) |
| Manual user command | `/new` or `/reset` | N/A |

### Configuring Reset Behavior

```json5
{
  session: {
    reset: {
      dailyResetHour: 6,         // reset at 6 AM instead of 4 AM
      idleMinutes: 120,          // also reset after 2 hours of inactivity
    },
  },
}
```

To disable daily reset (keep one long-running session):
```json5
{
  session: {
    reset: {
      dailyResetHour: null,      // disable daily reset
    },
  },
}
```

---

## DM Scope: Isolation per User/Channel

The `session.dmScope` setting controls how sessions are isolated in multi-user or multi-channel deployments:

| Value | Behavior | Use Case |
|-------|---------|---------|
| `main` (default) | All DMs share one session | Personal single-user setup |
| `per-peer` | Isolated by sender identity across channels | Multi-user, mixed channels |
| `per-channel-peer` (recommended) | Isolated by channel + sender | Multi-user, clean separation |
| `per-account-channel-peer` | Isolated by account + channel + sender | Multi-account deployments |

```json5
{
  session: {
    dmScope: "per-channel-peer",  // recommended for multi-user
  },
}
```

---

## Message Routing by Source

| Source | Session Behavior |
|--------|----------------|
| Direct messages | Governed by `dmScope` setting |
| Group chats | Isolated per group/room |
| Channel rooms | Isolated per room |
| Cron jobs | Fresh session per run |
| Webhooks | Isolated per hook path |

---

## Compaction

### How It Works

Compaction summarizes older conversation turns into a persistent summary entry while preserving recent messages. The runtime:

1. Assembles the current context window
2. Identifies turns older than `keepRecentTokens` (default: 20,000)
3. Generates a summary of the older portion
4. Replaces older turns with the summary in the transcript
5. Keeps tool call / tool result pairs intact (never splits them)

### Compaction Triggers

| Trigger | Condition |
|---------|----------|
| Overflow recovery | Model returns context overflow error |
| Threshold maintenance | After a successful turn when `contextTokens > contextWindow - reserveTokens` |

Key compaction settings:

| Setting | Default | Effect |
|---------|---------|--------|
| `reserveTokens` | 16,384 | Headroom reserved for output |
| `keepRecentTokens` | 20,000 | Recent tokens always preserved |

### Pre-Compaction Memory Flush

Before compaction runs, OpenClaw executes a silent background turn using the `NO_REPLY` token to write durable state (MEMORY.md updates) to disk. This ensures nothing is lost.

### Manual Compaction

Trigger compaction immediately:
```
/compact
```

### Custom Context Engines

For advanced use cases, plugins can replace the default context engine with a custom implementation:

```typescript
api.registerContextEngine({
  id: "my-engine",
  ownsCompaction: true,   // take over compaction logic

  async ingest(session, message) { /* store/index */ },

  async assemble(session, budget) {
    return {
      messages: [...],
      systemPromptAddition: "Relevant context: ...",  // dynamic recall
    };
  },

  async compact(session) { /* custom summarization */ },
});
```

---

## Session CLI Commands

### Listing Sessions

```bash
# List all sessions for all agents
openclaw sessions

# JSON output (for scripting)
openclaw sessions --json

# List for a specific agent
openclaw sessions --agent-id coding
```

### Session Cleanup

```bash
# Preview what would be pruned (safe dry run)
openclaw sessions cleanup --dry-run

# Enforce pruning per maintenance config
openclaw sessions cleanup --enforce
```

### Viewing Session Status

```bash
# In-chat: current session token usage
/status

# CLI: current session details
openclaw status
```

---

## Session Maintenance Config

Configure automatic session pruning:

```json5
{
  session: {
    maintenance: {
      mode: "enforce",       // "warn" (default) | "enforce"
      pruneAfter: "30d",     // prune sessions older than 30 days
      maxEntries: 10000,     // prune if more than 10,000 sessions
    },
  },
}
```

In `warn` mode, OpenClaw logs that cleanup is needed but takes no action. Switch to `enforce` for automatic pruning in production.

---

## Conversation Search

OpenClaw's memory search covers session transcripts when the QMD or builtin backend indexes them.

```bash
# Search across session history via CLI
openclaw memory search "database migration decision"

# In-chat: agent uses memory_search tool automatically
"What did we decide about the deployment strategy last week?"
```

For richer search, configure QMD to index the sessions directory:

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        backend: "qmd",
        extraDirs: [
          "~/.openclaw/agents/main/sessions/",
        ],
      },
    },
  },
}
```

---

## Conversation Export

OpenClaw does not have a built-in export UI. Transcripts are plain JSONL — process them directly:

### Read a Single Transcript

```bash
# Pretty-print a conversation
cat ~/.openclaw/agents/main/sessions/<sessionId>.jsonl | \
  jq -r 'select(.role) | "\(.role): \(.content[0].text // "")"'
```

### Export All Sessions to Text

```bash
# Bulk export conversations to readable text
for f in ~/.openclaw/agents/main/sessions/*.jsonl; do
  echo "=== $f ===" >> export.txt
  jq -r 'select(.role) | "\(.role): \(.content[0].text // "")"' "$f" >> export.txt
done
```

### Export Session Metadata

```bash
# Extract session index as JSON
cat ~/.openclaw/agents/main/sessions/sessions.json | jq '.'
```

---

## Thread Bindings

Thread bindings control how messages in threaded platforms (Slack, Discord) map to sessions:

```json5
{
  session: {
    threads: {
      idleHours: 24,     // treat thread as new session after 24h idle
      maxAge: "7d",      // always start new session if thread is older than 7 days
    },
  },
}
```

---

## Context Engine Architecture

The context engine controls what the model sees in each turn. Four lifecycle points:

| Phase | When | Purpose |
|-------|------|---------|
| Ingest | On new message | Store/index new content |
| Assemble | Before model call | Build token window; inject dynamic context |
| Compact | When context fills | Summarize older history |
| After Turn | Post-response | Persist state, trigger background tasks |

The `systemPromptAddition` returned during assembly prepends dynamic context (memory search results, retrieved facts) to the system prompt without modifying static workspace files.

---

## Related Topics

- [../05-memory-optimization/memory-system.md](memory-system.md) — Memory files and search
- [../05-memory-optimization/session-history-management.md](session-history-management.md) — Compaction deep dive
- [../05-memory-optimization/context-window-optimization.md](context-window-optimization.md) — Token budget management
- [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — session:compact hooks

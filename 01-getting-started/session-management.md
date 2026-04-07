# Session Management

**Last Updated**: 2026-04-07 (Session 17 — session routing, lifecycle, maintenance, inspection)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/session.md (2026-04-07)

---

## Overview

OpenClaw organizes conversations into **sessions**. Each message is routed to a session based on where it came from — DMs, group chats, cron jobs, etc. Sessions persist conversation history and can be isolated per-user, per-group, or shared.

---

## How Messages Are Routed

| Source | Behavior |
|--------|----------|
| Direct messages | Shared session by default |
| Group chats | Isolated per group |
| Rooms/channels | Isolated per room |
| Cron jobs | Fresh session per run |
| Webhooks | Isolated per hook |

---

## DM Isolation

By default, all DMs share one session for continuity. This is fine for single-user setups.

**Warning:** If multiple people can message your agent, enable DM isolation. Without it, all users share the same conversation context — Alice's private messages would be visible to Bob.

```json5
{
  session: {
    dmScope: "per-channel-peer",  // isolate by channel + sender
  },
}
```

### dmScope Options

| Value | Description |
|-------|-------------|
| `main` (default) | All DMs share one session |
| `per-peer` | Isolate by sender (across channels) |
| `per-channel-peer` | Isolate by channel + sender (recommended for multi-user) |
| `per-account-channel-peer` | Isolate by account + channel + sender |

**Identity linking:** If the same person contacts you from multiple channels, use `session.identityLinks` to link their identities so they share one session.

Verify your setup with:
```bash
openclaw security audit
```

---

## Session Lifecycle

Sessions are reused until they expire:

| Reset Trigger | Behavior |
|--------------|----------|
| **Daily reset** (default) | New session at 4:00 AM local time on the gateway host |
| **Idle reset** (optional) | New session after a period of inactivity |
| **Manual reset** | Type `/new` or `/reset` in chat; `/new <model>` also switches model |

When both daily and idle resets are configured, whichever expires first wins.

### Session Config

```json5
{
  session: {
    dmScope: "per-channel-peer",
    reset: {
      mode: "daily",
      atHour: 4,        // hour for daily reset (default: 4 = 4:00 AM)
      idleMinutes: 120, // new session after 2h of inactivity
    },
    threadBindings: {
      enabled: true,
      idleHours: 24,
      maxAgeHours: 0,
    },
  },
}
```

---

## Where State Lives

All session state is owned by the **gateway**. UI clients query the gateway for session data.

| File | Contents |
|------|----------|
| `~/.openclaw/agents/<agentId>/sessions/sessions.json` | Session index and metadata |
| `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl` | Conversation transcripts (one entry per line) |

---

## Session Maintenance

OpenClaw automatically bounds session storage over time. Default mode is `warn` (reports what would be cleaned).

```json5
{
  session: {
    maintenance: {
      mode: "enforce",     // warn (default) | enforce
      pruneAfter: "30d",   // prune sessions older than 30 days
      maxEntries: 500,     // maximum number of sessions to keep
    },
  },
}
```

Preview cleanup without applying:
```bash
openclaw sessions cleanup --dry-run
```

---

## Inspecting Sessions

```bash
openclaw status                          # session store path + recent activity
openclaw sessions --json                 # all sessions
openclaw sessions --json --active 60    # sessions active in last 60 minutes
```

In-chat commands:
- `/status` — context usage, model, and toggles
- `/context list` — what is in the system prompt

---

## Thread Bindings

Discord and some other channels support thread-bound session routing:

| Command | Description |
|---------|-------------|
| `/focus` | Bind current thread to a session |
| `/unfocus` | Remove thread binding |
| `/agents` | List agents available for binding |
| `/session idle` | Set idle timeout for this thread's session |
| `/session max-age` | Set maximum age for this thread's session |

Global thread binding config:
```json5
{
  session: {
    threadBindings: {
      enabled: true,
      idleHours: 24,    // session expires after 24h idle
      maxAgeHours: 0,   // 0 = no maximum age
    },
  },
}
```

---

## Further Reading

- [Session Pruning](../05-memory-optimization/session-pruning.md) — trimming tool results in memory
- [Context Engine](context-engine.md) — how context is assembled
- [Channel Routing](channel-routing.md) — how inbound messages route to sessions
- [Multi-Agent Setups](../06-models/multi-agent-setups.md) — routing and session isolation across agents

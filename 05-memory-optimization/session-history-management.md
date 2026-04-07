# Session History Management

**Last Updated**: 2026-04-07 (Session 6 — expanded with official session management docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/session (primary — scraped directly)
- https://docs.openclaw.ai/help/faq (session history section)
- https://docs.openclaw.ai/concepts/multi-agent (cross-agent memory)
- https://docs.openclaw.ai/gateway/configuration

## Overview

OpenClaw maintains persistent session history for each agent. Sessions accumulate chat history, tool call records, and model responses. Managing this history well is important for:
- Keeping prompt sizes (and costs) manageable
- Ensuring fast response times
- Enabling cross-agent memory search
- Auditing what the agent has done

---

## How Sessions Work

Each conversation with an agent is a "session." Sessions persist across app restarts — the agent remembers previous conversations by default.

**Session storage paths:**
- Store: `~/.openclaw/agents/<agentId>/sessions/sessions.json`
- Transcripts: `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl`

All session state is owned by the **gateway**. UI clients query the gateway for session data.

### Session Lifecycle

1. **Active**: Current conversation in progress
2. **Compacted**: History summarized to reduce token count (auto-compaction)
3. **Archived**: Old sessions moved to long-term storage
4. **Recalled**: Can be searched and summarized for future sessions

### Session Reset Options

Sessions are reused until they expire:

| Reset type | Behavior |
|-----------|---------|
| **Daily reset** (default) | New session at 4:00 AM local time on the gateway host |
| **Idle reset** (optional) | New session after a period of inactivity |
| **Manual reset** | Type `/new` or `/reset` in chat; `/new <model>` also switches the model |

When both daily and idle resets are configured, whichever expires first wins.

Configure idle reset:
```json5
{
  session: {
    reset: {
      idleMinutes: 60,  // start a new session after 60 min of inactivity
    },
  },
}
```

---

## Message Routing and DM Isolation

Messages are routed to sessions based on source:

| Source | Default behavior |
|--------|----------------|
| Direct messages | Shared session (all DMs to one session) |
| Group chats | Isolated per group |
| Rooms/channels | Isolated per room |
| Cron jobs | Fresh session per run |
| Webhooks | Isolated per hook |

### DM Isolation (Important for Multi-User Setups)

**Warning**: By default, all DMs share one session. If multiple people can message your agent, Alice's private messages would be visible to Bob without DM isolation.

Fix with `dmScope`:

```json5
{
  session: {
    dmScope: "per-channel-peer",  // isolate by channel + sender (recommended)
  },
}
```

| Option | Behavior |
|--------|---------|
| `"main"` (default) | All DMs share one session |
| `"per-peer"` | Isolate by sender (across channels) |
| `"per-channel-peer"` | Isolate by channel + sender (recommended for multi-user) |
| `"per-account-channel-peer"` | Isolate by account + channel + sender |

Verify your setup with `openclaw security audit`.

### Identity Links

If the same person contacts you from multiple channels, link their identities so they share one session:

```json5
{
  session: {
    identityLinks: [
      { telegram: "123456789", discord: "987654321@example.com" },
    ],
  },
}
```

---

## Session Maintenance

OpenClaw automatically bounds session storage over time. By default it runs in `warn` mode (reports what would be cleaned). Set to `enforce` for automatic cleanup:

```json5
{
  session: {
    maintenance: {
      mode: "enforce",      // "warn" (default) | "enforce"
      pruneAfter: "30d",    // remove sessions older than 30 days
      maxEntries: 500,      // cap total session count
    },
  },
}
```

Preview what would be cleaned:
```bash
openclaw sessions cleanup --dry-run
```

---

## Compaction

OpenClaw automatically compacts session history to keep prompt sizes manageable. When a session grows too long:

1. The gateway triggers compaction
2. Older turns are summarized
3. The summary replaces the raw history in the active prompt
4. Raw history is preserved in storage for recall

**What gets stripped during recall/compaction**:
- Thinking tags (`<thinking>...</thinking>`)
- `<relevant-memories>` scaffolding
- Plain-text tool-call XML payloads
- Malformed model control tokens
- Truncated tool-call blocks

**Don't disable auto-compaction** — it's what keeps sessions running efficiently as they grow.

---

## Session Commands

### In-Chat Commands

```
/new        # start a fresh session (clears active session)
/reset      # reset session (keeps workspace notes, clears chat history)
/status     # show session state + token count
/abort      # stop the current run without ending the session
```

### CLI Commands

```bash
# List all sessions
openclaw sessions list

# List sessions for a specific agent
openclaw sessions list --agent work

# View session history
openclaw sessions history <session-id>

# Start a new session
openclaw sessions new

# Abort a running session
openclaw sessions abort <session-id>

# Search across session history (QMD)
openclaw sessions search "keyword or phrase"
```

---

## Cross-Agent Memory Search (QMD)

Agents can search across each other's session history using Query-based Memory Discovery (QMD). This is how memory "moves across agents."

The search returns a bounded, sanitized view — not raw transcripts. It strips sensitive scaffolding and returns relevant chunks.

```bash
# From CLI
openclaw sessions search "project alpha design decisions" --cross-agent

# From in chat
"What do you remember from our discussion about project alpha?"
→ Agent uses sessions_history tool with cross-agent mode
```

**Notes**:
- Cross-agent search is opt-in per agent
- Returned memories are sanitized (see stripping list above)
- Results are bounded to a token limit to avoid flooding context

---

## Session History Configuration

```json5
{
  agents: {
    defaults: {
      sessions: {
        // How long to keep full session history
        retention: "90d",          // keep sessions for 90 days
        
        // Cross-agent search settings
        crossAgentSearch: {
          enabled: true,           // allow other agents to search this agent's history
          agentIds: ["main", "work"],  // only allow these agents to search
        },
        
        // Auto-compaction threshold (approximate)
        compactAfterTokens: 50000,  // compact when session exceeds this
      },
    },
  },
}
```

**Note**: Exact config key names for retention/compaction should be verified against live docs.

---

## Workspace Memory Files

Beyond session history, agents maintain structured memory files in their workspace:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent role definition — who the agent is |
| `SOUL.md` | Agent personality — how it behaves |
| `USER.md` | Information about the user — persistent user context |
| `HEARTBEAT.md` | Scheduled task definitions |
| `notes/` | Agent-maintained notes directory |

These files persist between sessions and are loaded fresh on every new session. Unlike session history (which can be compacted/truncated), workspace files are always fully included.

**Best practice**: Put important persistent context in workspace files, not just in chat history. Things like user preferences, project context, and frequently referenced information belong in `USER.md` or the notes directory.

---

## Optimizing Session Size

### Keep Context in Workspace Files

Instead of re-explaining context every session, write it to workspace files:

```
"Remember that I prefer TypeScript over JavaScript for all new projects. 
Add that to my USER.md."
```

### Use `/new` for Unrelated Tasks

When switching to a completely different task, start a fresh session with `/new`. This prevents unrelated history from polluting the context of the new task.

### Pin Important Context at Session Start

For recurring tasks, build a session starter that loads the relevant context:

```
"Load my project-alpha context and let's continue where we left off."
```

---

## Disk Space Management

Session history accumulates over time. Monitor storage usage:

```bash
# Check sessions directory size
du -sh ~/.openclaw/agents/*/sessions/

# Check total openclaw data size
du -sh ~/.openclaw/
```

To prune old sessions manually:
```bash
# Archive sessions older than 90 days
# (CLI command — verify exact syntax)
openclaw sessions prune --older-than 90d
```

---

## Related Topics
- [context-window-optimization.md](context-window-optimization.md) — Token and context management
- [ram-management.md](ram-management.md) — Memory usage
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Session FAQ
- [../10-tips-and-tricks/power-user-tips.md](../10-tips-and-tricks/power-user-tips.md) — CLI tips

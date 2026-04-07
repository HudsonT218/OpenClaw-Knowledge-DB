# Session Tools Reference

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/session-tool.md

---

## Overview

Session tools enable agents to work across sessions, inspect status, and orchestrate sub-agents. They are the foundation for multi-agent coordination in OpenClaw.

---

## Available Tools

| Tool | Function |
|------|----------|
| `sessions_list` | List sessions with optional filters (kind, recency) |
| `sessions_history` | Retrieve conversation transcripts for specific sessions |
| `sessions_send` | Send messages to other sessions with optional response waiting |
| `sessions_spawn` | Create isolated sub-agent sessions for background tasks |
| `sessions_yield` | End current turn to await sub-agent results |
| `subagents` | Control spawned child agents (list, steer, terminate) |
| `session_status` | Display session usage info and model overrides |

---

## Tool Details

### `sessions_send`

Send a message to another session.

**Fire-and-forget** (no wait):
```json5
{
  sessionKey: "agent:research",
  message: "summarize your findings",
  timeoutSeconds: 0
}
```

**Wait for response** (up to 5 reply loops):
```json5
{
  sessionKey: "agent:research",
  message: "what's the status?",
  timeoutSeconds: 30
}
```

The target session can reply `REPLY_SKIP` to exit the reply loop early.

---

### `sessions_spawn`

Create a new isolated sub-agent session (always non-blocking).

```json5
{
  task: "Research competitive pricing for product X",
  label: "pricing-research",
  agentId: "research",               // optional: which agent to spawn under
  model: "openrouter/google/gemini-2.5-pro",
  thinking: "high",
  runTimeoutSeconds: 900,            // 0 = no timeout
  runtime: "subagent",               // "subagent" (default) or "acp"
  sandbox: "require",                // optional: force sandboxing
  thread: true                       // bind to current chat thread
}
```

Returns immediately with `runId` and `childSessionKey`.

---

### `sessions_yield`

End current turn and resume when sub-agent completes:

```json5
{
  runId: "run_abc123",
  timeoutSeconds: 120
}
```

---

### `sessions_list`

```json5
{
  kind: "subagent",      // filter by session type
  limit: 20,
  recent: true
}
```

---

### `sessions_history`

Returns normalized conversation text (thinking tags, tool XML, and credentials are stripped/redacted):

```json5
{
  sessionKey: "agent:research:subagent:uuid123",
  limit: 50
}
```

Large histories may drop older rows. Long blocks are truncated.

---

### `subagents`

Control spawned sub-agents:

```json5
// List active sub-agents
{ action: "list" }

// Steer a running sub-agent
{ action: "steer", runId: "run_abc123", message: "focus on Q1 data only" }

// Terminate a sub-agent
{ action: "kill", runId: "run_abc123" }
```

---

## Visibility Scoping

Controls which sessions a tool can access:

| Level | Access |
|-------|--------|
| `self` | Current session only |
| `tree` | Current session + spawned sub-agents (default) |
| `agent` | All sessions for this agent |
| `all` | Cross-agent visibility |

Sandboxed sessions are clamped to `tree` regardless of configured level.

---

## Orchestration Hierarchy

**Leaf sub-agents** (depth 0): Do not receive session tools — cannot spawn further sub-agents.

**Orchestrator sub-agents** (depth ≥ 1, when `maxSpawnDepth >= 2`): Receive `sessions_spawn`, `subagents`, `sessions_list`, and `sessions_history` in addition to base tools.

Configuration:

```json5
{
  agents: {
    defaults: {
      subagents: {
        maxSpawnDepth: 3       // 0 = disable spawning, default 5
      }
    }
  }
}
```

---

## Data Safety

`sessions_history` strips from returned text:
- Thinking tags and memory scaffolding blocks
- Tool-call XML payloads and control tokens
- Credential/token-like content (redacted)

---

## Related Docs

- [subagents-guide.md](subagents-guide.md) — Full sub-agents guide with examples
- [acp-agents.md](acp-agents.md) — ACP agent protocol
- [multi-agent-patterns.md](multi-agent-patterns.md) — Multi-agent orchestration patterns
- [agent-send-cli.md](../03-optimal-setups/agent-send-cli.md) — CLI agent send commands

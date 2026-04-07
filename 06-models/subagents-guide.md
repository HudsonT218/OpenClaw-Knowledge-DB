# Sub-Agents Guide

**Last Updated**: 2026-04-07 (Session 6 — scraped from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/subagents (primary — scraped directly)

## Overview

Sub-agents are background agent runs spawned from an existing agent run. They run in their own session (`agent:<agentId>:subagent:<uuid>`) and, when finished, **announce** their result back to the requester chat channel. Each sub-agent run is tracked as a background task.

**Primary use cases:**
- Parallelize research, long tasks, or slow tool work without blocking the main run
- Keep sub-agents isolated by default (session separation + optional sandboxing)
- Support configurable nesting depth for orchestrator patterns

**Cost note**: each sub-agent has its own context and token usage. Use a cheaper model for sub-agents and keep your main agent on a higher-quality model.

---

## Spawning Sub-Agents

### Slash Command

```
/subagents spawn <agentId> <task> [--model <model>] [--thinking <level>]
```

Non-blocking: returns a run ID immediately. The sub-agent announces its result back to the requester when finished.

### Via Tool (`sessions_spawn`)

```json5
{
  task: "Research competitive pricing for product X",
  label: "pricing-research",       // optional
  agentId: "research",             // optional: spawn under a different agent
  model: "openrouter/google/gemini-2.5-pro",  // optional override
  thinking: "high",                // optional thinking level override
  runTimeoutSeconds: 900,          // 0 = no timeout (default)
  thread: false,                   // true = bind to channel thread
  mode: "run",                     // "run" | "session"
  cleanup: "keep",                 // "keep" | "delete"
  sandbox: "inherit",              // "inherit" | "require"
}
```

`sessions_spawn` is always non-blocking — returns `{ status: "accepted", runId, childSessionKey }` immediately.

---

## Session Lifecycle

### Depth Levels

| Depth | Session key shape | Role | Can spawn? |
|-------|-----------------|------|------------|
| 0 | `agent:<id>:main` | Main agent | Always |
| 1 | `agent:<id>:subagent:<uuid>` | Sub-agent (orchestrator when depth 2 allowed) | Only if `maxSpawnDepth >= 2` |
| 2 | `agent:<id>:subagent:<uuid>:subagent:<uuid>` | Sub-sub-agent (leaf worker) | Never |

Maximum nesting depth is 5 (`maxSpawnDepth` range: 1–5). **Depth 2 is recommended for most use cases.**

### Announce Chain

Results flow back up the chain:
1. Depth-2 worker finishes → announces to parent (depth-1 orchestrator)
2. Depth-1 orchestrator synthesizes results, finishes → announces to main
3. Main agent delivers to the user

Each level only sees announces from its direct children.

---

## Thread-Bound Sessions (Discord)

Sub-agents can stay bound to a Discord thread so follow-up messages in that thread keep routing to the same sub-agent session:

```json5
// Spawn with thread binding
sessions_spawn({ task: "...", thread: true, mode: "session" })
```

Thread controls:
```
/focus <subagent-label|session-key>   # bind current thread to a sub-agent
/unfocus                               # remove thread binding
/agents                                # list active runs and binding state
/session idle <duration|off>           # set inactivity auto-unfocus
/session max-age <duration|off>        # set hard cap
```

Thread binding config (Discord):
```json5
{
  channels: {
    discord: {
      threadBindings: {
        enabled: true,
        idleHours: 4,
        maxAgeHours: 24,
        spawnSubagentSessions: true,
      },
    },
  },
}
```

---

## Configuration

### Enable Nested Sub-Agents (Orchestrator Pattern)

```json5
{
  agents: {
    defaults: {
      subagents: {
        maxSpawnDepth: 2,          // allow sub-agents to spawn children (default: 1)
        maxChildrenPerAgent: 5,    // max active children per agent session (default: 5)
        maxConcurrent: 8,          // global concurrency lane cap (default: 8)
        runTimeoutSeconds: 900,    // default timeout for sessions_spawn (0 = no timeout)
        model: "openrouter/google/gemini-2.5-flash",  // cheaper model for sub-agents
        archiveAfterMinutes: 60,   // auto-archive after completion (default: 60)
      },
    },
  },
}
```

### Tool Policy for Sub-Agents

By default, sub-agents get **all tools except session tools**. Override:

```json5
{
  tools: {
    subagents: {
      tools: {
        deny: ["gateway", "cron"],   // deny wins
        // allow: ["read", "exec"]   // if set, becomes allow-only (deny still wins)
      },
    },
  },
}
```

### Require Explicit Agent Target

```json5
{
  agents: {
    defaults: {
      subagents: {
        requireAgentId: true,  // block sessions_spawn calls that omit agentId
      },
    },
  },
}
```

### Agent Target Allowlist

```json5
{
  agents: {
    list: [
      {
        id: "main",
        subagents: {
          allowAgents: ["research", "writer"],  // only these agents can be targeted
          // allowAgents: ["*"]  // allow any
        },
      },
    ],
  },
}
```

---

## Tool Policy by Depth

| Depth | Can spawn? | Session tools available? |
|-------|-----------|------------------------|
| 0 (main) | Always | Full |
| 1 (leaf, maxSpawnDepth=1) | No | No session tools |
| 1 (orchestrator, maxSpawnDepth≥2) | Yes | `sessions_spawn`, `subagents`, `sessions_list`, `sessions_history` |
| 2 (leaf worker) | Never | No session tools |

---

## Controlling and Monitoring

### Slash Commands

```
/subagents list                        # list active sub-agents for current session
/subagents info <id|#>                 # show run metadata
/subagents log <id|#> [limit] [tools]  # view transcript
/subagents kill <id|#|all>             # stop sub-agent(s)
/subagents send <id|#> <message>       # send a message to sub-agent
/subagents steer <id|#> <message>      # steer sub-agent mid-run
```

### Cascade Stop

```
/stop                        # stops all depth-1 agents and cascades to depth-2
/subagents kill <id>         # stops specific sub-agent and cascades to its children
/subagents kill all          # stops all sub-agents for the requester
```

---

## Announce Behavior

When a sub-agent finishes, it announces its result back via an announce step:

- The announce step runs inside the sub-agent session (not the requester session)
- If the sub-agent replies exactly `ANNOUNCE_SKIP`, nothing is posted
- If the latest assistant text is `NO_REPLY` or `no_reply`, announce is suppressed
- Announce payload includes: Result, Status, runtime/token stats, sessionKey, transcript path
- **Internal metadata is for orchestration only** — user-facing replies should be rewritten in normal assistant voice

---

## Authentication

Sub-agent auth is resolved by **agent id**, not session type:
- The sub-agent session key is `agent:<agentId>:subagent:<uuid>`
- Auth store is loaded from that agent's `agentDir`
- The main agent's auth profiles are merged in as a **fallback**; agent profiles override main profiles on conflicts

---

## Limitations

- Sub-agent announce is **best-effort** — if the gateway restarts, pending "announce back" work is lost
- Sub-agents share the same gateway process resources — treat `maxConcurrent` as a safety valve
- Sub-agent context only injects `AGENTS.md` + `TOOLS.md` (no `SOUL.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`, or `BOOTSTRAP.md`)
- Maximum nesting depth is 5; depth 2 is recommended
- `maxChildrenPerAgent` caps active children per session (default: 5, range: 1–20)
- `runTimeoutSeconds` stops the run but does NOT auto-archive; session remains until `archiveAfterMinutes`

---

## Operational Guidance

- **Don't poll**: start child work once and wait for completion events instead of polling `sessions_list`, `sessions_history`, or `/subagents list`
- **Silent token**: if a child completion event arrives after you already sent the final answer, reply with the exact silent token `NO_REPLY` / `no_reply`
- **Use `sessions_history` for safe recall**: it strips thinking tags, scaffolding blocks, control tokens, and redacts credentials
- **Thread-bound for persistent sessions**: use `thread: true` + `mode: "session"` for Discord sessions that need to accept follow-up user input

---

## Related

- [multi-agent-patterns.md](multi-agent-patterns.md) — named multi-agent patterns using sub-agents
- [../03-optimal-setups/background-tasks-and-taskflow.md](../03-optimal-setups/background-tasks-and-taskflow.md) — background task tracking for sub-agent runs
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — sandbox isolation for sub-agents
- [../04-security/elevated-mode.md](../04-security/elevated-mode.md) — elevated mode for sandboxed agents

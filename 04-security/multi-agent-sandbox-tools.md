# Multi-Agent Sandbox & Tool Configuration

**Last Updated**: 2026-04-07 (Session 9 — per-agent sandbox and tool config from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/multi-agent-sandbox-tools

---

## Overview

Each agent in a multi-agent setup can override the global sandbox and tool policy. This page covers per-agent configuration, precedence rules, and practical examples.

**See also:**
- **Sandbox backends and modes**: [Sandboxing](sandboxing.md)
- **Debugging blocked tools**: [Sandbox vs Tool Policy vs Elevated](sandbox-tool-policy-elevated.md) and `openclaw sandbox explain`
- **Elevated exec**: [Elevated Mode](elevated-mode.md)

**Auth is per-agent:** Each agent reads from its own `agentDir` auth store at `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`. Credentials are **not** shared between agents. To share creds, copy `auth-profiles.json` into the other agent's `agentDir`.

---

## Configuration Examples

### Example 1: Personal + Restricted Family Agent

```json5
{
  "agents": {
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "Personal Assistant",
        "workspace": "~/.openclaw/workspace",
        "sandbox": { "mode": "off" }
      },
      {
        "id": "family",
        "name": "Family Bot",
        "workspace": "~/.openclaw/workspace-family",
        "sandbox": {
          "mode": "all",
          "scope": "agent"
        },
        "tools": {
          "allow": ["read"],
          "deny": ["exec", "write", "edit", "apply_patch", "process", "browser"]
        }
      }
    ]
  },
  "bindings": [
    {
      "agentId": "family",
      "match": {
        "provider": "whatsapp",
        "accountId": "*",
        "peer": {
          "kind": "group",
          "id": "120363424282127706@g.us"
        }
      }
    }
  ]
}
```

**Result:** `main` agent runs on host with full tool access; `family` agent runs in Docker (one container per agent), only `read` tool allowed.

---

### Example 2: Work Agent with Shared Sandbox

```json5
{
  "agents": {
    "list": [
      {
        "id": "personal",
        "workspace": "~/.openclaw/workspace-personal",
        "sandbox": { "mode": "off" }
      },
      {
        "id": "work",
        "workspace": "~/.openclaw/workspace-work",
        "sandbox": {
          "mode": "all",
          "scope": "shared",
          "workspaceRoot": "/tmp/work-sandboxes"
        },
        "tools": {
          "allow": ["read", "write", "apply_patch", "exec"],
          "deny": ["browser", "gateway", "discord"]
        }
      }
    ]
  }
}
```

---

### Example 2b: Global Coding Profile + Messaging-Only Agent

```json5
{
  "tools": { "profile": "coding" },
  "agents": {
    "list": [
      {
        "id": "support",
        "tools": { "profile": "messaging", "allow": ["slack"] }
      }
    ]
  }
}
```

**Result:** Default agents get coding tools; `support` agent is messaging-only (+ Slack tool).

---

### Example 3: Different Sandbox Modes per Agent

```json5
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",  // Global default
        "scope": "session"
      }
    },
    "list": [
      {
        "id": "main",
        "workspace": "~/.openclaw/workspace",
        "sandbox": {
          "mode": "off"  // Override: main never sandboxed
        }
      },
      {
        "id": "public",
        "workspace": "~/.openclaw/workspace-public",
        "sandbox": {
          "mode": "all",  // Override: public always sandboxed
          "scope": "agent"
        },
        "tools": {
          "allow": ["read"],
          "deny": ["exec", "write", "edit", "apply_patch"]
        }
      }
    ]
  }
}
```

---

## Configuration Precedence

### Sandbox Config

Agent-specific settings override global defaults:

```
agents.list[].sandbox.mode           > agents.defaults.sandbox.mode
agents.list[].sandbox.scope          > agents.defaults.sandbox.scope
agents.list[].sandbox.workspaceRoot  > agents.defaults.sandbox.workspaceRoot
agents.list[].sandbox.workspaceAccess > agents.defaults.sandbox.workspaceAccess
agents.list[].sandbox.docker.*       > agents.defaults.sandbox.docker.*
agents.list[].sandbox.browser.*      > agents.defaults.sandbox.browser.*
agents.list[].sandbox.prune.*        > agents.defaults.sandbox.prune.*
```

Note: `agents.list[].sandbox.{docker,browser,prune}.*` overrides are ignored when sandbox scope resolves to `"shared"`.

### Tool Restriction Filtering Order

Each level can only **further restrict** tools, not grant back denied tools from earlier levels:

1. Tool profile (`tools.profile` or `agents.list[].tools.profile`)
2. Provider tool profile (`tools.byProvider[provider].profile` or agent-specific)
3. Global tool policy (`tools.allow` / `tools.deny`)
4. Provider tool policy (`tools.byProvider[provider].allow/deny`)
5. Agent-specific tool policy (`agents.list[].tools.allow/deny`)
6. Agent provider policy (`agents.list[].tools.byProvider[provider].allow/deny`)
7. Sandbox tool policy (`tools.sandbox.tools` or `agents.list[].tools.sandbox.tools`)
8. Subagent tool policy (`tools.subagents.tools`, if applicable)

Tool policies support `group:*` shorthands. See [Tool Groups](sandbox-tool-policy-elevated.md) for the full list.

---

## Tool Restriction Recipes

### Read-Only Agent

```json5
{
  "tools": {
    "allow": ["read"],
    "deny": ["exec", "write", "edit", "apply_patch", "process"]
  }
}
```

### Safe Execution Agent (no file modifications)

```json5
{
  "tools": {
    "allow": ["read", "exec", "process"],
    "deny": ["write", "edit", "apply_patch", "browser", "gateway"]
  }
}
```

### Communication-Only Agent

```json5
{
  "tools": {
    "sessions": { "visibility": "tree" },
    "allow": ["sessions_list", "sessions_send", "sessions_history", "session_status"],
    "deny": ["exec", "write", "edit", "apply_patch", "read", "browser"]
  }
}
```

Note: `sessions_history` still returns a bounded, sanitized recall view — it strips thinking tags, scaffolding, tool-call XML, and malformed tokens before redaction.

---

## Common Pitfall: "non-main"

`agents.defaults.sandbox.mode: "non-main"` is based on `session.mainKey` (default `"main"`), not the agent id. Group/channel sessions always get their own keys, so they are treated as non-main and **will be sandboxed**.

If you want an agent to never sandbox, set `agents.list[].sandbox.mode: "off"` explicitly.

---

## Migration from Single Agent

**Before (single agent):**
```json5
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "sandbox": { "mode": "non-main" }
    }
  },
  "tools": {
    "sandbox": {
      "tools": {
        "allow": ["read", "write", "apply_patch", "exec"],
        "deny": []
      }
    }
  }
}
```

**After (multi-agent with different profiles):**
```json5
{
  "agents": {
    "list": [
      {
        "id": "main",
        "default": true,
        "workspace": "~/.openclaw/workspace",
        "sandbox": { "mode": "off" }
      }
    ]
  }
}
```

Legacy `agent.*` configs are migrated by `openclaw doctor`; prefer `agents.defaults` + `agents.list` going forward.

---

## Testing

After configuring multi-agent sandbox and tools:

```bash
# 1. Check agent resolution
openclaw agents list --bindings

# 2. Verify sandbox containers
docker ps --filter "name=openclaw-sbx-"

# 3. Monitor logs
tail -f "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/logs/gateway.log" | grep -E "routing|sandbox|tools"
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Agent not sandboxed despite `mode: "all"` | Check global `agents.defaults.sandbox.mode` — agent-specific takes precedence; set `agents.list[].sandbox.mode: "all"` |
| Tools still available despite deny list | Check tool filtering order; each level can only further restrict; verify logs: `[tools] filtering tools for agent:${agentId}` |
| Container not isolated per agent | Set `scope: "agent"` in agent-specific sandbox config (default is `"session"`) |

---

## Related

- [Sandboxing](sandboxing.md) — full sandbox reference (modes, scopes, backends, images)
- [Sandbox vs Tool Policy vs Elevated](sandbox-tool-policy-elevated.md) — debugging "why is this blocked?"
- [Elevated Mode](elevated-mode.md) — sandbox escape with allowlists
- [Multi-Agent Patterns](../06-models/multi-agent-patterns.md) — agent routing and setup patterns
- [Session History Management](../05-memory-optimization/session-history-management.md) — how session keys work

# Broadcast Groups

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/broadcast-groups.md

---

## Overview

Broadcast Groups let multiple agents process and respond to the same message simultaneously in a single chat. This enables specialized agent teams — for example, a code reviewer, security auditor, and documentation bot all responding to the same code snippet.

**Status:** Experimental (added in v2026.1.9)
**Current scope:** WhatsApp only (web channel) — Telegram, Discord, Slack planned

Broadcast groups are evaluated **after** channel allowlists and group activation rules. In WhatsApp groups, broadcasts happen when OpenClaw would normally reply (after mention gating if applicable).

---

## Use Cases

| Use Case | Example Setup |
|----------|--------------|
| Specialized teams | CodeReviewer + SecurityAuditor + TestGenerator in a dev group |
| Multi-language support | Agent_EN + Agent_DE + Agent_ES in an international group |
| Quality assurance | SupportAgent (answers) + QAAgent (reviews; only replies if issues found) |
| Task automation | TaskTracker + TimeLogger + ReportGenerator in a project group |

---

## Configuration

Add a top-level `broadcast` section (next to `bindings`). Keys are WhatsApp peer IDs:
- **Group chats**: group JID (e.g., `120363403215116621@g.us`)
- **DMs**: E.164 phone number (e.g., `+15551234567`)

### Basic setup

```json
{
  "broadcast": {
    "120363403215116621@g.us": ["alfred", "baerbel", "assistant3"]
  }
}
```

### Processing strategy

```json
{
  "broadcast": {
    "strategy": "parallel",   // or "sequential" (default: "parallel")
    "120363403215116621@g.us": ["alfred", "baerbel"]
  }
}
```

| Strategy | Behavior |
|----------|----------|
| `parallel` (default) | All agents process simultaneously — fastest |
| `sequential` | Agents process in order, one waits for the previous |

### Complete example

```json
{
  "agents": {
    "list": [
      {
        "id": "code-reviewer",
        "name": "Code Reviewer",
        "workspace": "/path/to/code-reviewer",
        "sandbox": { "mode": "all" }
      },
      {
        "id": "security-auditor",
        "name": "Security Auditor",
        "workspace": "/path/to/security-auditor",
        "sandbox": { "mode": "all" }
      },
      {
        "id": "docs-generator",
        "name": "Documentation Generator",
        "workspace": "/path/to/docs-generator"
      }
    ]
  },
  "broadcast": {
    "strategy": "parallel",
    "120363403215116621@g.us": ["code-reviewer", "security-auditor", "docs-generator"],
    "120363424282127706@g.us": ["support-en", "support-de"],
    "+15555550123": ["assistant", "logger"]
  }
}
```

---

## Session Isolation

Each agent in a broadcast group maintains completely separate:

- **Session keys** (e.g., `agent:alfred:whatsapp:group:120363...` vs `agent:baerbel:whatsapp:group:120363...`)
- **Conversation history** (agents don't see each other's messages)
- **Workspace** (separate sandboxes if configured)
- **Tool access** (different allow/deny lists)
- **Memory/context** (separate IDENTITY.md, SOUL.md, etc.)

**Shared:** The group context buffer (recent group messages) is shared per peer — all broadcast agents see the same recent context when triggered.

---

## Routing Precedence

Broadcast takes **priority over bindings**:

```json5
{
  "bindings": [
    { "match": { "channel": "whatsapp", "peer": { "kind": "group", "id": "GROUP_A" } }, "agentId": "alfred" }
  ],
  "broadcast": {
    "GROUP_B": ["agent1", "agent2"]
  }
}
```
- `GROUP_A` → only alfred responds (normal routing)
- `GROUP_B` → agent1 AND agent2 respond (broadcast)

---

## Best Practices

1. **Keep agents focused**: Design each agent with a single, clear responsibility
2. **Use descriptive names**: Make it clear what each agent does from its name
3. **Configure different tool access**: Give agents only the tools they need
4. **Monitor performance**: Limit to 5-10 agents; use faster models for simpler agents
5. **Design for independent failure**: Agents fail independently — one error doesn't block others

### Per-agent tool restriction example

```json5
{
  "agents": {
    "reviewer": {
      "tools": { "allow": ["read", "exec"] }     // Read-only reviewer
    },
    "fixer": {
      "tools": { "allow": ["read", "write", "edit", "exec"] }  // Read-write fixer
    }
  }
}
```

---

## How It Works Internally

1. Incoming WhatsApp message arrives
2. Broadcast check: is the peer ID in `broadcast`?
3. **If yes:** all listed agents process the message; each gets own session key + isolated context
4. **If no:** normal routing applies (first matching binding)

---

## Debugging

```bash
tail -f ~/.openclaw/logs/gateway.log | grep broadcast
```

**Only one agent responding?** Peer ID might be in `bindings` but not `broadcast`.
**Agents not responding?** Check agent IDs exist in `agents.list` and the peer ID format is correct.
**Slow responses?** Reduce agents per group or use lighter models.

---

## Current Limitations

1. **WhatsApp only** — Telegram/Discord/Slack planned
2. **No shared context** — agents don't see each other's responses (by design; isolation is the goal)
3. **Message ordering** — parallel responses may arrive in any order
4. **Rate limits** — all agents count toward the same WhatsApp rate limits
5. **No hard agent cap** — but 10+ agents may be slow

---

## Related

- [Channel Routing](channel-routing.md) — routing rules and precedence
- [Multi-Agent Patterns](../06-models/multi-agent-patterns.md) — architectural patterns
- [Multi-Agent Sandbox & Tools](../04-security/multi-agent-sandbox-tools.md) — per-agent tool/sandbox config

# Multi-Agent Architecture Patterns

**Last Updated**: 2026-04-09 (Cycle 17 — corrected 3 sandbox config blocks; old mode/filesystem/network fields replaced with mode/workspaceAccess/docker.network)
**Confidence**: Verified (config syntax, routing rules) + Community-reported (pattern names and use cases)
**Sources**:
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/channels/pairing
- https://openclaw.ai (community testimonials)

## Overview

OpenClaw's multi-agent system allows you to run multiple named AI instances from a single gateway, each with independent workspaces, model configs, skill sets, auth profiles, and channel routing. This page catalogs the most useful multi-agent architectures.

---

## Core Concepts

### What Makes an Agent "Different"

Each agent in `agents.list` is isolated by:

| Property | Config Key | Description |
|----------|-----------|-------------|
| Workspace | `workspace` | Separate filesystem directory |
| Sessions | (per-agent) | Independent chat history |
| Auth profiles | `auth.order` | Different API keys |
| Models | `model.primary` | Different default models |
| Skills | `skills: []` | Different capability sets |
| Tools | `tools.allow/deny` | Different tool access |
| DM policy | `dmPolicy` | Different access rules |
| Heartbeat | `heartbeat` | Different schedules |
| Persona | SOUL.md in workspace | Different personality/role |

### Routing: How Messages Reach Agents

The Gateway routes incoming messages to agents based on:
1. **Channel assignment** — which agent is bound to which channel
2. **DM paths** — which agent handles direct messages on that channel
3. **Explicit routing rules** — `agents.routing` config block

---

## Pattern 1: Work / Personal Split

The most common pattern. Two agents on the same channels, routed by context.

```json5
{
  agents: {
    list: [
      {
        id: "work",
        workspace: "~/.openclaw/workspace-work",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
        skills: ["github", "calendar", "code-review", "tasks"],
        heartbeat: {
          every: "1h",
          quiet: "20:00-08:00",  // work hours only
          showAlerts: true,
          showOk: false,
        },
      },
      {
        id: "personal",
        workspace: "~/.openclaw/workspace-personal",
        model: {
          primary: "openai/gpt-5.4",  // different model for variety
        },
        skills: ["obsidian", "home-assistant", "web-research"],
        heartbeat: {
          every: "4h",
          quiet: "23:00-07:00",
          showAlerts: true,
          showOk: false,
        },
      },
    ],
    routing: [
      // Discord work server → work agent
      { channel: "discord", account: "work-server", agent: "work" },
      // Telegram personal → personal agent
      { channel: "telegram", account: "personal", agent: "personal" },
    ],
  },
}
```

**Benefit**: Work context never bleeds into personal memory and vice versa.

---

## Pattern 2: Specialist Agents (Task-Based Routing)

Each agent is a specialist. Route specific tasks to the right expert.

```json5
{
  agents: {
    list: [
      {
        id: "coder",
        workspace: "~/.openclaw/workspace-code",
        model: { primary: "anthropic/claude-opus-4-6" },  // best model for code
        skills: ["github", "git", "code-review"],
        tools: { allow: ["exec", "apply_patch", "web_search"] },
        sandbox: {
          mode: "all",
          workspaceAccess: "rw",
          docker: { network: "none" },
        },
      },
      {
        id: "researcher",
        workspace: "~/.openclaw/workspace-research",
        model: { primary: "google/gemini-2.5-pro" },  // strong at long-context research
        skills: ["web-research", "brave-search", "perplexity"],
        tools: { allow: ["web_search", "browser", "message"] },
      },
      {
        id: "home",
        workspace: "~/.openclaw/workspace-home",
        model: { primary: "groq/llama-3.3-70b-versatile" },  // fast, cheap for IoT
        skills: ["home-assistant"],
        tools: { allow: ["message"] },  // no exec/browser needed
      },
    ],
  },
}
```

**Tip**: Use `openclaw agent helper` in chat to route tasks to the right specialist mid-conversation.

---

## Pattern 3: Owner + Public Agent

One fully trusted agent for you, one minimal agent for external users.

```json5
{
  agents: {
    list: [
      {
        id: "main",
        dmPolicy: "pairing",  // only you
        tools: {},            // no restrictions
        skills: ["github", "obsidian", "home-assistant", "calendar"],
        sandbox: { mode: "off" },
      },
      {
        id: "public",
        dmPolicy: "allowlist",  // only approved contacts
        tools: {
          allow: ["web_search", "message"],  // whitelist only
        },
        skills: ["weather", "web-research"],  // minimal, safe skills
        sandbox: {
          mode: "all",
          workspaceAccess: "none",
          docker: { network: "none" },
        },
      },
    ],
    routing: [
      // Slack public channel → public agent
      { channel: "slack", account: "public-workspace", agent: "public" },
      // Everything else → main agent
      { agent: "main" },
    ],
  },
}
```

---

## Pattern 4: Monitoring Stack

Multiple monitoring agents on short heartbeat cycles.

```json5
{
  agents: {
    list: [
      {
        id: "infra-monitor",
        workspace: "~/.openclaw/workspace-infra",
        model: { primary: "groq/llama-3.3-70b-versatile" },  // fast + cheap
        tools: { allow: ["exec", "web_search", "message"] },
        heartbeat: {
          every: "15m",
          quiet: "none",   // 24/7 monitoring
          showAlerts: true,
          showOk: false,
        },
      },
      {
        id: "app-monitor",
        workspace: "~/.openclaw/workspace-app",
        model: { primary: "anthropic/claude-haiku-4-6" },  // fast + capable
        heartbeat: {
          every: "5m",    // very frequent for critical app
          quiet: "none",
          showAlerts: true,
          showOk: false,
          alertChannel: "telegram",  // phone notifications
        },
      },
    ],
  },
}
```

`HEARTBEAT.md` for `infra-monitor`:
```markdown
# Infrastructure Monitor

## CRITICAL (always alert)
- Ping production servers — alert if any is unreachable
- Check disk on all servers — alert if > 90%
- Check if any systemd service is failed

## IMPORTANT
- Check for available security updates
- Check SSL certificate expiry — alert if < 30 days
```

---

## Pattern 5: Subagent Architecture

One "orchestrator" agent that spawns task-specific subagents.

```json5
{
  agents: {
    list: [
      {
        id: "orchestrator",
        tools: { allow: ["subagent", "message", "web_search"] },
        model: { primary: "anthropic/claude-opus-4-6" },  // best model for planning
      },
      {
        id: "executor",
        tools: { allow: ["exec", "apply_patch", "web_search"] },
        model: { primary: "anthropic/claude-sonnet-4-6" },
        sandbox: { mode: "all", workspaceAccess: "rw" },
      },
    ],
  },
}
```

The orchestrator agent uses the `subagent` tool to delegate specific execution tasks to the executor agent. This keeps the planning context clean and applies strict sandboxing only to the execution layer.

---

## Pattern 6: Channel-Specific Personas

Different personalities/roles on different channels.

```json5
{
  agents: {
    list: [
      {
        id: "discord-assistant",
        workspace: "~/.openclaw/workspace-discord",
        // SOUL.md in this workspace: "You are a friendly, casual Discord assistant..."
      },
      {
        id: "slack-professional",
        workspace: "~/.openclaw/workspace-slack",
        // SOUL.md in this workspace: "You are a professional Slack assistant..."
      },
    ],
    routing: [
      { channel: "discord", agent: "discord-assistant" },
      { channel: "slack", agent: "slack-professional" },
    ],
  },
}
```

Each workspace has its own `SOUL.md`, `USER.md`, and `AGENTS.md` defining tone and context.

---

## Cross-Agent Memory

Agents can share memory via the cross-agent QMD search:

```
# In any agent's chat:
"What did my work agent say about the project last week?"
→ Sessions_history tool searches across agent histories
→ Returns a bounded, sanitized view of relevant context
```

This is what community users describe as "memory moves across agents" — you get persistent knowledge across separate workspaces.

**Note**: The cross-agent search returns a *view*, not raw session data. The agent cannot directly access another agent's workspace files.

---

## Agent Helper CLI

The `openclaw agent helper` command provides CLI access to a secondary agent without switching UI context:

```bash
# Ask the coder agent a question from the terminal
openclaw agent helper --agent coder "Review the diff in my current git branch"

# Send a message to a specific agent
openclaw agent send --agent researcher "Research the best database for time-series IoT data"
```

---

## Debugging Multi-Agent Setups

```bash
# List all configured agents
openclaw agents list

# Check which agent a message would route to
openclaw routing debug --channel telegram --sender "@user"

# View each agent's status
openclaw status --all-agents

# Check a specific agent's config
openclaw agent inspect <agent-id>

# View a specific agent's logs
openclaw logs --agent <agent-id> --follow
```

---

## Common Multi-Agent Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Shared workspace across agents | Agents overwrite each other's files | Give each agent a distinct `workspace` path |
| No routing rules | All messages go to `main` agent | Add `agents.routing` rules |
| Same skills on all agents | High token cost, slow responses | Scope skills per agent via `skills: []` |
| Missing `id` field | Agent not addressable | Always set `id` in `agents.list[]` |
| Heartbeat on every agent | Noisy, expensive | Only enable heartbeat where proactive monitoring is needed |

---

## Related Topics
- [multi-model-setups.md](multi-model-setups.md) — Model failover within agents
- [model-routing.md](model-routing.md) — Model routing logic
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill assignment patterns
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — Per-agent sandboxing
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Per-agent heartbeat

# Multi-Tenant Deployments

**Last Updated**: 2026-04-08
**Confidence**: Community-reported (patterns) + Verified (underlying config mechanics)
**Sources**:
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/channels/pairing

## Overview

A "multi-tenant" OpenClaw deployment serves multiple distinct users or groups from a single gateway instance. While OpenClaw is primarily designed as a *personal* assistant (single owner), its multi-agent architecture supports shared deployments for families, small teams, or developer environments where multiple people use the same gateway.

This is distinct from multi-agent setups (one user, multiple specialist agents). Multi-tenant means multiple human users, each with their own isolated experience.

---

## Core Isolation Mechanisms

OpenClaw provides four levers for isolating tenants:

| Mechanism | Config Key | What it Isolates |
|-----------|-----------|-----------------|
| Separate agents | `agents.list` | Sessions, history, persona, model, skills |
| Separate workspaces | `agents[].workspace` | Files, notes, SOUL.md, HEARTBEAT.md |
| Separate auth profiles | `auth.order` (per-agent) | API key billing, rate limit pools |
| Channel routing | `agents.routing` | Which channel/account reaches which agent |

Full isolation requires all four. Partial isolation (e.g., shared auth, separate agents) is also valid depending on your threat model.

---

## Pattern 1: Family Shared Gateway

Each family member has their own agent, routing through the same Telegram or WhatsApp bot.

```json5
{
  agents: {
    list: [
      {
        id: "alice",
        workspace: "~/.openclaw/workspace-alice",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        skills: ["tasks", "calendar"],
      },
      {
        id: "bob",
        workspace: "~/.openclaw/workspace-bob",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        skills: ["tasks", "github"],
      },
      {
        id: "kids",
        workspace: "~/.openclaw/workspace-kids",
        model: { primary: "anthropic/claude-haiku-3-5" },  // cheaper for kids
        skills: [],
        // restrict tools for kids agent
        tools: {
          deny: ["exec", "browser", "files"],
        },
      },
    ],
  },
}
```

**Routing**: Use per-channel pairing. Each family member pairs their phone number to their specific agent. When they message the bot, OpenClaw routes to their agent based on their paired identity.

```bash
# Alice pairs to the "alice" agent
openclaw pairing approve telegram ALICE-CODE --agent alice

# Bob pairs to the "bob" agent
openclaw pairing approve telegram BOB-CODE --agent bob
```

---

## Pattern 2: Small Team Shared Instance

A team shares a single OpenClaw instance hosted on a server. Each team member has their own agent with separate billing auth.

```json5
{
  agents: {
    list: [
      {
        id: "team-alice",
        workspace: "~/.openclaw/workspace-team-alice",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        skills: ["github", "tasks", "calendar"],
        auth: { order: { anthropic: ["alice-key"] } },
      },
      {
        id: "team-bob",
        workspace: "~/.openclaw/workspace-team-bob",
        model: { primary: "openai/gpt-4o" },
        skills: ["github", "tasks"],
        auth: { order: { openai: ["bob-key"] } },
      },
    ],
  },
  auth: {
    profiles: [
      { id: "alice-key", provider: "anthropic", apiKey: "$ALICE_ANTHROPIC_KEY" },
      { id: "bob-key", provider: "openai", apiKey: "$BOB_OPENAI_KEY" },
    ],
  },
}
```

**Result**: Alice's usage is billed to her Anthropic key; Bob's to his OpenAI key. Sessions and workspaces are fully isolated.

---

## Pattern 3: Developer Testing Environment

Multiple developer personas for testing different configurations, models, or skill sets against the same codebase.

```json5
{
  agents: {
    list: [
      {
        id: "dev-production-config",
        workspace: "~/.openclaw/workspace-prod-config",
        model: { primary: "anthropic/claude-opus-4-6" },
        skills: ["github", "code-review"],
      },
      {
        id: "dev-experimental",
        workspace: "~/.openclaw/workspace-experimental",
        model: { primary: "openai/gpt-5.4" },
        skills: ["github", "code-review", "experimental-skill"],
      },
      {
        id: "dev-budget",
        workspace: "~/.openclaw/workspace-budget",
        model: { primary: "groq/llama-3.3-70b-versatile" },
        skills: ["github"],
      },
    ],
  },
}
```

Swap between configurations via CLI without changing config:
```bash
# Send a test message to a specific agent
openclaw agent send --agent dev-experimental "Review PR #42"
openclaw agent send --agent dev-budget "Review PR #42"
```

---

## Routing Rules

The `agents.routing` block maps incoming messages to agents based on channel, account, and (where supported) sender:

```json5
{
  agents: {
    routing: [
      // Route a specific Telegram bot account to a specific agent
      { channel: "telegram", account: "alice-bot", agent: "alice" },
      { channel: "telegram", account: "bob-bot", agent: "bob" },

      // Route a webhook endpoint to a specific agent
      { channel: "webhook", account: "ci-webhook", agent: "coding" },

      // Default fallback -- catch-all for unmatched routes
      { channel: "*", agent: "main" },
    ],
  },
}
```

**Routing priority**: More specific rules match first. The catch-all `*` is applied last.

---

## Access Control in Multi-Tenant Setups

### Per-Agent DM Policy

Each agent can have its own `dmPolicy`. In multi-tenant setups, use `pairing` for all agents:

```json5
{
  channels: {
    telegram: {
      dmPolicy: "pairing",   // every new sender must be approved
    },
  },
}
```

### Approving Users to Specific Agents

The `--agent` flag on pairing approval routes a user to a specific agent:
```bash
openclaw pairing list telegram
openclaw pairing approve telegram <CODE> --agent alice
```

Users paired to the `alice` agent cannot access the `bob` agent — their messages always route to `alice` once approved.

### Tool Restrictions Per Tenant

Restrict what tools each tenant's agent can use:
```json5
{
  agents: {
    list: [
      {
        id: "restricted-user",
        tools: {
          deny: ["exec", "browser", "files.write"],  // read-only, no shell
        },
      },
      {
        id: "power-user",
        tools: {
          allow: ["*"],   // unrestricted
        },
      },
    ],
  },
}
```

---

## Storage and Data Isolation

### Workspace Paths

Each agent's workspace is a separate directory:
```
~/.openclaw/
  workspace-alice/
    SOUL.md         # Alice's persona
    USER.md         # Alice's profile
    notes/          # Alice's files
  workspace-bob/
    SOUL.md
    USER.md
    notes/
  workspace-main/   # Default agent workspace
```

Set this in each agent's config:
```json5
{ id: "alice", workspace: "~/.openclaw/workspace-alice" }
```

### Session Isolation

Sessions are per-agent by default. Agent `alice` cannot read sessions from agent `bob`. There is no cross-tenant session search.

---

## Operational Considerations

### Monitoring Multi-Tenant Usage

```bash
# See status for all agents
openclaw status --all-agents

# Sessions per agent
openclaw sessions stats

# Logs per agent
openclaw logs --agent alice --follow
openclaw logs --agent bob --follow
```

### Cost Tracking

If using shared auth profiles, all tenant usage appears under the same API key. For per-tenant cost tracking, assign each tenant their own auth profile (Pattern 2 above).

### Backup

Back up each workspace separately to preserve per-tenant data:
```bash
tar -czf alice-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/workspace-alice/
tar -czf bob-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/workspace-bob/
```

See [backup-and-recovery.md](backup-and-recovery.md) for full backup guidance.

---

## Limitations

- OpenClaw is not designed as a commercial multi-tenant SaaS platform. For large-scale (100+ users) deployments, consider running separate gateway instances per user.
- There is no built-in tenant management UI — all routing and isolation is configured via `openclaw.json`.
- Pairing approval is manual; there is no self-service signup flow.
- Skills are loaded globally (all agents see skills from the shared skills directory unless scoped per-agent).

---

## Related Topics

- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Multi-agent patterns (single user)
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing codes and allowlists
- [../01-getting-started/channel-configuration.md](../01-getting-started/channel-configuration.md) — Channel config
- [backup-and-recovery.md](backup-and-recovery.md) — Backup strategies

# Architecture Overview

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/architecture (live scrape 2026-04-08)
- https://github.com/openclaw/openclaw (README)
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/gateway/configuration

## Overview

OpenClaw is a TypeScript application that runs as a persistent "Gateway" daemon on your machine. It bridges your chosen messaging channels to AI model providers, while giving the agent access to your local environment through tools.

---

## Core Components

### Gateway (Daemon)

The heart of OpenClaw. A persistent Node.js process that:
- Listens on port **18789** (default)
- Manages one or more **agents** and their sessions
- Connects to **channels** (messaging platforms)
- Routes requests to **model providers**
- Executes **cron jobs** and **heartbeat** tasks
- Serves the **Control UI** dashboard

```bash
# Lifecycle commands
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway status
```

---

### Agents

An agent is a fully scoped AI instance. Each agent has:
- Its own **workspace** (filesystem directory)
- Its own **session store** (chat history)
- Its own **auth profiles** (API keys, OAuth tokens)
- Its own **model configuration** (primary + fallbacks)
- Its own **skill set**
- Its own **tool access list**
- Its own **heartbeat schedule**

**Default**: OpenClaw creates a single `main` agent. You can add more.

```bash
openclaw agents add work
openclaw agents add personal
openclaw agents list
```

---

### Channels

The messaging platforms the Gateway connects to. Each channel has a bot/account that users interact with. The Gateway receives messages from channels, routes them to the appropriate agent, and sends responses back.

**20+ channels**: WhatsApp, Telegram, Slack, Discord, iMessage, Signal, Google Chat, Teams, Matrix, IRC, and more.

---

### Model Providers

The AI models the agents use. OpenClaw connects to 40+ providers via their APIs. The Gateway handles:
- API key management and rotation
- Failover between models
- Rate limit handling and cooldown
- Session stickiness (cache efficiency)

---

### Tools

Built-in functions the agent can call: `exec`, `browser`, `web_search`, `apply_patch`, `image_generate`, `message`, etc. These are what give the agent real-world capabilities.

---

### Skills

Markdown files (`SKILL.md`) injected into the agent's system prompt. They teach the agent *when and how* to use tools. Skills are loaded from workspace directories at session start.

---

### Plugins

npm packages that extend OpenClaw's capabilities. A plugin can register: channels, model providers, tools, skills, speech providers, or any combination. Install via `openclaw plugins install`.

---

## File System Layout

```
~/.openclaw/
├── openclaw.json               # Main config (JSON5)
├── credentials/                # API keys, OAuth tokens (sensitive, chmod 700)
│   └── auth-profiles.json      # Auth profile store
├── workspace/                  # Default agent workspace
│   ├── AGENTS.md               # Agent role definition
│   ├── SOUL.md                 # Agent personality
│   ├── USER.md                 # User context
│   ├── HEARTBEAT.md            # Scheduled task definitions
│   ├── notes/                  # Agent-maintained notes
│   └── skills/                 # Workspace-level skills
├── skills/                     # Managed/shared skills (all agents)
└── agents/                     # Per-agent storage
    └── <agent-id>/
        ├── agent/              # Agent-specific auth profiles
        └── sessions/           # Session history store

/tmp/openclaw/
└── openclaw-*.log              # Log files
```

---

## Request Flow

When a user sends a message:

```
User message (e.g., Telegram)
    ↓
Channel adapter (Telegram → Gateway)
    ↓
Gateway routing: which agent handles this? (channel bindings)
    ↓
Agent session lookup (or new session)
    ↓
Context assembly: AGENTS.md + SOUL.md + USER.md + skills + session history
    ↓
Model selection: primary → fallback chain → auth profile rotation
    ↓
AI inference (model provider API call)
    ↓
Tool execution (if model calls tools: exec, browser, etc.)
    ↓
Response delivery back to channel
    ↓
Session history update + optional compaction
```

---

## Single-Agent vs Multi-Agent

### Single Agent (Default)

```
All channels → Gateway → main agent → claude-sonnet
```

Simple setup, one AI persona, one workspace, one model config.

### Multi-Agent

```
Telegram (work-bot) → Gateway → work agent  → claude-opus
WhatsApp            → Gateway → personal agent → claude-sonnet
Discord (code-bot)  → Gateway → coding agent → codex
```

Each agent is isolated. Different personas, skills, models, workspaces.

---

## Control UI (Dashboard)

OpenClaw ships with a web-based dashboard at `http://localhost:18789`. It shows:
- Gateway health and status
- Connected channels
- Active sessions
- Model and auth status
- Cron job schedule

```bash
openclaw dashboard    # open in browser
```

The dashboard can be replaced with a custom build (`gateway.controlUi.root`).

---

## WebSocket Wire Protocol

The Gateway exposes a WebSocket API used by the Control UI, CLI, companion apps (macOS/iOS/Android), and automation clients.

### Frame Format

**Requests** (client → server):
```json
{
  "type": "req",
  "id": "unique-request-id",
  "method": "agent.run",
  "params": { ... }
}
```

**Responses** (server → client):
```json
{
  "type": "res",
  "id": "unique-request-id",
  "result": { ... }
}
```

**Server-pushed events** (no reply required):
```json
{
  "type": "event",
  "event": "agent.output",
  "payload": { ... },
  "seq": 42,
  "stateVersion": "v3"
}
```

### Event Types

| Event | Description |
|-------|-------------|
| `agent` | Agent execution events (start, output, complete) |
| `chat` | Chat message events |
| `presence` | Connection presence updates |
| `health` | Gateway health status |
| `heartbeat` | Heartbeat execution events |
| `cron` | Cron job execution events |

### Connection Handshake

1. Client establishes WebSocket connection
2. **First frame must be `connect`** — non-JSON or non-compliant frames trigger hard closure
3. Handshake includes: device identity, optional challenge signing, auth token (or trusted proxy headers)
4. `connect.challenge` nonce must be signed by all non-loopback connections
5. Local loopback connections can auto-approve for convenience

### Request Lifecycle (Agent Runs)

1. Client submits agent request
2. Server responds: `status: "accepted"` with `runId`
3. Server streams execution events as the agent runs
4. Final response includes: execution status + summary

### Idempotency

Side-effecting methods require idempotency keys for safe retries. Include in `params.idempotencyKey`.

### Node Devices

macOS/iOS/Android companions connect as `role: node` with explicit capability declarations:
- Canvas manipulation
- Camera access
- Screen recording
- Location services
- Voice wake detection

### Trust Levels

| Connection Source | Trust Level | Auto-Approve? |
|-----------------|-------------|---------------|
| Loopback (127.0.0.1) | Trusted | Yes (for convenience) |
| Tailnet (Tailscale) | Requires approval | No |
| LAN | Requires approval | No |
| Remote | Requires approval + challenge signing | No |

---

## Security Boundary

```
Internet
    ↓
Channel APIs (Telegram, Discord, etc.)
    ↓
Gateway (port 18789, localhost-only by default)
    ↓
[your trust boundary — everything below is on your machine]
    ↓
Agent → Tools → Your files, shell, browser
```

The Gateway is the trust boundary. Anything that reaches the agent (via properly authenticated channels) can trigger tool use on your machine. This is why DM policy and access control matter.

---

## Related Ecosystem Projects

| Project | Language | Stars | Description |
|---------|----------|-------|-------------|
| [zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | 29.6k | Rust alternative runtime |
| [MimiClaw](https://github.com/memovai/mimiclaw) | C | 5.1k | Runs on $5 chip, no Node.js |
| [goclaw](https://github.com/smallnest/goclaw) | Go | 523 | Go framework/wrapper |
| [youclaw](https://github.com/CodePhiliaX/youclaw) | TypeScript | 652 | TS alternative |

---

## Related Topics
- [installation.md](installation.md) — Getting started
- [initial-setup.md](initial-setup.md) — Configuration walkthrough
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Technical questions
- [../03-optimal-setups/software-config.md](../03-optimal-setups/software-config.md) — Config patterns

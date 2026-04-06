# Architecture Overview

**Last Updated**: 2026-04-06 (Session 5 — wire protocol, nodes/WebChat, pairing details added from official architecture doc)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/architecture (primary — scraped directly)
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

## Components: Clients, Nodes, and WebChat

### Clients (macOS App / CLI / Web Admin)

Control-plane clients connect to the Gateway over **WebSocket** (`ws://127.0.0.1:18789`):
- One WS connection per client
- Send requests: `health`, `status`, `send`, `agent`, `system-presence`
- Subscribe to events: `tick`, `agent`, `presence`, `shutdown`

### Nodes (macOS / iOS / Android / Headless)

Nodes also connect over WebSocket but declare `role: node` with explicit capabilities and commands:
- Provide a device identity in `connect`; pairing is device-based
- Expose device-level commands: `canvas.*`, `camera.*`, `screen.record`, `location.get`
- Used for mobile control planes, remote machines, and IoT integrations

### WebChat

A static UI served by the Gateway at `http://127.0.0.1:18789`. Uses the same Gateway WS API for chat history and sends. In remote setups, connects through the same SSH/Tailscale tunnel as other clients.

---

## Wire Protocol

The Gateway uses a typed WebSocket protocol:

- **Transport**: WebSocket, text frames with JSON payloads
- **First frame**: must be `connect`
- **After handshake**:
  - Requests: `{type:"req", id, method, params}` → `{type:"res", id, ok, payload|error}`
  - Events: `{type:"event", event, payload, seq?, stateVersion?}`
- **Auth**: `connect.params.auth.token` or `connect.params.auth.password` (shared secret). Tailscale Serve and `trusted-proxy` modes satisfy auth from request headers.
- **Idempotency**: side-effecting methods (`send`, `agent`) require idempotency keys for safe retries
- **Protocol typed**: TypeBox schemas → JSON Schema → Swift model codegen

---

## Pairing and Device Trust

All clients and nodes include a **device identity** on `connect`:
- New device IDs require pairing approval
- The Gateway issues a **device token** for subsequent connects
- Direct loopback connects can be auto-approved (same-host UX)
- **Tailnet and LAN connects** — including same-host tailnet binds — still require explicit pairing approval
- Signature payload `v3` binds `platform` + `deviceFamily`; the gateway pins paired metadata and requires re-pairing for metadata changes

---

## Canvas and A2UI

The Gateway HTTP server hosts two special surfaces on the same port (18789):
- `/__openclaw__/canvas/` — agent-editable HTML/CSS/JS for rich output
- `/__openclaw__/a2ui/` — Agent-to-UI host for structured UI components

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

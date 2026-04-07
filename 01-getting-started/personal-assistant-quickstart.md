# Personal Assistant Quickstart (WhatsApp)

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/openclaw.md (2026-04-07)

---

## Overview

OpenClaw is a self-hosted gateway connecting multiple messaging platforms to AI agents. This guide covers creating a dedicated personal assistant, specifically focused on the WhatsApp setup path — the most common starting point for personal use.

---

## Critical Safety Requirements

Before deployment, implement these protections:

- **Always configure `channels.whatsapp.allowFrom`** to restrict who can contact the assistant
- Use a **dedicated phone number** specifically for the AI assistant (not your personal number)
- Start with heartbeats disabled: `agents.defaults.heartbeat.every: "0m"`
- Recognize the agent can execute commands, access files, and send messages across multiple platforms

---

## Recommended Two-Phone Architecture

The recommended setup uses:
- **Your personal phone** — sends messages to the bot
- **A second phone number** — runs the AI agent locally on your Mac

This prevents treating all personal messages as agent input.

---

## Quick Start (3 Steps)

### Step 1 — Login to WhatsApp Web

```bash
openclaw channels login
```

This displays a QR code for scanning with the assistant phone.

### Step 2 — Launch the Gateway

```bash
openclaw gateway --port 18789
```

### Step 3 — Configure

Create `~/.openclaw/openclaw.json`:

```json5
{
  gateway: { mode: "local" },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

Replace `+15555550123` with your personal phone number.

---

## Agent Workspace Configuration

OpenClaw uses `~/.openclaw/workspace` for operating instructions and memory. The system auto-creates starter files:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent behavior instructions |
| `SOUL.md` | Identity and tone definition |
| `TOOLS.md` | Available tools and local infra notes |
| `IDENTITY.md` | Name, creature, vibe, avatar |
| `USER.md` | User name, pronouns, timezone, context |
| `HEARTBEAT.md` | Proactive heartbeat instructions |
| `BOOTSTRAP.md` | First-time initialization (created once) |
| `MEMORY.md` | Durable facts and preferences (user-created) |

Initialize workspace:
```bash
openclaw setup
```

> **Recommended practice:** Track `~/.openclaw/workspace` as a private git repository for backup.

---

## Production Configuration Template

```json5
{
  logging: { level: "info" },
  agent: {
    model: "anthropic/claude-opus-4-6",
    workspace: "~/.openclaw/workspace",
    thinkingDefault: "high",
    timeoutSeconds: 1800,
    heartbeat: { every: "0m" },
  },
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],
      groups: { "*": { requireMention: true } },
    },
  },
  routing: {
    groupChat: { mentionPatterns: ["@openclaw", "openclaw"] },
  },
  session: {
    scope: "per-sender",
    resetTriggers: ["/new", "/reset"],
    reset: {
      mode: "daily",
      atHour: 4,
      idleMinutes: 10080,
    },
  },
}
```

---

## Session Management

| Location | Contents |
|----------|---------|
| `~/.openclaw/agents/<agentId>/sessions/{{SessionId}}.jsonl` | Session transcript |
| `~/.openclaw/agents/<agentId>/sessions/sessions.json` | Session metadata |

**Reset commands (send in chat):**
- `/new` or `/reset` — start a fresh conversation thread
- `/compact [instructions]` — optimize context and report remaining budget

---

## Heartbeat (Proactive Agent Mode)

Default interval: 30 minutes. The system reads `HEARTBEAT.md` and executes instructions independently (checking news, sending reminders, etc.).

**Optimization:** Empty `HEARTBEAT.md` (only headers/whitespace) skips execution automatically.

**Heartbeat acknowledgment:** If agent replies with `HEARTBEAT_OK`, message delivery is suppressed.

**Block direct messaging while maintaining heartbeats:**
```json5
{
  agent: {
    heartbeat: { directPolicy: "block" },
  },
}
```

---

## Media Handling

### Inbound Media Templates

| Template variable | Contents |
|------------------|---------|
| `{{MediaPath}}` | Local temporary file path |
| `{{MediaUrl}}` | Pseudo-URL reference |
| `{{Transcript}}` | Audio transcription (if enabled) |

### Outbound Media

Include on a separate line in response:
```
MEDIA:https://example.com/screenshot.png
```

File access respects security policies — `tools.fs.workspaceOnly` controls whether local paths extend beyond the workspace directory.

---

## Operational Commands

```bash
openclaw status              # Local system state
openclaw status --all        # Full diagnosis
openclaw status --deep       # Live gateway health probe
openclaw health --json       # JSON health snapshot
openclaw dashboard           # Reopen control interface
```

Logs: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`

---

## Next Steps

- [Channel Configuration](channel-configuration.md) — add more channels
- [Heartbeat Configuration](../03-optimal-setups/heartbeat-configuration.md) — set up proactive automation
- [Workspace Templates](workspace-templates.md) — customize SOUL.md, USER.md, etc.
- [Security Hardening](../04-security/hardening-guide.md) — tighten permissions
- [Cron and Automation](../03-optimal-setups/cron-and-automation.md) — scheduled tasks

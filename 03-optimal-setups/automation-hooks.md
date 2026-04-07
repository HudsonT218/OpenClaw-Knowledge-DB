# Automation Hooks

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/hooks.md (2026-04-07)

---

## Overview

Hooks are automation scripts executed within the Gateway when specific events occur. They complement cron jobs (time-based) by reacting to agent lifecycle events. Two types exist: **internal hooks** (run in-process) and **webhooks** (call external HTTP endpoints).

---

## Event Types

| Event | Trigger |
|-------|---------|
| `command:new` | New user message/command received |
| `command:reset` | Session reset command |
| `command:stop` | Stop command issued |
| `command` | Any command event (generic) |
| `session:compact:before` | Immediately before compaction starts |
| `session:compact:after` | Immediately after compaction completes |
| `session:patch` | Session state is patched/modified |
| `agent:bootstrap` | Agent bootstrap sequence runs |
| `gateway:startup` | Gateway process starts |
| `message:received` | Inbound message arrives |
| `message:transcribed` | Audio transcription completes |
| `message:preprocessed` | Message preprocessed before routing |
| `message:sent` | Outbound reply sent |

---

## Hook Structure

Each hook lives in its own directory containing:

### `HOOK.md` (metadata)

```markdown
---
name: my-hook
description: What this hook does
emoji: 🔔
events:
  - message:received
  - session:compact:after
requires:
  - tool: git
os:
  - macos
  - linux
always: false
---

Brief description shown in `openclaw hooks list`.
```

### `handler.ts` (implementation)

```typescript
import type { HookContext } from 'openclaw/plugin-sdk/hooks';

export default async function handler(ctx: HookContext) {
  const { event, session, agent } = ctx;
  // Your logic here
}
```

---

## Bundled Hooks

| Name | Event | Description |
|------|-------|-------------|
| `session-memory` | `session:compact:before` | Saves session context to workspace memory before compaction |
| `bootstrap-extra-files` | `agent:bootstrap` | Injects additional files during agent initialization |
| `command-logger` | `command:new` | Records all commands to a log file |
| `boot-md` | `gateway:startup` | Executes `BOOT.md` startup script on gateway start |

---

## Discovery and Precedence

Hooks are discovered from these directories (increasing override precedence):

1. **Bundled** — shipped with OpenClaw
2. **Plugin** — registered by installed plugins
3. **Managed** — `~/.openclaw/hooks/`
4. **Workspace** — `<workspace>/hooks/`

---

## CLI Commands

```bash
openclaw hooks list              # List all hooks with status
openclaw hooks enable <name>     # Enable a hook
openclaw hooks disable <name>    # Disable a hook
openclaw hooks info <name>       # Show hook details and config
openclaw hooks check             # Validate hook configurations
```

---

## Configuration

Enable/disable and configure hooks in `openclaw.json`:

```json5
{
  hooks: {
    "command-logger": {
      enabled: true,
      env: {
        LOG_PATH: "/home/user/logs/openclaw-commands.log",
      },
    },
    "session-memory": {
      enabled: true,
    },
    "boot-md": {
      enabled: false,
    },
  },
}
```

---

## Webhook Hooks

Webhooks call an external HTTP endpoint on events:

```json5
{
  hooks: {
    "my-webhook": {
      type: "webhook",
      events: ["message:sent"],
      url: "https://n8n.example.com/webhook/openclaw",
      headers: {
        "x-secret": "${env:N8N_WEBHOOK_SECRET}",
      },
    },
  },
}
```

---

## Comparison with Other Automation

| Mechanism | Trigger | Use case |
|-----------|---------|----------|
| Hooks | Event-driven | React to agent lifecycle events |
| Cron | Time-based | Scheduled recurring tasks |
| Heartbeat | Periodic (30m) | Background awareness checks |
| Standing orders | Persistent authority | Ongoing autonomous programs |

---

## Related

- [Cron and Automation](cron-and-automation.md)
- [Standing Orders Guide](standing-orders-guide.md)
- [Task Flow Guide](taskflow-guide.md)
- [Automation Overview](../08-creative-use-cases/automation.md)

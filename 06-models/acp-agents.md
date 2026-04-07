# ACP Agents (External Harness Sessions)

**Last Updated**: 2026-04-07 (Session 7)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/acp-agents

## Overview

[Agent Client Protocol (ACP)](https://agentclientprotocol.com/) sessions let OpenClaw run external coding harnesses through an ACP backend plugin. Supported harnesses: **Pi, Claude Code, Codex, Cursor, Copilot, OpenClaw ACP, OpenCode, Gemini CLI**, and other ACPX harnesses.

Each ACP session spawn is tracked as a background task. ACP is different from sub-agents:

| Area | ACP session | Sub-agent run |
|------|-------------|---------------|
| Runtime | ACP backend plugin (e.g., `acpx`) | OpenClaw native sub-agent runtime |
| Session key | `agent:<id>:acp:<uuid>` | `agent:<id>:subagent:<uuid>` |
| Main commands | `/acp ...` | `/subagents ...` |
| Spawn tool | `sessions_spawn` with `runtime:"acp"` | `sessions_spawn` (default runtime) |

Use ACP when you want an external harness runtime. Use sub-agents for OpenClaw-native delegated runs.

---

## Does This Work Out of the Box?

Usually yes. Fresh installs ship the bundled `acpx` runtime plugin enabled by default. OpenClaw probes and self-repairs the binary on startup. Run `/acp doctor` for a quick readiness check.

What may still require first-run setup:
- Vendor auth (API keys for Claude, Codex, Gemini, etc.) on the host
- First-run adapter fetch via `npx` for some harnesses
- npm/network access for adapter downloads

---

## Fast Operator Flow

```
1. /acp spawn codex --bind here         # bind to current conversation
   /acp spawn codex --mode persistent --thread auto  # spawn in a thread
2. Work in the bound conversation/thread
3. /acp status                          # check runtime state
4. /acp model <provider/model>          # tune model
   /acp permissions <profile>           # adjust permissions
   /acp timeout <seconds>               # adjust timeout
5. /acp steer tighten logging and continue  # nudge active session
6. /acp cancel                          # stop current turn
   /acp close                           # close session + remove bindings
```

---

## Natural Language Examples

- "Bind this Discord channel to Codex."
- "Start a persistent Codex session in a thread here."
- "Run this as a one-shot Claude Code ACP session and summarize the result."
- "Use Gemini CLI for this task in a thread, then keep follow-ups in that same thread."

---

## Three ACP Surfaces (How to Choose)

| You want to… | Use | Notes |
|-------------|-----|-------|
| Run Codex/Claude Code/Gemini CLI **through** OpenClaw | This doc: ACP agents | Chat-bound sessions, `/acp spawn`, background tasks |
| Expose an OpenClaw session **as** an ACP server for an IDE | `openclaw acp` CLI | Bridge mode for editors |
| Use a local AI CLI as a text-only fallback model | CLI Backends | No ACP controls, no OpenClaw tools |

---

## Bound Sessions

### Current-Conversation Binds (`--bind here`)

The current conversation becomes a durable ACP workspace without creating a child thread:

- OpenClaw keeps owning channel transport, auth, safety, and delivery
- Follow-up messages in that conversation route to the same ACP session
- `/new` and `/reset` reset the bound ACP session in place
- `/acp close` removes the binding

```
/acp spawn codex --bind here
/acp spawn codex --bind here --cwd /workspace/repo
```

Notes:
- `--bind here` and `--thread ...` are mutually exclusive
- If spawning to a different ACP agent without `--cwd`, inherits the **target agent's** workspace by default
- Missing inherited workspace path (`ENOENT`) falls back to backend default cwd

### Thread-Bound Sessions (`--thread auto`)

Creates a child thread/topic and binds the ACP session there:

```
/acp spawn codex --mode persistent --thread auto
```

Thread binding support is adapter-specific. Required config:
```json5
{
  acp: { enabled: true },
  channels: {
    discord: { threadBindings: { spawnAcpSessions: true } },
    telegram: { threadBindings: { spawnAcpSessions: true } },
  },
}
```

Supported channels: **Discord threads/channels**, **Telegram topics** (forum topics in groups/supergroups)

---

## Persistent ACP Bindings (Config)

For non-ephemeral workflows, configure `bindings[]` entries:

```json5
{
  bindings: [
    {
      type: "acp",
      match: {
        channel: "discord",
        peer: { id: "<channelOrThreadId>" }
      },
      agentId: "main",
      acp: {
        mode: "persistent",
        cwd: "/workspace/repo",
        backend: "acpx",
      }
    }
  ]
}
```

Channel-specific `match.peer.id` formats:
- Discord: `<channelOrThreadId>`
- Telegram forum topic: `<chatId>:topic:<topicId>`
- iMessage DM/group: `<handle>` or `chat_id:*` (prefer stable IDs)

### Per-Agent Runtime Defaults

```json5
{
  agents: {
    list: [
      {
        runtime: {
          type: "acp",
          acp: {
            agent: "codex",   // harness id
            backend: "acpx",
            mode: "persistent",
            cwd: "/workspace",
          }
        }
      }
    ]
  }
}
```

Override precedence: `bindings[].acp.*` > `agents.list[].runtime.acp.*` > global ACP defaults

---

## `acpx` Plugin Setup

The bundled `acpx` plugin handles most harnesses. For the plugin backend:

```json5
{
  plugins: {
    entries: {
      "openclaw-acpx-app-server": {
        config: {
          // acpx harness config
        }
      }
    }
  }
}
```

Permission modes:
- `permissionMode`: controls how permissions are presented to the harness
- `nonInteractivePermissions`: bypass interactive prompts for known-safe operations

---

## How ACP Runs Claude Code

Full stack for Claude Code through ACP:
1. OpenClaw ACP session control plane
2. Bundled `acpx` runtime plugin
3. Claude ACP adapter
4. Claude-side runtime/session machinery

This gives ACP controls, session resume, background-task tracking, and conversation/thread binding — which is different from CLI backends (text-only local fallback, no ACP controls).

---

## Spawn from `sessions_spawn`

```json5
{
  "tool": "sessions_spawn",
  "runtime": "acp",
  "agentId": "codex",
  "mode": "persistent",
  "bindMode": "here"
}
```

---

## ACP Command Reference

| Command | Description |
|---------|-------------|
| `/acp spawn <harness>` | Start a new ACP session |
| `/acp spawn <harness> --bind here` | Bind to current conversation |
| `/acp spawn <harness> --thread auto` | Spawn in a child thread |
| `/acp spawn <harness> --mode persistent` | Persistent (default) or `oneshot` |
| `/acp spawn <harness> --cwd /path` | Set working directory |
| `/acp status` | Show current ACP session state |
| `/acp model <provider/model>` | Change runtime model |
| `/acp permissions <profile>` | Adjust permission profile |
| `/acp timeout <seconds>` | Set turn timeout |
| `/acp steer <instruction>` | Nudge active session |
| `/acp cancel` | Stop current turn |
| `/acp close` | Close session and remove bindings |
| `/acp doctor` | Readiness check for ACP runtime |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `/acp doctor` shows adapter missing | First-run fetch may be needed; check npm/network access |
| Harness auth errors | Ensure vendor API keys are configured on the execution host |
| Thread binding unsupported | Enable `channels.<channel>.threadBindings.spawnAcpSessions=true` |
| `ENOENT` on inherited workspace | Harness target agent's workspace missing; pass explicit `--cwd` |
| `--bind here` returns unsupported | Channel adapter doesn't expose current-conversation ACP bindings |

---

## Related

- [Sub-agents Guide](subagents-guide.md) — native OpenClaw delegated runs
- [Multi-Agent Patterns](multi-agent-patterns.md) — architectural patterns
- [Background Tasks and TaskFlow](../03-optimal-setups/background-tasks-and-taskflow.md) — ACP sessions create background tasks

# Sandbox vs Tool Policy vs Elevated: Mental Model

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated

## Overview

OpenClaw has three related but distinct security controls that are often confused. Understanding which one to reach for when debugging or hardening is essential.

| Control | Config path | What it controls |
|---------|------------|-----------------|
| **Sandbox** | `agents.defaults.sandbox.*` | **Where** tools run (Docker container vs host) |
| **Tool policy** | `tools.*` / `agents.list[].tools.*` | **Which** tools are available / allowed |
| **Elevated** | `tools.elevated.*` | **Exec-only** escape hatch to run outside the sandbox |

The most common confusion: tool policy errors and sandbox errors look similar, but they have completely different fixes.

---

## Quick Debug

Use the sandbox inspector to see what OpenClaw is actually doing:

```bash
openclaw sandbox explain
openclaw sandbox explain --session agent:main:main
openclaw sandbox explain --agent work
openclaw sandbox explain --json
```

This prints:
- Effective sandbox mode/scope/workspace access
- Whether the session is currently sandboxed (main vs non-main)
- Effective sandbox tool allow/deny (source: agent/global/default)
- Elevated gates and fix-it key paths

---

## 1. Sandbox: Where Tools Run

Controlled by `agents.defaults.sandbox.mode`:

| Mode | Behavior |
|------|---------|
| `"off"` | Everything runs on the host |
| `"non-main"` | Only non-main sessions are sandboxed (common "surprise" — group/channel runs are not main) |
| `"all"` | Everything is sandboxed |

See [sandboxing.md](sandboxing.md) for the full matrix (scope, workspace mounts, backend images).

### Bind mounts security quick check

- `docker.binds` **pierces** the sandbox filesystem — whatever you mount is visible inside the container at the specified mode (`:ro` or `:rw`).
- Default is read-write if you omit the mode; **prefer `:ro` for source/secrets**.
- `scope: "shared"` ignores per-agent binds (only global binds apply).
- OpenClaw validates bind sources twice: on the normalized path, then after resolving through symlinked ancestors — symlink-parent escapes are blocked.
- Non-existent leaf paths are still checked safely.
- **Binding `/var/run/docker.sock` effectively grants host control to the sandbox** — only do this intentionally.
- `workspaceAccess: "ro"` / `"rw"` is independent of bind modes.

---

## 2. Tool Policy: Which Tools Are Callable

Multiple layers, applied in order:

| Layer | Keys |
|-------|------|
| Tool profile | `tools.profile`, `agents.list[].tools.profile` |
| Provider tool profile | `tools.byProvider[provider].profile` |
| Global/per-agent allow/deny | `tools.allow`, `tools.deny`, `agents.list[].tools.allow/deny` |
| Provider tool policy | `tools.byProvider[provider].allow/deny` |
| Sandbox tool policy (sandboxed only) | `tools.sandbox.tools.allow/deny`, `agents.list[].tools.sandbox.tools.*` |

**Rules of thumb:**
- `deny` always wins.
- If `allow` is non-empty, everything not listed is blocked.
- Tool policy is the hard stop: `/exec` cannot override a denied `exec` tool.
- `/exec` only adjusts per-session exec defaults for authorized senders — it does not grant tool access.

### Tool groups (shorthands)

Instead of listing individual tools, use `group:*` entries:

```json5
{
  tools: {
    sandbox: {
      tools: {
        allow: ["group:runtime", "group:fs", "group:sessions", "group:memory"],
      },
    },
  },
}
```

| Group | Expands to |
|-------|-----------|
| `group:runtime` | `exec`, `process`, `code_execution` (`bash` is an alias for `exec`) |
| `group:fs` | `read`, `write`, `edit`, `apply_patch` |
| `group:sessions` | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `sessions_yield`, `subagents`, `session_status` |
| `group:memory` | `memory_search`, `memory_get` |
| `group:web` | `web_search`, `x_search`, `web_fetch` |
| `group:ui` | `browser`, `canvas` |
| `group:automation` | `cron`, `gateway` |
| `group:messaging` | `message` |
| `group:nodes` | `nodes` |
| `group:agents` | `agents_list` |
| `group:media` | `image`, `image_generate`, `video_generate`, `tts` |
| `group:openclaw` | All built-in OpenClaw tools (excludes provider plugins) |

---

## 3. Elevated: Exec-Only "Run on Host"

Elevated is a **narrowly scoped escape hatch** — it only affects `exec`, nothing else.

| Behavior | Details |
|----------|---------|
| When sandboxed | `/elevated on` (or `exec` with `elevated: true`) runs outside the sandbox |
| Skip exec approvals | `/elevated full` skips exec approvals for the session |
| When already direct | Elevated is effectively a no-op (still gated) |
| Tool allow/deny | Elevated does **not** override tool allow/deny |
| Cross-host | Elevated does not grant cross-host overrides from `host=auto` — follows normal exec target rules |

**Gates:**
- Enablement: `tools.elevated.enabled` (and optionally per-agent)
- Sender allowlists: `tools.elevated.allowFrom.<provider>`

---

## Common "Sandbox Jail" Fixes

### Error: "Tool X blocked by sandbox tool policy"

**Fix-it keys (pick one):**

Option A — Disable sandbox for the agent:
```json5
{
  agents: {
    defaults: {
      sandbox: { mode: "off" }
    }
  }
}
```

Option B — Allow the tool inside the sandbox:
```json5
{
  tools: {
    sandbox: {
      tools: {
        allow: ["exec"]  // or use group:runtime
      }
    }
  }
}
```

Option C — Remove from sandbox deny list:
```json5
// Remove "exec" from tools.sandbox.tools.deny
```

### Error: "I thought this was main, why is it sandboxed?"

In `"non-main"` mode, group/channel sessions are **not** main. The main session is the DM/direct session key shown by `sandbox explain`. Fix:

1. Use the main session key shown in `sandbox explain` output
2. Or switch to `sandbox.mode: "off"` if you don't need sandboxing

---

## Decision Guide

```
Tool doesn't exist/appear at all?
  → Tool policy issue: check tools.allow/deny

Tool appears but command fails inside container?
  → Sandbox issue: check sandbox.mode and tools.sandbox.tools

Tool works but accesses host when I expect container?
  → Elevated is on: check tools.elevated settings

exec runs in container but I need it on host?
  → Use /elevated on (if gates allow) or disable sandbox for that agent
```

---

## Config Examples

### Sandbox with controlled tool access inside

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",
        network: "none",
        workspaceAccess: "rw"
      },
      tools: {
        sandbox: {
          tools: {
            allow: ["group:runtime", "group:fs"]
          }
        }
      }
    }
  }
}
```

### Elevated for trusted owner sessions only

```json5
{
  tools: {
    elevated: {
      enabled: true,
      allowFrom: {
        telegram: ["owner-chat-id"]
      }
    }
  }
}
```

---

## Related Topics
- [sandboxing.md](sandboxing.md) — Full sandbox reference (modes, scopes, backends, images)
- [elevated-mode.md](elevated-mode.md) — Elevated mode directives and configuration
- [exec-tool-and-approvals.md](exec-tool-and-approvals.md) — Exec approvals and YOLO mode
- [access-control.md](access-control.md) — User/channel access control

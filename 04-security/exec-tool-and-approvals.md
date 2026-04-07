# Exec Tool and Approvals

**Last Updated**: 2026-04-07 (Session 7)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/exec
- https://docs.openclaw.ai/tools/exec-approvals

## Overview

The `exec` tool runs shell commands in the workspace. It supports foreground and background execution, multiple execution hosts (sandbox, gateway, or a paired node), and a layered authorization model with optional approval gates.

**Sandboxing is off by default.** With no config changes, `host=auto` resolves to `gateway`. Explicit `host=sandbox` still fails closed if no sandbox runtime is active.

---

## Exec Tool Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `command` | required | The shell command to run |
| `workdir` | cwd | Working directory |
| `env` | — | Key/value env overrides (PATH overrides rejected for host execution) |
| `yieldMs` | 10000 | Auto-background after this many ms |
| `background` | false | Background immediately |
| `timeout` | 1800s | Kill on expiry |
| `pty` | false | Run in a pseudo-terminal (TTY-only CLIs, terminal UIs, coding agents) |
| `host` | `auto` | Where to execute: `auto | sandbox | gateway | node` |
| `security` | varies | Enforcement mode: `deny | allowlist | full` |
| `ask` | `off` | Approval prompts: `off | on-miss | always` |
| `node` | unset | Node id/name when `host=node` |
| `elevated` | false | Escape sandbox onto configured host path |

### Host routing rules

- `auto` resolves to `sandbox` when a sandbox runtime is active for the session; otherwise `gateway`
- `host=gateway` from `auto` is only allowed when **no** sandbox runtime is active
- `host=node` from `auto` is always allowed
- `host=sandbox` explicit still fails closed if no runtime is active

---

## Exec Tool Config

```json5
{
  tools: {
    exec: {
      host: "auto",           // default
      security: "full",       // default for gateway/node
      ask: "off",             // default
      notifyOnExit: true,     // notify on backgrounded exec exit
      approvalRunningNoticeMs: 10000,  // "running" notice after this ms
      pathPrepend: ["~/bin", "/opt/oss/bin"],  // prepend to PATH
      strictInlineEval: false, // require approval for python -c, node -e, etc.
      safeBins: ["cut", "uniq", "head", "tail", "tr", "wc"],  // defaults
      safeBinTrustedDirs: ["/opt/homebrew/bin"],  // extra trusted dirs
    },
  },
}
```

### apply_patch subtool

`apply_patch` is a subtool of `exec` for structured multi-file edits. Enabled by default for OpenAI and OpenAI Codex models only.

```json5
{
  tools: {
    exec: {
      applyPatch: {
        workspaceOnly: true,      // default: true (workspace-contained)
        allowModels: ["gpt-5.4"], // restrict to specific models
      },
    },
  },
}
```

---

## Session Overrides (`/exec`)

Use `/exec` to set **per-session** defaults without writing config. Only honored for authorized senders:

```
/exec host=auto security=allowlist ask=on-miss node=mac-1
/exec          (show current values)
```

---

## PATH Handling

- **gateway**: Merges login-shell `PATH`. `env.PATH` overrides rejected.
  - macOS daemon PATH: `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`, `/bin`
  - Linux daemon PATH: `/usr/local/bin`, `/usr/bin`, `/bin`
- **sandbox**: Runs `sh -lc` (login shell); `/etc/profile` may reset PATH. OpenClaw prepends via internal env var after profile sourcing.
- **node**: `env.PATH` overrides rejected. Configure in node host service env (systemd/launchd) or install tools in standard locations.

Per-agent node binding:
```bash
openclaw config get agents.list
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
```

---

## Background Execution

```json5
// Foreground
{ "tool": "exec", "command": "ls -la" }

// Background + poll
{ "tool": "exec", "command": "npm run build", "yieldMs": 1000 }
{ "tool": "process", "action": "poll", "sessionId": "<id>" }

// Send keys (tmux-style)
{ "tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["Enter"] }
{ "tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["C-c"] }

// Paste
{ "tool": "process", "action": "paste", "sessionId": "<id>", "text": "line1\nline2\n" }
```

**Important**: Use `process` for on-demand status checks. Don't poll in loops — use automatic completion wake when it's enabled.

OpenClaw sets `OPENCLAW_SHELL=exec` in the spawned environment so scripts can detect exec-tool context.

---

## Exec Approvals

Exec approvals are the companion app / node host guardrail. Commands are allowed only when **policy + allowlist + optional user approval** all agree.

Approvals apply to `gateway` and `node` hosts. Effective policy is the **stricter** of `tools.exec.*` config and `~/.openclaw/exec-approvals.json`.

### Storage

```json5
// ~/.openclaw/exec-approvals.json
{
  "version": 1,
  "socket": {
    "path": "~/.openclaw/exec-approvals.sock",
    "token": "base64url-token"
  },
  "defaults": {
    "security": "deny",
    "ask": "on-miss",
    "askFallback": "deny",
    "autoAllowSkills": false
  },
  "agents": {
    "main": {
      "security": "allowlist",
      "ask": "on-miss",
      "allowlist": [
        {
          "id": "B0C8C0B3-2C2D-4F8A-9A3C-5A4B3C2D1E0F",
          "pattern": "~/Projects/**/bin/rg",
          "lastUsedAt": 1737150000000,
          "lastUsedCommand": "rg -n TODO",
          "lastResolvedPath": "/Users/user/Projects/.../bin/rg"
        }
      ]
    }
  }
}
```

### Policy knobs

| Knob | Values | Description |
|------|--------|-------------|
| `security` | `deny \| allowlist \| full` | Block all / allow allowlisted / allow everything |
| `ask` | `off \| on-miss \| always` | Never prompt / prompt on miss / always prompt |
| `askFallback` | `deny \| allowlist \| full` | Fallback when no UI is reachable |

### "YOLO" mode (no approvals)

YOLO is the default for gateway/node unless tightened. To explicitly enable:

```bash
# Config side
openclaw config set tools.exec.host gateway
openclaw config set tools.exec.security full
openclaw config set tools.exec.ask off
openclaw gateway restart

# Host approvals side
openclaw approvals set --stdin <<'EOF'
{
  version: 1,
  defaults: { security: "full", ask: "off", askFallback: "full" }
}
EOF
```

Session-only: `/exec security=full ask=off` (changes only the current session)

### Inspect effective policy

```bash
openclaw approvals get
openclaw approvals get --gateway
openclaw approvals get --node <id|name|ip>
```

---

## Allowlist

Allowlists are **per agent**. Patterns are case-insensitive glob matches against **resolved binary paths** (basename-only entries are ignored):

```
~/Projects/**/bin/peekaboo
~/.local/bin/*
/opt/homebrew/bin/rg
```

Shell chains (`&&`, `||`, `;`) require every top-level segment to satisfy the allowlist. Redirections remain unsupported in allowlist mode.

### Auto-allow skill CLIs

When `autoAllowSkills: true`, executables referenced by installed skills are auto-trusted on nodes. Disable for strict explicit allowlists.

---

## Safe Bins (stdin-only)

`tools.exec.safeBins` defines a narrow list of stdin-only stream filters (e.g., `cut`, `head`, `tail`, `tr`, `wc`) that run in allowlist mode without explicit allowlist entries.

**Default safe bins**: `cut`, `uniq`, `head`, `tail`, `tr`, `wc`

**Do NOT add**: interpreter/runtime binaries (`python3`, `node`, `ruby`, `bash`, `sh`).

Trusted directories for safe bins default to `/bin` and `/usr/bin`. Add others via `tools.exec.safeBinTrustedDirs`.

| Topic | `tools.exec.safeBins` | Allowlist (`exec-approvals.json`) |
|-------|----------------------|----------------------------------|
| Goal | Auto-allow narrow stdin filters | Explicitly trust specific executables |
| Match type | Executable name + safe-bin argv policy | Resolved executable path glob |
| Typical examples | `head`, `tail`, `tr`, `wc` | `jq`, `python3`, `node`, `ffmpeg`, custom CLIs |
| Best use | Low-risk text transforms in pipelines | Any tool with side effects |

Custom profile example:
```json5
{
  tools: {
    exec: {
      safeBins: ["myfilter"],
      safeBinProfiles: {
        myfilter: {
          minPositional: 0,
          maxPositional: 0,
          allowedValueFlags: ["-n", "--limit"],
          deniedFlags: ["-f", "--file"],
        },
      },
    },
  },
}
```

---

## Inline Interpreter Eval Hardening

`tools.exec.strictInlineEval: true` forces approval for inline eval forms even when the interpreter is allowlisted:

- `python -c`, `node -e`, `ruby -e`, `perl -e`, `php -r`, `lua -e`, `osascript -e`

`allow-always` does not persist these automatically in strict mode.

---

## Approval Flow

When a prompt is required:

1. Gateway broadcasts `exec.approval.requested` to operator clients
2. Control UI or macOS app resolves it via `exec.approval.resolve`
3. Gateway forwards approved request to the node host using the canonical `systemRunPlan`

System events:
- `Exec running` (when command exceeds `approvalRunningNoticeMs`)
- `Exec finished`
- `Exec denied`

Approval actions: **Allow once** / **Allow always** (adds to allowlist) / **Deny**

Pending exec approvals expire after **30 minutes** by default.

### Forward approvals to chat channels

```json5
{
  approvals: {
    exec: {
      enabled: true,
      mode: "session",  // "session" | "targets" | "both"
      agentFilter: ["main"],
      targets: [
        { channel: "slack", to: "U12345678" },
        { channel: "telegram", to: "123456789" },
      ],
    },
  },
}
```

Approve from chat:
```
/approve <id> allow-once
/approve <id> allow-always
/approve <id> deny
```

### macOS IPC flow

```
Gateway -> Node Service (WS)
                 |  IPC (UDS + token + HMAC + TTL)
                 v
             Mac App (UI + approvals + system.run)
```

Security: Unix socket mode `0600`, same-UID peer check, challenge/response with HMAC + short TTL.

---

## Security Audit

```bash
openclaw security audit   # warns on bad safeBins, missing profiles
openclaw doctor --fix     # scaffolds missing safeBinProfiles entries
```

Warnings generated:
- `tools.exec.safe_bins_interpreter_unprofiled` when interpreter bins are in `safeBins` without explicit profiles
- When broad-behavior bins like `jq` are added to `safeBins`

---

## Related

- [Sandboxing](sandboxing.md) — sandbox modes (off/non-main/all)
- [Elevated Mode](elevated-mode.md) — escaping sandbox with allowlists
- [OpenShell Backend](openshell-backend.md) — managed sandbox backend

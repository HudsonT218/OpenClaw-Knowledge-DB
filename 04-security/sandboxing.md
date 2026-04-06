# Sandboxing

**Last Updated**: 2026-04-06 (Session 4 — rewritten from official docs)
**Confidence**: Verified (official docs scraped 2026-04-06)
**Sources**:
- https://docs.openclaw.ai/gateway/sandboxing (primary — scraped directly)
- https://docs.openclaw.ai/gateway/security
- https://docs.openclaw.ai/tools/multi-agent-sandbox-tools

## Overview

OpenClaw can run **tools inside sandbox backends** to reduce blast radius. This is **optional** and controlled by `agents.defaults.sandbox` or `agents.list[].sandbox`. If sandboxing is off, tools run on the host.

The Gateway itself always stays on the host. Only tool execution runs in an isolated sandbox when enabled.

> This is not a perfect security boundary, but it materially limits filesystem and process access when the model does something unexpected.

---

## What Gets Sandboxed

**Sandboxed** (when enabled):
- Tool execution: `exec`, `read`, `write`, `edit`, `apply_patch`, `process`, etc.
- Optional sandboxed browser (`agents.defaults.sandbox.browser`)
  - Auto-starts by default when the browser tool needs it
  - Uses a dedicated Docker network (`openclaw-sandbox-browser`)
  - noVNC observer access is password-protected by default

**Not sandboxed**:
- The Gateway process itself
- Tools explicitly allowed to run outside the sandbox (`tools.elevated`) — **elevated exec bypasses sandboxing entirely**
- If sandboxing is off, `tools.elevated` has no additional effect (already on host)

---

## Sandbox Modes

`agents.defaults.sandbox.mode` controls **when** sandboxing is used:

| Mode | Behavior |
|------|----------|
| `"off"` | No sandboxing — tools run on the host |
| `"non-main"` | Sandbox only non-main sessions (default starter mode) |
| `"all"` | Every session runs in a sandbox |

> **Note on `"non-main"`**: based on `session.mainKey` (default `"main"`), not agent ID. Group/channel sessions use their own keys, so they count as non-main and will be sandboxed.

---

## Sandbox Scope

`agents.defaults.sandbox.scope` controls **how many containers** are created:

| Scope | Behavior |
|-------|----------|
| `"agent"` (default) | One container per agent |
| `"session"` | One container per session |
| `"shared"` | One container shared by all sandboxed sessions |

---

## Sandbox Backends

`agents.defaults.sandbox.backend` controls **which runtime** provides the sandbox:

| Backend | Description |
|---------|-------------|
| `"docker"` (default) | Local Docker-backed sandbox runtime |
| `"ssh"` | Generic SSH-backed remote sandbox runtime |
| `"openshell"` | OpenShell-managed sandbox runtime |

### Docker Backend

The default. Requires Docker to be installed. Build the sandbox image once:

```bash
scripts/sandbox-setup.sh
```

For a more functional sandbox with common tooling (`curl`, `jq`, `nodejs`, `python3`, `git`):

```bash
scripts/sandbox-common-setup.sh
```

Then set `agents.defaults.sandbox.docker.image` to `openclaw-sandbox-common:bookworm-slim`.

For the sandboxed browser:

```bash
scripts/sandbox-browser-setup.sh
```

**Default**: Docker sandbox containers run with **no network**. Override with `agents.defaults.sandbox.docker.network`.

### SSH Backend

Use `backend: "ssh"` to sandbox tool execution on a remote SSH-accessible machine:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "ssh",
        scope: "session",
        workspaceAccess: "rw",
        ssh: {
          target: "user@gateway-host:22",
          workspaceRoot: "/tmp/openclaw-sandboxes",
          strictHostKeyChecking: true,
          identityFile: "~/.ssh/id_ed25519",
          // Or use SecretRefs / inline contents:
          // identityData: { source: "env", provider: "default", id: "SSH_IDENTITY" },
        },
      },
    },
  },
}
```

**Remote-canonical model**: the remote SSH workspace becomes canonical after the initial seed. Host-local edits after seeding are not visible remotely until you run `openclaw sandbox recreate`.

Browser sandboxing is **not supported** on the SSH backend.

### OpenShell Backend

Use `backend: "openshell"` for OpenShell-managed remote sandboxes:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "openshell",
        scope: "session",
        workspaceAccess: "rw",
      },
    },
  },
  plugins: {
    entries: {
      openshell: {
        enabled: true,
        config: {
          from: "openclaw",
          mode: "remote",   // "mirror" | "remote"
          remoteWorkspaceDir: "/sandbox",
          remoteAgentWorkspaceDir: "/agent",
        },
      },
    },
  },
}
```

**OpenShell modes**:
- `"mirror"` (default): local workspace stays canonical. OpenClaw syncs local → remote before exec and syncs back after exec.
- `"remote"`: OpenShell workspace is canonical after initial seed. No sync-back after exec.

Browser sandboxing is **not yet supported** on the OpenShell backend.

### Backend Comparison

| | Docker | SSH | OpenShell |
|---|--------|-----|-----------|
| **Where it runs** | Local container | Any SSH host | OpenShell managed |
| **Setup** | `scripts/sandbox-setup.sh` | SSH key + target host | OpenShell plugin |
| **Workspace model** | Bind-mount or copy | Remote-canonical | mirror or remote |
| **Network control** | `docker.network` (default: none) | Depends on remote host | Depends on OpenShell |
| **Browser sandbox** | Supported | Not supported | Not supported yet |
| **Best for** | Local dev, full isolation | Offloading to remote | Managed remote sandboxes |

---

## Workspace Access

`agents.defaults.sandbox.workspaceAccess` controls **what the sandbox can see**:

| Value | Effect |
|-------|--------|
| `"none"` (default) | Tools see a sandbox workspace under `~/.openclaw/sandboxes` |
| `"ro"` | Mounts the agent workspace read-only at `/agent` (disables `write`/`edit`/`apply_patch`) |
| `"rw"` | Mounts the agent workspace read/write at `/workspace` |

Inbound media is copied into the active sandbox workspace (`media/inbound/*`). Skills are mirrored into the sandbox workspace so they're readable even with `workspaceAccess: "none"`.

---

## Custom Bind Mounts (Docker)

`agents.defaults.sandbox.docker.binds` mounts additional host directories into the container. Format: `host:container:mode` (e.g., `"/home/user/source:/source:rw"`).

Global and per-agent binds are **merged** (not replaced).

```json5
{
  agents: {
    defaults: {
      sandbox: {
        docker: {
          binds: ["/home/user/source:/source:ro", "/var/data/myapp:/data:ro"],
        },
      },
    },
    list: [
      {
        id: "build",
        sandbox: {
          docker: {
            binds: ["/mnt/cache:/cache:rw"],
          },
        },
      },
    ],
  },
}
```

**Security notes for bind mounts**:
- Binds bypass the sandbox filesystem — they expose host paths with whatever mode you set
- OpenClaw blocks dangerous bind sources: `docker.sock`, `/etc`, `/proc`, `/sys`, `/dev`
- OpenClaw blocks common credential roots: `~/.aws`, `~/.ssh`, `~/.docker`, `~/.gnupg`, `~/.config`, `~/.npm`, `~/.cargo`, `~/.netrc`
- Bind validation uses symlink-aware path normalization — symlink-parent escapes still fail
- Sensitive mounts should always be `:ro` unless writes are absolutely required

---

## Tool Policy + Escape Hatches

Tool allow/deny policies apply **before** sandbox rules. If a tool is denied globally or per-agent, sandboxing doesn't bring it back.

`tools.elevated` is an explicit escape hatch that runs `exec` **outside** the sandbox (on the host). Use this only for trusted operations that genuinely need host access.

To debug "why is this blocked?":

```bash
openclaw sandbox explain
```

See [Sandbox vs Tool Policy vs Elevated](https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated) for the full mental model.

---

## Per-Agent Overrides

Each agent can override sandbox settings:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",
      },
    },
    list: [
      {
        id: "trusted",
        sandbox: {
          mode: "off",   // this agent runs unsandboxed
        },
      },
      {
        id: "public",
        sandbox: {
          mode: "all",
          scope: "session",
          workspaceAccess: "none",
        },
      },
    ],
  },
}
```

---

## Minimal Enable Example

The simplest sandboxing configuration to get started:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",
        scope: "session",
        workspaceAccess: "none",
      },
    },
  },
}
```

This sandboxes all non-main sessions (group chats, channel messages) in per-session containers without workspace access, while leaving your main/personal chat unsandboxed.

---

## setupCommand (One-Time Container Setup)

`setupCommand` runs **once** after the container is created (not on every run):

```json5
{
  agents: {
    defaults: {
      sandbox: {
        docker: {
          setupCommand: "apt-get install -y nodejs",
        },
      },
    },
  },
}
```

**Common pitfalls**:
- Default `docker.network` is `"none"` (no egress), so package installs will fail unless you temporarily set a network
- `readOnlyRoot: true` prevents writes — set `readOnlyRoot: false` or bake a custom image
- The user must be root for package installs (omit `user` or set `user: "0:0"`)
- Sandbox exec does **not** inherit host `process.env` — use `agents.defaults.sandbox.docker.env` for skill API keys

---

## Sandbox Lifecycle Commands

```bash
# List all active sandboxes
openclaw sandbox list

# Recreate sandbox for an agent (deletes current, seeds fresh on next use)
openclaw sandbox recreate

# Debug effective sandbox mode, tool policy, and config
openclaw sandbox explain
```

---

## Sandboxing Recommendations by Use Case

| Use Case | Recommended Setup |
|----------|------------------|
| Personal single-user | Sandbox off; deny `exec` if not needed |
| Multi-user / shared | `mode: "all"`, `scope: "session"`, `workspaceAccess: "none"` |
| Processing untrusted web content | `mode: "all"`, no `browser` in elevated |
| Coding agent | `mode: "non-main"`, `workspaceAccess: "rw"`, dedicated workspace |
| Public webhook receiver | `mode: "all"`, minimal tool allow list, allowlist DM policy |

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Sandbox not applying | Mode is `"off"` | Set `mode: "non-main"` or `"all"` |
| Container OOM during build | Low RAM | Need 2+ GB for sandbox image builds |
| Package installs in setupCommand fail | `network: "none"` | Set `docker.network` temporarily during setup |
| Agent can't write files it should | `workspaceAccess: "none"` | Use `"rw"` if agent needs workspace writes |
| Browser tool unreachable | Default no-network sandbox | Set `docker.network` or use host browser |
| Debug why tool is blocked | Unclear tool/sandbox interaction | `openclaw sandbox explain` |

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full hardening checklist
- [access-control.md](access-control.md) — DM policies and pairing
- [prompt-injection-defense.md](prompt-injection-defense.md) — Prompt injection defense
- [../01-getting-started/docker-deployment.md](../01-getting-started/docker-deployment.md) — Docker for gateway deployment
- [vulnerability-notes.md](vulnerability-notes.md) — Known vulnerabilities

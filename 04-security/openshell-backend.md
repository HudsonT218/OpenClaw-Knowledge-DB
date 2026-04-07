# OpenShell Sandbox Backend

**Last Updated**: 2026-04-06 (Session 5 — created from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/openshell (primary — scraped directly)
- https://docs.openclaw.ai/gateway/sandboxing

## Overview

OpenShell is a **managed sandbox backend** for OpenClaw. Instead of running Docker containers locally, OpenClaw delegates sandbox lifecycle to the `openshell` CLI, which provisions remote environments with SSH-based command execution.

The OpenShell plugin reuses the same SSH transport and remote filesystem bridge as the generic SSH backend, but adds:
- OpenShell-specific lifecycle (`sandbox create/get/delete`, `sandbox ssh-config`)
- An optional `mirror` workspace sync mode

Use OpenShell when you want cloud-hosted sandboxes without managing Docker locally — especially for GPU-intensive workflows or long-running CI-style agents.

---

## Prerequisites

- The `openshell` CLI installed and on `PATH` (or set a custom path via `plugins.entries.openshell.config.command`)
- An OpenShell account with sandbox access
- OpenClaw Gateway running on the host

---

## Quick Start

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
          mode: "remote",
        },
      },
    },
  },
}
```

After restarting the Gateway, OpenClaw will create an OpenShell sandbox on the next agent turn.

Verify:
```bash
openclaw sandbox list
openclaw sandbox explain
```

---

## Workspace Modes

This is the most important decision when using OpenShell.

### `mirror` — Local workspace stays canonical

```json5
plugins.entries.openshell.config.mode: "mirror"
```

Behavior:
- Before `exec`: OpenClaw syncs the local workspace **into** the OpenShell sandbox
- After `exec`: OpenClaw syncs the remote workspace **back** to the local workspace
- File tools operate through the sandbox bridge, but local workspace stays source of truth

Best for:
- You edit files locally outside OpenClaw and want those changes visible in the sandbox
- You want the OpenShell sandbox to behave like the Docker backend
- You want host workspace to reflect sandbox writes after each exec turn

**Tradeoff**: Extra sync cost before and after each exec.

### `remote` — OpenShell workspace becomes canonical

```json5
plugins.entries.openshell.config.mode: "remote"
```

Behavior:
- When the sandbox is first created: OpenClaw seeds the remote workspace from the local workspace **once**
- After seeding: `exec`, `read`, `write`, `edit`, `apply_patch` operate directly against the remote OpenShell workspace
- OpenClaw does **not** sync remote changes back to the local workspace

Best for:
- The sandbox should live primarily on the remote side
- Lower per-turn sync overhead
- You don't want host-local edits to silently overwrite remote sandbox state

**Important**: If you edit files on the host after the initial seed, the remote sandbox does **not** see those changes. Use `openclaw sandbox recreate` to re-seed.

### Choosing a Mode

| | `mirror` | `remote` |
|--|---------|---------|
| **Canonical workspace** | Local host | Remote OpenShell |
| **Sync direction** | Bidirectional (each exec) | One-time seed |
| **Per-turn overhead** | Higher (upload + download) | Lower (direct remote ops) |
| **Local edits visible?** | Yes, on next exec | No, until recreate |
| **Best for** | Development workflows | Long-running agents, CI |

---

## Full Configuration Reference

All OpenShell config lives under `plugins.entries.openshell.config`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `mode` | `"mirror"` or `"remote"` | `"mirror"` | Workspace sync mode |
| `command` | string | `"openshell"` | Path or name of the openshell CLI |
| `from` | string | `"openclaw"` | Sandbox source for first-time create |
| `gateway` | string | — | OpenShell gateway name (`--gateway`) |
| `gatewayEndpoint` | string | — | OpenShell gateway endpoint URL (`--gateway-endpoint`) |
| `policy` | string | — | OpenShell policy ID for sandbox creation |
| `providers` | string[] | `[]` | Provider names to attach when sandbox is created |
| `gpu` | boolean | `false` | Request GPU resources |
| `autoProviders` | boolean | `true` | Pass `--auto-providers` during sandbox create |
| `remoteWorkspaceDir` | string | `"/sandbox"` | Primary writable workspace inside the sandbox |
| `remoteAgentWorkspaceDir` | string | `"/agent"` | Agent workspace mount path (read-only access) |
| `timeoutSeconds` | number | `120` | Timeout for `openshell` CLI operations |

---

## Examples

### Minimal Remote Setup

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "openshell",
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
          mode: "remote",
        },
      },
    },
  },
}
```

### Mirror Mode with GPU

Use `mirror` when you need GPU compute but still edit locally:

```json5
{
  agents: {
    list: [
      {
        id: "ml-agent",
        sandbox: {
          mode: "all",
          backend: "openshell",
          workspaceAccess: "rw",
          scope: "session",
        },
      },
    ],
  },
  plugins: {
    entries: {
      openshell: {
        enabled: true,
        config: {
          mode: "mirror",
          gateway: "gpu-cluster",
        },
      },
    },
  },
}
```

### Per-Agent OpenShell

Run OpenShell for only one agent while others use Docker:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "docker",   // default for most agents
      },
    },
    list: [
      {
        id: "cloud-worker",
        sandbox: {
          mode: "all",
          backend: "openshell",  // override for this agent only
          workspaceAccess: "rw",
        },
      },
    ],
  },
  plugins: {
    entries: {
      openshell: {
        enabled: true,
        config: {
          mode: "remote",
        },
      },
    },
  },
}
```

---

## Lifecycle Management

```bash
# List active sandboxes
openclaw sandbox list

# Explain current sandbox state
openclaw sandbox explain

# Recreate sandbox (re-seeds from local workspace in remote mode)
openclaw sandbox recreate

# Delete sandbox manually
openclaw sandbox delete <id>
```

### When to Recreate

- After editing local files in `remote` mode that you want visible in the sandbox
- After configuration changes that affect workspace paths
- If the sandbox becomes stale or corrupted

---

## Current Limitations

- **Sandbox browser is not supported** on the OpenShell backend
- In `remote` mode, host-local file edits are not automatically synced — use `sandbox recreate` manually
- `sandbox.docker.binds` does not apply to OpenShell
- Docker-specific runtime knobs under `sandbox.docker.*` apply only to the Docker backend
- Cleanup failures from browser automation in sandbox sessions are ignored (the cron result still succeeds)

---

## How It Works

1. On first agent turn: OpenClaw calls `openshell sandbox create` to provision a remote environment
2. OpenClaw configures SSH access via `openshell sandbox ssh-config`
3. Tool execution (`exec`, `read`, `write`, etc.) routes through the SSH bridge to the remote environment
4. In `mirror` mode: workspace files are synced bidirectionally around each `exec` call
5. In `remote` mode: only the initial seed is synced; subsequent operations are remote-only

---

## Related Topics
- [sandboxing.md](sandboxing.md) — Full sandboxing reference (Docker, SSH, OpenShell modes)
- [../03-optimal-setups/gateway-administration.md](../03-optimal-setups/gateway-administration.md) — Gateway lifecycle management
- [hardening-guide.md](hardening-guide.md) — Security hardening

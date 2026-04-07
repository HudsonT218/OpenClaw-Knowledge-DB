# CLI: `openclaw node`

**Last Updated**: 2026-04-07 (Session 34)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/node.md

---

## Overview

The `openclaw node` command turns any machine into a **headless node host** — a lightweight exec target that connects to the Gateway WebSocket and exposes `system.run` / `system.which` on that machine.

> **Distinction:** `openclaw node` (this page) manages the node host _on the current machine_.
> `openclaw nodes` (plural) manages _remote_ nodes that are already paired with the Gateway.

Related:
- [Nodes Guide](../01-getting-started/nodes-guide.md) — What nodes are, capabilities, routing
- [Exec Approvals](../04-security/exec-tool-and-approvals.md) — Controlling what runs
- [CLI: nodes](cli-nodes.md) — Managing paired devices from the Gateway

---

## Why Use a Node Host?

Use a node host when you want agents to **run commands on other machines** in your network without installing a full macOS companion app there:

- Run commands on remote Linux/Windows boxes (build servers, lab machines, NAS)
- Keep exec **sandboxed** on the gateway but delegate approved runs to other hosts
- Provide a lightweight, headless execution target for automation or CI nodes

Execution is still guarded by **exec approvals** and per-agent allowlists on the node host, so command access remains scoped and explicit.

---

## Browser Proxy (Zero-Config)

Node hosts automatically advertise a **browser proxy** if `browser.enabled` is not disabled on the node. This lets the agent use browser automation on that node without extra configuration.

By default, the proxy exposes the node's normal browser profile surface. Set `nodeHost.browserProxy.allowProfiles` to make the proxy restrictive — non-allowlisted profile targeting is rejected, and persistent profile create/delete routes are blocked.

Disable the proxy if not needed:

```json5
{
  nodeHost: {
    browserProxy: {
      enabled: false,
    },
  },
}
```

---

## Run (Foreground)

```bash
openclaw node run --host <gateway-host> --port 18789
```

Options:

| Flag | Description |
|------|-------------|
| `--host <host>` | Gateway WebSocket host (default: `127.0.0.1`) |
| `--port <port>` | Gateway WebSocket port (default: `18789`) |
| `--tls` | Use TLS for the gateway connection |
| `--tls-fingerprint <sha256>` | Expected TLS certificate fingerprint (sha256) |
| `--node-id <id>` | Override node id (clears pairing token) |
| `--display-name <name>` | Override the node display name |

Use foreground mode for debugging or one-shot execution targets.

---

## Gateway Auth for Node Host

`openclaw node run` and `openclaw node install` resolve gateway auth from config/env — there are **no `--token` or `--password` flags** on node commands.

Resolution order:

1. `OPENCLAW_GATEWAY_TOKEN` / `OPENCLAW_GATEWAY_PASSWORD` environment variables (checked first)
2. Local config fallback: `gateway.auth.token` / `gateway.auth.password`

**Important behaviors:**
- In local mode, node host intentionally does **not** inherit `gateway.remote.token` / `gateway.remote.password`
- If `gateway.auth.token` / `gateway.auth.password` is configured via SecretRef and **unresolved**, node auth resolution **fails closed** (no remote fallback masking)
- In `gateway.mode=remote`, remote client fields (`gateway.remote.token` / `gateway.remote.password`) are also eligible per remote precedence rules
- Only `OPENCLAW_GATEWAY_*` env vars are honored — not other `OPENCLAW_*` env vars

---

## Service (Background)

Install as a user service to run the node host persistently:

```bash
openclaw node install --host <gateway-host> --port 18789
```

Additional install options:

| Flag | Description |
|------|-------------|
| `--runtime <runtime>` | Service runtime: `node` (default) or `bun` |
| `--force` | Reinstall/overwrite if already installed |

Manage the service:

```bash
openclaw node status
openclaw node stop
openclaw node restart
openclaw node uninstall
```

All service commands accept `--json` for machine-readable output.

---

## Pairing

The **first connection** creates a pending device pairing request (role: `node`) on the Gateway. Approve it via:

```bash
openclaw devices list
openclaw devices approve <requestId>
```

> **Note:** Use `openclaw devices` (not `openclaw nodes`) to approve node host pairing requests. The `openclaw nodes` command manages existing paired nodes.

If the node retries pairing with **changed auth details** (role/scopes/public key), the previous pending request is superseded and a new `requestId` is created. Run `openclaw devices list` again before approval.

The node host stores its state in `~/.openclaw/node.json`:
- Node id
- Gateway auth token
- Display name
- Gateway connection info

---

## Exec Approvals

`system.run` on node hosts is gated by local exec approvals:

- Config file: `~/.openclaw/exec-approvals.json`
- Manage remotely: `openclaw approvals --node <id|name|ip>`

### Canonical Approval Flow

For async node exec, OpenClaw prepares a **canonical `systemRunPlan`** before prompting the user. When the later `system.run` forward executes the approved plan:

- The stored plan is reused exactly as approved
- Edits to `command`, `cwd`, or `session` fields made **after** the approval request was created are **rejected** (not silently applied)

This prevents command injection between approval time and execution time.

---

## Remote Network Setup

If the Gateway binds to loopback (default in local mode), remote node hosts cannot connect directly. Use an SSH tunnel:

```bash
# On the node machine: forward remote port 18789 to gateway port 18789
ssh -N -R 18790:127.0.0.1:18789 user@gateway-host

# Run the node, connecting through the tunnel
openclaw node run --host 127.0.0.1 --port 18790 --display-name "Build Node"
```

Or configure the Gateway to bind to the network interface (`gateway.bind: "lan"` or `"tailscale"`).

---

## Related

- [Nodes Guide](../01-getting-started/nodes-guide.md) — Full node architecture, capabilities, approval model
- [CLI: nodes](cli-nodes.md) — Manage already-paired nodes from the Gateway
- [Exec Approvals](../04-security/exec-tool-and-approvals.md) — Security model for remote exec
- [Tailscale](gateway-discovery.md) — Secure network access for remote nodes

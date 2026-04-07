# Gateway-Owned Node Pairing

**Last Updated**: 2026-04-07 (Session 17 — pairing flow, API surface, command gating, auto-approval)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/pairing.md (2026-04-07)

---

## Overview

In Gateway-owned pairing, the **gateway** is the source of truth for which nodes are allowed to join. UIs (macOS app, future clients) are just frontends that approve or reject pending requests.

**Important distinction:** WS nodes use **device pairing** (role `node`) during `connect`. `node.pair.*` is a separate pairing store and does **not** gate the WS handshake. Only clients that explicitly call `node.pair.*` use this flow.

---

## Key Concepts

| Term | Description |
|------|-------------|
| **Pending request** | A node asked to join; requires approval |
| **Paired node** | Approved node with an issued auth token |
| **Transport** | Gateway WS endpoint forwards requests but does not decide membership |

---

## How Pairing Works

1. A node connects to the Gateway WS and requests pairing
2. The gateway stores a **pending request** and emits `node.pair.requested`
3. You approve or reject the request (CLI or UI)
4. On approval, the gateway issues a **new token** (tokens are rotated on re-pair)
5. The node reconnects using the token and is now "paired"

Pending requests expire automatically after **5 minutes**.

---

## CLI Workflow

```bash
openclaw nodes pending                              # list pending requests
openclaw nodes approve <requestId>                  # approve a pending request
openclaw nodes reject <requestId>                   # reject a pending request
openclaw nodes status                               # show paired/connected nodes + capabilities
openclaw nodes rename --node <id|name|ip> --name "Living Room iPad"  # rename a paired node
```

---

## Approval Scope Requirements

`node.pair.approve` has extra approval-time scope checks on top of the base method scope:

| Request type | Required scopes |
|-------------|----------------|
| Commandless request | `operator.pairing` |
| Non-exec command request | `operator.pairing` + `operator.write` |
| Request with `system.run` / `system.run.prepare` / `system.which` | `operator.pairing` + `operator.admin` |

---

## API Surface (Gateway Protocol)

### Events

| Event | Description |
|-------|-------------|
| `node.pair.requested` | New pending request created |
| `node.pair.resolved` | Request approved/rejected/expired |

### Methods

| Method | Scope | Description |
|--------|-------|-------------|
| `node.pair.request` | — | Create or reuse pending request (idempotent per node) |
| `node.pair.list` | `operator.pairing` | List pending + paired nodes |
| `node.pair.approve` | `operator.pairing` (+write/admin for commands) | Approve pending request |
| `node.pair.reject` | `operator.pairing` | Reject pending request |
| `node.pair.verify` | `operator.pairing` | Verify `{ nodeId, token }` |

Notes:
- `node.pair.request` is idempotent per node — repeated calls return the same pending request
- Repeated requests also refresh stored node metadata and latest declared command snapshot
- Approval **always** generates a fresh token; no token is ever returned from `node.pair.request`
- Requests may include `silent: true` as a hint for auto-approval flows

---

## Node Command Gating (2026.3.31+)

**Breaking change:** Starting with `2026.3.31`, node commands are disabled until node pairing is approved. Device pairing alone is no longer enough to expose declared node commands.

When a node connects for the first time, pairing is requested automatically. Until the pairing request is approved:
- All pending node commands from that node are **filtered** and will not execute
- Commands queued before pairing approval are **dropped, not deferred**
- Once approved, the node's declared commands become available (subject to command policy)

This means nodes previously relying on device pairing alone must now complete node pairing.

---

## Node Event Trust Boundaries (2026.3.31+)

**Breaking change:** Node-originated runs now stay on a reduced trusted surface.

Node-originated summaries and related session events are restricted to the intended trusted surface. Notification-driven or node-triggered flows that previously relied on broader host or session tool access may need adjustment.

---

## Auto-Approval (macOS App)

The macOS app can optionally attempt a **silent approval** when:
- The request is marked `silent`, and
- The app can verify an SSH connection to the gateway host using the same user

If silent approval fails, it falls back to the normal "Approve/Reject" prompt.

---

## Storage

Pairing state is stored under the gateway state directory:

```
~/.openclaw/nodes/paired.json    # approved paired nodes
~/.openclaw/nodes/pending.json   # pending pairing requests
```

If you override `OPENCLAW_STATE_DIR`, the `nodes/` folder moves with it.

**Security:** Tokens are secrets — treat `paired.json` as sensitive. Rotating a token requires re-approval (or deleting the node entry).

---

## Per-Node Command Policy

- Node pairing is a trust/identity flow plus token issuance
- It does **not** pin the live node command surface per node
- Live node commands come from what the node declares on connect (after gateway's global node command policy `gateway.nodes.allowCommands`/`denyCommands` is applied)
- Per-node `system.run` allow/ask policy lives on the node in `exec.approvals.node.*`, not in the pairing record

---

## Transport Behavior

- The transport is **stateless**; it does not store membership
- If the gateway is offline or pairing is disabled, nodes cannot pair
- If the gateway is in remote mode, pairing still happens against the remote gateway's store

---

## Related Topics

- [Gateway Protocol](gateway-protocol.md) — WebSocket protocol details
- [Security Hardening](../04-security/security-hardening.md) — exec approvals and sandboxing
- [Exec Tool and Approvals](../04-security/exec-tool-and-approvals.md) — command approval workflows
- [Nodes Overview](../01-getting-started/nodes-overview.md) — node capabilities and setup

# Gateway WebSocket Protocol

**Last Updated**: 2026-04-07 (Session 17 — WS transport, handshake, roles, RPC families, auth)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/protocol.md (2026-04-07)

---

## Overview

The Gateway WebSocket (WS) protocol is the **single control plane + node transport** for OpenClaw. All clients (CLI, web UI, macOS app, iOS/Android nodes, headless nodes) connect over WebSocket and declare their **role** + **scope** at handshake time.

---

## Transport

- WebSocket, text frames with JSON payloads
- First frame **must** be a `connect` request
- Protocol version: `3` (current)

---

## Handshake

### 1. Gateway sends challenge

```json
{
  "type": "event",
  "event": "connect.challenge",
  "payload": { "nonce": "…", "ts": 1737264000000 }
}
```

### 2. Client sends connect

```json
{
  "type": "req",
  "id": "…",
  "method": "connect",
  "params": {
    "minProtocol": 3,
    "maxProtocol": 3,
    "client": {
      "id": "cli",
      "version": "1.2.3",
      "platform": "macos",
      "mode": "operator"
    },
    "role": "operator",
    "scopes": ["operator.read", "operator.write"],
    "caps": [],
    "commands": [],
    "permissions": {},
    "auth": { "token": "…" },
    "locale": "en-US",
    "userAgent": "openclaw-cli/1.2.3",
    "device": {
      "id": "device_fingerprint",
      "publicKey": "…",
      "signature": "…",
      "signedAt": 1737264000000,
      "nonce": "…"
    }
  }
}
```

### 3. Gateway responds with hello-ok

```json
{
  "type": "res",
  "id": "…",
  "ok": true,
  "payload": {
    "type": "hello-ok",
    "protocol": 3,
    "policy": { "tickIntervalMs": 15000 },
    "auth": {
      "deviceToken": "…",
      "role": "operator",
      "scopes": ["operator.read", "operator.write"]
    }
  }
}
```

---

## Frame Format

| Frame Type | Structure |
|-----------|-----------|
| **Request** | `{type:"req", id, method, params}` |
| **Response** | `{type:"res", id, ok, payload|error}` |
| **Event** | `{type:"event", event, payload, seq?, stateVersion?}` |

Side-effecting methods require **idempotency keys**.

---

## Roles and Scopes

### Roles

| Role | Description |
|------|-------------|
| `operator` | Control plane client (CLI/UI/automation) |
| `node` | Capability host (camera/screen/canvas/system.run) |

### Operator Scopes

| Scope | Description |
|-------|-------------|
| `operator.read` | Read-only access |
| `operator.write` | Write access |
| `operator.admin` | Admin access (required for config.*, exec.approvals.*, wizard.*, update.*) |
| `operator.approvals` | Exec approval resolution |
| `operator.pairing` | Node pairing management |
| `operator.talk.secrets` | talk.config with `includeSecrets: true` |

### Node Capabilities (caps/commands/permissions)

Nodes declare at connect time:
- `caps`: high-level capability categories (e.g. `camera`, `canvas`, `screen`, `location`, `voice`)
- `commands`: command allowlist for invoke (e.g. `camera.snap`, `canvas.navigate`)
- `permissions`: granular toggles (e.g. `screen.record: false`, `camera.capture: true`)

The gateway treats these as **claims** and enforces server-side allowlists.

---

## Auth Flow

1. Connect with shared-secret token or device token
2. Gateway issues a **device token** scoped to connection role + scopes in `hello-ok.auth.deviceToken`
3. **Persist the device token** for future connects
4. On reconnect, send the stored device token (reuses cached approved scopes)

**Auth precedence (normal connect):**
1. Explicit shared token/password
2. Explicit `deviceToken`
3. Stored per-device token
4. Bootstrap token

**Auth modes:**
- `shared-secret` — `connect.params.auth.token` or `connect.params.auth.password`
- `trusted-proxy` — auth satisfied from request headers (non-loopback with Tailscale Serve etc.)
- `none` — private-ingress only; do not expose on public/untrusted ingress

---

## Device Auth Migration Errors

| Message | Code | Reason | Meaning |
|---------|------|--------|---------|
| `device nonce required` | `DEVICE_AUTH_NONCE_REQUIRED` | `device-nonce-missing` | Client omitted `device.nonce` |
| `device nonce mismatch` | `DEVICE_AUTH_NONCE_MISMATCH` | `device-nonce-mismatch` | Client signed with stale/wrong nonce |
| `device signature invalid` | `DEVICE_AUTH_SIGNATURE_INVALID` | `device-signature` | Signature payload doesn't match v2 payload |
| `device signature expired` | `DEVICE_AUTH_SIGNATURE_EXPIRED` | `device-signature-stale` | Signed timestamp outside allowed skew |
| `device identity mismatch` | `DEVICE_AUTH_DEVICE_ID_MISMATCH` | `device-id-mismatch` | `device.id` doesn't match public key fingerprint |
| `device public key invalid` | `DEVICE_AUTH_PUBLIC_KEY_INVALID` | `device-public-key` | Public key format/canonicalization failed |

Migration target: always wait for `connect.challenge` and sign v3 payload (binds `platform` + `deviceFamily`).

---

## RPC Method Families

### System and Identity

| Method | Description |
|--------|-------------|
| `health` | Cached or freshly probed gateway health snapshot |
| `status` | Gateway summary (sensitive fields for admin-scoped clients) |
| `gateway.identity.get` | Gateway device identity (relay and pairing flows) |
| `system-presence` | Current presence snapshot for connected devices |
| `system-event` | Append system event and update/broadcast presence |
| `last-heartbeat` | Latest persisted heartbeat event |

### Models and Usage

| Method | Description |
|--------|-------------|
| `models.list` | Runtime-allowed model catalog |
| `usage.status` | Provider usage windows/remaining quota |
| `usage.cost` | Aggregated cost summaries for date range |
| `sessions.usage` | Per-session usage summaries |
| `sessions.usage.timeseries` | Timeseries usage for one session |

### Session Control

| Method | Description |
|--------|-------------|
| `sessions.list` | Current session index |
| `sessions.send` | Send message into existing session |
| `sessions.steer` | Interrupt-and-steer variant for active session |
| `sessions.abort` | Abort active work for a session |
| `sessions.reset` | Reset a session |
| `sessions.compact` | Compact a session |
| `chat.send` / `chat.abort` / `chat.history` | Chat execution (UI normalized — strips inline directives, leaked control tokens) |

### Config and Update

| Method | Scope | Description |
|--------|-------|-------------|
| `config.get` | `operator.read` | Current config snapshot + hash |
| `config.patch` | `operator.admin` | Partial update (merge patch semantics) |
| `config.apply` | `operator.admin` | Full config replacement |
| `config.schema` | `operator.read` | Live config schema |
| `update.run` | `operator.admin` | Self-update + restart |

### Messaging and Logs

| Method | Description |
|--------|-------------|
| `send` | Direct outbound delivery (channel/account/thread-targeted) |
| `logs.tail` | Gateway file-log tail with cursor/limit/max-byte controls |

### Talk and TTS

| Method | Description |
|--------|-------------|
| `talk.speak` | Synthesizes speech through active Talk provider |
| `tts.convert` | One-shot text-to-speech conversion |
| `tts.status` | TTS enabled state, active/fallback providers |

### Automation

| Method | Description |
|--------|-------------|
| `wake` | Schedule immediate or next-heartbeat wake text injection |
| `cron.list` / `cron.add` / `cron.remove` / `cron.run` | Cron job management |
| `cron.status` / `cron.runs` | Cron run status and history |

### Node Pairing and Invoke

| Method | Scope | Description |
|--------|-------|-------------|
| `node.pair.request` | — | Create/reuse pending pair request |
| `node.pair.list` | `operator.pairing` | List pending + paired nodes |
| `node.pair.approve` | `operator.pairing` + `operator.write` | Approve pending request |
| `node.pair.reject` | `operator.pairing` | Reject pending request |
| `node.invoke` | `operator.write` | Forward command to connected node |
| `node.list` / `node.describe` | `operator.read` | Known/connected node state |

### Approval Families

| Method | Description |
|--------|-------------|
| `exec.approval.request` | Request one-shot exec approval |
| `exec.approval.resolve` | Resolve exec approval (requires `operator.approvals`) |
| `exec.approval.waitDecision` | Wait on pending exec approval |
| `exec.approvals.get` / `exec.approvals.set` | Manage gateway exec approval policy |
| `plugin.approval.request` / `.resolve` | Plugin-defined approval flows |

### Skills and Tools

| Method | Scope | Description |
|--------|-------|-------------|
| `tools.catalog` | `operator.read` | Runtime tool catalog for an agent (grouped, with provenance) |
| `tools.effective` | `operator.read` | Session-scoped effective tool inventory |
| `skills.status` | `operator.read` | Visible skill inventory (eligibility, requirements, config checks) |
| `skills.install` | `operator.admin` | Install skill from ClawHub or gateway installer |
| `skills.update` | `operator.admin` | Update ClawHub skill or patch config values |
| `skills.search` / `skills.detail` | `operator.read` | ClawHub discovery metadata |

---

## Common Event Families

| Event | Description |
|-------|-------------|
| `chat` | UI chat updates |
| `session.message` / `session.tool` | Transcript/event-stream updates for subscribed session |
| `sessions.changed` | Session index or metadata changed |
| `presence` | System presence snapshot updates |
| `tick` | Periodic keepalive |
| `health` | Gateway health snapshot update |
| `heartbeat` | Heartbeat event stream update |
| `cron` | Cron run/job change event |
| `shutdown` | Gateway shutdown notification |
| `node.pair.requested` / `node.pair.resolved` | Node pairing lifecycle |
| `exec.approval.requested` / `exec.approval.resolved` | Exec approval lifecycle |
| `plugin.approval.requested` / `plugin.approval.resolved` | Plugin approval lifecycle |
| `voicewake.changed` | Wake-word trigger config changed |

---

## Node Command Gating (2026.3.31+)

**Breaking change:** Node commands are disabled until node pairing is approved. Device pairing alone is no longer enough.

When a node connects for the first time, pairing is requested automatically. Commands queued before pairing approval are **dropped, not deferred**.

---

## TLS and Pinning

- TLS is supported for WS connections
- Clients may optionally pin the gateway cert fingerprint:
  - Config: `gateway.tls`
  - CLI: `gateway.remote.tlsFingerprint` or `--tls-fingerprint`

---

## Related Topics

- [Gateway Authentication](gateway-authentication.md) — model provider and gateway auth
- [Gateway Pairing](gateway-pairing.md) — node pairing flow
- [Trusted Proxy Auth](trusted-proxy-auth.md) — non-loopback deployment auth
- [Network Model](network-model.md) — gateway topology

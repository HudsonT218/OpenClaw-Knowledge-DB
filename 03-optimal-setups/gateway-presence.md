# Gateway Presence System

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/presence.md

---

## Overview

The OpenClaw **presence system** provides a lightweight, best-effort view of the Gateway and connected clients. It primarily supports the macOS app's **Instances tab** and any tooling that needs to enumerate active connections.

> **Best-effort:** Presence is not guaranteed to be accurate. Clients may appear present for up to 5 minutes after disconnecting due to TTL-based cleanup.

---

## Presence Data Fields

Each presence entry contains:

| Field | Description |
|-------|-------------|
| `instanceId` | Stable client identity (survives restarts if set; recommended) |
| `host` | Human-friendly hostname |
| `ip` | Best-effort IP address |
| `version` | Client version string |
| `deviceFamily` | Hardware family identifier |
| `modelIdentifier` | Specific hardware model |
| `mode` | Connection type: `ui`, `webchat`, `cli`, `backend`, `probe`, `test`, `node` |
| `lastInputSeconds` | Seconds since last user input |
| `reason` | Source of update: `self`, `connect`, `node-connected`, `periodic` |
| `ts` | Last update timestamp in milliseconds (epoch) |

---

## Data Sources (Producers)

Presence entries are created from four sources:

1. **Gateway self entry** — Seeded automatically at startup with gateway metadata
2. **WebSocket connections** — Created on successful client handshake (CLI connections excluded to prevent spam)
3. **System-event beacons** — Clients send periodic updates with richer device data
4. **Node connections** — Nodes connecting with `role: node` generate their own presence entries

---

## Deduplication

Entries are stored in an in-memory map keyed by presence key. Using a stable `instanceId` (from `connect.client.instanceId`) that survives restarts is the optimal way to prevent duplicate entries.

---

## Lifecycle Management

| Property | Value |
|----------|-------|
| **TTL** | 5 minutes — entries older than this are pruned |
| **Max capacity** | 200 entries (oldest dropped first when exceeded) |
| **Storage** | In-memory only — not persisted to disk |

---

## Querying Presence

Access raw presence data via the gateway protocol:

```json
{
  "type": "req",
  "id": "1",
  "method": "system-presence",
  "params": {}
}
```

CLI equivalent (if available):
```bash
openclaw status --all
```

---

## Modes Explained

| Mode | Description |
|------|-------------|
| `ui` | Browser-based Control UI |
| `webchat` | WebChat interface |
| `cli` | CLI tool (excluded from presence to prevent spam) |
| `backend` | Backend service connection |
| `probe` | Health probe |
| `test` | Test runner |
| `node` | Companion app or headless node |

---

## Related

- [Gateway Health Checks](gateway-health-checks.md)
- [Nodes Guide](../01-getting-started/nodes-guide.md)
- [Network Model](network-model.md)
- [Gateway Protocol](gateway-protocol.md)

# Gateway Discovery and Transports

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/discovery.md

## Overview

OpenClaw addresses two network challenges: enabling a macOS menu bar app to control remote gateways, and allowing iOS/Android nodes to discover and securely pair with gateways. All network discovery and advertising is centralized in the **Node Gateway**; clients are consumers only.

---

## Core Components

| Component | Role |
|---------|------|
| **Gateway** | Persistent process managing sessions, pairing, and node registry. Most deployments run one per host. |
| **Gateway WS (control plane)** | Defaults to `127.0.0.1:18789` |
| **Direct WS transport** | LAN/tailnet-facing endpoint without SSH |
| **SSH transport** | Fallback using port forwarding |

---

## Discovery Methods

### Bonjour / DNS-SD (LAN)

The gateway advertises via `_openclaw-gw._tcp` service type with non-secret TXT records:

| TXT Key | Contents |
|---------|---------|
| Display name | Human-readable gateway name |
| Ports | Gateway WebSocket port |
| TLS fingerprint (optional) | For pinned TLS verification |

> **Important**: Treat TXT values as **UX hints only** — verify TLS pins independently. The gateway enforces authentication, ACLs, and rate limits regardless of discovery method.

For LAN auto-discovery configuration and debugging, see [bonjour-discovery.md](bonjour-discovery.md).

### Tailnet (Distributed)

For distributed setups, **MagicDNS names** provide preferred routing over raw IPs:
- Mobile nodes require secure endpoints (`wss://`) on tailnet/public routes
- Stable DNS names survive IP changes

### Manual / SSH

Universal fallback when direct routes are unavailable. Always works.

---

## Transport Selection Priority

Recommended client priority order:

1. **Paired direct endpoint** — cached from previous successful pairing
2. **Discovered local gateway** — via Bonjour/DNS-SD on LAN
3. **Tailnet DNS/IP** — via MagicDNS or explicit Tailscale IP
4. **SSH fallback** — port forwarding via SSH

---

## Security Model

| Property | Detail |
|---------|--------|
| Authentication | Always enforced by gateway (API token, password, or Tailscale identity) |
| Pairing | Decisions originate from the gateway; iOS/Android require fingerprint confirmation for first-time secure connections |
| ACLs | Rate limits and access control enforced at gateway level |
| TLS | Required for non-loopback connections; optional for loopback |

---

## WebSocket Endpoints

| Endpoint | Default | Use |
|---------|---------|-----|
| Control plane WS | `127.0.0.1:18789` | App-to-gateway communication |
| Direct WS transport | LAN/tailnet address | Cross-device node connections |
| SSH tunnel | Any port | Port-forwarded access |

---

## Related

- [bonjour-discovery.md](bonjour-discovery.md) — LAN auto-discovery details
- [tailscale-integration.md](tailscale-integration.md) — Tailscale Serve/Funnel setup
- [remote-access.md](remote-access.md) — Remote access via SSH
- [macos-remote-control.md](../01-getting-started/macos-remote-control.md) — macOS remote control configuration
- [gateway-pairing.md](gateway-pairing.md) — Node pairing flow

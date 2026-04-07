# Network Model

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/network-model.md

---

## Overview

OpenClaw's network model centers on the Gateway (`openclaw gateway`), a single long-running process that owns channel connections and the WebSocket control plane.

---

## Core Rules

1. **One Gateway per host is recommended.** It is the only process allowed to own the WhatsApp Web session. For rescue bots or strict isolation, run multiple gateways with isolated profiles and ports. See [Multiple Gateways](multiple-gateways.md).

2. **Loopback first.** The Gateway WS defaults to `ws://127.0.0.1:18789`. The wizard creates shared-secret auth by default and usually generates a token, even for loopback.
   - For non-loopback access, use a valid gateway auth path: shared-secret token/password auth, or a correctly configured non-loopback `trusted-proxy` deployment
   - Tailnet/mobile setups usually work best through Tailscale Serve or another `wss://` endpoint instead of raw tailnet `ws://`

3. **Nodes connect to the Gateway WS** over LAN, tailnet, or SSH as needed. The legacy TCP bridge has been removed (see [Bridge Protocol Legacy](../04-security/bridge-protocol-legacy.md)).

4. **Canvas host is served by the Gateway HTTP server** on the **same port** as the Gateway (default `18789`):
   - `/__openclaw__/canvas/`
   - `/__openclaw__/a2ui/`
   - When `gateway.auth` is configured and the Gateway binds beyond loopback, these routes are protected by Gateway auth
   - Node clients use node-scoped capability URLs tied to their active WS session

5. **Remote use** is typically SSH tunnel or tailnet VPN. See [Remote Access](remote-access.md) and [Tailscale Integration](tailscale-integration.md).

---

## Bind Options

| Bind Value | Behavior |
|-----------|---------|
| `loopback` | Binds to `127.0.0.1` only (default, safest) |
| `tailnet` | Binds to the Tailscale network interface |
| `0.0.0.0` | Binds to all interfaces (requires strong auth) |

```json5
{
  gateway: {
    bind: "loopback",  // or "tailnet" or "0.0.0.0"
    port: 18789,
  },
}
```

---

## Related Documents

- [Remote Access](remote-access.md)
- [Tailscale Integration](tailscale-integration.md)
- [Multiple Gateways](multiple-gateways.md)
- [Bonjour Discovery](bonjour-discovery.md)
- [Gateway Lock](../04-security/gateway-lock.md)
- [Gateway Health Checks](gateway-health-checks.md)

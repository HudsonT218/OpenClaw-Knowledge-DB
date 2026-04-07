# Bridge Protocol (Legacy — Removed)

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/bridge-protocol.md

---

## Status: REMOVED

> **The TCP bridge has been removed.** Current OpenClaw builds do not ship the bridge listener and `bridge.*` config keys are no longer in the schema. This page is kept for historical reference only.
>
> **Use the [Gateway Protocol](https://docs.openclaw.ai/gateway/protocol) for all node/operator clients.**

---

## Why It Existed

The bridge was a small-surface TCP transport that:
- Exposed a restricted allowlist instead of the full gateway API surface
- Owned node admission and pairing tied to per-node tokens
- Supported Bonjour discovery on LAN
- Kept the full WS control plane local unless tunneled via SSH

---

## Historical Details

**Transport:**
- TCP, one JSON object per line (JSONL)
- Optional TLS (when `bridge.tls.enabled` was true)
- Historical default listener port was `18790`

**Handshake flow:**
1. Client sends `hello` with node metadata + token (if already paired)
2. If not paired, gateway replied `error` (`NOT_PAIRED`/`UNAUTHORIZED`)
3. Client sent `pair-request`
4. Gateway waited for approval, then sent `pair-ok` and `hello-ok`

**Frame types (historical):**
- Client → Gateway: `req`/`res` (scoped RPC), `event` (node signals)
- Gateway → Client: `invoke`/`invoke-res` (node commands), `event` (chat updates), `ping`/`pong`

**Exec lifecycle events (historical):**
- `exec.finished` — surface system.run activity to the session
- `exec.denied` — surface denial reason to the session
- Legacy nodes may still emit `exec.started`

---

## Migration Note

All functionality previously handled by the TCP bridge now goes through the WebSocket [Gateway Protocol](https://docs.openclaw.ai/gateway/protocol).

For remote access:
- See [Remote Access](../03-optimal-setups/remote-access.md) for SSH tunnel and Tailscale approaches
- See [Bonjour Discovery](../03-optimal-setups/bonjour-discovery.md) for LAN auto-discovery
- See [Multiple Gateways](../03-optimal-setups/multiple-gateways.md) for isolated profiles

---

## Config Keys Removed

`bridge.*` keys are no longer valid in `openclaw.json`. If you see validation errors mentioning bridge config, remove those keys. Use `openclaw doctor --fix` to detect and clean up stale config.

---

## Related Documents

- [Remote Access](../03-optimal-setups/remote-access.md)
- [Bonjour Discovery](../03-optimal-setups/bonjour-discovery.md)
- [Gateway Administration](../03-optimal-setups/gateway-administration.md)

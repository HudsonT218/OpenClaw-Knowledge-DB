# Gateway Lock

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/gateway-lock.md

---

## Overview

The gateway lock ensures only one gateway instance runs per base port on the same host. It survives crashes and SIGKILL without leaving stale lock files, and fails fast with a clear error when the control port is already occupied.

---

## Mechanism

- The gateway binds the WebSocket listener (default `ws://127.0.0.1:18789`) immediately on startup using an **exclusive TCP listener**
- If the bind fails with `EADDRINUSE`, startup throws `GatewayLockError`
- The OS releases the listener automatically on any process exit, including crashes and SIGKILL — **no separate lock file or cleanup step is needed**
- On shutdown, the gateway closes the WebSocket server and underlying HTTP server to free the port promptly

---

## Error Surface

| Error | Cause |
|-------|-------|
| `GatewayLockError("another gateway instance is already listening on ws://127.0.0.1:<port>")` | Another gateway (or any process) already holds the port |
| `GatewayLockError("failed to bind gateway socket on ws://127.0.0.1:<port>: …")` | Other bind failure (permissions, network, etc.) |

---

## Operational Notes

- If the port is occupied by another process: free the port or choose another with `openclaw gateway --port <port>`
- The macOS app still maintains its own lightweight PID guard before spawning the gateway; the runtime lock is enforced by the WebSocket bind
- For multiple gateway instances on the same host, each must use an isolated profile and unique port — see [Multiple Gateways](../03-optimal-setups/multiple-gateways.md)

---

## Why No Lock File?

Using the TCP bind as the lock mechanism means:
- No stale lock files after crashes or SIGKILL
- Immediate feedback on startup (no PID polling)
- OS-managed cleanup — works across process restart, upgrade, and container restarts

---

## Related Documents

- [Multiple Gateways](../03-optimal-setups/multiple-gateways.md)
- [Gateway Administration](../03-optimal-setups/gateway-administration.md)
- [Gateway Health Checks](../03-optimal-setups/gateway-health-checks.md)

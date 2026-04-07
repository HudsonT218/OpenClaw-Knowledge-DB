# macOS IPC Architecture (XPC)

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/xpc.md

## Overview

OpenClaw's macOS app uses a **Unix domain socket** to connect the node host service to the app for execution approvals and system commands. This local IPC channel keeps privileged operations within the app process while the Gateway runs as a separate daemon.

---

## Architecture Components

### 1. Gateway + Node Transport

The app runs a local Gateway and connects as a **node**. Agent actions flow through `node.invoke` calls over the standard WebSocket protocol.

### 2. IPC Channel

A headless node service connects via WebSocket to forward `system.run` requests to the macOS app through Unix domain sockets with security tokens. This is used for:
- Exec approvals (prompt the user before running commands)
- System-level privileged operations

### 3. PeekabooBridge

A separate socket handles UI automation for the Peekaboo integration. Uses JSON protocol with multiple host application priority ordering.

---

## Security Measures

| Measure | Details |
|---------|---------|
| **Local-only sockets** | No exposed network sockets |
| **Socket permissions** | `0600` (owner-only read/write) |
| **Peer-UID validation** | Verifies the connecting process is the same user |
| **HMAC authentication** | Prevents unauthorized IPC callers |
| **Token-based TTL** | Time-limited session tokens prevent replay attacks |
| **TeamID allowlist** | Privileged surfaces restricted to TeamID-matching callers |

> "Predictable permissions: always the same signed bundle ID, launched by launchd" — this ensures consistent TCC authorization grants.

---

## Exec Approvals Flow

1. Agent issues a `system.run` request via node tool call
2. Request reaches the Gateway's exec handler
3. Gateway forwards to the macOS app via the Unix socket
4. App checks `~/.openclaw/exec-approvals.json` for an existing policy
5. If no policy or policy requires confirmation: approval dialog shown to user
6. Decision is sent back through the socket and the command executes (or is rejected)

---

## Related

- [exec-tool-and-approvals.md](../04-security/exec-tool-and-approvals.md) — Full exec tool and approvals reference
- [macos-permissions.md](macos-permissions.md) — TCC permission management
- [peekaboo-bridge.md](peekaboo-bridge.md) — Peekaboo UI automation bridge
- [macos-overview.md](macos-overview.md) — macOS platform overview

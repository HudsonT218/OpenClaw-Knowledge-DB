# Peekaboo Bridge (macOS)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/peekaboo.md (2026-04-07)

---

## Overview

OpenClaw.app can act as a **PeekabooBridge** host — a lightweight UI automation broker for the `peekaboo` CLI. When enabled, OpenClaw provides its macOS TCC permissions (screen capture, accessibility) to Peekaboo clients via a local UNIX socket.

Peekaboo.app provides the full interface experience; OpenClaw.app serves as a fallback/lightweight broker.

---

## Enabling the Bridge

In the OpenClaw macOS app:

1. Open **Settings** (or Preferences)
2. Select **Enable Peekaboo Bridge**

This starts a local UNIX socket server. Disabling the option stops the host, and `peekaboo` will seek the next available host.

---

## Host Discovery Priority

When a Peekaboo client starts, it discovers hosts in this order:

1. **Peekaboo.app** — full interface experience
2. **Claude.app** — when available
3. **OpenClaw.app** — lightweight broker

Check active hosts:

```bash
peekaboo bridge status --verbose
```

Override the socket path:

```bash
export PEEKABOO_BRIDGE_SOCKET=/path/to/bridge.sock
```

---

## Security

- **Code signature validation** — The bridge validates caller code signatures; only TeamIDs on the allowlist are accepted.
- **Request timeout** — ~10 seconds per request.
- **Permission errors** — Missing TCC permissions produce explicit error messages (no silent system prompts).

For development/testing with unsigned clients:

```bash
PEEKABOO_ALLOW_UNSIGNED_SOCKET_CLIENTS=1 peekaboo ...
```

> **Warning:** Only use `PEEKABOO_ALLOW_UNSIGNED_SOCKET_CLIENTS=1` in debug/development mode.

---

## Snapshot Management

Snapshots (screen captures) reside in memory with automatic expiration. Clients requiring extended retention should recapture rather than holding references.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Authorization failures | Verify code signing or run with debug env var |
| "No hosts detected" | Launch Peekaboo.app or OpenClaw.app and confirm TCC permissions are granted |
| Socket errors | Check `peekaboo bridge status --verbose` for active host state |

---

## Related

- [macOS Companion](macos-companion.md)
- [Canvas Guide](canvas-guide.md)
- [Exec Tool and Approvals](../04-security/exec-tool-and-approvals.md)

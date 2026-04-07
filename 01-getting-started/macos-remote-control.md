# macOS Remote Control (SSH/WS)

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/remote.md

## Overview

The macOS OpenClaw app can connect to a Gateway running on **another host** via SSH tunnel or direct WebSocket. In this mode, the Mac acts as a remote control and node provider for the remote gateway.

---

## Operating Modes

| Mode | Description |
|------|-------------|
| **Local** | Default — app manages a Gateway on the same Mac |
| **Remote over SSH** | SSH tunnel forwards the gateway port to localhost; client IP appears as loopback |
| **Remote direct** | WebSocket connection without SSH tunneling; actual client IP visible to gateway |

---

## Setup (macOS App)

1. Open **Settings → General**
2. Select transport type: **SSH tunnel** or **Direct WebSocket**
3. Configure SSH target (hostname or Tailscale IP), identity file, and optional gateway URL
4. Optionally set: project root, CLI path, gateway URL override
5. Click **"Test remote"** to verify connectivity

---

## Transport Comparison

| Property | SSH Tunnel | Direct WS |
|---------|-----------|-----------|
| Client IP seen by gateway | `127.0.0.1` (loopback) | Actual client IP |
| Requires SSH access | Yes | No |
| Works off-network | With Tailscale IPs | With public/Tailscale URL |
| Security recommendation | Preferred | Requires gateway auth configured |

---

## Requirements for SSH Mode

The remote host must have:
- Node.js and pnpm installed
- `openclaw` CLI accessible in `PATH` for **non-interactive shells** (e.g., `.bashrc`/`.zshenv`, not `.bash_profile`)
- SSH key authentication configured (password auth works but is less convenient)
- Preferably a **Tailscale IP** for reliable off-network access

> **Common issue**: Exit code 127 means the CLI isn't discoverable in PATH for non-interactive shells. Add the `openclaw` bin dir to `~/.zshenv` (not `~/.zshrc`).

---

## Web Chat in Remote Mode

Web Chat connects through:
- **SSH mode**: Via the SSH tunnel (gateway control port forwarded)
- **Direct mode**: Via the direct gateway WebSocket URL

Use `http://127.0.0.1:18789/` rather than LAN IPs when opening the UI from the same machine, to avoid insecure-origin issues.

---

## Permissions Note

The **remote host** requires the same TCC permissions as a local node if you want node capabilities (camera, screen recording, etc.):
- Automation
- Accessibility
- Screen Recording
- Microphone
- Speech Recognition
- Notifications

---

## Related

- [macos-overview.md](macos-overview.md) — macOS platform overview
- [remote-access.md](../03-optimal-setups/remote-access.md) — Remote access via SSH/tailnet
- [tailscale-integration.md](../03-optimal-setups/tailscale-integration.md) — Tailscale for secure remote access
- [gateway-authentication.md](../03-optimal-setups/gateway-authentication.md) — Gateway auth for direct connections

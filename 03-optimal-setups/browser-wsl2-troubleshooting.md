# Browser Tool: WSL2 / Windows Remote CDP Troubleshooting

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/browser-wsl2-windows-remote-cdp-troubleshooting.md

## Overview

This guide covers the split-host setup where the OpenClaw Gateway runs in WSL2, Chrome runs on Windows, and browser control crosses the WSL2/Windows boundary. Multiple independent problems can appear at once, making the wrong layer look broken first.

---

## Recommended Architecture

```
WSL2: OpenClaw Gateway (127.0.0.1:18789)
Windows: Chrome with --remote-debugging-port=9222
Bridge: WSL2 → Windows CDP endpoint
```

**Use raw remote CDP** (not host-local Chrome MCP) for this setup.

---

## Two Browser Mode Options

| Option | Works For | Features |
|--------|-----------|---------|
| **Raw remote CDP from WSL2 to Windows** | Split-host WSL2+Windows | Full feature set: responsebody, PDF export, batch actions |
| **Host-local Chrome MCP** | Same-machine only | Limited; cannot bridge WSL2/Windows boundary |

---

## Five-Layer Validation Process

Work through these layers in order before assuming the problem is deeper:

### Layer 1: Verify Windows Chrome CDP

```powershell
# Start Chrome with CDP (Windows)
chrome.exe --remote-debugging-port=9222

# Verify CDP is working (Windows)
curl http://127.0.0.1:9222/json/version
curl http://127.0.0.1:9222/json/list
```

### Layer 2: Verify WSL2 Connectivity

```bash
# From WSL2, test the Windows endpoint
# Replace <windows-ip> with the WSL2 host gateway IP (usually 172.x.x.1)
curl http://<windows-ip>:9222/json/version
```

Find the Windows host IP from WSL2: `cat /etc/resolv.conf | grep nameserver`

### Layer 3: Configure OpenClaw Browser Profile

```json
{
  "browser": {
    "profiles": {
      "remote": {
        "cdpUrl": "http://<windows-ip>:9222",
        "attachOnly": true
      }
    }
  }
}
```

> Use the WSL2-reachable address for `cdpUrl`, not `127.0.0.1` (which points to WSL2 itself).

### Layer 4: Verify Control UI Access

```
http://127.0.0.1:18789/
```

> **Critical rule**: When the UI is opened from Windows, use Windows localhost — `http://127.0.0.1:18789/` — **not** a LAN IP. LAN IPs create insecure-origin issues that block features.

Verify:
- Page origin matches `gateway.controlUi.allowedOrigins`
- Authentication is properly configured (token, password, or trusted proxy)

### Layer 5: End-to-End Browser Control Test

Test opening a tab and executing a browser command through the agent interface.

---

## Common Error Messages

| Error | Meaning | Fix |
|-------|---------|-----|
| `control-ui-insecure-auth` | Origin or secure-context issue (not CDP) | Use `127.0.0.1`, not a LAN IP |
| `token_missing` | Auth configuration problem | Check gateway auth config |
| `pairing required` | Device not paired/approved | Run pairing flow |
| `Remote CDP for profile "remote" is not reachable` | WSL2 can't reach Windows endpoint | Check Layer 1 and Layer 2 |
| `Browser attachOnly is enabled and CDP websocket is not reachable` | HTTP works but DevTools WS fails | Check Chrome is running with CDP enabled |
| `gateway timeout after 1500ms` | CDP endpoint slow or unreachable | Verify endpoint from WSL2 (Layer 2) |

---

## Quick Troubleshooting Checklist

1. Does `curl http://127.0.0.1:9222/json/version` work on **Windows**?
2. Does the same curl work from **WSL2** using the Windows host IP?
3. Is OpenClaw's `cdpUrl` using the **WSL2-reachable** Windows IP?
4. Is the Control UI opened via **localhost** (not a LAN IP)?
5. Are you using **raw remote CDP** (not host-local Chrome MCP)?

---

## Related

- [browser-tool.md](browser-tool.md) — Full browser tool reference
- [browser-linux-troubleshooting.md](browser-linux-troubleshooting.md) — Linux Chrome/snap troubleshooting
- [windows-setup.md](../01-getting-started/windows-setup.md) — Windows/WSL2 gateway setup
- [dashboard-guide.md](dashboard-guide.md) — Control UI auth and access

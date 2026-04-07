# Remote Access Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/remote.md

## Overview

OpenClaw supports remote access so you can run the Gateway on a dedicated host (home server, VPS, desktop) and connect to it from other machines, iOS/Android apps, or the macOS menu bar app.

**Core principle:** The Gateway WebSocket binds to **loopback** by default. Remote access works by forwarding that port over SSH or using a tailnet/VPN.

---

## Common Setup Patterns

### 1. Always-On Gateway (VPS or Home Server)

Run the Gateway on a persistent host and reach it via Tailscale or SSH.

- **Best UX:** `gateway.bind: "loopback"` + Tailscale Serve for Control UI
- **Universal fallback:** SSH tunnel from any machine that needs access
- **Hosting options:** exe.dev (easy VM) or Hetzner (production VPS)

Ideal when your laptop sleeps often but you want the agent always-on.

### 2. Home Desktop Runs Gateway, Laptop is Remote Control

The laptop doesn't run the agent — it connects remotely via the macOS app's **Remote over SSH** mode (Settings → General → "OpenClaw runs"). The app opens and manages the tunnel automatically, so WebChat and health checks "just work."

### 3. Laptop Runs Gateway, Remote from Other Machines

Keep the Gateway local but expose it safely:
- SSH tunnel from other machines, or
- Tailscale Serve the Control UI with the Gateway on loopback

---

## Architecture: What Runs Where

One Gateway owns **state + channels**. Nodes are peripherals.

**Example flow (Telegram → node):**
1. Telegram message → **Gateway**
2. Gateway runs the **agent**, decides to call a node tool
3. Gateway calls the **node** over Gateway WebSocket (`node.*` RPC)
4. Node returns result → Gateway replies to Telegram

**Important:** Nodes do not run the Gateway service. Only one gateway should run per host unless you use isolated profiles ([multiple-gateways.md](multiple-gateways.md)).

---

## SSH Tunnel

Create a local tunnel to the remote Gateway WebSocket:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```

With the tunnel up, CLI commands reach the remote gateway via `ws://127.0.0.1:18789`:
```bash
openclaw health
openclaw status --deep
```

Replace `18789` with your `gateway.port` if customized.

---

## CLI Remote Defaults

Persist a remote target so CLI commands use it automatically:

```json5
{
  gateway: {
    mode: "remote",
    remote: {
      url: "ws://127.0.0.1:18789",
      token: "your-token",
    },
  },
}
```

When `gateway.bind: "loopback"`, keep the URL at `ws://127.0.0.1:18789` and open the SSH tunnel first.

---

## Credential Precedence

| Context | Token Resolution Order |
|---------|----------------------|
| Local mode — token | `OPENCLAW_GATEWAY_TOKEN` → `gateway.auth.token` → `gateway.remote.token` (fallback only when local auth token is unset) |
| Local mode — password | `OPENCLAW_GATEWAY_PASSWORD` → `gateway.auth.password` → `gateway.remote.password` |
| Remote mode — token | `gateway.remote.token` → `OPENCLAW_GATEWAY_TOKEN` → `gateway.auth.token` |
| Remote mode — password | `OPENCLAW_GATEWAY_PASSWORD` → `gateway.remote.password` → `gateway.auth.password` |

**Rules:**
- Explicit credentials (`--token`, `--password`) always win
- CLI `--url` overrides never reuse implicit config/env credentials — provide `--token` explicitly
- Env URL overrides (`OPENCLAW_GATEWAY_URL`) may use env credentials only
- Node-host local-mode exception: `gateway.remote.token/password` are ignored
- `gateway.remote.tlsFingerprint` pins the remote TLS cert for `wss://`

---

## Security Rules

- **Keep the Gateway loopback-only** unless you specifically need a non-loopback bind
- Plain `ws://` is loopback-only by default; for trusted private networks set `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1` (break-glass only)
- Non-loopback binds (`lan`/`tailnet`/`custom`) must use gateway auth: token, password, or `trusted-proxy`
- `gateway.remote.token/password` are client credential sources — they don't configure server auth
- Treat browser control like operator access: tailnet-only + deliberate node pairing
- If `gateway.auth.token` via SecretRef is unresolved, fails closed (no remote fallback masking)

---

## macOS: Persistent SSH Tunnel via LaunchAgent

For macOS clients connecting to a remote gateway, use an SSH `LocalForward` config plus a LaunchAgent for auto-restart.

### Step 1: SSH Config

Edit `~/.ssh/config`:
```
Host remote-gateway
    HostName <REMOTE_IP>
    User <REMOTE_USER>
    LocalForward 18789 127.0.0.1:18789
    IdentityFile ~/.ssh/id_rsa
```

### Step 2: Copy SSH Key (One-Time)

```bash
ssh-copy-id -i ~/.ssh/id_rsa <REMOTE_USER>@<REMOTE_IP>
```

### Step 3: Store Gateway Token

```bash
openclaw config set gateway.remote.token "<your-token>"
```

### Step 4: Create LaunchAgent

Save as `~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>ai.openclaw.ssh-tunnel</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/ssh</string>
        <string>-N</string>
        <string>remote-gateway</string>
    </array>
    <key>KeepAlive</key>
    <true/>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

### Step 5: Load LaunchAgent

```bash
launchctl bootstrap gui/$UID ~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist
```

The tunnel auto-starts at login, restarts on crash, and keeps the port forwarded.

### Troubleshooting the Tunnel

```bash
# Check if running
ps aux | grep "ssh -N remote-gateway" | grep -v grep
lsof -i :18789

# Restart
launchctl kickstart -k gui/$UID/ai.openclaw.ssh-tunnel

# Stop
launchctl bootout gui/$UID/ai.openclaw.ssh-tunnel
```

---

## Related Topics
- [tailscale-integration.md](tailscale-integration.md) — Tailscale Serve/Funnel for remote access
- [multiple-gateways.md](multiple-gateways.md) — Running multiple gateway instances
- [macos-companion.md](../01-getting-started/macos-companion.md) — macOS app Remote over SSH mode
- [network-security.md](../04-security/network-security.md) — Network security

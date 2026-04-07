# Remote Gateway Setup (SSH Tunnel)

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/remote-gateway-readme.md
- https://docs.openclaw.ai/gateway/remote.md

## Overview

OpenClaw.app uses SSH tunneling to connect to a remote gateway. This guide shows you how to set up a persistent SSH tunnel so the macOS companion app connects to a gateway running on a remote machine.

> **Note**: This content has been merged into the main [Remote Access guide](https://docs.openclaw.ai/gateway/remote). See the `remote-access.md` doc for the full current reference.

---

## Architecture

```
Client Machine                          Remote Machine
┌──────────────────────┐               ┌───────────────────┐
│  OpenClaw.app        │               │  Gateway WebSocket │
│  ws://127.0.0.1:18789│               │  ws://127.0.0.1:18789│
│         │            │               │         │         │
│    SSH Tunnel ───────────────────────────────► │         │
└──────────────────────┘               └───────────────────┘
```

OpenClaw.app connects to `ws://127.0.0.1:18789` on the client machine. The SSH tunnel forwards that connection to port 18789 on the remote machine where the Gateway is running.

---

## Quick Setup

### Step 1: Add SSH Config

Edit `~/.ssh/config`:

```ssh
Host remote-gateway
    HostName <REMOTE_IP>
    User <REMOTE_USER>
    LocalForward 18789 127.0.0.1:18789
    IdentityFile ~/.ssh/id_rsa
```

Replace `<REMOTE_IP>` and `<REMOTE_USER>` with your values.

### Step 2: Copy SSH Key

```bash
ssh-copy-id -i ~/.ssh/id_rsa <REMOTE_USER>@<REMOTE_IP>
```

### Step 3: Configure Remote Gateway Auth

```bash
openclaw config set gateway.remote.token "<your-token>"
```

Use `gateway.remote.password` instead if your remote gateway uses password auth. `OPENCLAW_GATEWAY_TOKEN` is still valid as a shell-level override, but the durable remote-client setup uses `gateway.remote.token` / `gateway.remote.password`.

### Step 4: Start SSH Tunnel

```bash
ssh -N remote-gateway &
```

### Step 5: Restart OpenClaw.app

Quit OpenClaw.app (⌘Q), then reopen. The app will now connect to the remote gateway through the SSH tunnel.

---

## Auto-Start Tunnel on Login (LaunchAgent)

To have the SSH tunnel start automatically when you log in, create a Launch Agent.

Save this as `~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist`:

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

Load the Launch Agent:

```bash
launchctl bootstrap gui/$UID ~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist
```

The tunnel will now start automatically when you log in, restart if it crashes, and keep running in the background.

> **Note**: Remove any leftover `com.openclaw.ssh-tunnel` LaunchAgent if present (legacy label).

---

## Reference

| Component | What It Does |
|-----------|--------------|
| `LocalForward 18789 127.0.0.1:18789` | Forwards local port 18789 to remote port 18789 |
| `ssh -N` | SSH without executing remote commands (just port forwarding) |
| `KeepAlive` | Automatically restarts tunnel if it crashes |
| `RunAtLoad` | Starts tunnel when the agent loads |

---

## Troubleshooting

**Check if tunnel is running:**

```bash
ps aux | grep "ssh -N remote-gateway" | grep -v grep
lsof -i :18789
```

**Restart the tunnel:**

```bash
launchctl kickstart -k gui/$UID/ai.openclaw.ssh-tunnel
```

**Stop the tunnel:**

```bash
launchctl bootout gui/$UID/ai.openclaw.ssh-tunnel
```

---

## Related Docs

- [Remote Access](remote-access.md) — full remote access guide including Tailscale
- [Tailscale Integration](tailscale-integration.md) — VPN-based remote access alternative
- [Gateway Authentication](gateway-authentication.md) — token and password auth setup

# Remote Access to OpenClaw Gateway

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/remote

## Overview

The OpenClaw Gateway WebSocket binds to **loopback** (`127.0.0.1`) on port 18789 by default. This is intentional: it prevents accidental public exposure. To reach the gateway from a remote machine — a laptop, a mobile, or a CI server — you need to establish a secure tunnel or use a tailnet (Tailscale).

This document covers the three main remote access patterns, authentication, and production-hardening considerations.

---

## Deployment Patterns

### Pattern 1: Always-on Gateway in a Tailnet (Recommended)

Run the gateway on a VPS or home server and access it via [Tailscale](https://tailscale.com). The Gateway stays loopback-only; Tailscale provides the encrypted overlay network.

```bash
# On gateway host: start gateway normally (loopback bind, no changes needed)
openclaw gateway start

# On remote client: connect CLI through the tailnet
export OPENCLAW_GATEWAY_URL="http://<tailscale-ip>:18789"
openclaw status
```

For the macOS companion app's Remote over SSH mode, configure the SSH host in the app settings instead.

**Advantages**: No public port exposure; zero gateway config changes; Tailscale handles auth and encryption.

### Pattern 2: Home Desktop as Gateway, Remote Laptop as Client

The desktop runs the OpenClaw gateway and the macOS app. From a remote laptop, use the macOS app's built-in "Remote over SSH" mode, which creates the SSH tunnel automatically.

1. On the desktop: ensure SSH is enabled (System Settings > Sharing > Remote Login)
2. On the remote laptop: open the OpenClaw macOS app > Preferences > Remote > SSH
3. Enter the desktop hostname/IP and SSH credentials
4. The app creates a `LocalForward 18789:127.0.0.1:18789` tunnel and reconnects

### Pattern 3: SSH Tunnel (Manual or Scripted)

Create a port-forward from your local machine to the remote Gateway:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@gateway-host
```

Once the tunnel is up, all local CLI commands reach the remote gateway transparently:

```bash
openclaw health
openclaw status --deep
openclaw logs --follow
```

---

## Persistent SSH Tunnel (macOS LaunchAgent)

For a tunnel that survives reboots and reconnects after network interruptions:

**Step 1**: Add to `~/.ssh/config`:

```
Host openclaw-gateway
    HostName <gateway-ip-or-hostname>
    User <your-user>
    LocalForward 18789 127.0.0.1:18789
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ExitOnForwardFailure yes
```

**Step 2**: Set the remote gateway token:

```bash
openclaw config set gateway.remote.token "$(cat ~/.openclaw/gateway.token)"
```

**Step 3**: Create `~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>ai.openclaw.ssh-tunnel</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/ssh</string>
        <string>-N</string>
        <string>openclaw-gateway</string>
    </array>
    <key>KeepAlive</key>
    <true/>
    <key>RunAtLoad</key>
    <true/>
    <key>StandardErrorPath</key>
    <string>/tmp/openclaw-ssh-tunnel.log</string>
</dict>
</plist>
```

**Step 4**: Load the agent:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist
```

This creates automatic reconnection and crash recovery. Check tunnel status with:

```bash
launchctl list | grep openclaw
```

---

## Authentication

Remote access requires authentication. OpenClaw resolves credentials in this precedence order:

### Local Mode (Connecting to Local Gateway)

1. Explicit `--token` flag (highest priority)
2. `OPENCLAW_GATEWAY_TOKEN` environment variable
3. Token from `gateway.local.token` in config
4. No auth (if gateway has no auth configured — loopback-only deployments)

### Remote Mode (Connecting to Remote Gateway)

1. Explicit `--token` or `--password` flag (highest priority)
2. `OPENCLAW_REMOTE_TOKEN` environment variable
3. `gateway.remote.token` in config
4. Falls back to local token if remote token not configured

**Rule**: `--url` overrides never inherit implicit config credentials. If you specify `--url`, provide credentials explicitly:

```bash
openclaw status --url http://192.168.1.100:18789 --token my-token
```

---

## TLS and Certificate Pinning

When exposing the Gateway over HTTPS (for example via Tailscale Serve or a reverse proxy):

```json5
{
  gateway: {
    remote: {
      url: "wss://openclaw.my-tailnet.ts.net",
      tlsFingerprint: "sha256:<hex-fingerprint>",  // Pin the cert
    },
  },
}
```

Obtain the fingerprint:

```bash
openssl s_client -connect openclaw.my-tailnet.ts.net:443 2>/dev/null \
  | openssl x509 -fingerprint -sha256 -noout \
  | cut -d= -f2
```

TLS certificate pinning (`tlsFingerprint`) prevents MITM attacks when connecting over untrusted networks.

---

## Security Best Practices

| Practice | Reason |
|----------|--------|
| Keep Gateway loopback-only by default | Prevents accidental public exposure |
| Use a tailnet instead of opening firewall ports | Mutual TLS, no public attack surface |
| Enable gateway token auth before any non-loopback bind | Unauthenticated gateways accept all requests |
| Pin TLS fingerprint when using `wss://` | Prevents MITM on certificate rotation |
| Use `ServerAliveInterval` in SSH config | Detects dead tunnels quickly; avoids silently broken connections |
| Rotate gateway tokens periodically | Limits exposure window if a token is compromised |

### Configuring Gateway Token Auth

```json5
{
  gateway: {
    auth: {
      token: "${env:OPENCLAW_GATEWAY_TOKEN}",
    },
  },
}
```

```bash
# Generate a secure token
openssl rand -hex 32
export OPENCLAW_GATEWAY_TOKEN="<generated-token>"
```

---

## Verifying Remote Access

After establishing a tunnel or tailnet connection:

```bash
# Basic connectivity
openclaw health

# Full diagnostic (confirms remote agent sessions are accessible)
openclaw status --deep

# View logs from remote gateway
openclaw logs --follow

# Check which gateway URL is in use
openclaw config get gateway.remote.url
```

---

## Related Topics

- [nodes-reference.md](../01-getting-started/nodes-reference.md) — Connecting node hosts to remote gateways
- [network-security.md](../04-security/network-security.md) — Port hardening, firewall rules
- [hardening-guide.md](../04-security/hardening-guide.md) — Production security checklist
- [production-deployment.md](production-deployment.md) — Multi-instance and HA gateway setups

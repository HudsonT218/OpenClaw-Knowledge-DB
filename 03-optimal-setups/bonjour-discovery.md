# Bonjour / mDNS Discovery

**Last Updated**: 2026-04-07 (Session 12)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/bonjour

## Overview

OpenClaw uses Bonjour (mDNS / DNS-SD) to allow companion apps (macOS, iOS, Android) to automatically discover the Gateway on a local network. This is a **convenience feature**, not a transport — it does not replace SSH or Tailscale connectivity.

- **LAN discovery**: Multicast `local.` browsing — automatic, no config needed
- **Cross-network**: Wide-Area Bonjour via Tailscale unicast DNS-SD — requires setup
- Only the **Gateway** advertises; nodes/companion apps browse

---

## Service Types

| Service | Description |
|---------|-------------|
| `_openclaw-gw._tcp` | Gateway transport beacon — used by macOS/iOS/Android nodes |

---

## TXT Record Keys (Non-Secret Hints)

The Gateway advertises small non-secret hints in DNS-SD TXT records:

| Key | Description |
|-----|-------------|
| `role=gateway` | Identifies this as a gateway service |
| `displayName=<name>` | Friendly display name |
| `lanHost=<hostname>.local` | LAN hostname hint |
| `gatewayPort=<port>` | Gateway WebSocket + HTTP port |
| `gatewayTls=1` | Only present when TLS is enabled |
| `gatewayTlsSha256=<sha256>` | TLS fingerprint hint (when TLS enabled + fingerprint available) |
| `canvasPort=<port>` | Canvas host port (when canvas host enabled; same as `gatewayPort`) |
| `transport=gateway` | Transport type |
| `tailnetDns=<magicdns>` | Optional Tailnet MagicDNS hint |
| `sshPort=<port>` | SSH port (mDNS full mode only) |
| `cliPath=<path>` | CLI path hint (mDNS full mode; wide-area publishes as remote-install hint) |

> **Security note**: TXT records are **unauthenticated**. Clients must route using the resolved service endpoint (SRV + A/AAAA). Treat `lanHost`, `tailnetDns`, `gatewayPort`, and `gatewayTlsSha256` as hints only — never as authoritative routing or for TLS pin override.

---

## Wide-Area Bonjour Over Tailscale

For nodes on different networks (e.g., gateway at home, Android on mobile), multicast mDNS won't cross network boundaries. Use **unicast DNS-SD** ("Wide-Area Bonjour") over Tailscale.

### High-Level Steps

1. Run a DNS server on the gateway host (reachable over Tailnet)
2. Publish DNS-SD records for `_openclaw-gw._tcp` under a zone (e.g., `openclaw.internal.`)
3. Configure Tailscale split DNS so your chosen domain resolves via that DNS server

### Gateway Configuration

```json5
{
  gateway: { bind: "tailnet" },              // Tailnet-only bind (recommended)
  discovery: { wideArea: { enabled: true } }, // Enable wide-area DNS-SD publishing
}
```

### One-Time DNS Server Setup (Gateway Host)

```bash
# Install CoreDNS and configure wide-area DNS-SD
openclaw dns setup --apply
```

This command:
- Installs CoreDNS
- Configures it to listen on port 53 only on the gateway's Tailscale interfaces
- Serves your chosen domain from `~/.openclaw/dns/<domain>.db`

Validate from a tailnet-connected machine:
```bash
dns-sd -B _openclaw-gw._tcp openclaw.internal.
dig @<TAILNET_IPV4> -p 53 _openclaw-gw._tcp.openclaw.internal PTR +short
```

### Tailscale DNS Settings

In the Tailscale admin console:
1. Add a nameserver pointing at the gateway's tailnet IP (UDP/TCP 53)
2. Add a split DNS entry for your discovery domain pointing at that nameserver

Once clients accept tailnet DNS, iOS/Android nodes and CLI discovery can browse `_openclaw-gw._tcp` in your discovery domain without multicast.

---

## Configuration Options

| Option | Description |
|--------|-------------|
| `OPENCLAW_DISABLE_BONJOUR=1` | Disable Bonjour advertising entirely |
| `gateway.bind` | Gateway bind mode (`loopback`, `lan`, `tailnet`) |
| `OPENCLAW_SSH_PORT` | Override advertised SSH port |
| `OPENCLAW_TAILNET_DNS` | Publish MagicDNS hint in TXT |
| `OPENCLAW_CLI_PATH` | Override advertised CLI path |
| `discovery.wideArea.enabled` | Enable wide-area DNS-SD publishing |

### Disable Bonjour

```json5
// In ~/.openclaw/openclaw.json
{
  discovery: {
    bonjour: { enabled: false },  // disables advertising
  },
}
```

Or via environment variable: `OPENCLAW_DISABLE_BONJOUR=1`

---

## Debugging

### On macOS (CLI tools)

```bash
# Browse all OpenClaw gateway instances
dns-sd -B _openclaw-gw._tcp local.

# Resolve a specific instance
dns-sd -L "<instance>" _openclaw-gw._tcp local.

# Wide-area domain
dns-sd -B _openclaw-gw._tcp openclaw.internal.
```

> If browsing works but resolving fails, you're usually hitting a LAN policy or mDNS resolver issue.

### In Gateway Logs

The Gateway writes a rolling log file (path printed on startup as `gateway log file: ...`). Look for `bonjour:` lines:

```
bonjour: advertise failed ...
bonjour: ... name conflict resolved / hostname conflict resolved
bonjour: watchdog detected non-announced service ...
```

### On iOS Node

- Settings → Gateway → Advanced → **Discovery Debug Logs**
- Settings → Gateway → Advanced → **Discovery Logs** → reproduce → **Copy**

The log includes browser state transitions and result-set changes. The iOS node uses `NWBrowser` to discover `_openclaw-gw._tcp`.

---

## Common Failure Modes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Bonjour doesn't cross networks | mDNS is multicast-only | Use Tailscale or SSH |
| Multicast blocked | Some Wi-Fi networks disable mDNS | Use manual host/port or Tailscale |
| Sleep/interface churn | macOS may temporarily drop mDNS results | Retry; restart gateway |
| Browse works but resolve fails | Complex machine name (emojis/punctuation) | Simplify hostname; restart gateway |

---

## Escaped Instance Names (`\032`)

Bonjour/DNS-SD escapes bytes in service instance names as decimal `\DDD` sequences (e.g., spaces become `\032`). This is normal at the protocol level. UIs decode these for display automatically.

---

## Related
- [../01-getting-started/ios-companion.md](../01-getting-started/ios-companion.md) — iOS app connection
- [../01-getting-started/android-companion.md](../01-getting-started/android-companion.md) — Android app connection
- [../01-getting-started/macos-companion.md](../01-getting-started/macos-companion.md) — macOS app
- [../01-getting-started/nodes-guide.md](../01-getting-started/nodes-guide.md) — Nodes overview

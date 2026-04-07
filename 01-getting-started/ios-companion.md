# iOS Companion App

**Last Updated**: 2026-04-07 (Session 12)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/ios

## Overview

The iOS app is a **companion node** — it connects to a remote Gateway and exposes iOS-specific capabilities (Canvas, Screen snapshot, Camera capture, Location, Talk mode, Voice wake). The iOS device does **not** host the Gateway.

> **Availability**: Internal preview only. The iOS app is not publicly distributed yet.

---

## What It Does

- Connects to a Gateway over WebSocket (LAN or tailnet)
- Exposes node capabilities: **Canvas**, **Screen snapshot**, **Camera capture**, **Location**, **Talk mode**, **Voice wake**
- Receives `node.invoke` commands and reports node status events

---

## Requirements

- Gateway running on another device (macOS, Linux, or Windows via WSL2)
- Network path:
  - Same LAN via **Bonjour** (mDNS), **or**
  - Cross-network via **Tailnet with unicast DNS-SD** (e.g., `openclaw.internal.`), **or**
  - **Manual host/port** as fallback

---

## Quick Start (Pair + Connect)

### Step 1 — Start the Gateway

```bash
openclaw gateway --port 18789
```

### Step 2 — Connect from iOS

In the iOS app: open Settings and pick a discovered gateway, or enable **Manual Host** and enter host/port.

### Step 3 — Approve Pairing

```bash
openclaw devices list
openclaw devices approve <requestId>
```

> If the app retries pairing with changed auth details (role/scopes/public key), the previous pending request is superseded. Run `openclaw devices list` again before approval.

### Step 4 — Verify Connection

```bash
openclaw nodes status
openclaw gateway call node.list --params "{}"
```

---

## Discovery Paths

### Bonjour (LAN)

The iOS app browses `_openclaw-gw._tcp` on `local.` for same-LAN gateways. No configuration needed.

### Tailnet (Cross-Network)

If mDNS is blocked or nodes are on different networks:
1. Use unicast DNS-SD with a zone like `openclaw.internal.`
2. Set up Tailscale split DNS pointing at the gateway's DNS server
3. See [Bonjour Discovery](../03-optimal-setups/bonjour-discovery.md) for the full CoreDNS example

### Manual Host/Port

In Settings, enable **Manual Host** and enter the gateway host and port (default `18789`).

---

## Canvas + A2UI

The iOS node renders a WKWebView canvas. Navigate via `node.invoke`:

```bash
openclaw nodes invoke \
  --node "iOS Node" \
  --command canvas.navigate \
  --params '{"url":"http://<gateway-host>:18789/__openclaw__/canvas/"}'
```

- The Gateway canvas host serves `/__openclaw__/canvas/` and `/__openclaw__/a2ui/` (same port as `gateway.port`, default `18789`)
- The iOS node **auto-navigates to A2UI** on connect when a canvas host URL is advertised
- Return to built-in scaffold: `canvas.navigate` with `{"url":""}`

### Canvas Eval / Snapshot

```bash
# Evaluate JavaScript
openclaw nodes invoke --node "iOS Node" \
  --command canvas.eval \
  --params '{"javaScript":"(() => { ... })()"}'

# Take a snapshot
openclaw nodes invoke --node "iOS Node" \
  --command canvas.snapshot \
  --params '{"maxWidth":900,"format":"jpeg"}'
```

---

## Voice Wake + Talk Mode

- Voice wake and talk mode are available in Settings
- iOS may suspend background audio — treat voice features as **best-effort when app is not active**

---

## Relay-Backed Push (Official Builds)

Official/TestFlight iOS builds use an external push relay instead of publishing raw APNs tokens to the gateway.

### Gateway Configuration

```json5
{
  gateway: {
    push: {
      apns: {
        relay: {
          baseUrl: "https://relay.example.com",
        },
      },
    },
  },
}
```

### How the Relay Flow Works

1. **iOS app → relay**: App registers with App Attest + receipt proof; relay validates official build
2. **Gateway identity delegation**: App includes paired gateway identity in relay registration
3. **gateway → relay → APNs**: Gateway signs send requests; relay verifies and delivers via APNs
4. **Security guarantee**: A different gateway cannot reuse the stored registration

### Local Build (Direct APNs)

For Xcode/dev builds without the relay, configure direct APNs credentials on the gateway host:

```bash
export OPENCLAW_APNS_TEAM_ID="TEAMID"
export OPENCLAW_APNS_KEY_ID="KEYID"
export OPENCLAW_APNS_PRIVATE_KEY_P8="$(cat /path/to/AuthKey_KEYID.p8)"
```

Recommended storage:
```bash
mkdir -p ~/.openclaw/credentials/apns
chmod 700 ~/.openclaw/credentials/apns
mv /path/to/AuthKey_KEYID.p8 ~/.openclaw/credentials/apns/AuthKey_KEYID.p8
chmod 600 ~/.openclaw/credentials/apns/AuthKey_KEYID.p8
export OPENCLAW_APNS_PRIVATE_KEY_PATH="$HOME/.openclaw/credentials/apns/AuthKey_KEYID.p8"
```

Do **not** commit the `.p8` file or place it under the repo checkout.

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `NODE_BACKGROUND_UNAVAILABLE` | Canvas/camera/screen commands require foreground | Bring the iOS app to the foreground |
| `A2UI_HOST_NOT_CONFIGURED` | Gateway did not advertise a canvas host URL | Check `canvasHost` in Gateway configuration |
| Pairing prompt never appears | UI didn't receive the pending request | Run `openclaw devices list` and approve manually |
| Reconnect fails after reinstall | Keychain pairing token cleared | Re-pair the node from scratch |

---

## Related
- [nodes-guide.md](nodes-guide.md) — Full node guide including iOS
- [macos-companion.md](macos-companion.md) — macOS companion app
- [android-companion.md](android-companion.md) — Android companion app
- [../03-optimal-setups/bonjour-discovery.md](../03-optimal-setups/bonjour-discovery.md) — mDNS/Tailscale discovery
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and approval

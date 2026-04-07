# Android Companion App

**Last Updated**: 2026-04-07 (Session 12)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/android
- https://docs.openclaw.ai/nodes

## Overview

The Android app is a **companion node** — it connects to a remote Gateway and exposes Android-specific capabilities (camera, canvas, location, notifications, SMS, contacts, calendar, device info). The Android device does **not** host the Gateway.

> **Note:** The Android app has not been publicly released yet. The source code is available in the [OpenClaw repository](https://github.com/openclaw/openclaw) under `apps/android`. Build it yourself using Java 17 and the Android SDK (`./gradlew :app:assemblePlayDebug`). See `apps/android/README.md` for build instructions.

---

## Support Snapshot

| Item | Details |
|------|---------|
| Role | Companion node app (not a gateway host) |
| Gateway required | Yes — run on macOS, Linux, or Windows via WSL2 |
| Connection protocol | WebSocket (mDNS/NSD or manual) |
| Canvas | Yes (WKWebView equivalent via Android WebView) |
| Camera | Yes (photo + video) |
| Voice | Mic on/off flow with `talk.speak` playback |
| Location | Yes |
| Notifications | Forwarding to gateway (permission required) |

---

## Connection Runbook

Android connects to the Gateway via WebSocket: `Android ⇄ (mDNS/NSD + WebSocket) ⇄ Gateway`

### Network Requirements

- **Same LAN**: mDNS/NSD auto-discovery works
- **Tailscale (different networks)**: Requires Wide-Area Bonjour or manual endpoint — plus a secure `wss://` endpoint via Tailscale Serve/Funnel
- **Manual fallback**: Enter host/port in Advanced controls

> **Important:** Raw `ws://` cleartext remains supported only for private LAN addresses, `.local` hosts, `localhost`, `127.0.0.1`, and the Android emulator bridge (`10.0.2.2`). All tailnet/public connections need `wss://`.

### Step 1 — Start the Gateway

```bash
# Standard gateway
openclaw gateway --port 18789 --verbose

# For remote Android access over Tailscale (recommended)
openclaw gateway --tailscale serve
```

The Tailscale Serve option gives Android a secure `wss://` endpoint. A plain `gateway.bind: "tailnet"` without TLS termination is not enough for first-time remote Android pairing.

### Step 2 — Verify Discovery (optional)

```bash
# Browse for gateway service on local network
dns-sd -B _openclaw-gw._tcp local.

# View discovered gateways
openclaw gateway discover --json
```

For cross-network Tailscale discovery, see [Bonjour Discovery](../03-optimal-setups/bonjour-discovery.md).

#### Tailnet Wide-Area Bonjour

If your Android and gateway are on different networks via Tailscale:
1. Set up a DNS-SD zone (e.g., `openclaw.internal.`) on the gateway host
2. Configure Tailscale split DNS pointing at that DNS server
3. See [Bonjour Discovery](../03-optimal-setups/bonjour-discovery.md) for the full CoreDNS example

### Step 3 — Connect from Android

In the Android app:
- The app keeps its connection alive via a **foreground service** (persistent notification)
- Open the **Connect** tab
- Use **Setup Code** or **Manual** mode
- If discovery is blocked, use **Advanced controls** for manual host/port

After the first successful pairing, Android auto-reconnects on launch using the last successful endpoint.

### Step 4 — Approve Pairing (CLI)

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
```

### Step 5 — Verify Connection

```bash
openclaw nodes status
openclaw gateway call node.list --params "{}"
```

---

## Canvas + Camera

### Canvas / A2UI

Navigate the Android node to the Gateway canvas host:

```bash
openclaw nodes invoke \
  --node "<Android Node>" \
  --command canvas.navigate \
  --params '{"url":"http://<gateway-hostname>.local:18789/__openclaw__/canvas/"}'
```

For Tailscale: use the MagicDNS name or tailnet IP instead of `.local`.

Available canvas commands (foreground only):
- `canvas.eval` — execute JavaScript
- `canvas.snapshot` — take screenshot (returns `{ format, base64 }`, default JPEG)
- `canvas.navigate` — navigate to URL (use `{"url":""}` to return to default scaffold)
- `canvas.a2ui.push`, `canvas.a2ui.reset` — push A2UI content

The A2UI host lives at `http://<gateway-host>:18789/__openclaw__/a2ui/`.

### Camera Commands

All camera commands require foreground (app visible):

```bash
# List available cameras
openclaw nodes invoke --node "<Android Node>" --command camera.list --params "{}"

# Take a photo
openclaw nodes invoke --node "<Android Node>" --command camera.snap \
  --params '{"facing":"back","maxWidth":1600}'

# Record a clip
openclaw nodes invoke --node "<Android Node>" --command camera.clip \
  --params '{"durationMs":5000,"includeAudio":true}'
```

For the full camera parameter reference, see [nodes-guide.md](nodes-guide.md).

---

## Voice

Android uses a single mic on/off flow in the Voice tab:
- Transcript capture and `talk.speak` playback
- Local system TTS used only when `talk.speak` is unavailable
- Voice stops when the app leaves the foreground
- Voice wake/talk-mode toggles are currently removed from Android UX

---

## Android Command Surface

Additional Android command families (availability depends on device and permissions):

| Family | Commands | Notes |
|--------|---------|-------|
| Device | `device.status`, `device.info`, `device.permissions`, `device.health` | Always available |
| Notifications | `notifications.list`, `notifications.actions` | Requires Notification Listener permission |
| Photos | `photos.latest` | Requires storage permission |
| Contacts | `contacts.search`, `contacts.add` | Requires contacts permission |
| Calendar | `calendar.events`, `calendar.add` | Requires calendar permission |
| Call Log | `callLog.search` | Requires read_call_log permission |
| SMS | `sms.search` | Requires read_sms permission |
| Motion | `motion.activity`, `motion.pedometer` | Requires activity recognition permission |

---

## Assistant Entrypoints

Android supports launching OpenClaw from the system assistant trigger (Google Assistant):
- Hold the home button or say "Hey Google, ask OpenClaw…"
- Opens the app and hands the prompt into the chat composer
- Uses Android **App Actions** metadata in the app manifest
- No extra configuration needed on the gateway side
- Requires: Google Play Services, setting OpenClaw as the default assistant app

---

## Notification Forwarding

Android can forward device notifications to the gateway as events. Configuration:

```json5
{
  notifications: {
    allowPackages: ["com.slack", "com.whatsapp"],   // Only these packages (allow-list)
    denyPackages: ["com.android.systemui"],          // Never these (applied after allow)
    quietHours: {
      start: "22:00",
      end: "07:00",
    },
    rateLimit: 5,  // Max notifications per package per minute
  },
}
```

| Key | Type | Description |
|-----|------|-------------|
| `notifications.allowPackages` | `string[]` | Only forward notifications from these package names |
| `notifications.denyPackages` | `string[]` | Never forward from these packages |
| `notifications.quietHours.start` | `string (HH:mm)` | Start of quiet hours window |
| `notifications.quietHours.end` | `string (HH:mm)` | End of quiet hours window |
| `notifications.rateLimit` | `number` | Max forwarded notifications per package per minute |

> **Permission required**: The app prompts for Android Notification Listener permission during setup.

---

## Chat / History

The Android Chat tab supports session selection (default `main`, plus other existing sessions):
- `chat.history` — display-normalized; strips directive tags, tool-call XML, and control tokens
- `chat.send` — send a message
- `chat.subscribe` → `event:"chat"` — push updates (best-effort)

---

## Related
- [nodes-guide.md](nodes-guide.md) — Full node guide including Android
- [macos-companion.md](macos-companion.md) — macOS companion app
- [ios-companion.md](ios-companion.md) — iOS companion app
- [../03-optimal-setups/bonjour-discovery.md](../03-optimal-setups/bonjour-discovery.md) — mDNS/Tailscale discovery
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and approval

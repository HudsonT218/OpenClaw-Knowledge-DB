# Mobile Apps (iOS and Android)

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/ios
- https://docs.openclaw.ai/platforms/android
- https://docs.openclaw.ai/nodes
- https://docs.openclaw.ai/nodes/voicewake
- https://docs.openclaw.ai/nodes/audio

## Overview

OpenClaw has companion node apps for iOS and Android. These apps do NOT run the Gateway — they connect to an existing Gateway running on macOS, Linux, or Windows (WSL2) and expose device capabilities (camera, canvas, voice, location, SMS) to agents running on that gateway.

**Architecture**: Mobile device = "node" that connects via WebSocket to a remote Gateway. The Gateway processes AI logic; the mobile app provides hardware capabilities and a chat interface.

**Release status (as of April 2026)**:
- iOS: Internal preview — not publicly distributed. No public App Store link yet.
- Android: Source available in the main repo (`apps/android`); not released to Play Store. Manual build required.

---

## Connecting to a Gateway

Both apps discover and connect to gateways through the same three mechanisms:

| Method | How | Best For |
|--------|-----|---------|
| Bonjour/mDNS | Automatic LAN discovery | Same-network home use |
| Tailnet | Tailscale network | Cross-network, secure remote |
| Manual | Enter host + port directly | Custom setups |

For Tailscale (recommended for remote access):
- Requires `wss://` (TLS) endpoints — use Tailscale Serve
- Raw IP addresses over Tailscale do NOT work for pairing; use MagicDNS hostnames

### Pairing Process

1. Open the app and discover / enter the Gateway
2. App sends a device identity and requests pairing
3. Gateway emits a pairing request
4. Approve via CLI or Control UI:
   ```bash
   openclaw devices list
   openclaw devices approve <requestId>
   # or via Control UI: Nodes panel
   ```
5. Approved pairing record is persisted — no re-pairing on reconnect

---

## iOS App

### Installation

- **Not publicly available** — requires TestFlight invitation or local build from source
- Official builds use Apple Push Notification relay (credentials stored on relay server, not your gateway)

### Setup

1. Run Gateway on macOS/Linux/Windows
2. Open iOS app → Discovery or manual gateway entry
3. Complete pairing (see above)

### Core Features

| Feature | Notes |
|---------|-------|
| Chat | Full message send/receive with session selection |
| Canvas (WKWebView) | Agent can navigate URLs, eval JS, capture snapshots |
| Camera | Photo (JPEG) and video (MP4) capture |
| Screen snapshot | PNG/JPG with configurable dimensions and quality |
| Location | Opt-in; lat/lon/accuracy/timestamp; precision modes |
| Talk mode | Voice input/output via ElevenLabs TTS |
| Voice Wake | Wake-word triggered capture (Settings toggle) |
| Push notifications | Via relay-backed APNs system |

### Voice Wake (iOS)

- Uses global wake word list managed by the Gateway
- `VoiceWakeManager` handles local trigger detection
- Best-effort when app is not active — iOS background audio suspension applies
- Wake words configured in Settings; synced across all connected nodes via `voicewake.changed` event

### Limitations

- Canvas and camera commands require the app to be in the **foreground**; background calls return `NODE_BACKGROUND_UNAVAILABLE`
- Voice features are suspended when the app is inactive (iOS background policy)
- Push notifications require official/TestFlight build (relay system)
- No iOS version minimum documented; requires modern iOS

---

## Android App

### Installation

Build from source (in the main OpenClaw repo):

```bash
# Requirements: Java 17, Android SDK
cd apps/android
./gradlew :app:assemblePlayDebug
```

Install the resulting APK on device.

Source location: `apps/android/` in the main OpenClaw repository.

### Setup

1. Build and install APK
2. Open app → automatic NSD/mDNS discovery or manual gateway entry
3. Connection uses WebSocket:
   - Local (same network): `ws://` cleartext works
   - Remote: requires `wss://` (TLS) — use Tailscale Serve
4. Complete pairing

A persistent foreground service notification maintains the connection actively.

### Core Features

| Feature | Notes |
|---------|-------|
| Chat | Session select, history, send via `chat.send` / `chat.subscribe` |
| Canvas | HTML/CSS/JS from Gateway canvas host; `canvas.eval`, `canvas.snapshot`, `canvas.navigate` |
| Camera | `camera.snap` (JPEG), `camera.clip` (MP4, max 60s) |
| Voice | Microphone toggle in Voice tab; transcript → chat; TTS playback |
| Device status | Status, info, permissions, health monitoring |
| Notifications | Forward system notifications to Gateway (requires Notification Listener permission) |
| Photos | Photo retrieval from device gallery |
| Contacts | Contact management with permission |
| Calendar | Calendar event access |
| Call log | Call history search |
| SMS | Search and send (when telephony available + permission granted) |
| Motion/Activity | Motion and activity sensor data |
| Google Assistant | Launch via "Hey Google, ask OpenClaw..." (App Actions) |

### Google Assistant Integration

The app supports Android App Actions metadata so it appears as a system assistant target:
- Hold home button → select OpenClaw
- "Hey Google, ask OpenClaw..." → launches with voice input routed to chat composer
- Requires Android Google Assistant setup (introduced in v2026.4.2)

### Notification Forwarding Configuration

```json5
// In Gateway config or agent workspace
{
  notifications: {
    packageAllowlist: ["com.example.app"],    // whitelist specific apps
    packageDenylist: ["com.spam.app"],         // block specific apps
    quietHours: {
      start: "22:00",
      end: "08:00",
      timezone: "America/New_York"
    },
    rateLimit: {
      perPackage: 10   // max notifications per package per hour
    }
  }
}
```

Requires "Android Notification Listener" permission granted during setup.

### Android Limitations

- Voice stops when app moves to background
- Camera and notification features are permission-gated (runtime prompts)
- Cross-network discovery requires Wide-Area Bonjour/DNS-SD or Tailscale
- Remote pairing requires `wss://` endpoints, not raw IP addresses
- SMS: requires device telephony support + user permission grant
- Voice Wake: currently disabled on Android — use manual microphone toggle in Voice tab

---

## Audio Output Formats (Android)

Android supports multiple PCM output formats for low-latency TTS streaming:

| Sample Rate | Use Case |
|-------------|---------|
| 16000 Hz | Voice/telephony quality |
| 22050 Hz | Standard audio |
| 24000 Hz | ElevenLabs default |
| 44100 Hz | CD quality |

---

## Node Commands Reference

Both apps expose capabilities via `node.invoke` calls from the Gateway:

| Command | Platform | Description |
|---------|----------|-------------|
| `canvas.navigate` | Both | Navigate WebView to URL |
| `canvas.eval` | Both | Execute JavaScript in WebView |
| `canvas.snapshot` | Both | Capture PNG/JPG screenshot |
| `camera.snap` | Both | Capture JPEG photo |
| `camera.clip` | Both | Record MP4 video (max 60s) |
| `location.get` | Both | Get lat/lon/accuracy/timestamp |
| `sms.send` | Android only | Send SMS (with permission) |
| `sms.search` | Android only | Search SMS history |
| `contacts.list` | Android only | List device contacts |
| `notifications.list` | Android only | List system notifications |
| `system.notify` | macOS | System notification with priority |

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `NODE_BACKGROUND_UNAVAILABLE` | App not in foreground | Bring app to foreground |
| `*_PERMISSION_REQUIRED` | OS permission missing | Grant in device Settings |
| Can't discover gateway | Different network | Use Tailscale or manual entry |
| Pairing fails | Request not approved | Run `openclaw devices approve <id>` |
| Voice stops abruptly | App backgrounded | Keep app in foreground for voice |
| wss:// connection fails | TLS cert issue | Use Tailscale Serve (provides valid certs) |

```bash
# Check connected nodes
openclaw nodes status

# List pending/approved devices
openclaw devices list

# Approve a pending device
openclaw devices approve <requestId>

# Get node approval status
openclaw approvals get --node <idOrNameOrIp>
```

---

## Related Topics

- [../03-optimal-setups/control-ui-dashboard.md](../03-optimal-setups/control-ui-dashboard.md) — Web dashboard (also covers node panel)
- [../03-optimal-setups/voice-and-speech.md](../03-optimal-setups/voice-and-speech.md) — Voice and TTS deep dive
- [../04-security/access-control.md](../04-security/access-control.md) — Device pairing security
- [../08-creative-use-cases/home-automation.md](../08-creative-use-cases/home-automation.md) — Mobile home automation patterns

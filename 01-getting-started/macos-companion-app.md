# macOS Companion App

**Last Updated**: 2026-04-08
**Confidence**: Verified (Canvas, voice wake) + Community-reported (menu bar details, Spotlight)
**Sources**:
- https://docs.openclaw.ai/apps/macos
- https://docs.openclaw.ai/concepts/canvas
- https://docs.openclaw.ai/concepts/voice
- https://github.com/openclaw/openclaw (apps/macos source)

## Overview

The OpenClaw macOS companion app is a native macOS application that provides a menu bar integration, system notifications, Canvas visual workspace (via WKWebView), voice input/output, and Spotlight/shortcut quick-access to your OpenClaw agent. It connects to a running Gateway as a **node device** over WebSocket.

The macOS app is distinct from the Gateway itself — the Gateway is the server process; the app is the client-side UI companion.

---

## Installation

The macOS app ships as part of the main OpenClaw distribution. After installing OpenClaw:

```bash
# The macOS app is bundled at:
ls "$(openclaw which app)"

# Or locate it directly:
ls ~/Applications/OpenClaw.app       # User Applications
ls /Applications/OpenClaw.app        # System Applications (if installed system-wide)
```

### First Launch

1. Open `OpenClaw.app` from Applications or Spotlight
2. On first launch, the app prompts for your Gateway URL (default: `http://localhost:18789`)
3. Pair with your gateway via the in-app pairing flow or the Telegram `/pair` command
4. Approve the pairing request: `openclaw pairing list` → `openclaw pairing approve <id>`

---

## Menu Bar Integration

The app lives in the macOS menu bar as a small icon (the OpenClaw lobster claw logo).

### Menu Bar Icon States

| Icon State | Meaning |
|-----------|---------|
| Filled / active | Gateway connected, agent idle |
| Animated / pulsing | Agent is processing a request |
| Dimmed / grey | Gateway disconnected or offline |
| Red dot | Unread message or alert from agent |

### Menu Bar Quick Actions

Clicking the menu bar icon opens a compact popover with:
- **Quick chat input**: Type a message directly, sent to the main agent
- **Recent messages**: Last few agent interactions with copy buttons
- **Status**: Gateway connection state, active model, current agent
- **Open Canvas**: Opens the Canvas visual workspace (macOS-only)
- **Open Control UI**: Opens `http://localhost:18789/web/control-ui` in your browser
- **Preferences**: App settings (startup behavior, notification preferences)

### Auto-Start at Login

```bash
# Enable app to start at login via the app menu:
# OpenClaw menu bar icon → Preferences → "Launch at Login" checkbox

# Or via CLI (macOS):
osascript -e 'tell application "System Events" to make login item at end with properties {path:"/Applications/OpenClaw.app", hidden:true}'

# Disable:
osascript -e 'tell application "System Events" to delete login item "OpenClaw"'
```

---

## System Notifications

The app bridges Gateway events to macOS native notifications (via `UNUserNotificationCenter`).

### Notification Types

| Event | Notification |
|-------|-------------|
| Agent message (proactive) | System banner with message preview |
| Heartbeat alert | System banner with alert content |
| Pairing request | Actionable notification: Approve / Decline |
| Gateway goes offline | System notification with reconnect action |
| Cron job completed | Optional — disabled by default |

### Notification Configuration

```json5
// In openclaw.json
{
  apps: {
    macos: {
      notifications: {
        enabled: true,
        sound: true,           // Play system notification sound
        showPreview: "always", // "always" | "whenUnlocked" | "never"
        types: {
          agentMessages: true,
          heartbeatAlerts: true,
          pairingRequests: true,
          cronCompletion: false,  // Off by default (too noisy for frequent cron jobs)
          gatewayStatus: true,
        },
      },
    },
  },
}
```

### Actionable Notifications

Pairing requests appear as actionable notifications — click **Approve** directly from the notification banner without opening the app. This requires notification permissions granted in System Settings → Notifications → OpenClaw.

---

## Canvas Visual Workspace

The Canvas is embedded in the macOS app via **WKWebView** and provides a visual, document-like workspace alongside the agent.

### Opening Canvas

```
Menu bar icon → Open Canvas
# Or keyboard shortcut (configurable): Cmd+Shift+O
```

### Canvas Storage

Files created in Canvas sessions are stored at:
```
~/Library/Application Support/OpenClaw/canvas/<session>/
```

### Canvas Agent API

The agent can control Canvas via the Gateway WebSocket. Available actions:

```typescript
// Show/hide Canvas window
await canvas.show();
await canvas.hide();

// Navigate to a Canvas document
await canvas.navigate("/path/to/document.md");

// Execute JavaScript in the Canvas WKWebView
await canvas.eval("document.title = 'My Research'");

// Take a snapshot (PNG) of current Canvas state
const snapshot = await canvas.snapshot();
```

See [canvas-ui.md](../08-creative-use-cases/canvas-ui.md) for full Canvas documentation.

---

## Voice Wake (macOS)

Voice Wake allows you to activate the agent with a spoken wake word without touching the keyboard.

### Requirements

- macOS 13 (Ventura) or later
- Microphone permission granted to OpenClaw.app
- Enabled in v2026.4.1+

### Configuration

```json5
{
  apps: {
    macos: {
      voiceWake: {
        enabled: true,
        wakeWord: "Hey Claw",       // Default wake phrase
        sensitivity: 0.7,           // 0.0–1.0 (higher = more sensitive, more false positives)
        listenAfterWake: true,       // Auto-start listening after wake word
        silenceTimeout: 3000,        // ms of silence before auto-stopping (default: 700ms general, varies)
      },
    },
  },
}
```

### Voice Wake Runtime

Voice Wake uses Apple's on-device speech recognition (`VoiceWakeRuntime` / `VoiceWakeManager`), which:
- Runs entirely locally (no network for wake word detection)
- Requires macOS Speech Recognition permission
- Consumes ~2–5% CPU continuously when enabled

Disable when battery is critical or in meetings:

```bash
# Via chat command:
/mute voice-wake

# Or toggle via menu bar: icon → "Pause Voice Wake"
```

---

## Spotlight Integration

The macOS app registers a **Spotlight action** so you can send messages to OpenClaw without opening any window.

### Triggering from Spotlight

1. Open Spotlight: `Cmd+Space`
2. Type your message or question
3. Look for the **"Ask OpenClaw"** suggestion (appears below standard results)
4. Press `Return` to send — the agent's response appears in the menu bar popover

### Deep Link (URL Scheme)

The app registers the `openclaw://` URL scheme. You can trigger agent runs from any macOS app, Alfred, Raycast, or terminal:

```bash
# Open Canvas with a pre-loaded message
open "openclaw://agent?message=Summarize%20my%20tasks%20for%20today"

# Open to a specific agent
open "openclaw://agent/work?message=What%20meetings%20do%20I%20have%3F"

# Just open the app
open "openclaw://open"
```

### Raycast / Alfred Integration

Community members have published Raycast extensions and Alfred workflows:

**Raycast** (Community-reported):
```
# Search Raycast Store for "OpenClaw"
# Provides: quick chat, session switching, model picker
```

**Alfred workflow** (Community-reported):
```
# Trigger phrase: "claw <your message>"
# Sends message to main agent via openclaw:// deep link
# Response displayed in Alfred Large Type
```

---

## Keyboard Shortcuts

Configure app-wide keyboard shortcuts in `Preferences → Keyboard Shortcuts`:

| Default Shortcut | Action |
|----------------|--------|
| `Cmd+Shift+Space` | Open quick chat input (global) |
| `Cmd+Shift+O` | Toggle Canvas window |
| `Cmd+Shift+N` | New chat session |
| `Cmd+Shift+C` | Open Control UI in browser |
| `Escape` | Dismiss menu bar popover |

All shortcuts are remappable in app preferences.

---

## Connection Management

### Gateway Discovery

The app auto-discovers the local gateway at `http://localhost:18789`. For remote gateways (e.g., a Pi on your network):

```
Menu bar → Preferences → Gateway → Custom URL → http://192.168.1.100:18789
```

For secure remote access, use Tailscale:

```bash
# The app can connect to a Tailscale-served gateway:
# Gateway URL in app: https://your-machine.tail123.ts.net
tailscale serve https:443 / http://127.0.0.1:18789
```

### Multiple Gateways (Community-reported)

The app supports connecting to multiple gateways via profiles (requires v2026.4.x or later):

```
Menu bar → Preferences → Gateways → Add Gateway
```

Switch between gateways from the menu bar icon → "Switch Gateway".

---

## Known Limitations

| Limitation | Notes |
|-----------|-------|
| Canvas is macOS-only | Not available in mobile apps or browser |
| Voice Wake requires macOS 13+ | macOS 12 and earlier: no wake word |
| iOS app is internal preview only | Not on App Store as of April 2026 |
| `NODE_BACKGROUND_UNAVAILABLE` | Camera/Canvas return this error when app is backgrounded |
| Spotlight suggestions | May not appear on first install — try signing out/in to restart Spotlight indexing |

---

## Troubleshooting

### Menu bar icon doesn't appear

```bash
# Check if the app is running
pgrep -l "OpenClaw"

# If not running, start manually
open /Applications/OpenClaw.app

# Check log for startup errors
log show --predicate 'process == "OpenClaw"' --last 1h | tail -50
```

### Canvas won't open

Canvas requires the Gateway to be running and connected. Verify:

```bash
openclaw status
# Should show: gateway: running, canvas: available
```

If Canvas shows blank/white: check `~/Library/Application Support/OpenClaw/canvas/` permissions.

### Voice Wake not detecting wake word

1. Check microphone permission: System Settings → Privacy & Security → Microphone → OpenClaw ✓
2. Check Speech Recognition permission: System Settings → Privacy & Security → Speech Recognition → OpenClaw ✓
3. Increase sensitivity: `voiceWake.sensitivity: 0.9`
4. Verify v2026.4.1+: `openclaw --version`

### Notifications not appearing

System Settings → Notifications → OpenClaw → Allow Notifications ✓

---

## Related Topics

- [canvas-ui.md](../08-creative-use-cases/canvas-ui.md) — Full Canvas visual workspace guide
- [mobile-apps.md](mobile-apps.md) — iOS and Android apps
- [voice-and-speech.md](../03-optimal-setups/voice-and-speech.md) — Full voice stack configuration
- [access-control.md](../04-security/access-control.md) — Device pairing and node approval

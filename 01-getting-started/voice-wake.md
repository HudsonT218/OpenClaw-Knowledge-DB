# Voice Wake (Wake Word Detection)

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/voicewake.md

---

## Overview

Voice Wake lets you trigger OpenClaw's Talk mode (or other actions) by saying a wake word — without pressing any buttons. OpenClaw listens in the background and activates when it hears a configured trigger phrase like "openclaw", "claude", or "computer".

**Key design:** Wake words are a **single global list owned by the Gateway** — not per-node. Any connected node/app can edit the list; changes are persisted by the Gateway and broadcast to all clients.

---

## Platform Support

| Platform | Voice Wake Status |
|----------|------------------|
| macOS | Full — enabled/disabled toggle + wake word editing |
| iOS | Full — enabled/disabled toggle + wake word editing |
| Android | **Disabled** — uses manual mic flow in Voice tab instead |

macOS and iOS each have their own local enabled/disabled toggle (because microphone permission behavior differs per platform), but they all share the same gateway-owned trigger list.

---

## Storage (Gateway Host)

Wake words are stored on the **gateway machine** at:
```
~/.openclaw/settings/voicewake.json
```

Format:
```json
{
  "triggers": ["openclaw", "claude", "computer"],
  "updatedAtMs": 1730000000000
}
```

Triggers are normalized (trimmed, empties dropped). Empty lists fall back to defaults. Limits are enforced on count and length.

---

## Protocol

### RPC Methods

| Method | Description |
|--------|-------------|
| `voicewake.get` | Returns `{ triggers: string[] }` |
| `voicewake.set` | Params: `{ triggers: string[] }` → Returns `{ triggers: string[] }` |

### Events

| Event | Payload | Recipients |
|-------|---------|------------|
| `voicewake.changed` | `{ triggers: string[] }` | All WebSocket clients (macOS, WebChat, etc.) + all connected nodes (iOS/Android) + new nodes on connect |

---

## Per-Client Behavior

### macOS App

- Uses the global list to gate `VoiceWakeRuntime` triggers
- Editing "Trigger words" in Voice Wake settings calls `voicewake.set` and relies on the broadcast event to keep other clients in sync
- Has a local enabled/disabled toggle (respects macOS microphone permissions)

### iOS Node

- Uses the global list for `VoiceWakeManager` trigger detection
- Editing Wake Words in iOS Settings calls `voicewake.set` over the Gateway WebSocket
- Has a local enabled/disabled toggle

### Android Node

- Voice Wake is currently **disabled** in Android runtime and Settings
- Android voice uses manual mic capture in the Voice tab instead of wake-word triggers

---

## Editing Wake Words

**Via macOS app:**
- Go to Config tab → Voice Wake → "Trigger words"
- Changes are broadcast to all connected nodes

**Via iOS app:**
- Settings → Wake Words
- Changes sync to gateway and all other nodes

**Via CLI** (if you have an RPC client):
```bash
openclaw rpc voicewake.set --triggers '["openclaw", "hey claude"]'
```

---

## Related

- [Talk Mode](talk-mode.md) — the conversation loop triggered by wake words
- [Audio Transcription](audio-voice-notes.md) — voice note processing
- [iOS Companion](ios-companion.md) — iOS voice + wake setup
- [macOS Companion](macos-companion.md) — macOS voice + wake setup

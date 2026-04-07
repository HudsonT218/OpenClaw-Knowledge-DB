# Voice Wake & Push-to-Talk (macOS)

The macOS app supports two voice input modes: always-on wake-word detection and push-to-talk. This page covers the macOS-specific implementation details.

See also: [macOS voice overlay](macos-voice-overlay.md) for the VoiceSessionCoordinator session adoption model, and [voice wake](voice-wake.md) for the general gateway-owned trigger list and RPC protocol.

---

## Modes

| Mode | Trigger | How to enable |
|------|---------|---------------|
| **Wake-word** (default) | Always-on Speech recognizer watches for trigger tokens | Settings → Voice Wake toggle |
| **Push-to-talk** | Hold right Option key | Settings → Hold Cmd+Fn to talk (disabled on macOS < 26) |

---

## Wake-Word Mode

The runtime lives in `VoiceWakeRuntime`.

**Timing parameters:**

| Parameter | Value | Description |
|-----------|-------|-------------|
| Meaningful pause before trigger fires | ~0.55s | Gap between wake word and next word needed |
| Silence window (speech flowing) | 2.0s | Auto-send after silence when speech is happening |
| Silence window (trigger only heard) | 5.0s | Longer wait when only the trigger was heard |
| Hard stop | 120s | Prevents runaway sessions |
| Debounce between sessions | 350ms | Minimum gap between consecutive sessions |

**Flow:**
1. Overlay and chime can start on the pause even before the command begins
2. Overlay shows partial text via `VoiceWakeOverlayController` (committed/volatile coloring)
3. After send, recognizer restarts cleanly to listen for the next trigger

---

## Push-to-Talk Mode

- **Hotkey:** Global `.flagsChanged` monitor for **right Option** key (`keyCode 61` + `.option`) — observed only, not swallowed
- **Capture pipeline:** `VoicePushToTalk` starts Speech immediately, streams partials to overlay, calls `VoiceWakeForwarder` on release
- **Conflict prevention:** Wake-word runtime is paused while push-to-talk is active; it restarts automatically after release
- **Required permissions:** Microphone + Speech; Accessibility/Input Monitoring for key events
- **External keyboards:** Some may not expose right Option as expected — offer a fallback shortcut if users report misses

---

## Lifecycle Invariants

- If Voice Wake is enabled and permissions are granted, the wake-word recognizer **must** be listening (except during explicit push-to-talk capture)
- Overlay visibility must never prevent the recognizer from resuming

### Previous Sticky Overlay Failure Mode (Fixed)

Previously, manually closing the overlay (X button) could leave Voice Wake "dead" because the restart attempt was blocked by overlay visibility. **Fix applied:**
- Wake runtime restart is no longer blocked by overlay visibility
- Overlay dismiss completion triggers `VoiceWakeRuntime.refresh(...)` via `VoiceSessionCoordinator`
- Manual X-dismiss always resumes listening

---

## User-Facing Settings

| Setting | Description |
|---------|-------------|
| **Voice Wake** toggle | Enables wake-word runtime |
| **Hold Cmd+Fn to talk** | Enables push-to-talk monitor (macOS ≥ 26) |
| Language picker | Speech recognition language |
| Mic picker | Preserves last selection on disconnect; shows disconnected hint; falls back to system default temporarily |
| Trigger-word table | Configure wake word tokens (`swabbleTriggerWords`) |
| Tester | Local-only test (does not forward to Gateway) |
| **Sounds** | Chimes on trigger detect and on send; defaults to macOS "Glass" sound; pick any `NSSound`-loadable file (MP3/WAV/AIFF) or "No Sound" for each event |

---

## Forwarding Behavior

When Voice Wake is enabled, transcripts are forwarded to the active Gateway/agent using the same local vs. remote mode as the rest of the macOS app.

Replies are delivered to the **last-used main provider** (WhatsApp/Telegram/Discord/WebChat). If delivery fails, the error is logged and the run is still visible via WebChat/session logs.

`VoiceWakeForwarder.prefixedTranscript(_:)` prepends a machine hint before sending. This is shared between the wake-word and push-to-talk paths.

---

## Menu Bar Icon Integration

During wake-word capture, `AppState.triggerVoiceEars(ttl: nil)` is called to scale ears to 1.9× in the menu bar. `stopVoiceEars()` is called after 1s of silence. See [macOS icon states](macos-icon.md).

---

## Quick Verification

1. Toggle push-to-talk on, hold Cmd+Fn, speak, release
2. Overlay should show partials then send
3. While holding, menu bar ears should stay enlarged; they drop after release

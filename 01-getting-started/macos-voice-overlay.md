# macOS Voice Overlay

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/voice-overlay.md

## Overview

The macOS voice overlay coordinates voice input when wake-word and push-to-talk features overlap. It uses a **token-based session model** to ensure predictable behavior when both input modes are active simultaneously.

---

## Core Components

| Component | Purpose |
|-----------|---------|
| **VoiceSessionCoordinator** | Manages the single active session; tracks source (wake-word or push-to-talk); drops callbacks from expired tokens |
| **VoiceSession** | Maintains session state: committed/volatile text and overlay mode |
| **VoiceSessionPublisher** | Bridges session state to SwiftUI without direct singleton mutations |

---

## Behavioral Rules

| Scenario | Behavior |
|---------|---------|
| Wake-word alone | Auto-send on silence detected |
| Push-to-talk alone | Sends immediately on button release |
| Wake-word active + hotkey pressed | Hotkey session **adopts** existing text — does NOT reset it |
| Empty text on release | Dismisses overlay without sending |
| After push-to-talk completes | Cooldown prevents wake-word retriggering |

> "If the overlay is already visible from wake-word and the user presses the hotkey, the hotkey session *adopts* the existing text instead of resetting it."

---

## Session Adoption

The adoption model prevents double-send and lost context:

1. Wake word fires → overlay shows with live transcription
2. User presses push-to-talk hotkey mid-sentence
3. Push-to-talk session **adopts** the current transcription text
4. Releasing the hotkey sends the combined text immediately
5. Cooldown timer prevents the wake word from re-triggering during the send window

---

## Development and Debugging

```bash
# Stream voice overlay logs
sudo log stream --predicate 'subsystem == "ai.openclaw" AND category CONTAINS "voicewake"'
```

### Migration Strategy (for contributors)

The recommended phased refactor approach:
1. Establish `VoiceSessionCoordinator` as the single source of truth
2. Update runtime components to use the coordinator
3. Wire `VoiceSessionPublisher` to the overlay controller
4. Add integration tests covering adoption and cooldown scenarios

---

## Related

- [talk-mode.md](talk-mode.md) — Continuous voice conversation loop
- [voice-wake.md](voice-wake.md) — Wake word configuration and RPC protocol
- [macos-overview.md](macos-overview.md) — macOS platform overview
- [ios-companion.md](ios-companion.md) — iOS voice wake behavior

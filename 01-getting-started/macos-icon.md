# Menu Bar Icon States (macOS)

The OpenClaw macOS app menu bar icon animates to reflect the current system state. Author: steipete.

---

## Icon States

| State | Indicator | Trigger |
|-------|-----------|---------|
| **Idle** | Normal blink + occasional wiggle | Default when no activity |
| **Paused** | `appearsDisabled`; no motion | When gateway/agent is paused |
| **Voice trigger (big ears)** | Ears scale to 1.9×, circular ear holes for readability | Wake word detected |
| **Working** | "Tail/leg scurry" micro-motion (faster leg wiggle + slight offset) | Agent is running (e.g., WebChat agent call) |

---

## Voice Trigger ("Big Ears") Detail

- `AppState.triggerVoiceEars(ttl: nil)` is called when the wake word is heard
- `earBoostActive = true` keeps ears enlarged while the utterance is captured
- After 1s of silence: `stopVoiceEars()` is called and ears return to normal
- Fires only from the in-app voice pipeline (not from external/CLI triggers)

**Wiring point:** Runtime/tester calls `AppState.triggerVoiceEars(ttl: nil)` on trigger and `stopVoiceEars()` after 1s of silence to match the capture window.

---

## Working State Detail

`AppStateStore.shared.setWorking(true/false)` drives the scurry animation. Currently toggled around WebChat agent runs.

**Wiring point:** Call `setWorking(true)` at the start of work spans and `setWorking(false)` in `defer` blocks to avoid stuck animations. Keep spans short.

---

## Shapes & Sizes

- Base icon rendered by `CritterIconRenderer.makeIcon(blink:legWiggle:earWiggle:earScale:earHoles:)`
- Default ear scale: `1.0`; voice boost sets `earScale = 1.9` + `earHoles = true`
- Frame size: 18×18 pt template image rendered into a 36×36 px Retina backing store (no frame change during voice boost)
- Scurry: leg wiggle up to ~1.0 with small horizontal jiggle, additive to idle wiggle

---

## Behavioral Notes

- No external CLI/broker toggle for ears or working state — keep it internal to the app's own signals to avoid accidental flapping
- Keep TTLs short (<10s) so the icon returns to baseline quickly if a job hangs

---

## Related

- [macOS health checks](macos-health.md) — menu bar status dot (green/orange/red) for Gateway health
- [macOS voice overlay](macos-voice-overlay.md) — VoiceSessionCoordinator, session adoption model
- [macOS voice wake](macos-voice-wake.md) — push-to-talk, voice runtime behavior

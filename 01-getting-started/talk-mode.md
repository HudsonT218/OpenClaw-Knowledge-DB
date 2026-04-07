# Talk Mode (Continuous Voice Conversation)

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/talk.md

---

## Overview

Talk mode is a continuous voice conversation loop — speak, get a response read aloud, repeat. It turns OpenClaw into a fully hands-free voice assistant on macOS, iOS, and Android.

**The loop:**
1. Listen for speech
2. Detect a pause → send transcript to the model (main session, via `chat.send`)
3. Wait for the response
4. Speak the reply via the configured Talk provider (`talk.speak`)

---

## Behavior

### macOS

- **Always-on overlay** while Talk mode is enabled
- Three phases: **Listening → Thinking → Speaking**
- On a **short pause** (silence window), the current transcript is sent
- Replies are **written to WebChat** (same as typing — visible in the UI)
- **Interrupt on speech** (default on): if you speak while the assistant is talking, playback stops and the interruption timestamp is noted for the next prompt

### Silence detection

The pause window before sending defaults to:
- **700ms** on macOS and Android
- **900ms** on iOS

Override with `talk.silenceTimeoutMs`.

---

## macOS UI

- **Menu bar toggle**: "Talk" button
- **Config tab**: "Talk Mode" group (voice id + interrupt toggle)
- **Overlay indicators**:
  - **Listening**: cloud pulses with mic level
  - **Thinking**: sinking animation
  - **Speaking**: radiating rings
  - Click cloud: stop speaking
  - Click X: exit Talk mode

---

## Voice Directives in Replies

The assistant can prefix its reply with a **single JSON line** to control voice behavior for that turn:

```json
{ "voice": "<voice-id>", "once": true }
```

Rules:
- First non-empty line only
- Unknown keys are ignored
- `once: true` applies only to the current reply; without `once`, the voice becomes the new default
- The JSON line is stripped before TTS playback

Supported keys:

| Key | Description |
|-----|-------------|
| `voice` / `voice_id` / `voiceId` | Voice identifier |
| `model` / `model_id` / `modelId` | TTS model |
| `speed`, `rate` | Speed (WPM) |
| `stability`, `similarity`, `style` | Voice style params |
| `speakerBoost`, `seed`, `normalize` | ElevenLabs params |
| `lang`, `output_format`, `latency_tier` | Output format |
| `once` | Apply to current reply only |

---

## Configuration

```json5
{
  talk: {
    voiceId: "elevenlabs_voice_id",
    modelId: "eleven_v3",
    outputFormat: "mp3_44100_128",
    apiKey: "elevenlabs_api_key",
    silenceTimeoutMs: 1500,
    interruptOnSpeech: true,
  },
}
```

### Defaults

| Setting | Default | Notes |
|---------|---------|-------|
| `interruptOnSpeech` | `true` | Stop playback when user speaks |
| `silenceTimeoutMs` | platform default | 700ms macOS/Android, 900ms iOS |
| `voiceId` | First ElevenLabs voice | Falls back to `ELEVENLABS_VOICE_ID` / `SAG_VOICE_ID` |
| `modelId` | `eleven_v3` | ElevenLabs model |
| `apiKey` | — | Falls back to `ELEVENLABS_API_KEY` |
| `outputFormat` | `pcm_44100` (macOS/iOS), `pcm_24000` (Android) | Set `mp3_*` to force MP3 streaming |

---

## Platform Notes

- Requires **Speech + Microphone** permissions on all platforms
- Uses `chat.send` against session key `main` — responses go to the main session
- The gateway resolves Talk playback through `talk.speak` using the active Talk provider
- **Android**: falls back to local system TTS when gateway RPC is unavailable
- **Android**: supports `pcm_16000`, `pcm_22050`, `pcm_24000`, `pcm_44100` output formats

### ElevenLabs model-specific notes

- `stability` for `eleven_v3` is validated to `0.0`, `0.5`, or `1.0`; other models accept `0..1`
- `latency_tier` is validated to `0..4` when set

---

## Related

- [Audio Transcription](audio-voice-notes.md) — transcribing voice notes
- [Voice Wake](voice-wake.md) — wake word to trigger Talk mode
- [TTS Guide](../03-optimal-setups/tts-guide.md) — full TTS configuration
- [iOS Companion](ios-companion.md) — voice on iOS
- [Android Companion](android-companion.md) — voice on Android

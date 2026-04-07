# Text-to-Speech (TTS) Guide

**Last Updated**: 2026-04-07 (Session 10 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/tts (scraped directly)

## Overview

OpenClaw can convert outbound replies into audio using ElevenLabs, Microsoft, MiniMax, or OpenAI. It works anywhere OpenClaw can send audio. Auto-TTS is **off by default** — you must enable it in config or via the `/tts` slash command.

---

## Supported Providers

| Provider | API Key Required | Notes |
|----------|-----------------|-------|
| **ElevenLabs** | Yes (`ELEVENLABS_API_KEY` or `XI_API_KEY`) | Primary or fallback; highest quality voices |
| **OpenAI** | Yes (`OPENAI_API_KEY`) | Primary or fallback; also used for auto-summary |
| **Microsoft** | No | Uses Microsoft Edge neural TTS (`node-edge-tts`); best-effort (no SLA/quota) |
| **MiniMax** | Yes (`MINIMAX_API_KEY`) | Primary or fallback; uses T2A v2 API |

**Microsoft note**: The bundled Microsoft implementation uses Microsoft Edge's online neural TTS service. It does not require an API key and is free, but has no published SLA or quota guarantees. For production use, prefer OpenAI or ElevenLabs.

**Legacy alias**: `provider: "edge"` is automatically normalized to `microsoft`.

---

## Enabling TTS

TTS is **disabled by default**. Enable it:

**Via config** (permanent):
```json5
{
  messages: {
    tts: {
      auto: "always",
      provider: "elevenlabs",
    },
  },
}
```

**Via slash command** (current session only):
```
/tts always    # or: /tts on
/tts off
/tts inbound   # only after inbound voice messages
/tts tagged    # only when reply contains [[tts]] tag
/tts status    # see current state + fallback details
```

**Discord note**: `/tts` is a built-in Discord command. OpenClaw registers `/voice` as the native Discord command instead. Text `/tts ...` commands still work.

---

## Auto-TTS Modes

| Mode | Behavior |
|------|---------|
| `off` | No auto-TTS (default) |
| `always` | All replies converted to audio |
| `inbound` | Only replies to inbound voice messages get audio |
| `tagged` | Only replies with `[[tts]]` tags get audio |

**Auto-TTS behavior** — when enabled, OpenClaw:
- Skips TTS if the reply already contains media or a `MEDIA:` directive
- Skips very short replies (< 10 chars)
- Summarizes long replies (using `summaryModel` or primary model) before converting
- Attaches generated audio to the reply

---

## Configuration Reference

### Minimal config (enable + provider)
```json5
{
  messages: {
    tts: {
      auto: "always",
      provider: "elevenlabs",
    },
  },
}
```

### OpenAI primary with ElevenLabs fallback
```json5
{
  messages: {
    tts: {
      auto: "always",
      provider: "openai",
      summaryModel: "openai/gpt-4.1-mini",
      modelOverrides: { enabled: true },
      providers: {
        openai: {
          apiKey: "openai_api_key",
          baseUrl: "https://api.openai.com/v1",
          model: "gpt-4o-mini-tts",
          voice: "alloy",
        },
        elevenlabs: {
          apiKey: "elevenlabs_api_key",
          baseUrl: "https://api.elevenlabs.io",
          voiceId: "voice_id",
          modelId: "eleven_multilingual_v2",
          seed: 42,
          applyTextNormalization: "auto",
          languageCode: "en",
          voiceSettings: {
            stability: 0.5,
            similarityBoost: 0.75,
            style: 0.0,
            useSpeakerBoost: true,
            speed: 1.0,
          },
        },
      },
    },
  },
}
```

### Microsoft primary (no API key needed)
```json5
{
  messages: {
    tts: {
      auto: "always",
      provider: "microsoft",
      providers: {
        microsoft: {
          enabled: true,
          voice: "en-US-MichelleNeural",
          lang: "en-US",
          outputFormat: "audio-24khz-48kbitrate-mono-mp3",
          rate: "+10%",
          pitch: "-5%",
        },
      },
    },
  },
}
```

### MiniMax primary
```json5
{
  messages: {
    tts: {
      auto: "always",
      provider: "minimax",
      providers: {
        minimax: {
          apiKey: "minimax_api_key",
          baseUrl: "https://api.minimax.io",
          model: "speech-2.8-hd",
          voiceId: "English_expressive_narrator",
          speed: 1.0,
          vol: 1.0,
          pitch: 0,
        },
      },
    },
  },
}
```

### Only reply with audio after an inbound voice message
```json5
{ messages: { tts: { auto: "inbound" } } }
```

### Custom limits and preferences path
```json5
{
  messages: {
    tts: {
      auto: "always",
      maxTextLength: 4000,
      timeoutMs: 30000,
      prefsPath: "~/.openclaw/settings/tts.json",
    },
  },
}
```

### Disable Microsoft speech (keep as fallback only)
```json5
{ messages: { tts: { providers: { microsoft: { enabled: false } } } } }
```

---

## Config Fields Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auto` | `off\|always\|inbound\|tagged` | `off` | Auto-TTS mode |
| `provider` | string | auto-detect | Speech provider ID: `elevenlabs`, `microsoft`, `minimax`, `openai` |
| `summaryModel` | string | primary model | Cheap model for auto-summary of long replies (e.g. `openai/gpt-4.1-mini`) |
| `modelOverrides.enabled` | boolean | `true` | Allow model to emit `[[tts:...]]` directives |
| `modelOverrides.allowProvider` | boolean | `false` | Allow model to switch providers via directive |
| `maxTextLength` | integer | — | Hard cap on TTS input (chars); skips audio if exceeded and summary off |
| `timeoutMs` | integer | — | Request timeout (ms) |
| `prefsPath` | string | `~/.openclaw/settings/tts.json` | Path for per-user prefs override |
| `mode` | `final\|all` | `final` | `all` includes tool/block replies in TTS |

### Provider-specific fields

**ElevenLabs** (`providers.elevenlabs.*`):
- `apiKey`, `baseUrl`, `voiceId`, `modelId`
- `voiceSettings.stability`, `.similarityBoost`, `.style` (0..1), `.useSpeakerBoost`, `.speed` (0.5..2.0)
- `applyTextNormalization`: `auto|on|off`
- `languageCode`: ISO 639-1 (e.g. `en`, `de`)
- `seed`: integer 0..4294967295 for best-effort determinism

**OpenAI** (`providers.openai.*`):
- `apiKey`, `baseUrl` (also: `OPENAI_TTS_BASE_URL` env var for OpenAI-compatible endpoints)
- `model` (e.g. `gpt-4o-mini-tts`), `voice` (e.g. `alloy`)

**MiniMax** (`providers.minimax.*`):
- `apiKey`, `baseUrl` (default `https://api.minimax.io`, env: `MINIMAX_API_HOST`)
- `model` (default `speech-2.8-hd`, env: `MINIMAX_TTS_MODEL`)
- `voiceId` (default `English_expressive_narrator`, env: `MINIMAX_TTS_VOICE_ID`)
- `speed`: 0.5..2.0, `vol`: (0, 10], `pitch`: -12..12

**Microsoft** (`providers.microsoft.*`):
- `enabled` (default `true`; no API key)
- `voice` (e.g. `en-US-MichelleNeural`), `lang` (e.g. `en-US`)
- `outputFormat` (e.g. `audio-24khz-48kbitrate-mono-mp3`)
- `rate`, `pitch`, `volume`: percent strings (e.g. `+10%`, `-5%`)
- `saveSubtitles`: write JSON subtitles alongside audio
- `proxy`: proxy URL, `timeoutMs`: timeout override

---

## Output Formats by Channel

| Channel | Format |
|---------|--------|
| Feishu, Matrix, Telegram, WhatsApp | Opus voice message (48kHz / 64kbps) |
| All other channels | MP3 (44.1kHz / 128kbps) |
| MiniMax | MP3 (32kHz, no voice-note format) |
| Microsoft | Uses `outputFormat` config (default: `audio-24khz-48kbitrate-mono-mp3`) |

---

## Auto-TTS Flow

```
Reply → TTS enabled?
  no  → send text
  yes → has media / MEDIA: directive / < 10 chars?
          yes → send text
          no  → length > maxTextLength?
                   no  → TTS → attach audio
                   yes → summary enabled?
                            no  → send text
                            yes → summarize (summaryModel) → TTS → attach audio
```

---

## Model-Driven TTS Directives

When `modelOverrides.enabled: true` (default), the model can emit TTS directives in its reply to control audio behavior per-message. This is required when `auto: "tagged"`.

**Directive format in model reply**:
```
Here you go.
[[tts:voiceId=pMsXgVXv3BLzUgSXRplE model=eleven_v3 speed=1.1]]
[[tts:text]](laughs) Read the song once more.[[/tts:text]]
```

The `[[tts:text]]...[/tts:text]]` block provides expressive text (laughter, singing cues, etc.) that only appears in the audio, not the text reply.

**Available directive keys**:
- `provider` (requires `allowProvider: true`)
- `voice` (OpenAI) or `voiceId` (ElevenLabs/MiniMax)
- `model` (provider model ID)
- `stability`, `similarityBoost`, `style`, `speed`, `useSpeakerBoost`
- `vol` / `volume` (MiniMax)
- `pitch` (MiniMax)
- `applyTextNormalization`, `languageCode`, `seed`

**Disable model overrides entirely**:
```json5
{ messages: { tts: { modelOverrides: { enabled: false } } } }
```

---

## Per-User Preferences

Slash commands write per-user overrides to `prefsPath` (default: `~/.openclaw/settings/tts.json`). Override path via `OPENCLAW_TTS_PREFS` env var.

Stored preference fields:
- `enabled` (current mode)
- `provider` (selected provider)
- `maxLength` (summary threshold; default 1500 chars)
- `summarize` (default `true`)

These override `messages.tts.*` for that host, allowing each user to have their own TTS settings.

---

## Slash Command Reference

```
/tts off              # disable for this session
/tts always           # enable for all replies
/tts inbound          # enable only after voice messages
/tts tagged           # enable only for [[tts]]-tagged replies
/tts on               # alias for /tts always
/tts status           # show current state + fallback/error details
/tts provider openai  # switch provider (stored in prefs)
/tts limit 2000       # set summary threshold (stored in prefs)
/tts summary off      # disable auto-summary for long replies
/tts audio Hello!     # one-shot: generate audio for this text (no mode toggle)
```

`/tts status` shows fallback details:
- **Success**: `Fallback: <primary> -> <used>` plus `Attempts: ...`
- **Failure**: `Error: ...` plus `Attempts: ...`
- **Detailed**: `Attempt details: provider:outcome(reasonCode) latency`

---

## Gateway RPC Methods

| Method | Description |
|--------|-------------|
| `tts.status` | Get current TTS status |
| `tts.enable` | Enable TTS |
| `tts.disable` | Disable TTS |
| `tts.convert` | Convert text to audio |
| `tts.setProvider` | Change active provider |
| `tts.providers` | List available providers |

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `ELEVENLABS_API_KEY` or `XI_API_KEY` | ElevenLabs API key |
| `MINIMAX_API_KEY` | MiniMax API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `OPENAI_TTS_BASE_URL` | Custom OpenAI TTS endpoint (for compatible APIs) |
| `MINIMAX_API_HOST` | Override MiniMax API base URL |
| `MINIMAX_TTS_MODEL` | Override default MiniMax TTS model |
| `MINIMAX_TTS_VOICE_ID` | Override default MiniMax voice |
| `OPENCLAW_TTS_PREFS` | Override path for per-user TTS prefs |

---

## Related

- [media-generation.md](../08-creative-use-cases/media-generation.md) — Overview of all media generation (image, video, music, TTS)
- [music-generation-guide.md](../08-creative-use-cases/music-generation-guide.md) — Music generation deep dive
- [slash-commands-reference.md](slash-commands-reference.md) — Full slash command reference
- [tools-reference.md](tools-reference.md) — All built-in tools

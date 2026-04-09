# Voice and Speech

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/tts
- https://docs.openclaw.ai/nodes/audio
- https://docs.openclaw.ai/nodes/voicewake
- https://docs.openclaw.ai/nodes/talk
- https://docs.openclaw.ai/platforms/mac/voicewake
- https://docs.openclaw.ai/concepts/features

## Overview

OpenClaw has a comprehensive voice stack covering text-to-speech (TTS) output, speech-to-text (STT) input, voice note transcription, talk mode (continuous voice conversation), and wake-word activation. These features span the Gateway-level `messages.tts` configuration, node-level talk mode on mobile and macOS, and the global voice wake system.

Voice capabilities depend on:
1. The **channel** in use (Telegram and WhatsApp send voice messages natively; others vary)
2. The **TTS/STT provider** configured under `messages.tts`
3. Whether **talk mode** is active (continuous voice loop via node apps)
4. Whether **voice wake** is configured (wake-word always-on listening)

---

## Text-to-Speech (TTS)

### Supported Providers

Four providers are built in under `messages.tts`:

| Provider | Config Key | API Key | Notes |
|----------|-----------|---------|-------|
| ElevenLabs | `elevenlabs` | Required | Best quality; most customization |
| OpenAI | `openai` | Required | Reliable; multiple voice presets |
| MiniMax | `minimax` | Required | T2A v2 API |
| Microsoft | `microsoft` | NOT required | Edge neural TTS; hosted service, no SLA |

**Microsoft TTS**: No API key, uses Microsoft endpoints. Best-effort reliability, but free and easy to set up.

### Configuring TTS (`messages.tts`)

```json5
{
  messages: {
    tts: {
      auto: "off",          // "off" | "always" | "inbound" | "tagged"
      mode: "final",        // "final" | "all"
      provider: "openai",   // primary provider; others become fallbacks
      maxTextLength: 4000,  // hard character limit
      timeoutMs: 10000,

      openai: {
        apiKey: "${OPENAI_API_KEY}",
        model: "tts-1",     // "tts-1" | "tts-1-hd"
        voice: "nova"       // alloy | echo | fable | onyx | nova | shimmer
      },

      elevenlabs: {
        apiKey: "${ELEVENLABS_API_KEY}",
        voiceId: "21m00Tcm4TlvDq8ikWAM",
        modelId: "eleven_v3",
        voiceSettings: {
          stability: 0.5,
          similarityBoost: 0.75,
          style: 0.0,
          useSpeakerBoost: true,
          speed: 1.0          // 0.5–2.0
        }
      }
    }
  }
}
```

### Auto Mode Behavior

| Mode | When TTS Runs |
|------|---------------|
| `"off"` | Never (agent must explicitly call tts tool) |
| `"always"` | Every reply is converted to audio |
| `"inbound"` | Only when inbound message was a voice note |
| `"tagged"` | Only when model emits `[[tts:...]]` directive |

Automatic skipping: TTS is bypassed for replies with existing media, text under 10 characters, or when hitting character limits. Long replies trigger summarization before audio generation when a `summaryModel` is configured.

### Model-Driven Voice Overrides

Models can include voice directives in replies (requires `modelOverrides.enabled: true`):

```
[[tts: voice="shimmer", speed=1.2]]
This is the part that will be spoken in a different voice.
[[/tts:text]]
```

Supported directive keys: `voice`, `speed`, `stability`, `model`, `seed`, `once`

The JSON directive is stripped before playback — the user hears only the content.

### Output Audio Formats

| Format | Sample Rate | Bitrate | Use Case |
|--------|-------------|---------|---------|
| Opus | 48 kHz | 64 kbps | Chat platforms (Telegram, Discord) |
| MP3 | 44.1 kHz | 128 kbps | General use |

Format selection is automatic based on channel type and provider capabilities.

### Per-User Preferences

Local TTS preferences override global config per-user:
- Stored at `~/.openclaw/settings/tts.json`
- Fields: `enabled`, `provider`, `summaryEnabled`
- Editable via Control UI or directly

---

## Speech-to-Text (STT) / Voice Note Transcription

### How It Works

When a voice note arrives on a supported channel, OpenClaw:
1. Locates the audio attachment (local path or URL)
2. Downloads if remote
3. Passes to the first eligible model in the configured list
4. Returns transcript text, which populates the `{{Transcript}}` template variable
5. Agent receives the transcribed text as the user's message

### Supported Models and Providers

| Provider | Default Model | Offline | Notes |
|----------|--------------|---------|-------|
| OpenAI | `gpt-4o-mini-transcribe` | No | Default; reliable |
| Groq | (Whisper-based) | No | Fast |
| Deepgram | `nova-3` | No | Fastest cloud option |
| Google/Gemini | (auto) | No | Multimodal |
| Mistral | `Voxtral-mini-latest` | No | European compliance option |
| Whisper (Python CLI) | configurable | Yes | Requires local Python + Whisper install |
| whisper.cpp (`whisper-cli`) | configurable | Yes | Compiled binary, fast on Apple Silicon |
| Sherpa-ONNX (`sherpa-onnx-offline`) | configurable | Yes | Fully offline ONNX models |
| Gemini CLI | `read_many_files` | No | Batch processing mode |

### Configuration

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        maxBytes: 20971520,   // 20 MB per audio file
        timeoutSeconds: 60,
        echoTranscript: true, // send confirmation message with transcript
        scope: {
          default: "all",     // "all" | "direct" | "group" | "room"
          rules: []
        },
        models: [
          "openai/gpt-4o-mini-transcribe",
          "groq/whisper-large-v3"
        ]
      }
    }
  }
}
```

### Group Mention with Voice Notes

When `requireMention: true` is set for a group, voice notes undergo **preflight transcription** before mention checking. This means:
- Voice note arrives → transcribed first → transcript checked for mention → if mention found, sent to agent
- Allows "Hey OpenClaw, ..." in a voice message to satisfy the group mention requirement

### Local Whisper (Fully Offline STT)

```bash
# Python Whisper
pip install openai-whisper
# whisper-cli (compiled)
# sherpa-onnx (ONNX models)
```

Configure local CLI backend:
```json5
{
  tools: {
    media: {
      audio: {
        models: ["whisper-cli/medium"]  // exact model format varies by backend
      }
    }
  }
}
```

---

## Talk Mode (Continuous Voice Conversation)

Talk mode is a continuous voice loop available on macOS, iOS, and Android nodes:

**Flow**: Listen → detect silence → transcribe → send to model → receive response → speak via TTS → repeat

### Configuration

Settings in `~/.openclaw/openclaw.json`:

```json5
{
  talk: {
    provider: "elevenlabs",
    providers: {
      elevenlabs: {
        voiceId: "21m00Tcm4TlvDq8ikWAM",
        voiceAliases: {},
        modelId: "eleven_v3",
        outputFormat: "pcm_24000",
        apiKey: "${ELEVENLABS_API_KEY}"
      }
    },
    silenceTimeoutMs: 700,     // 700ms macOS/Android; 900ms iOS (default)
    interruptOnSpeech: true    // allow interrupting assistant speech
  }
}
```

### Platform-Specific Talk Mode Behavior

**macOS**:
- Always-on overlay while Talk mode is enabled
- Visual phases: Listening → Thinking → Speaking
- Transcript sent after pause window (default 700ms silence)
- Interrupt timestamps noted for next prompt
- Menu bar toggle; click cloud to stop; X to exit
- "Hold Cmd+Fn to talk" (macOS 26+) = push-to-talk hotkey

**iOS**:
- Available in Settings; best-effort when app is not active
- Background audio suspended by iOS — requires foreground
- Falls back to system TTS when `talk.speak` RPC unavailable
- `silenceTimeoutMs`: 900ms default

**Android**:
- Manual microphone toggle in Voice tab (no always-on listening)
- Supports multiple PCM output formats: 16000, 22050, 24000, 44100 Hz
- Falls back to system TTS when `talk.speak` RPC unavailable

### Voice Directives in Talk Mode Replies

Replies can begin with a JSON line to control voice parameters (stripped before playback):

```json
{"voice": "shimmer", "speed": 1.1, "stability": 0.6, "model": "eleven_v3", "seed": 42, "once": true}
```

---

## Voice Wake (Wake-Word Activation)

Always-on wake-word listener that triggers voice capture when the trigger word is detected.

### Architecture

- **Global list**: Wake words are a single global list managed by the Gateway, not per-node
- **Sync**: Changes to the list broadcast immediately to all connected nodes/apps via `voicewake.changed` event
- **Storage**: `~/.openclaw/settings/voicewake.json`

### Supported Platforms

| Platform | Support |
|----------|---------|
| macOS | Full — `VoiceWakeRuntime` |
| iOS | Full — `VoiceWakeManager` |
| Android | Disabled — use manual mic toggle in Voice tab |

### macOS Voice Wake Details

| Parameter | Value |
|-----------|-------|
| Silence detection (speech flowing) | 2.0 seconds |
| Silence detection (only trigger heard) | 5.0 seconds |
| Max session duration | 120 seconds |
| Debounce between sessions | 350 milliseconds |

**Permissions required** (macOS):
- Microphone access
- Speech recognition
- Accessibility / Input Monitoring (for hotkey detection)

**macOS Settings options**:
- Enable/disable toggle
- Language and microphone selection
- Trigger word configuration table
- Sound settings for detection/send events
- Push-to-talk activation (Hold right Option key)

**Known limitation**: Push-to-talk may not work on external keyboards that don't expose the right Option key correctly.

### Managing Wake Words

Wake words are configured via `voicewake.set` (CLI or Control UI). The system normalizes triggers by trimming whitespace and removing empty entries, enforcing count limits for safety.

```bash
# View current wake words
openclaw voicewake get

# Set wake words
openclaw voicewake set "hey openclaw" "ok claw"
```

### Delivery

After wake-word capture, transcripts route to the active Gateway using the app's existing connection, then forward to the last-used channel provider (WhatsApp, Telegram, Discord, or WebChat).

---

## STT Providers (Sending Voice Messages TO OpenClaw)

On channels that support voice messages (Telegram, WhatsApp, iMessage), users can send voice memos directly. OpenClaw will transcribe them before passing to the agent.

```json5
{
  agents: {
    defaults: {
      tools: {
        stt: {
          enabled: true,
          provider: "openai",           // openai | google | deepgram | whisper-local
          model: "whisper-1",
          language: "en",               // ISO 639-1 code; omit for auto-detect
        },
      },
    },
  },
}
```

### STT Providers

| Provider | Config Key | Quality | Offline | Notes |
|----------|-----------|---------|---------|-------|
| OpenAI Whisper | `openai` | Excellent | No | Best default choice |
| Deepgram | `deepgram` | Excellent | No | Fastest; good for real-time |
| Google STT | `google` | Excellent | No | Many languages |
| Azure STT | `azure` | Excellent | No | 85+ languages |
| Whisper Local | `whisper-local` | Excellent | Yes | Requires local Whisper install |
| Vosk | `vosk` | Good | Yes | Lightweight local option |

### Local Whisper (Fully Offline)

```json5
{
  agents: {
    defaults: {
      tools: {
        stt: {
          provider: "whisper-local",
          model: "medium",              // tiny | base | small | medium | large
          device: "cpu",               // cpu | cuda | mps (Apple Silicon)
        },
      },
    },
  },
}
```

> **Performance note (Community-reported)**: On Apple Silicon (M1/M2/M3), `device: "mps"` gives 3-5x speedup over CPU for the `medium` model.

---

## Voice Workflows

### Voice Briefing via Heartbeat

Configure the agent to send a daily audio briefing:

```markdown
# HEARTBEAT.md

## Daily at 8:00am
- Compile today's briefing: weather, calendar, top 3 priorities
- Send as a voice message (use TTS with nova voice)
```

Or via cron:
```json5
{
  gateway: {
    cron: {
      jobs: [
        {
          id: "morning-voice-briefing",
          schedule: "0 8 * * 1-5",
          message: "Give me my morning briefing as a voice message. Use TTS. Keep it under 90 seconds.",
          channel: "telegram",
        },
      ],
    },
  },
}
```

### Voice Replies Toggle

To make the agent always respond with voice instead of text for certain agents:

```json5
{
  agents: {
    list: [
      {
        id: "voice-assistant",
        description: "Always responds with voice messages",
        tools: {
          tts: {
            provider: "openai",
            voice: "shimmer",
            autoReply: true,    // auto-use TTS for all responses (Unconfirmed — check docs)
          },
        },
      },
    ],
  },
}
```

> **Unconfirmed**: The `autoReply` field is community-suggested behavior. Verify against current docs. The reliable approach is to specify it in `AGENT.md`.

### Instructing Voice Behavior via AGENT.md

A more reliable pattern — put voice preferences in the workspace's `AGENT.md`:

```markdown
# AGENT.md

## Communication Style
- When the user sends a voice message, respond with a voice message (use the tts tool)
- For long technical responses, use text. For conversational replies, use voice.
- Use the "nova" voice for TTS.
- Keep voice responses concise — under 60 seconds.
```

---

## Channel-Specific Voice Notes

| Channel | Voice Message Support | Notes |
|---------|----------------------|-------|
| Telegram | Full (send + receive) | Best voice experience; OGG format preferred |
| WhatsApp | Full (send + receive) | Works well; MP3 or OGG |
| iMessage | Receive only (Unconfirmed) | BlueBubbles bridge may have limitations |
| Discord | Receive (via voice channel — Unconfirmed) | Voice channel integration is limited |
| Signal | Receive only | Signal voice note support varies |
| SMS | No | Text only |
| Slack | Receive only | Can transcribe Slack voice memos |

---

## Multi-Language Voice

OpenClaw's STT/TTS stack supports many languages. Configure language preferences:

```json5
{
  agents: {
    defaults: {
      tools: {
        stt: {
          language: "auto",   // auto-detect, or e.g. "fr", "ja", "es"
        },
        tts: {
          provider: "openai",
          voice: "nova",      // OpenAI TTS supports multiple languages with the same voice
        },
      },
    },
  },
}
```

For best multilingual TTS quality, ElevenLabs `eleven_multilingual_v2` is community-recommended.

---

## Privacy Considerations for Voice

- Voice messages sent to cloud STT providers (OpenAI, Google, Deepgram) leave your machine
- For sensitive conversations, use local Whisper (`whisper-local`) for transcription
- TTS audio is generated server-side for cloud providers; use `edge-tts`, `piper`, or `coqui` for local synthesis
- The transcribed text is stored in the session history just like typed messages

---

## Troubleshooting Voice

```bash
# Check if TTS tool is loaded
openclaw tools list | grep tts

# Check if STT tool is loaded
openclaw tools list | grep stt

# Test TTS manually
openclaw tools test tts '{"text": "Hello, this is a test", "voice": "nova"}'

# Check plugin status if using ElevenLabs
openclaw plugins list --status | grep elevenlabs

# View STT transcription errors
openclaw logs --level error | grep -i "transcri\|stt\|whisper"
```

### Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Voice messages not transcribed | STT not configured | Add `tools.stt` to config |
| TTS audio never arrives | TTS provider auth failed | Check API key, run `openclaw doctor` |
| Transcription in wrong language | Language auto-detect failure | Set `stt.language` explicitly |
| Audio quality poor | Low-quality TTS model | Switch to `tts-1-hd` or ElevenLabs |
| Local Whisper slow | Running on CPU | Set `device: "mps"` (Apple Silicon) or `cuda` (NVIDIA) |

---

## Related Topics
- [../07-skills/best-skills.md](../07-skills/best-skills.md) — Skills for voice workflows
- [../03-optimal-setups/plugin-system.md](plugin-system.md) — ElevenLabs plugin setup
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Heartbeat voice briefings
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Managing session size with voice transcripts

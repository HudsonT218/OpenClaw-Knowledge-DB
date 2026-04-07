# Voice Call Plugin

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/voice-call.md

---

## Overview

The **Voice Call plugin** (`@openclaw/voice-call`) enables outbound phone notifications and multi-turn voice conversations through OpenClaw's Gateway. It supports inbound call policies, real-time streaming transcription, and multiple telephony providers.

---

## Installation

```bash
openclaw plugins install @openclaw/voice-call
```

Restart Gateway after installation.

**Local development:**
```bash
PLUGIN_SRC=./path/to/local/voice-call-plugin
openclaw plugins install "$PLUGIN_SRC"
cd "$PLUGIN_SRC" && pnpm install
```

---

## Supported Providers

| Provider | Type | Notes |
|---------|------|-------|
| **Twilio** | Programmable Voice + Media Streams | Requires public webhook URL |
| **Telnyx** | Call Control v2 | Requires public webhook URL |
| **Plivo** | Voice API + XML + GetInput speech | Requires public webhook URL |
| **Mock** | Development/testing | No network required |

---

## Configuration

Under `plugins.entries.voice-call.config`:

```json5
{
  plugins: {
    entries: {
      "voice-call": {
        config: {
          provider: "twilio",           // twilio | telnyx | plivo | mock
          fromNumber: "+15550001234",   // Originating number
          toNumber: "+15559876543",     // Destination number
          serve: {
            port: 3334,                 // Webhook server port
            path: "/voice-webhook"      // Webhook endpoint path
          }
        }
      }
    }
  }
}
```

---

## Provider-Specific Setup

### Twilio

```json5
{
  provider: "twilio",
  accountSid: "AC...",
  authToken: "..."
}
```

### Telnyx

```json5
{
  provider: "telnyx",
  apiKey: "KEY...",
  connectionId: "...",
  publicKey: "..."   // or TELNYX_PUBLIC_KEY env var
}
```

### Plivo

```json5
{
  provider: "plivo",
  authId: "...",
  authToken: "..."
}
```

---

## Inbound Calls

Inbound calls are **disabled by default**. Enable with allowlist policy:

```json5
{
  inboundPolicy: "allowlist",
  allowFrom: ["+15550001234"],
  inboundGreeting: "Hello! How can I help?",
  responseModel: "anthropic/claude-sonnet-4-6",
  responseSystemPrompt: "You are a helpful voice assistant.",
  responseTimeoutMs: 30000
}
```

---

## Streaming Transcription

Real-time transcription during calls. Default uses OpenAI:

```json5
{
  streaming: {
    providers: {
      openai: {
        model: "gpt-4o-transcribe",
        silenceThresholdMs: 800,
        vadThreshold: 0.5
      }
    }
  }
}
```

---

## Text-to-Speech

Leverages core `messages.tts` configuration with plugin-level overrides (deep merge). 

> **Note:** Microsoft speech is ignored for voice calls — telephony requires PCM audio format not available through current Microsoft transport.

Twilio Media Streams uses core TTS. Non-streaming calls default to provider-native voices.

---

## CLI Commands

```bash
# Initiate a call
openclaw voicecall call --to "+1555..." --message "Deployment complete."

# Continue an active call
openclaw voicecall continue --call-id <id> --message "What else do you need?"

# Speak without agent turn
openclaw voicecall speak --call-id <id> --message "Please hold."

# End a call
openclaw voicecall end --call-id <id>

# Get call status
openclaw voicecall status --call-id <id>

# Stream call logs
openclaw voicecall tail

# Measure latency
openclaw voicecall latency

# Expose webhook publicly via Tailscale Funnel
openclaw voicecall expose --mode funnel
```

---

## Agent Tool Integration

The `voice_call` tool is available to agents with these actions:

| Action | Description |
|--------|-------------|
| `initiate_call` | Start an outbound call |
| `continue_call` | Continue an active call with agent response |
| `speak_to_user` | Speak text without agent turn |
| `end_call` | Terminate a call |
| `get_status` | Get call status and metadata |

---

## Gateway RPC Methods

| Method | Description |
|--------|-------------|
| `voicecall.initiate` | Start call |
| `voicecall.continue` | Continue with response |
| `voicecall.speak` | Speak text |
| `voicecall.end` | End call |
| `voicecall.status` | Query status |

---

## Webhook Security

- **Signature verification**: Twilio and Plivo requests are cryptographically verified
- **Replay protection**: Prevents request replay attacks
- **Forwarding header trust**: Configure via `allowedHosts` and `trustedProxyIPs`
- **Pre-auth body limits**: 64 KB / 5 seconds max

---

## Stale Call Management

`staleCallReaperSeconds` terminates calls lacking terminal webhooks (e.g., network issues preventing final callback delivery).

**Recommended:**
- Notify-style flows: 120–300 seconds
- Interactive flows: `maxDurationSeconds` + 30–60 seconds

---

## Performance Tuning

Streaming socket limits:

| Config | Description |
|--------|-------------|
| `maxPendingConnections` | Total unauthenticated pre-start sockets |
| `maxPendingConnectionsPerIp` | Per-IP cap for unauthenticated sockets |
| `maxConnections` | Total open media stream sockets |
| `preStartTimeoutMs` | Socket closure timeout for invalid `start` frames |

---

## Related

- [Talk Mode](../01-getting-started/talk-mode.md)
- [TTS Guide](../03-optimal-setups/tts-guide.md)
- [Community Plugins](community-plugins.md)
- [Plugin Building Guide](plugin-building-guide.md)

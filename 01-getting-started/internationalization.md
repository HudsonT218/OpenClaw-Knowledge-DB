# Internationalization and Multilingual Setup

**Last Updated**: 2026-04-09 (Cycle 13)
**Confidence**: Verified (v2026.4.5 language list) + Community-reported (RTL notes, agent language config)
**Sources**:
- https://blockchain.news/ainews/openclaw-2026-4-5-release-built-in-video-and-music-generation-structured-task-progress-and-multilingual-control-ui-analysis
- https://github.com/openclaw/openclaw/issues/3460
- https://github.com/openclaw/openclaw/issues/2794
- https://x.com/iamlukethedev/status/2040999993457229996

## Overview

OpenClaw v2026.4.5 introduced multilingual Control UI support for 12 languages. The platform itself is English-first, but agents can respond in any language the underlying model supports, and the Control UI can be localized.

---

## Control UI Language Support (v2026.4.5+)

The Control UI (dashboard at `http://localhost:18789`) can be displayed in:

| Language | Code | Notes |
|----------|------|-------|
| English | `en` | Default |
| Simplified Chinese | `zh-CN` | Largest non-English user base |
| Traditional Chinese | `zh-TW` | |
| Brazilian Portuguese | `pt-BR` | |
| German | `de` | |
| Spanish | `es` | |
| Japanese | `ja` | |
| Korean | `ko` | |
| French | `fr` | |
| Turkish | `tr` | |
| Indonesian | `id` | |
| Polish | `pl` | |
| Ukrainian | `uk` | |

### Setting the Control UI Language

The language is set in the browser (locale-based), or via config:

```json5
{
  gateway: {
    controlUi: {
      locale: "zh-CN",   // force a specific language
    },
  },
}
```

If not configured, the Control UI uses the browser's `Accept-Language` header.

---

## Agent Response Language

The agent responds in the language of the conversation by default. To set a preferred response language:

### Method 1: SOUL.md

```markdown
# SOUL.md

You communicate in French (fr-FR). All responses should be in French unless the user explicitly writes in a different language.
```

### Method 2: AGENTS.md

```markdown
# AGENTS.md

Language: Japanese (ja). You are a Japanese-language assistant. Respond in Japanese.
```

### Method 3: System config (per-agent)

```json5
{
  agents: {
    list: [
      {
        id: "japanese-agent",
        persona: {
          language: "ja",
          instruction: "Always respond in Japanese.",
        },
      },
    ],
  },
}
```

---

## Multilingual Channels

OpenClaw channels handle multilingual conversations natively — the underlying model transcribes and responds in the user's language. No special configuration is required for multilingual chat.

For voice channels (Telegram voice, Signal voice), the transcription model should support the target language:

```json5
{
  agents: {
    defaults: {
      transcriptionModel: {
        primary: "openai/whisper-large-v3",   // multilingual by default
      },
    },
  },
}
```

Whisper supports 100+ languages and is the recommended transcription model for multilingual setups.

---

## RTL Language Considerations

RTL (right-to-left) language support (Arabic, Hebrew, Persian) in the Control UI was not included in the v2026.4.5 multilingual launch. Status as of April 2026:

- GitHub issue #3460 tracks i18n/RTL support — open since early development
- RTL layout in the Control UI is **not yet officially supported**
- The agent can still understand and respond in Arabic/Hebrew — the limitation is only in the Control UI rendering

**Workaround for RTL users**: Use a messaging channel (Telegram, WhatsApp) as your primary interface rather than the Control UI. The channel apps handle RTL natively.

---

## Date, Time, and Number Formatting

The agent uses the model's built-in knowledge of locale conventions. For consistent locale-aware formatting in agent outputs:

```markdown
# SOUL.md

When formatting dates, use DD/MM/YYYY format (European standard).
When formatting numbers, use a period as the decimal separator and a comma for thousands.
Monetary amounts should use the euro sign (€) before the amount.
```

For cron schedules and heartbeat, times are always in the server's local timezone unless `activeHours.timezone` is explicitly set.

---

## Translating Persona Files

Persona files (`SOUL.md`, `AGENTS.md`, `USER.md`) should be written in the target language for best results:

```markdown
# SOUL.md (example — Japanese agent)

あなたは「クロー」という名前のAIアシスタントです。
日本語で応答し、丁寧かつ親切なトーンで話します。
```

The agent reads persona files with the same model that handles conversations, so any language the model supports works.

---

## Timezone Configuration for Multilingual/International Setups

When users are in non-local timezones, the heartbeat and cron systems need timezone awareness. The `activeHours.timezone` field accepts IANA timezone identifiers:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        activeHours: {
          start: "08:00",
          end: "22:00",
          timezone: "Asia/Tokyo",   // IANA timezone name
        },
      },
    },
  },
}
```

Common IANA identifiers for major OpenClaw user regions:
| Region | IANA Timezone |
|--------|--------------|
| US Eastern | `America/New_York` |
| US Pacific | `America/Los_Angeles` |
| London | `Europe/London` |
| Paris / Germany | `Europe/Berlin` |
| Beijing / Shanghai | `Asia/Shanghai` |
| Tokyo | `Asia/Tokyo` |
| Seoul | `Asia/Seoul` |
| Mumbai | `Asia/Kolkata` |
| Sydney | `Australia/Sydney` |

---

## Locale-Specific Model Recommendations

Some models perform significantly better in specific languages:

| Language | Recommended Models | Notes |
|----------|--------------------|-------|
| Chinese (Simplified/Traditional) | `together/moonshotai/Kimi-K2.5`, `zai/glm-4.7` | Native Chinese training |
| Japanese | `anthropic/claude-sonnet-4-6`, `google/gemini-1.5-pro` | Strong CJK handling |
| Korean | `anthropic/claude-sonnet-4-6`, `google/gemini-1.5-pro` | Good Korean fluency |
| German/French/Spanish | Any frontier model | Most top models handle European languages well |
| Arabic / Hebrew | `openai/gpt-4.1`, `anthropic/claude-opus-4-6` | Moderate; RTL rendering in Control UI still not supported |
| Local/offline | Qwen2.5 via Ollama | Best local Chinese model; free |

For local inference with Chinese models via Ollama:
```bash
ollama pull qwen2.5:7b
```

Then configure:
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/qwen2.5:7b",
      },
    },
  },
}
```

---

## Community Notes

- Chinese-speaking users are among the fastest-growing OpenClaw communities (Discord has dedicated Chinese channels)
- The v2026.4.5 multilingual Control UI was driven by community requests from Chinese, Japanese, and German users
- LM Studio + Chinese models (Qwen, GLM) is a popular local setup in Asia for privacy-sensitive deployments
- Translation of the official docs is community-driven at https://github.com/openclaw/openclaw (check the `docs/i18n/` directory)
- v2026.4.9 did not add new Control UI languages; the 13-language set from v2026.4.5 remains current as of April 2026
- RTL issue #3460 remains open as of April 2026; no confirmed timeline for fix

---

## Related Topics

- [initial-setup.md](initial-setup.md) — Base setup including timezone config
- [persona-files.md](persona-files.md) — SOUL.md, AGENTS.md, USER.md
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — `activeHours.timezone` field
- [../03-optimal-setups/voice-and-speech.md](../03-optimal-setups/voice-and-speech.md) — Multilingual STT/TTS configuration
- [../06-models/provider-deepdives.md](../06-models/provider-deepdives.md) — LM Studio and local multilingual models
- [../08-creative-use-cases/education-and-learning.md](../08-creative-use-cases/education-and-learning.md) — Language learning use cases

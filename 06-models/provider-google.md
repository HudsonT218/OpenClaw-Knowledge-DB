# Google (Gemini) Provider

**Last Updated**: 2026-04-07 (Session 47)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/google.md (2026-04-07)
- https://docs.openclaw.ai/concepts/model-providers (2026-04-07)

---

## Overview

The Google provider gives OpenClaw access to the **Gemini** model family, including text generation, image/video/music generation, web search via Gemini Grounding, and thinking/reasoning. It is accessed via the `google` provider identifier.

Note: the official docs page is `/providers/google.md`, not `/providers/gemini.md`.

---

## Authentication

Two authentication methods are supported:

### Method 1 — API Key (Recommended)

```bash
# Interactive
openclaw onboard --auth-choice gemini-api-key

# Non-interactive
export GEMINI_API_KEY="AIza..."
# or
export GOOGLE_API_KEY="AIza..."
```

Obtain a key from Google AI Studio (aistudio.google.com).

### Method 2 — Gemini CLI OAuth

Provider ID: `google-gemini-cli`

Uses PKCE flow via the local Gemini CLI installation.

> **Warning:** This is an **unofficial** integration. Some users have reported Google account restrictions after using third-party clients. Review Google's terms of service and use a non-critical account if you choose to proceed. For production, use API key auth.

#### Setup steps

1. Install the Gemini CLI:
   ```bash
   # macOS (Homebrew)
   brew install gemini-cli

   # npm
   npm install -g @google/gemini-cli
   ```

2. Enable the bundled Google plugin:
   ```bash
   openclaw plugins enable google
   ```

3. Log in and set as default:
   ```bash
   openclaw models auth login --provider google-gemini-cli --set-default
   ```
   Or via onboarding:
   ```bash
   openclaw onboard --auth-choice google-gemini-cli
   ```

4. Default model is `google-gemini-cli/gemini-3-flash-preview`.

5. If requests fail after login, set the project env var on the gateway host:
   ```bash
   export GOOGLE_CLOUD_PROJECT="your-project-id"
   # or
   export GOOGLE_CLOUD_PROJECT_ID="your-project-id"
   ```

**Token storage**: tokens are stored in auth profiles on the gateway host (`~/.openclaw/agents/<agentId>/agent/auth-profiles.json`). Do **not** paste client IDs or secrets into `openclaw.json`.

**Response parsing**: Gemini CLI JSON replies are parsed from `response`; usage falls back to `stats`, with `stats.cached` normalized to `cacheRead`.

---

## Models

| Model Ref | Description |
|-----------|-------------|
| `google/gemini-3.1-pro-preview` | Default text model |
| `google/gemini-3.1-flash-image-preview` | Image generation (default) |
| `google/gemini-3-pro-image-preview` | Image generation (pro) |
| `google/veo-3.1-fast-generate-preview` | Video generation (default) |
| `google/lyria-3-clip-preview` | Music generation (clip, default) |
| `google/lyria-3-pro-preview` | Music generation (pro, wav output supported) |

### Manual Config Example

```json5
{
  env: { GEMINI_API_KEY: "AIza..." },
  agents: {
    defaults: {
      model: { primary: "google/gemini-3.1-pro-preview" },
    },
  },
}
```

---

## Supported Capabilities

| Feature | Supported |
|---------|-----------|
| Chat / text generation | Yes |
| Image generation (up to 4 per request) | Yes |
| Image editing (up to 5 input images) | Yes |
| Video generation (text-to-video / image-to-video) | Yes — 4–8 sec |
| Music generation with lyrics/instrumental controls | Yes |
| Image understanding | Yes |
| Audio understanding | Yes |
| Video understanding | Yes |
| Web search via Gemini Grounding | Yes |
| Thinking / reasoning (Gemini 3.1+) | Yes |
| Streaming | Yes |
| Tool calling | Yes |

---

## Advanced Features

### google-gemini-cli is Text-Only

The `google-gemini-cli` provider is a separate text-inference surface only. Image generation, media understanding (image/audio/video), and Gemini Grounding stay on the `google` provider ID, not `google-gemini-cli`.

---

### Prompt Cache Reuse (Direct Gemini Cache)

For direct Gemini API runs (`api: "google-generative-ai"`), OpenClaw forwards a configured `cachedContent` handle to Gemini requests. Both `cachedContent` and legacy `cached_content` are accepted; `cachedContent` wins when both are present.

Configure per-model:

```json5
{
  agents: {
    defaults: {
      models: {
        "google/gemini-2.5-pro": {
          params: {
            cachedContent: "cachedContents/prebuilt-context",
          },
        },
      },
    },
  },
}
```

Gemini cache-hit usage is normalized into OpenClaw `cacheRead` from upstream `cachedContentTokenCount`.

### Thinking Levels

Gemini 3.1+ models support multi-level reasoning. The OpenClaw `/think` directive maps to Gemini's native reasoning controls.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / API key invalid | Verify `GEMINI_API_KEY` or `GOOGLE_API_KEY` is set. Run `openclaw models status` to check auth. |
| Image gen fails | Confirm your plan has image generation entitlements in Google AI Studio. |
| OAuth (Gemini CLI) account restriction | Switch to API key auth (`--auth-choice gemini-api-key`). |
| Daemon process missing key | Add `GEMINI_API_KEY` to `~/.openclaw/.env` for background process access. |

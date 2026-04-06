# Provider Authentication Guide

**Last Updated**: 2026-04-06
**Confidence**: Verified (auth types, profile format) + Community-reported (OAuth flows)
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/gateway/configuration

## Overview

OpenClaw supports three authentication types across its 40+ providers: API key, OAuth browser login, and subscription-routing tokens. Understanding how each works is essential for setting up reliable model failover and avoiding authentication errors.

---

## Authentication Types

| Auth Type | How It Works | Typical Providers |
|-----------|-------------|------------------|
| `api_key` | Static key sent with every request | Anthropic, OpenAI, Groq, Mistral, Google AI Studio, OpenRouter, most cloud providers |
| `oauth` | Browser-based OAuth flow; session token stored locally | Anthropic (Claude Max), OpenAI (ChatGPT subscription) |
| `subscription_token` | Long-lived routing token from a subscription service | GitHub Copilot, Microsoft Copilot |

---

## API Key Authentication

### Setting Keys

API keys can be set in three ways (order of precedence):

**1. Onboarding wizard (recommended)**:
```bash
openclaw onboard
# Follow prompts to enter API keys securely
```

**2. Config file**:
```json5
{
  providers: {
    anthropic: { apiKey: "sk-ant-api03-..." },
    openai:    { apiKey: "sk-proj-..." },
    groq:      { apiKey: "gsk_..." },
    google:    { apiKey: "AIza..." },
  },
}
```

**3. Environment variables**:
```bash
export OPENCLAW_ANTHROPIC_API_KEY="sk-ant-..."
export OPENCLAW_OPENAI_API_KEY="sk-proj-..."
export OPENCLAW_GROQ_API_KEY="gsk_..."
```

Environment variables override config file values.

### Key Storage Location

When set via onboarding, keys are stored in:
```
~/.openclaw/credentials/
├── anthropic.json
├── openai.json
├── groq.json
└── ...
```

```bash
# Verify credentials directory is secure
chmod 700 ~/.openclaw/credentials/
```

---

## OAuth Authentication

### How OAuth Works in OpenClaw

When you authenticate with OAuth (e.g., Claude Max, ChatGPT subscription), OpenClaw opens a browser window for you to log in to the provider. After successful login, the OAuth token is stored in `~/.openclaw/credentials/` and automatically refreshed.

### Setting Up OAuth

```bash
# Run the OAuth flow for a provider
openclaw auth login anthropic-oauth

# Or via onboarding
openclaw onboard
# Select "Claude Max subscription" when prompted for Anthropic auth type
```

### OAuth vs API Key: Which to Use

| Situation | Use OAuth | Use API Key |
|-----------|----------|------------|
| You have Claude Max/ChatGPT subscription | Yes | No (you don't have an API key) |
| You need pay-per-token billing | No | Yes |
| You want rate limit independence | No | Yes |
| Cost optimization (subscriptions are flat-rate) | Yes | No |

### OAuth "Looks Lost" Issue

If you have both OAuth and API key for the same provider, the failover round-robin can alternate between them, creating inconsistent behavior. Fix by pinning the preferred auth type:

```json5
{
  auth: {
    profiles: [
      { provider: "anthropic", id: "oauth", type: "oauth" },
      { provider: "anthropic", id: "api", type: "api_key", key: "sk-..." },
    ],
    order: {
      anthropic: ["anthropic:oauth"],  // always try OAuth first, skip API key
    },
  },
}
```

---

## Multiple Auth Profiles (Failover)

The most resilient setup: multiple API keys (or mixed OAuth + API key) for each provider, with explicit rotation order.

### Config Format

```json5
{
  auth: {
    profiles: [
      // Anthropic: two API keys
      { provider: "anthropic", id: "key1", type: "api_key", key: "sk-ant-key1..." },
      { provider: "anthropic", id: "key2", type: "api_key", key: "sk-ant-key2..." },

      // OpenAI: OAuth subscription + API key fallback
      { provider: "openai", id: "chatgpt-oauth", type: "oauth" },
      { provider: "openai", id: "api-key", type: "api_key", key: "sk-proj-..." },

      // Groq: single key
      { provider: "groq", id: "groq-main", type: "api_key", key: "gsk_..." },
    ],
    order: {
      // Anthropic: try key1 first, then key2
      anthropic: ["anthropic:key1", "anthropic:key2"],
      // OpenAI: try OAuth first (free tier), fall back to paid API
      openai: ["openai:chatgpt-oauth", "openai:api-key"],
    },
  },
}
```

### Session Stickiness

OpenClaw "pins" the chosen auth profile per session to keep provider caches warm. This is called session stickiness:

- Profile is selected at session start
- Stays on that profile for the entire session
- Only rotates when: session resets (`/new`), compaction runs, or profile enters cooldown

**Why it matters for cost**: Provider prompt caching (Anthropic, OpenAI) is only effective when consecutive requests use the same model/auth combination. Session stickiness ensures you benefit from caching across a long conversation.

---

## Provider-Specific Authentication Notes

### Anthropic

```json5
{
  providers: {
    anthropic: { apiKey: "sk-ant-api03-..." },
  },
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: {
            context1m: false,  // disable 1M context if you see 429 errors
          },
        },
      },
    },
  },
}
```

**`context1m` flag**: Enables routing to Anthropic's 1M context tier. Only works with eligible credentials (Claude Max or high-tier API accounts). If you see Anthropic 429 errors referencing "long context" or "1M", set `context1m: false`.

### OpenAI

```json5
{
  providers: {
    openai: {
      apiKey: "sk-proj-...",
      // Optional: specify org ID for multi-org accounts
      organization: "org-...",
    },
  },
}
```

**Codex/ChatGPT OAuth**: When set up via OAuth, OpenClaw can route through your ChatGPT subscription, accessing models like `o3`, `o4-mini`, and `codex` without pay-per-token charges.

### Google (Gemini)

```json5
{
  providers: {
    google: {
      apiKey: "AIza...",  // Google AI Studio API key
    },
  },
}
```

Or via Google Cloud:
```json5
{
  providers: {
    vertex: {
      project: "your-project-id",
      location: "us-central1",
      // Uses Application Default Credentials (gcloud auth application-default login)
    },
  },
}
```

### Groq

```json5
{
  providers: {
    groq: {
      apiKey: "gsk_...",
    },
  },
}
```

Groq is notable for its high throughput. Use it as a last-resort fallback for fast, cheap responses when primary models are rate-limited.

### OpenRouter

```json5
{
  providers: {
    openrouter: {
      apiKey: "sk-or-v1-...",
    },
  },
}
```

OpenRouter provides access to hundreds of models through a single API key. Use `openclaw models list --scan-openrouter-free` to enumerate currently free models for your fallback chain.

### Ollama (Local Models)

```json5
{
  providers: {
    ollama: {
      baseUrl: "http://localhost:11434",  // default Ollama port
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
      },
    },
  },
}
```

No API key needed — Ollama runs locally. Ensure the Ollama daemon is running before starting OpenClaw.

### LM Studio

```json5
{
  providers: {
    lmstudio: {
      baseUrl: "http://localhost:1234/v1",  // LM Studio OpenAI-compatible endpoint
    },
  },
}
```

---

## Checking Auth Status

```bash
# Show all configured auth profiles
openclaw auth list

# Show auth status (tokens redacted automatically)
openclaw status --all

# Test a specific provider
openclaw auth test anthropic

# Check for expired OAuth tokens
openclaw auth refresh --all

# Re-run OAuth flow for a provider
openclaw auth login <provider>
```

---

## Cooldowns and Rate Limits

When a provider returns a rate limit error (429), OpenClaw enters that auth profile into a "cooldown" period. During cooldown:

- The profile is skipped in the rotation
- The next profile in `auth.order` is tried
- If all profiles are in cooldown: a `FallbackSummaryError` is thrown with the soonest cooldown expiry time

```bash
# View current cooldown status
openclaw auth cooldowns

# Clear a cooldown manually (if rate limit was transient)
openclaw auth cooldowns clear anthropic:key1
```

---

## Auth Error Reference

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Wrong or revoked API key | Re-enter key via `openclaw onboard` |
| `429 Too Many Requests` | Rate limit hit | Cooldown auto-applies; add more auth profiles |
| `FallbackSummaryError` | All profiles in cooldown | Wait for soonest cooldown expiry; add more keys |
| `OAuth token expired` | OAuth session expired | Run `openclaw auth refresh anthropic-oauth` |
| `context1m: ineligible` | Account not eligible for 1M context | Set `params.context1m: false` |
| `"model is not allowed"` | API key lacks permission for that model | Check provider account tier |

---

## Related Topics
- [multi-model-setups.md](multi-model-setups.md) — Failover chain configuration
- [model-routing.md](model-routing.md) — How models are selected
- [../04-security/api-key-management.md](../04-security/api-key-management.md) — Key security
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Auth error fixes

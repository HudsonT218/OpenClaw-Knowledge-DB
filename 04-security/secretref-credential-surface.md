# SecretRef Credential Surface

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/secretref-credential-surface.md (2026-04-07)

---

## Overview

The SecretRef credential surface defines which credentials OpenClaw supports as user-supplied secrets (via `env:`, `file:`, or `exec:` providers). Only **user-supplied credentials that OpenClaw does not mint or rotate** are in scope.

**Out of scope:** Runtime-minted credentials, OAuth refresh tokens, rotating session artifacts.

For setup instructions see [Secrets Management](secrets-management.md).

---

## Scope Boundaries

| In Scope | Out of Scope |
|----------|-------------|
| API keys (all model providers) | Gmail push notification tokens |
| Channel bot tokens | Discord webhook thread binding IDs |
| Gateway auth tokens/passwords | WhatsApp session credentials (managed by baileys) |
| Webhook signing secrets | All OAuth durable materials (refresh tokens, PKCE) |
| Skills/tool API keys | Claude CLI session credentials |
| TLS certificates and keys | Runtime-generated device tokens |

---

## Supported Credential Categories

### Model Provider Credentials (~30+ keys)

API keys and custom headers for all bundled providers:

```
env.ANTHROPIC_API_KEY, env.OPENAI_API_KEY, env.GEMINI_API_KEY,
env.GROQ_API_KEY, env.MISTRAL_API_KEY, env.DEEPSEEK_API_KEY,
env.XAI_API_KEY, env.TOGETHER_API_KEY, env.OPENROUTER_API_KEY,
env.FIREWORKS_API_KEY, env.NVIDIA_API_KEY, env.HUGGINGFACE_HUB_TOKEN,
env.QWEN_API_KEY, env.VOLCENGINE_API_KEY, env.VENICE_API_KEY,
env.ARCEEAI_API_KEY, env.STEPFUN_API_KEY, env.CHUTES_API_KEY,
env.SGLANG_API_KEY, env.QIANFAN_API_KEY, env.RUNWAY_API_KEY,
env.AI_GATEWAY_API_KEY, env.CLOUDFLARE_AI_GATEWAY_API_KEY,
env.PERPLEXITY_API_KEY, ... (all ~35 providers)
```

### Communication Channel Credentials

```
env.TELEGRAM_BOT_TOKEN
env.SLACK_BOT_TOKEN, env.SLACK_APP_TOKEN, env.SLACK_SIGNING_SECRET
env.DISCORD_BOT_TOKEN
env.MATRIX_ACCESS_TOKEN, env.MATRIX_PASSWORD
env.MATTERMOST_TOKEN, env.MATTERMOST_WEBHOOK_SECRET
env.IRC_SASL_PASSWORD, env.IRC_NICKSERV_PASSWORD
env.ZALO_API_KEY
channels.feishu.appSecret, channels.feishu.encryptKey, channels.feishu.verificationToken
channels.msteams.appPassword
channels.nextcloud-talk.webhookSecret
```

### Skills and Web Search Tool Keys

```
plugins.entries.brave.config.webSearch.apiKey
plugins.entries.exa.config.webSearch.apiKey
plugins.entries.firecrawl.config.webSearch.apiKey
plugins.entries.perplexity.config.webSearch.apiKey
plugins.entries.tavily.config.webSearch.apiKey
plugins.entries.searxng.config.webSearch.apiKey
```

### TLS / Proxy Credentials

```
gateway.tls.key, gateway.tls.cert, gateway.tls.ca
models.providers.<name>.tls.key, .cert, .ca
```

### Gateway Credentials

```
env.OPENCLAW_GATEWAY_TOKEN
env.OPENCLAW_GATEWAY_PASSWORD
gateway.remote.token, gateway.remote.password
```

### Webhook and Cron Credentials

```
cron.jobs[*].delivery.webhook.token
channels.webhook.token
```

---

## Auth Profile Credentials

Credentials in `auth-profiles.json` can use SecretRefs **unless** OAuth mode is active for the same profile ID. OAuth and SecretRef are mutually exclusive per profile.

---

## Key Technical Notes

- SecretRef **markers** (e.g., `${env:ANTHROPIC_API_KEY}`) are stored in generated config, not actual secret values.
- Web search supports explicit `apiKey` via SecretRef or auto-detection from environment.
- When a credential is not in scope (e.g., WhatsApp), it cannot be managed via SecretRef — use platform-native credential storage.

---

## Related

- [Secrets Management](secrets-management.md)
- [API Key Management](api-key-management.md)
- [Gateway Authentication](../03-optimal-setups/gateway-authentication.md)

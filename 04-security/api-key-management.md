# API Key Management

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover (referenced)

## Overview

OpenClaw supports multiple model providers, each requiring API keys or OAuth tokens. Keys are stored in `~/.openclaw/credentials/` and are auto-redacted from logs.

## Supported Auth Methods

| Method | Providers |
|--------|-----------|
| API Key | Anthropic, OpenAI, Google, most providers |
| OAuth (subscription routing) | OpenAI (ChatGPT/Codex), GitHub Copilot |
| Auth profile rotation | Multiple keys per provider for failover |

## Setting API Keys

### Via Onboarding (Recommended)

```bash
openclaw onboard
```

The wizard prompts for keys and stores them securely.

### Via CLI

```bash
# Set an API key for a provider
openclaw config set providers.anthropic.apiKey "sk-ant-..."

# Remove a key
openclaw config unset providers.anthropic.apiKey
```

### Via Direct Config

```json5
// ~/.openclaw/openclaw.json
{
  providers: {
    anthropic: {
      apiKey: "sk-ant-...",
    },
    openai: {
      apiKey: "sk-...",
    },
  },
}
```

> Note: Prefer the CLI method over direct editing to avoid syntax errors.

## Where Keys Are Stored

```
~/.openclaw/credentials/
├── anthropic-key.json
├── openai-key.json
├── <channel>-pairing.json
└── <channel>-allowFrom.json
```

Protect these files:
```bash
chmod 700 ~/.openclaw/credentials/
```

## Auth Profile Rotation (Multiple Keys)

OpenClaw supports multiple auth profiles per provider for failover/rotation:

```json5
{
  providers: {
    anthropic: {
      profiles: [
        { id: "primary", apiKey: "sk-ant-primary..." },
        { id: "backup", apiKey: "sk-ant-backup..." },
      ],
    },
  },
}
```

On rate limit or auth failure, OpenClaw rotates to the next profile before moving to a fallback model. See: `docs.openclaw.ai/concepts/model-failover`

## OAuth Subscriptions (ChatGPT/Codex)

For routing via your ChatGPT or GitHub Copilot subscription:

```bash
openclaw onboard
# Select OpenAI (OAuth) during setup
```

This allows OpenClaw to use your existing subscription as an API endpoint without needing a separate API key.

Community note:
> "I had my claw bot setup a proxy to route my CoPilot subscription as a API endpoint so now it runs on that." — @jonahships_

## Security Best Practices

1. Never commit `~/.openclaw/openclaw.json` to git (it may contain inline keys)
2. Never commit `~/.openclaw/credentials/` to git
3. Use minimum-permission API keys where possible
4. Rotate keys periodically
5. Use `openclaw status --all` to verify tokens are redacted in shared reports
6. If a key is compromised, revoke it at the provider first, then remove from OpenClaw:
   ```bash
   openclaw config unset providers.anthropic.apiKey
   ```

## Add to .gitignore

```bash
# Add to global gitignore
echo "~/.openclaw/" >> ~/.gitignore_global
git config --global core.excludesfile ~/.gitignore_global
```

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security checklist
- [../06-models/model-comparison.md](../06-models/model-comparison.md) — Provider comparison
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Failover configuration

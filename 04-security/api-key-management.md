# API Key Management

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover (referenced)
- https://docs.openclaw.ai/channels/pairing

## Overview

OpenClaw supports multiple model providers, each requiring API keys or OAuth tokens. Keys are stored in `~/.openclaw/credentials/` and are auto-redacted from logs. This guide covers how to set, manage, and secure all credentials — including the differences between API key providers and subscription-based OAuth providers.

---

## Supported Auth Methods

| Method | Providers | Notes |
|--------|-----------|-------|
| API Key | Anthropic, OpenAI, Google, Groq, DeepSeek, Mistral, and most others | Stored in credentials dir |
| OAuth (subscription routing) | OpenAI (ChatGPT/Codex), GitHub Copilot, Anthropic Claude Pro, Google Gemini | Routes through existing subscription |
| Auth profile rotation | Multiple keys per provider for failover | Configured under `auth.profiles` |
| AWS credentials | Amazon Bedrock | Uses `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY`, or IAM role |
| Environment variables | Any | `"${env:MY_KEY}"` syntax in config |

---

## Setting API Keys

### Via Onboarding (Recommended)

```bash
openclaw onboard
```

The interactive wizard prompts for keys and stores them securely. Run this initially and whenever you add a new provider.

### Via CLI

```bash
# Set an API key for a provider
openclaw config set providers.anthropic.apiKey "sk-ant-..."

# Set multiple providers
openclaw config set providers.openai.apiKey "sk-..."
openclaw config set providers.google.apiKey "AIza..."
openclaw config set providers.groq.apiKey "gsk_..."
openclaw config set providers.deepseek.apiKey "sk-..."

# Remove a key
openclaw config unset providers.anthropic.apiKey

# Verify without exposing the key
openclaw models status   # shows auth status per provider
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
    google: {
      apiKey: "AIza...",
    },
  },
}
```

> Note: Prefer the CLI method over direct editing to avoid syntax errors. If you do edit directly, run `openclaw doctor` after to validate.

### Via Environment Variables (Best for Security)

Store keys in environment variables rather than the config file:

```json5
{
  providers: {
    anthropic: {
      apiKey: "${env:ANTHROPIC_API_KEY}",
    },
    openai: {
      apiKey: "${env:OPENAI_API_KEY}",
    },
  },
}
```

Then export in your shell profile (`~/.zshrc` / `~/.bashrc`):
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export OPENAI_GROQ_KEY="gsk_..."
```

**Advantage**: Keys never appear in the config file — no risk of accidentally committing them to git.

---

## Where Keys Are Stored

```
~/.openclaw/credentials/
├── anthropic-key.json
├── openai-key.json
├── google-key.json
├── <channel>-pairing.json           # Pairing codes pending approval
├── <channel>-allowFrom.json         # Approved sender allowlist (default account)
└── <channel>-<accountId>-allowFrom.json  # Approved sender allowlist (named account)
```

Protect the entire credentials directory:
```bash
chmod 700 ~/.openclaw/credentials/
chmod 600 ~/.openclaw/credentials/*.json
```

---

## OAuth Subscriptions (ChatGPT/Codex/Copilot)

For routing via your existing AI subscriptions:

```bash
openclaw onboard
# Select the OAuth-based provider during setup:
# - OpenAI (ChatGPT Plus/Pro)
# - OpenAI (Codex)
# - GitHub Copilot
# - Anthropic (Claude Pro/Max)
# - Google (Gemini)
```

This allows OpenClaw to use your existing subscription as an API endpoint without a separate API key. The OAuth token is stored in credentials dir and auto-refreshed.

```json5
// After OAuth setup, use the subscription model:
{
  agents: {
    defaults: {
      model: {
        primary: "openai/gpt-5.4",    // routes via ChatGPT Plus OAuth
        fallbacks: [
          "anthropic/claude-sonnet-4-6",  // routes via Claude Pro OAuth (if set up)
          "openai/gpt-4o-mini",            // falls back to direct API
        ],
      },
    },
  },
}
```

Community note:
> "I had my claw bot setup a proxy to route my CoPilot subscription as a API endpoint so now it runs on that." — @jonahships_

**Rate limiting note**: Subscription routing is subject to the provider's rate limits. ChatGPT Plus has usage limits per period; if they're hit, OpenClaw will automatically fall back to the next model in the chain.

---

## Auth Profile Rotation (Multiple Keys)

OpenClaw supports multiple auth profiles per provider for failover and load distribution. When one profile hits a rate limit, it enters cooldown and OpenClaw moves to the next profile.

```json5
{
  providers: {
    anthropic: {
      profiles: [
        { id: "primary",  apiKey: "sk-ant-primary..." },
        { id: "backup",   apiKey: "sk-ant-backup..." },
        { id: "personal", apiKey: "sk-ant-personal..." },
      ],
    },
  },
}
```

Or using environment variables to keep keys out of config files:

```json5
{
  providers: {
    anthropic: {
      profiles: [
        { id: "primary",  apiKey: "${env:ANTHROPIC_KEY_PRIMARY}" },
        { id: "backup",   apiKey: "${env:ANTHROPIC_KEY_BACKUP}" },
      ],
    },
  },
}
```

**Rotation order within a provider**:
1. OAuth profiles first (before API keys)
2. Then sorted by `lastUsed` (oldest used first = natural round-robin)
3. Cooldown/disabled profiles moved to end (ordered by soonest expiry)

See [../06-models/model-routing.md](../06-models/model-routing.md) for the full auth profile selection algorithm.

---

## Amazon Bedrock Credentials

Bedrock uses AWS credentials rather than API keys:

### Method 1: Environment Variables (Recommended)
```bash
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"
```

### Method 2: AWS Credentials File
```ini
# ~/.aws/credentials
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
region = us-east-1
```

### Method 3: IAM Role (Best for EC2/ECS/Lambda)
No credentials needed — the service role is automatically detected. This is the recommended approach for cloud deployments.

**Required IAM permissions for Bedrock**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": "arn:aws:bedrock:*::foundation-model/anthropic.claude-*"
    }
  ]
}
```

**OpenClaw config for Bedrock**:
```json5
{
  providers: {
    bedrock: {
      region: "us-east-1",    // must match region where models are enabled
    },
  },
}
```

---

## Channel Bot Token Management

Channel tokens (Telegram bot token, Discord bot token, etc.) are different from model API keys but equally sensitive:

```
~/.openclaw/credentials/
├── telegram-pairing.json    # pairing state
└── telegram-allowFrom.json  # approved senders
```

The actual bot token lives in the config:
```json5
{
  channels: {
    telegram: {
      botToken: "${env:TELEGRAM_BOT_TOKEN}",  // use env var, never hardcode
    },
  },
}
```

**Telegram bot token best practices**:
1. Use `@BotFather` to create the bot and get the token
2. Never share the token — anyone with it can receive your messages and send messages as your bot
3. If compromised: immediately revoke via `@BotFather` → `/revoke`, then update your config
4. Use `${env:}` syntax to keep tokens out of config files

**Discord bot token best practices**:
1. Discord Developer Portal → Your App → Bot → Reset Token to revoke and regenerate
2. Use minimum required intents (avoid "Message Content Intent" unless needed)
3. Restrict the bot to specific servers/channels where possible

---

## Key Security Best Practices

1. **Never commit credentials to git** — add to `.gitignore`:
   ```bash
   echo "~/.openclaw/" >> ~/.gitignore_global
   git config --global core.excludesfile ~/.gitignore_global
   ```

2. **Use `${env:}` syntax** for all keys — keeps them out of config files:
   ```json5
   { apiKey: "${env:ANTHROPIC_API_KEY}" }
   ```

3. **Use minimum-permission API keys** where possible:
   - Anthropic: no scope control yet; use with care
   - OpenAI: Organization API key restrictions via dashboard
   - Google: API key restrictions by IP or referrer

4. **Rotate keys periodically** — set a calendar reminder every 90 days

5. **Use `openclaw status --all` for safe sharing** — tokens are auto-redacted:
   ```bash
   openclaw status --all   # safe to paste in support tickets
   ```

6. **If a key is compromised**, revoke at the provider first, then remove from OpenClaw:
   ```bash
   # Revoke at provider (Anthropic: console.anthropic.com/settings/keys)
   
   # Then remove from OpenClaw
   openclaw config unset providers.anthropic.apiKey
   openclaw gateway restart
   ```

7. **Separate keys for production vs. development** — use different API keys so you can revoke dev keys without affecting production agents.

---

## Key Rotation Procedure

For planned rotation without service interruption:

```bash
# Step 1 — Add the new key as a second profile
openclaw config set providers.anthropic.profiles[1].apiKey "sk-ant-new..."
openclaw config set providers.anthropic.profiles[1].id "new-primary"

# Step 2 — Restart and verify the new key works
openclaw gateway restart
openclaw models status    # check auth status for anthropic

# Step 3 — Remove the old key
openclaw config unset providers.anthropic.profiles[0]

# Step 4 — Or update the primary key directly
openclaw config set providers.anthropic.apiKey "sk-ant-new..."
openclaw gateway restart
```

---

## Verifying Key Status

```bash
# Check auth status for all providers
openclaw models status

# Detailed status including profile breakdown
openclaw status --all

# Check logs for auth events
openclaw logs | grep -i "auth\|401\|403\|credentials"
```

The `openclaw models status` output shows:
- Provider name
- Auth status (ok, failed, cooldown)
- Which profile is currently active
- Cooldown expiry time (if in cooldown)

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security checklist
- [network-security.md](network-security.md) — Network security for the Gateway
- [access-control.md](access-control.md) — Channel pairing and access control
- [../06-models/model-comparison.md](../06-models/model-comparison.md) — Provider comparison
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Failover configuration
- [../06-models/model-routing.md](../06-models/model-routing.md) — Auth profile selection algorithm

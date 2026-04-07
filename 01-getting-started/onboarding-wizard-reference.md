# Onboarding Wizard Reference

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/wizard-cli-reference.md (2026-04-07)
- https://docs.openclaw.ai/start/wizard-cli-automation.md (2026-04-07)
- https://docs.openclaw.ai/reference/wizard.md (2026-04-07)

---

## Overview

`openclaw onboard` is the interactive wizard that guides you through OpenClaw setup. This reference covers the wizard's detailed steps, all non-interactive flags, and provider-specific configuration examples.

---

## Local Mode Wizard Steps

### Step 0: Existing Config Detection

The wizard checks for `~/.openclaw/openclaw.json`. Options:
- **Keep** — proceed with existing config
- **Modify** — adjust specific sections
- **Reset** — remove config before reconfiguring

```bash
# Reset defaults to: config + credentials + sessions
openclaw onboard --reset

# Full reset (includes workspace):
openclaw onboard --reset-scope full
```

> The wizard does **not** wipe anything unless you explicitly choose **Reset** or pass `--reset`.

### Step 1: Model & Authentication

Provider options:

| Provider | Auth Method |
|----------|-------------|
| Anthropic | API key (reuses `ANTHROPIC_API_KEY` if present) |
| OpenAI | Codex subscription (OAuth) or API key |
| xAI/Grok | API key |
| Ollama | Auto-discovery or cloud mode |
| MiniMax | API key |
| StepFun | API key |
| Moonshot/Kimi | API key |
| Vercel AI Gateway | Config |
| Cloudflare AI Gateway | Config |
| Synthetic | No credentials needed |
| Custom (OpenAI-compatible) | API key + base URL |
| Custom (Anthropic-compatible) | API key + base URL |
| Skip | No auth configured yet |

Keys store as plaintext or environment-backed SecretRef:
```bash
# Store as plaintext
--anthropic-api-key "$ANTHROPIC_API_KEY"

# Store as SecretRef reference
--secret-input-mode ref --anthropic-api-key-ref-env ANTHROPIC_API_KEY
```

### Step 2: Workspace Configuration

Default: `~/.openclaw/workspace`

Seeds bootstrap files: `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`, `BOOTSTRAP.md`.

### Step 3: Gateway Settings

| Setting | Default |
|---------|---------|
| Port | 18789 |
| Bind | loopback |
| Auth mode | token |
| Tailscale | disabled |

Store gateway token as plaintext or SecretRef:
```bash
--gateway-token-ref-env OPENCLAW_GATEWAY_TOKEN
```

> `--gateway-token` and `--gateway-token-ref-env` cannot be used together.

### Step 4: Channel Integration

| Channel | Notes |
|---------|-------|
| WhatsApp | QR code login; DMs default to pairing mode |
| Telegram | Bot token |
| Discord | Bot token |
| Google Chat | Service account |
| Mattermost | Token |
| Signal | signal-cli required |
| BlueBubbles | Server URL + password |
| iMessage | macOS only; legacy imsg RPC |

DM security defaults: `dmPolicy: "pairing"` — approve via:
```bash
openclaw pairing approve <channel> <code>
```

### Step 5: Web Search Provider

Providers available: Brave, DuckDuckGo, Tavily, Perplexity, Exa, others.

Reconfigure later:
```bash
openclaw configure --section web
```

### Step 6: Daemon Installation

| Platform | Method |
|----------|--------|
| macOS | LaunchAgent |
| Linux / WSL2 | systemd user unit |
| Windows | Scheduled Task + Startup folder fallback |

Runtime: Node (recommended for gateway).

### Step 7: Health Check & Skills

Verifies gateway health and offers skill installation with npm/pnpm/bun.

---

## Non-Interactive Mode

Use `--non-interactive` for scripted deployments:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice apiKey \
  --anthropic-api-key "$ANTHROPIC_API_KEY"
```

> Use `--non-interactive` instead of `--json` for scripted flows.

### Baseline Example

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice apiKey \
  --anthropic-api-key "$ANTHROPIC_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback \
  --install-daemon \
  --runtime node
```

---

## Provider-Specific Non-Interactive Examples

### OpenAI

```bash
openclaw onboard --non-interactive \
  --auth-choice apiKey \
  --openai-api-key "$OPENAI_API_KEY"
```

### Gemini (Google)

```bash
openclaw onboard --non-interactive \
  --auth-choice apiKey \
  --gemini-api-key "$GEMINI_API_KEY"
```

### Z.AI

```bash
openclaw onboard --non-interactive \
  --auth-choice apiKey \
  --zai-api-key "$ZAI_API_KEY"
```

### Vercel AI Gateway

```bash
openclaw onboard --non-interactive \
  --auth-choice vercel-ai-gateway \
  --vercel-api-key "$VERCEL_AI_GATEWAY_KEY"
```

### Cloudflare AI Gateway

```bash
openclaw onboard --non-interactive \
  --auth-choice cloudflare-ai-gateway \
  --cloudflare-api-key "$CLOUDFLARE_AI_GATEWAY_KEY"
```

### Moonshot/Kimi

```bash
openclaw onboard --non-interactive \
  --auth-choice apiKey \
  --moonshot-api-key "$MOONSHOT_API_KEY"
```

### Mistral

```bash
openclaw onboard --non-interactive \
  --auth-choice apiKey \
  --mistral-api-key "$MISTRAL_API_KEY"
```

### Ollama (Local)

```bash
openclaw onboard --non-interactive \
  --auth-choice ollama \
  --ollama-base-url "http://localhost:11434"
```

### Synthetic (No credentials)

```bash
openclaw onboard --non-interactive \
  --auth-choice synthetic
```

### OpenCode CLI

```bash
openclaw onboard --non-interactive \
  --auth-choice opencode
```

### Custom Provider (OpenAI-compatible)

```bash
openclaw onboard --non-interactive \
  --auth-choice custom-api-key \
  --custom-base-url "https://api.example.com/v1" \
  --custom-model-id "my-model" \
  --custom-api-key "$CUSTOM_API_KEY" \
  --custom-provider-id "myProvider" \
  --custom-compatibility openai
```

### Custom Provider (Anthropic-compatible)

```bash
openclaw onboard --non-interactive \
  --auth-choice custom-api-key \
  --custom-base-url "https://api.example.com" \
  --custom-model-id "my-model" \
  --custom-api-key "$CUSTOM_API_KEY" \
  --custom-compatibility anthropic
```

---

## SecretRef Mode (Reference Storage)

Store credentials as environment variable references rather than plaintext:

```bash
export ANTHROPIC_API_KEY="your-key"
export OPENCLAW_GATEWAY_TOKEN="your-token"

openclaw onboard --non-interactive \
  --secret-input-mode ref \
  --anthropic-api-key-ref-env ANTHROPIC_API_KEY \
  --gateway-token-ref-env OPENCLAW_GATEWAY_TOKEN
```

> With `--secret-input-mode ref`, environment variables must be pre-set before running the command.

---

## Multi-Agent Setup

```bash
# Add a second agent
openclaw agents add coding

# Non-interactive
openclaw agents add coding --non-interactive --auth-choice apiKey --anthropic-api-key "$KEY"
```

Default workspace pattern: `~/.openclaw/workspace-<agentId>`

---

## Configuration Output

The wizard writes to `~/.openclaw/openclaw.json`:

```json5
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "model": "anthropic/claude-opus-4-6"
    }
  },
  "gateway": {
    "mode": "local",
    "port": 18789,
    "bind": "loopback",
    "auth": { "mode": "token", "token": "..." }
  },
  "session": { "dmScope": "per-channel-peer" },
  "skills": { "install": { "nodeManager": "npm" } },
  "_wizard": {
    "lastRunAt": "2026-04-07T...",
    "lastRunVersion": "2026.4.5",
    "lastRunCommand": "onboard",
    "lastRunMode": "local"
  }
}
```

Auth profiles: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`

---

## Reconfiguration

```bash
# Adjust specific sections
openclaw configure                    # Full wizard
openclaw configure --section model    # Model/auth only
openclaw configure --section web      # Web search only
openclaw configure --section gateway  # Gateway only
openclaw configure --section channels # Channels only
openclaw configure --section skills   # Skills only
openclaw configure --section health   # Health checks only
```

---

## Remote Mode

Remote mode configures connection to an **existing** external gateway without modifying it:

```bash
openclaw onboard --mode remote \
  --gateway-url "wss://your-gateway.example.com:18789" \
  --gateway-token "$REMOTE_TOKEN"
```

---

## Related Docs

- [Onboarding CLI](onboarding-cli.md) — quick start overview
- [Onboarding Overview](onboarding-overview.md) — CLI vs macOS app comparison
- [CLI Configure Reference](../03-optimal-setups/cli-configure-docs-skills.md) — `openclaw configure` wizard sections

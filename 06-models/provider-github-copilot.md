# GitHub Copilot Provider

**Last Updated**: 2026-04-07 (Session 45)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/github-copilot.md (2026-04-07)
- https://docs.openclaw.ai/providers/models.md (2026-04-07)

---

## Overview

OpenClaw supports GitHub Copilot as a model provider through two approaches:

1. **Native GitHub Copilot provider** (`github-copilot`) — device-based OAuth login via GitHub. Recommended.
2. **Copilot Proxy VS Code extension** — local VS Code extension acting as an intermediary that OpenClaw calls via its `/v1` endpoint.

**Key requirement:** Interactive terminal access is required for the initial device login flow.

---

## Option A: Native GitHub Copilot Provider (Recommended)

### Login

```bash
openclaw models auth login-github-copilot
```

This triggers GitHub's device authentication flow:
1. A URL and one-time code are displayed.
2. Visit the URL in a browser and enter the code.
3. Authorize the OpenClaw application.
4. The flow must complete within an active terminal session.

Alternative consolidated command:

```bash
openclaw models auth login --provider github-copilot --method device --set-default
```

### Set a default model

```bash
openclaw models set github-copilot/gpt-4o
```

Or in config:

```json5
{
  agents: {
    defaults: {
      model: { primary: "github-copilot/gpt-4o" }
    }
  }
}
```

### How it works

- OpenClaw stores GitHub tokens locally.
- During execution, tokens are exchanged for Copilot API credentials.
- Model availability varies by GitHub Copilot subscription tier (Individual, Business, Enterprise).

---

## Option B: Copilot Proxy (VS Code Extension — Native Auth Choice)

OpenClaw supports the VS Code Copilot Proxy bridge as a first-class auth choice:

```bash
openclaw onboard --auth-choice copilot-proxy
```

This configures OpenClaw to use a locally-running VS Code Copilot Proxy bridge. The extension exposes a local `/v1` endpoint that proxies requests to GitHub Copilot APIs.

For manual configuration, point OpenClaw at the local proxy:

```json5
{
  plugins: {
    entries: {
      "custom-openai-compat": {
        config: {
          baseUrl: "http://localhost:YOUR_PORT/v1",
          apiKey: "dummy",
          models: ["gpt-4o", "claude-sonnet-4-6"],
        }
      }
    }
  }
}
```

---

## Available Models

Model availability depends on your GitHub Copilot subscription tier. Common models:

| Model | Notes |
|-------|-------|
| `github-copilot/gpt-4o` | GPT-4o via Copilot |
| `github-copilot/gpt-4.1` | GPT-4.1 via Copilot |
| `github-copilot/claude-sonnet-4-6` | Claude via Copilot |
| `github-copilot/o3` | OpenAI o3 reasoning (tier-dependent) |

> **Note:** If your initial model selection fails, try alternative model identifiers — availability varies by subscription tier and region.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| Device login times out | Restart the login flow: `openclaw models auth login-github-copilot` |
| "Model not available" | Try a different model identifier; check your Copilot subscription tier |
| Token expired | Re-run login: `openclaw models auth login-github-copilot` |
| No terminal available for login | Run login from an interactive terminal session; headless/daemon login is not supported |
| Proxy connection refused | Ensure the VS Code Copilot Proxy extension is running and the port matches |

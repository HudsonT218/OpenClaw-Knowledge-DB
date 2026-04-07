# Onboarding Overview

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/onboarding-overview.md (2026-04-07)

---

## Overview

OpenClaw offers two setup paths for configuring authentication, the Gateway, and optional chat channels. Both paths establish the same foundational configuration.

---

## Choose Your Path

| Path | Best For | Platforms |
|------|---------|-----------|
| **CLI onboarding** (`openclaw onboard`) | Servers, headless setups, full control | macOS, Linux, Windows |
| **macOS App onboarding** | Visual setup on Mac | macOS only |

**Recommended:** CLI onboarding for most users, including first-time installs on servers and cloud deployments.

---

## What Onboarding Configures

Both paths establish:

1. **Model provider authentication** — API key, OAuth, or setup token for your chosen AI provider (Anthropic, OpenAI, xAI, Groq, Ollama, MiniMax, GitHub Copilot, etc.)
2. **Workspace directory** — where agent files, memory, and persona templates are stored
3. **Gateway settings** — port and bind address (default: port 18789 on loopback)
4. **Optional chat integrations** — Discord, Telegram, Teams, Slack, WhatsApp, and more
5. **Optional daemon** — automatic startup service (systemd on Linux, launchd on macOS)

---

## CLI Onboarding

```bash
openclaw onboard
```

Runs in interactive mode. For details on all steps and flags, see the [CLI Onboarding Guide](./onboarding-cli.md).

**QuickStart defaults (non-interactive):**
- Bind: loopback (`127.0.0.1`)
- Port: `18789`
- Auth token: auto-generated
- Tool profile: coding
- DM scope: per-channel-peer
- Tailscale: off

---

## macOS App Onboarding

The macOS companion app provides a visual onboarding wizard for users who prefer a GUI. See the [macOS Companion App guide](./macos-companion.md) for details.

---

## Non-Standard / Custom Providers

Both paths support configuring unlisted providers via the **Custom Provider** option:
- Specify API compatibility mode (OpenAI-compatible, Anthropic-compatible, etc.)
- Set the base URL
- Provide an API key
- Specify a model ID

Multiple custom endpoints can coexist — each gets its own endpoint ID.

---

## After Onboarding

Once onboarding completes:

1. **Access Control UI** at `http://localhost:18789/openclaw` (or your configured host/port)
2. **Pair your first channel** using the Control UI or by following the channel-specific setup guide
3. **Configure agent workspace** — review `AGENTS.md`, `USER.md`, and `SOUL.md` in your workspace
4. **Install skills** from ClawHub: `openclaw skills install <skill-name>`

---

## Related Guides

- [CLI Onboarding Reference](./onboarding-cli.md) — all 7 steps, flags, and non-interactive mode
- [First Run Guide](./first-run-guide.md) — what happens when you run OpenClaw for the first time
- [Bootstrapping](./bootstrapping.md) — agent workspace bootstrapping on first launch
- [Agent Workspace](./agent-workspace.md) — understanding workspace files (AGENTS.md, USER.md, SOUL.md)
- [Installation](./installation.md) — platform-specific install instructions

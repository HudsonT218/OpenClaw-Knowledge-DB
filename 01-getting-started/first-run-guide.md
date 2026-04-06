# First Run Guide

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/start/onboarding-overview
- https://openclaw.ai (homepage testimonials)

## Overview

This guide is for brand-new OpenClaw users. It covers everything from zero to having a running, connected AI assistant that responds to you on your preferred messaging app.

## What You're Building

OpenClaw has two main pieces:
1. **Gateway** — The always-on server daemon running on your machine (port 18789). It manages the AI model, tools, memory, and channels.
2. **Channels** — The messaging apps you talk to it through (Telegram, WhatsApp, Discord, etc.).

You own both. Your data, your compute, your configuration.

## Prerequisites

- A computer running macOS, Linux, or Windows (WSL2 recommended)
- An internet connection
- An API key from one of: Anthropic, OpenAI, Google, or a supported provider
  - Fastest option: Anthropic API key from https://console.anthropic.com

## Full First-Run Walkthrough

### 1. Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This script:
- Detects your OS
- Installs Node 24 if needed
- Installs the `openclaw` CLI globally
- Launches the onboarding wizard automatically

### 2. Complete Onboarding

The wizard (`openclaw onboard --install-daemon`) asks:

1. **Model provider** — Choose Anthropic, OpenAI, Google, or others
2. **API key** — Paste your key (stored securely in `~/.openclaw/credentials/`)
3. **Gateway port** — Default is 18789 (accept default)
4. **Install daemon** — Yes: installs as a background service that starts on login

### 3. Verify Everything Works

```bash
openclaw status          # Overall health snapshot
openclaw gateway status  # Gateway-specific status
openclaw models status   # Model auth + availability
```

Healthy output from `openclaw gateway status`:
```
Runtime: running
RPC probe: ok
Port: 18789
```

### 4. Open the Dashboard

```bash
openclaw dashboard
```

Opens http://127.0.0.1:18789 in your browser.
- The **Chat** tab lets you talk to your assistant right away
- The **Config** tab is where you configure channels, models, tools
- The **Logs** tab shows live activity

### 5. Send Your First Message

In the dashboard chat, type: `Hello! What can you do?`

The assistant will introduce itself and list its capabilities.

### 6. Connect a Messaging Channel (Optional but Recommended)

The fastest channel to connect is **Telegram**:

1. Message @BotFather on Telegram, create a bot, copy the bot token
2. Run:
   ```bash
   openclaw config set channels.telegram.botToken "YOUR_TOKEN"
   openclaw config set channels.telegram.enabled true
   openclaw gateway restart
   ```
3. Message your bot on Telegram to start chatting

See the full channel list at https://docs.openclaw.ai/channels

### 7. Test Pairing (If Using DM Policy)

If you set `dmPolicy: "pairing"` (recommended for security):
1. Message your bot from an unknown number/account
2. The bot replies with a pairing code
3. Approve it from your terminal:
   ```bash
   openclaw pairing list telegram
   openclaw pairing approve telegram <CODE>
   ```

## Quick Reference Commands

```bash
# Check system health
openclaw status

# Run the repair/diagnostic tool
openclaw doctor

# Follow logs in real time
openclaw logs --follow

# List available models
openclaw models list

# Switch models mid-conversation
/model                    # in chat
/model openai/gpt-5.4     # in chat

# Update OpenClaw
openclaw update
```

## First Things to Try

1. **Ask it to remember something**: "Remember that I prefer dark roast coffee in the mornings."
2. **Set up a heartbeat**: Ask it to check in with you daily with a summary of pending tasks.
3. **Install a skill**: `openclaw skills install github` to connect it to GitHub.
4. **Browse the web**: "Search for the latest news about AI assistants."
5. **Run a script**: "Create a Python script that downloads all my starred GitHub repos."

## Common First-Run Issues

| Issue | Fix |
|-------|-----|
| `openclaw: command not found` | Restart terminal, or check PATH (`echo $PATH`) |
| Gateway not starting | Run `openclaw doctor` |
| Model API key rejected | Re-run `openclaw onboard` to reset credentials |
| No replies from bot | Check `openclaw logs --follow` for pairing or allowlist issues |
| Dashboard won't load | Check `openclaw gateway status` — gateway may be down |

## Related Topics
- [installation.md](installation.md) — All install methods
- [initial-setup.md](initial-setup.md) — Config reference
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlists
- [../09-faq/general-faq.md](../09-faq/general-faq.md) — FAQ

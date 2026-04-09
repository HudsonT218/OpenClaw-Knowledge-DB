# First Run Guide

**Last Updated**: 2026-04-08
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

---

## Critical First-Run Gotchas

These are the issues that trip up most new users. Address them before you do anything else.

### 1. Canvas Host Binding (Security)

OpenClaw's Canvas (browser UI) defaults to binding `0.0.0.0`, meaning any device on your local network can reach your interface. This is tracked as **GitHub Issue #5263** (closed as "not planned" by maintainers — the default is unchanged).

Fix immediately after install:

```json5
{
  gateway: {
    canvas: {
      host: "127.0.0.1",   // bind only to localhost
    },
  },
}
```

Or via CLI:
```bash
openclaw config set gateway.canvas.host "127.0.0.1"
openclaw gateway restart
```

### 2. Token Consumption Is Much Higher Than Chat Apps

OpenClaw is an agentic system. Each task triggers 5–10 API calls (reasoning, tool reads, file access, revisions), and every call re-sends the full conversation context. A single long session can consume 200K+ tokens.

**Avoid this**: Don't leave your primary model set to `claude-opus-4-6` for all tasks from day one. Start with `claude-sonnet-4-6` and only switch to Opus for complex tasks.

### 3. Skills Are Code You're Responsible For

Before installing any skill from ClawHub:
- Check the VirusTotal scan on the skill's listing page
- Stick to skills from verified/trusted authors initially
- Skills have access to your filesystem and can make network requests

### 4. Daemon Installation vs. Manual Start

`openclaw onboard --install-daemon` registers the gateway as a managed OS service (launchd on macOS, systemd on Linux). This is strongly recommended — it:
- Survives reboots automatically
- Handles crash restarts
- Avoids the "my agent stopped overnight" problem

If you forgot to install the daemon during onboarding:
```bash
openclaw gateway install-daemon
```

---

## Time Expectations

| Step | Time |
|------|------|
| Install + onboard | 5–10 minutes |
| First Telegram bot setup | 5 minutes |
| First real conversation | Day 1 |
| Understanding heartbeats and skills | Day 2–3 |
| Multi-agent setup | Week 1–2 |

Most users are through install, onboard, dashboard chat, and first Telegram message in **15–30 minutes**.

---

## Recommended First Config Changes

After the default onboarding, make these adjustments before doing anything heavy:

```json5
{
  // 1. Lock the Canvas UI to localhost only
  gateway: {
    canvas: {
      host: "127.0.0.1",
    },
  },

  // 2. Set a sensible model for daily use (not Opus)
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "google/gemini-2.5-flash",
        ],
      },

      // 3. Cap image sizes to save tokens
      imageMaxDimensionPx: 800,
    },
  },

  // 4. Set pairing policy so only approved users can message your bot
  channels: {
    telegram: {
      dmPolicy: "pairing",  // require pairing code from new contacts
    },
  },
}
```

---

## Your First Week Milestones

**Day 1**: Install, connect to Telegram, send your first message. Ask it "What do you know about me so far?" to understand baseline state.

**Day 2**: Set up your `SOUL.md` (personality/preferences file). Ask it to remember key facts about you. Try a real task: "Summarize this article for me" or "Write a draft email to...".

**Day 3**: Install one skill. Recommended first skills:
- `github` — connects it to your GitHub account
- `web-search` — lets it browse the web
- `calendar` — hooks into Google Calendar

**Day 4–5**: Set up a heartbeat. Ask: "Set up a daily check-in at 9am that reminds me of my top 3 priorities and asks if there's anything new to remember."

**Week 1**: Try multi-model setup if you have budget concerns. Route heartbeat tasks to a cheap model (Gemini Flash or DeepSeek) and keep your main model as Sonnet.

---

## Related Topics
- [installation.md](installation.md) — All install methods
- [initial-setup.md](initial-setup.md) — Config reference
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlists
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Canvas binding and security hardening
- [../09-faq/general-faq.md](../09-faq/general-faq.md) — FAQ

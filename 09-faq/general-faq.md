# General FAQ

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://github.com/openclaw/openclaw

## What is OpenClaw?

OpenClaw is an open-source personal AI assistant platform you run on your own devices. It:
- Connects to 20+ messaging channels (WhatsApp, Telegram, Discord, iMessage, Slack, Signal, etc.)
- Supports voice on macOS/iOS/Android
- Runs autonomously with cron jobs, heartbeat tasks, and automation
- Gives the AI access to your files, browser, shell, and devices
- Is self-hosted — your data stays on your machine

**Website**: https://openclaw.ai
**GitHub**: https://github.com/openclaw/openclaw (350k stars, 70k forks)

## Why is it called OpenClaw? What's the lobster thing?

The project's mascot is a lobster ("the lobster way"). The tagline is "EXFOLIATE! EXFOLIATE!" The crustacean theme runs throughout — the Docker image management tool is called "Swabble," the skills registry is "ClawHub," etc.

## Is it really free and open source?

Yes. OpenClaw is MIT-licensed. The code is at https://github.com/openclaw/openclaw. You run it yourself on your own hardware.

## What do I need to run it?

- Node.js 24 (recommended) or 22.14+
- macOS, Linux, or Windows (WSL2 recommended)
- An API key from a model provider (Anthropic, OpenAI, Google, etc.)
- ~500 MB disk space

## How do I install it?

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This installs the CLI and launches onboarding. Full guide: [installation.md](../01-getting-started/installation.md)

## What channels does it support?

WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, BlueBubbles, IRC, Microsoft Teams, Matrix, Feishu, LINE, Mattermost, Nextcloud Talk, Nostr, Synology Chat, Tlon, Twitch, Zalo, Zalo Personal, WeChat, WebChat, and more.

## Which AI model does it use?

You choose. OpenClaw supports 40+ providers. Most users start with Anthropic (Claude) or OpenAI (GPT/Codex). The official recommendation is to use the strongest latest-generation model available to you.

## Does it work with my ChatGPT subscription?

Yes. OpenClaw supports OAuth-based routing via ChatGPT/Codex subscriptions. Set this up during `openclaw onboard`.

## Does it work with GitHub Copilot?

Yes. GitHub Copilot OAuth routing is supported.

## Can I use it without paying for an API?

You can use:
- Local models via Ollama (free, no API needed)
- OpenRouter's free model tier (`openclaw models list --scan-openrouter-free`)
- Your existing ChatGPT or Copilot subscription via OAuth

## How do I update it?

```bash
openclaw update
# or
npm install -g openclaw@latest
```

## Where does my data live?

Everything is on your machine:
```
~/.openclaw/workspace/   - files and notes
~/.openclaw/credentials/ - API keys and tokens (sensitive)
~/.openclaw/openclaw.json - config
```

OpenClaw does not have access to a central server. What goes to model providers is whatever you send in messages (same as any AI tool).

## How do I join the community?

Discord: https://discord.gg/clawd

## Who makes OpenClaw?

Created by @steipete (Peter Steinberger). Sponsored by OpenAI, GitHub, NVIDIA, Vercel, Blacksmith, and Convex.

## Related Topics
- [technical-faq.md](technical-faq.md) — Technical Q&A
- [troubleshooting-faq.md](troubleshooting-faq.md) — Troubleshooting
- [../01-getting-started/first-run-guide.md](../01-getting-started/first-run-guide.md) — First run

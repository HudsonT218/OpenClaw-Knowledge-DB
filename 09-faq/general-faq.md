# General FAQ

**Last Updated**: 2026-04-07 (Session 41 — expanded: value proposition, VPS requirements, subscription auth, Bun warning, Mac mini questions, switching install methods)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq.md (scraped 2026-04-07)
- https://github.com/openclaw/openclaw

---

## What is OpenClaw?

OpenClaw is an open-source personal AI assistant platform you run on your own devices. It:
- Connects to 20+ messaging channels (WhatsApp, Telegram, Discord, iMessage, Slack, Signal, etc.)
- Supports voice on macOS/iOS/Android
- Runs autonomously with cron jobs, heartbeat tasks, and automation
- Gives the AI access to your files, browser, shell, and devices
- Is self-hosted — your data stays on your machine

**Website**: https://openclaw.ai  
**GitHub**: https://github.com/openclaw/openclaw (350k stars, 70k forks)

### Why use OpenClaw instead of a hosted SaaS?

OpenClaw is a **local-first control plane** with key advantages:
- **Your devices, your data**: run the Gateway on your own hardware; workspace + session history stay local
- **Real channels**: WhatsApp/Telegram/Slack/Discord/Signal/iMessage — not just a web sandbox
- **Model-agnostic**: use Anthropic, OpenAI, MiniMax, OpenRouter, etc., with per-agent routing and failover
- **Local-only option**: run local models so all data can stay on your device
- **Multi-agent routing**: separate agents per channel, account, or task
- **Open source and hackable**: inspect, extend, and self-host without vendor lock-in

---

## Why is it called OpenClaw? What's the lobster thing?

The project's mascot is a lobster ("the lobster way"). The tagline is "EXFOLIATE! EXFOLIATE!" The name = CLAW + TARDIS (it's bigger on the inside). The crustacean theme runs throughout — the skills registry is "ClawHub," etc.

---

## Is it really free and open source?

Yes. OpenClaw is MIT-licensed. The code is at https://github.com/openclaw/openclaw. You run it yourself on your own hardware.

---

## What do I need to run it?

- Node.js 24 (recommended) or 22.14+
- macOS, Linux, or Windows (WSL2 recommended)
- An API key from a model provider (Anthropic, OpenAI, Google, etc.) — or a local model via Ollama
- ~500 MB disk space
- **Minimum VPS**: 1 vCPU, 1GB RAM for basic Gateway + one channel
- **Recommended VPS**: 1-2 vCPU, 2GB RAM+ for headroom with multiple channels or browser automation

---

## How do I install it?

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This installs the CLI and launches onboarding. Full guide: [installation.md](../01-getting-started/installation.md)

For verbose output if stuck:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --verbose
```

For beta channel:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --beta
```

---

## What channels does it support?

WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, BlueBubbles, IRC, Microsoft Teams, Matrix, Feishu, LINE, Mattermost, Nextcloud Talk, Nostr, Synology Chat, Tlon, Twitch, Zalo, Zalo Personal, QQ Bot, WebChat, and more.

---

## Which AI model does it use?

You choose. OpenClaw supports 40+ providers. Most users start with Anthropic (Claude) or OpenAI (GPT/Codex). The official recommendation is to use the strongest latest-generation model available to you.

> **Security note:** weaker/quantized models are more vulnerable to prompt injection. Use large models for any bot with tools access.

---

## Does it work with my ChatGPT subscription?

Yes. OpenClaw supports OAuth-based routing via ChatGPT/Codex subscriptions (`openai-codex/*` route). Set this up during `openclaw onboard`.

## Does it work with Claude subscription auth (Claude Pro or Max)?

Yes. Anthropic staff confirmed this usage is allowed. OpenClaw treats Claude CLI reuse and `claude -p` usage as sanctioned. For production or multi-user workloads, an Anthropic API key is more predictable.

## Does it work with GitHub Copilot?

Yes. GitHub Copilot OAuth routing is supported.

---

## Can I use it without paying for an API?

You can use:
- Local models via Ollama (free, no API needed)
- OpenRouter's free model tier (`openclaw models list --scan-openrouter-free`)
- Your existing ChatGPT or Copilot subscription via OAuth
- Qwen Cloud Coding Plan, MiniMax Coding Plan, or Z.AI/GLM Coding Plan (subscription-style options)

---

## Should I run on my laptop or a VPS?

**Laptop (local Gateway)**:
- Pros: no server cost, direct local file access, live browser window
- Cons: sleep/network drops = disconnects; OS reboots interrupt service

**VPS / cloud**:
- Pros: always-on, stable network, no laptop sleep issues
- Cons: headless browser; must SSH for updates; remote file access

**Recommended**: use a VPS if you've had gateway disconnects. Local is great when actively using the Mac and wanting local file access or UI automation.

---

## Do I need a Mac to run OpenClaw?

No. OpenClaw runs on macOS or Linux (Windows via WSL2). A Mac is only needed for **macOS-only tools** (like iMessage, Screen Recording, Apple Notes).

For iMessage, use [BlueBubbles](../01-getting-started/channel-bluebubbles.md) — the BlueBubbles server runs on any Mac, and the Gateway can run on Linux or elsewhere.

---

## Should I use Bun as the runtime?

**No.** Bun is not recommended and is not production-supported. Known runtime bugs exist, especially with WhatsApp and Telegram. Use **Node.js** for stable gateways.

---

## What's the difference between stable, beta, and dev channels?

- **stable** (`latest` npm tag): production releases
- **beta** (`beta` npm tag): early testing builds; may match stable after promotion
- **dev**: moving head of `main` (git); published as npm `dev` dist-tag

Switch channels:
```bash
openclaw update --channel stable    # or beta / dev
```

---

## What's the difference between npm install and the hackable git install?

| | npm install | Hackable (git) install |
|-|-------------|----------------------|
| Use case | "Just run it" | Contributors / developers |
| Editable | No | Yes |
| Updates | npm dist-tags | git pull |
| Docs access | No local docs | Full source + docs locally |

Get hackable install:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git
```

### Can I switch between npm and git installs later?

Yes. Installing the other flavor and running `openclaw doctor` repoints the service. Your state and workspace (`~/.openclaw`) are untouched.

---

## How do I update it?

```bash
openclaw update
# or
npm install -g openclaw@latest
```

For update status: `openclaw update status`

---

## Where does my data live?

Everything is on your machine:
```
~/.openclaw/openclaw.json           — config
~/.openclaw/agents/<id>/sessions/   — conversation history
~/.openclaw/credentials/            — channel credentials
~/.openclaw/workspace/              — files, notes, AGENTS.md, MEMORY.md
```

See [technical-faq.md: Where Things Live on Disk](technical-faq.md#where-things-live-on-disk) for the full path reference table.

OpenClaw does not have access to a central server. What goes to model providers is whatever you send in messages (same as any AI tool).

---

## How do I join the community?

Discord: https://discord.gg/clawd

## Who makes OpenClaw?

Created by @steipete (Peter Steinberger). Sponsored by OpenAI, GitHub, NVIDIA, Vercel, Blacksmith, and Convex.

---

## Related Topics

- [technical-faq.md](technical-faq.md) — Technical Q&A
- [troubleshooting-faq.md](troubleshooting-faq.md) — Troubleshooting
- [../01-getting-started/first-run-guide.md](../01-getting-started/first-run-guide.md) — First run
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Installation guide

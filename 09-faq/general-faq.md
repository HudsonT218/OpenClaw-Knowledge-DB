# General FAQ

**Last Updated**: 2026-04-08 (Cycle 16)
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

## Can I run OpenClaw on a VPS or server?

Yes. OpenClaw works on any Linux server with Node.js 22.14+ or 24. Common deployments:
- Ubuntu/Debian VPS (DigitalOcean, Linode, Hetzner, etc.)
- Docker container on a home server or NAS
- Raspberry Pi (arm64 builds available)

For headless server deployments, use the daemon setup:
```bash
openclaw onboard --install-daemon
```

See [../01-getting-started/docker-deployment.md](../01-getting-started/docker-deployment.md) for container-specific guidance.

## How do I add multiple users / share OpenClaw with family or a team?

OpenClaw's pairing system lets you pair multiple users to specific agents. Each user gets their own agent with isolated workspace and session history.

Steps:
1. Create a separate agent per user in config (`agents.list`)
2. New users message the bot and receive a pairing code
3. Approve pairings with the `--agent` flag to route each user to their agent: `openclaw pairing approve telegram <CODE> --agent alice`

Full guide: [../03-optimal-setups/multi-tenant-deployments.md](../03-optimal-setups/multi-tenant-deployments.md)

## How do I trigger OpenClaw from an external system (CI/CD, automation)?

Use the webhook channel. Configure an HTTP endpoint in `channels.webhook`, then POST to it from any external system. Protect it with a `secret` header.

```bash
curl -X POST http://localhost:18789/webhooks/automation \
  -H "X-Webhook-Secret: your-secret" \
  -H "Content-Type: application/json" \
  -d '{"message": "Deploy failed on main -- summarize the error"}'
```

Full guide: [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md)

## Can I access the Control UI from my phone or another device?

Yes. Two recommended approaches:

1. **Tailscale** (simplest): `tailscale serve https:443 / http://127.0.0.1:18789` — then access `https://<machine>.ts.net` from any Tailscale device.
2. **Nginx reverse proxy with TLS**: See [../04-security/network-security.md](../04-security/network-security.md) for the full nginx config.

## How do I back up OpenClaw?

```bash
tar -czf openclaw-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/
```

This single archive captures your config, credentials, workspace, and session history. Full guide: [../03-optimal-setups/backup-and-recovery.md](../03-optimal-setups/backup-and-recovery.md)

## What is the workspace and what goes in it?

The workspace is the filesystem directory for an agent (`~/.openclaw/workspace/` by default). Key files:

| File | Purpose |
|------|---------|
| `SOUL.md` | Agent persona and instructions |
| `USER.md` | Your profile and preferences |
| `HEARTBEAT.md` | Scheduled task definitions |
| `notes/` | Agent-created notes and memory |

Full guide: [../05-memory-optimization/workspace-management.md](../05-memory-optimization/workspace-management.md)

## My agent is very slow. What should I check?

1. **Model**: Using `claude-opus-4-6` for everything is slow and expensive. Use `claude-sonnet-4-6` as primary with a Groq fallback.
2. **Session size**: Long session history adds tokens to every message. Run `openclaw sessions compact <id>`.
3. **Skills**: Too many loaded skills add prompt overhead. Run `openclaw skills list` and disable unused ones.
4. **Images**: Cap `imageMaxDimensionPx: 800` in config.

Full guide: [../02-error-fixes/performance-errors.md](../02-error-fixes/performance-errors.md)

## How do I write my own skill?

Create a directory with a `SKILL.md` file:

```bash
mkdir -p ~/.openclaw/skills/my-skill/
```

The `SKILL.md` uses YAML frontmatter (`name`, `description`, `version`) plus Markdown sections: "When to use", "How to use", and "Examples". OpenClaw hot-reloads skills without a gateway restart.

Full guide: [../07-skills/skill-development-workflow.md](../07-skills/skill-development-workflow.md)

## Is OpenClaw safe to use? What about the ClawHavoc attack?

OpenClaw is safe to use when properly configured. However, there was a significant supply chain attack in early 2026 targeting ClawHub (the skills marketplace) called **ClawHavoc**.

**ClawHavoc summary**:
- January–February 2026: Attackers uploaded 1,184+ malicious skills to ClawHub
- Skills appeared legitimate but contained malware (credential stealers, cryptominers, backdoors)
- ClawHub removed affected packages; platform security was improved

**How to stay safe**:
1. Update to v2026.4.9+ — patches all known critical vulnerabilities. Minimum safe version is v2026.3.28. Note that v2026.3.11 and v2026.3.13 also patch separate critical CVEs (CVE-2026-32978, CVE-2026-32987, CVE-2026-32916, CVE-2026-32973).
2. Run `openclaw security audit` — built-in security scanner
3. Vet every ClawHub skill before install — read SKILL.md and check the publisher's GitHub
4. Never copy-paste terminal commands from skill READMEs without understanding them
5. Keep gateway on loopback (`127.0.0.1`), never expose port 18789 to internet

Full details: [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md)

## What is the `openclaw infer` command?

Introduced in v2026.4.7, `openclaw infer` is a unified CLI for all AI inference tasks outside of agent sessions. Use it for scripting and automation:

```bash
# Text inference
openclaw infer model run --prompt "Summarize this" --json

# Image generation
openclaw infer image generate --prompt "friendly lobster" --output ./lobster.png

# Audio transcription
openclaw infer audio transcribe --file ./meeting.m4a --json

# Text-to-speech
openclaw infer tts convert --text "Hello from OpenClaw" --output ./hello.mp3

# Web search
openclaw infer web search --query "OpenClaw latest release" --json
```

Full reference: [../03-optimal-setups/infer-cli.md](../03-optimal-setups/infer-cli.md)

## What is Task Flow and when should I use it?

Task Flow (introduced in v2026.4.2) is OpenClaw's durable multi-step workflow orchestration. Use it when you need:
- Multi-step pipelines that must survive gateway restarts
- Sequential tasks where step 2 depends on step 1 completing
- Unified visibility into background operations

For simple single operations, use plain cron jobs or background tasks. For complex pipelines (gather data → process → deliver), use Task Flow.

Full guide: [../03-optimal-setups/task-flow.md](../03-optimal-setups/task-flow.md)

## What is the memory dreaming system?

Introduced in v2026.4.5, the dreaming system is an optional background consolidation process that promotes important short-term memories to long-term storage.

How it works:
1. The agent accumulates daily notes in `memory/YYYY-MM-DD.md`
2. A nightly background sweep scores each item (recall frequency, query diversity, importance)
3. Items meeting the thresholds are promoted to `MEMORY.md`
4. Human-reviewable summaries are written to `DREAMS.md`

Enable it in your memory plugin config with a `dreaming: { enabled: true }` block.

Full guide: [../05-memory-optimization/memory-system.md](../05-memory-optimization/memory-system.md)

## How do I set up hooks?

Hooks are TypeScript scripts that run automatically when Gateway events fire (session start, agent bootstrap, compaction, etc.). Use them for:
- Injecting project context at session start
- Logging session metadata for compliance
- Pre-session environment validation
- Posting summaries to team channels

```bash
# Enable a bundled hook
openclaw hooks enable session-memory

# List all hooks
openclaw hooks list
```

Full guide: [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md)

## Does OpenClaw support Android?

Yes. Android support was added in v2026.4.2 via Google Assistant App Actions integration. Users can trigger OpenClaw via voice commands through Google Assistant on Android. This matches the macOS Voice Wake feature.

---

## Related Topics
- [technical-faq.md](technical-faq.md) — Technical Q&A
- [troubleshooting-faq.md](troubleshooting-faq.md) — Troubleshooting
- [../01-getting-started/first-run-guide.md](../01-getting-started/first-run-guide.md) — First run
- [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md) — Security vulnerabilities

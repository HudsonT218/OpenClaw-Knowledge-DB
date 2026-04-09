# Best Skills

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/tools/clawhub
- https://clawhub.ai (official registry)
- https://openclaw.ai (community testimonials)

## Overview

Skills are markdown files (`SKILL.md`) injected into the agent's system prompt, teaching it how to use tools effectively. They are the primary way to extend and customize OpenClaw's capabilities. As of early 2026, the ClawHub registry hosts over 13,700 community-built skills.

---

## Skills Registry

Browse all available skills at: **https://clawhub.ai**

Community-curated index: **https://github.com/VoltAgent/awesome-openclaw-skills** (5,400+ filtered and categorized skills)

---

## Installing Skills

```bash
# Install a skill into your workspace
openclaw skills install <skill-slug>

# Update all installed skills
openclaw skills update --all

# List installed skills
openclaw skills list

# Search ClawHub from CLI (v2026.4.x+)
# Also available in the Control UI Skills panel
```

---

## Top Community-Verified Skills (April 2026)

Based on community testing, ClawHub ratings, and verified install paths. Source: Composio "Top OpenClaw Skills" guide, BetterClaw.io, and KDnuggets.

### Development & Coding

| Skill | Description | Install |
|-------|-------------|---------|
| `github` | GitHub integration — PRs, issues, repos, comments | `openclaw skills install github` |
| `git` | Advanced git operations | `openclaw skills install git` |
| `code-review` | Code review workflows | Community — search ClawHub |
| `sentry` | Auto-resolve Sentry errors + open PRs | Community — @nateliason pattern |
| `vercel` | Natural language → Vercel CLI deployment actions | `clawhub.ai/TheSethRose/vercel` |
| `exa-search` | Developer-focused search (GitHub, docs, coding forums) | `clawhub.ai/fardeenxyz/exa` |
| `reverse-engineering` | Network analyst for traffic capture, protocol decoding | `skills.sh/wshobson/agents/protocol-reverse-engineering` |
| `frontend-design` | Production-grade UI generation (beyond generic templates) | `skills.sh/anthropics/skills/frontend-design` |

### Productivity

| Skill | Description | Install |
|-------|-------------|---------|
| `obsidian` | Read/write Obsidian notes — builds a second brain while you chat | `openclaw skills install obsidian` |
| `google-workspace` | Calendar + Docs + Gmail integration | Available via Google integration channel |
| `tasks` | Task management workflows | `openclaw skills install tasks` |
| `n8n-workflow` | Chat-driven control of local N8N instances for complex multi-app automation | `clawhub.ai/KOwl64/n8n-workflow-automation` |
| `composio` | One integration unlocking 860+ external tools (GitHub, Slack, Gmail, Jira, etc.) | `npx skills add composiohq/skills` |

### Memory & Self-Improvement

| Skill | Description | Install |
|-------|-------------|---------|
| `self-improving-agent` | Logs errors, learnings, and preferences; continuously refines itself | `clawhub.ai/pskoett/self-improving-agent` |
| `memory-wiki` | Structured memory with claim/evidence fields; built-in as of v2026.4.7 | Bundled in v2026.4.7+ |

### Voice & Communication

| Skill | Description | Install |
|-------|-------------|---------|
| `elevenlabs-agent` | Voice automation + failsafe phone calling when text/email fails | `clawhub.ai/PennyroyalTea/elevenlabs-agents` |
| `openai-whisper` | Local Whisper transcription — no audio leaves your machine | `clawhub.ai/steipete/openai-whisper` |

### Home & Life Automation

| Skill | Description | Install |
|-------|-------------|---------|
| `home-assistant` | Natural language control for smart home devices, full local operation | `clawhub.ai/iAhmadZain/home-assistant` |
| `iot-controls` | Generic IoT device control | Community — search ClawHub |

### Research & Web

| Skill | Description | Install |
|-------|-------------|---------|
| `web-research` | Structured web research | Built-in web tools |
| `brave-search` | Brave Search web search | Plugin: `openclaw plugins install brave` |
| `perplexity` | Perplexity web search with built-in citations | Provider-based (`perplexity/*`) |
| `searxng` | Self-hosted privacy-preserving web search | Bundled plugin in v2026.4.1+ |

### Media Generation (New in v2026.4.5)

| Skill | Description | Notes |
|-------|-------------|-------|
| `image-gen` | Image generation workflows | Via `image_generate` tool — `fal/*`, `openai/*` |
| `music-gen` | Music generation | Via `music_generate` tool — `google/*`, `minimax/*` |
| `video-gen` | Video generation | Via `video_generate` tool — `qwen/*`, `runway/*` |
| `comfyui` | ComfyUI local and cloud workflow media | Bundled ComfyUI plugin in v2026.4.5+ |
| `tts` | Text-to-speech | Built-in `tts` tool |

---

## Community-Highlighted Use Cases

From real users:
- "Set up a proxy to route CoPilot subscription as API endpoint" — @jonahships_
- "Sentry webhook → auto-resolve errors + open PRs" — @nateliason
- "Obsidian second brain that builds while I chat" — @christinetyip
- "Controlling Winix air purifier and room air quality" — @antonplex
- "Lemonade Insurance dispute resolution" — @Hormold (autonomous!)

---

## Skill Selection by Goal

Decision guide for common needs:

| Goal | Best Skills to Start With |
|------|--------------------------|
| Code-focused personal assistant | `github`, `git`, `sentry`, `exa-search` |
| Second brain / knowledge management | `obsidian`, `self-improving-agent`, `memory-wiki` |
| Voice-first interface | `elevenlabs-agent`, `openai-whisper` |
| Home automation | `home-assistant` |
| Business automation | `composio`, `n8n-workflow`, `google-workspace` |
| Research assistant | `web-research`, `perplexity`, `exa-search` |
| Content creator | `image-gen`, `tts`, `video-gen` |
| Self-hosting / privacy | `searxng`, `openai-whisper`, `home-assistant` |

---

## Skill Security: VirusTotal Partnership

ClawHub has a VirusTotal partnership — each skill's ClawHub page shows a VirusTotal report. Check this before installing any community skill:

1. Go to the skill's page on clawhub.ai
2. Find the VirusTotal section
3. If flagged as risky, do not install

> "Treat third-party skills as **untrusted code**. Read them before enabling."

Always review the SKILL.md content directly — skills are injected into the system prompt and can influence agent behavior.

---

## Skill Precedence Order

When the same skill name exists in multiple locations, this order applies (highest priority first):

1. `<workspace>/skills/` — project-specific skills
2. `<workspace>/.agents/skills/` — project agent skills
3. `~/.agents/skills/` — personal agent skills
4. `~/.openclaw/skills/` — shared/managed skills
5. Bundled skills (shipped with OpenClaw)
6. `skills.load.extraDirs` — extra directories (lowest)

---

## Related Topics
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills for maximum effect
- [custom-skill-creation.md](custom-skill-creation.md) — Write your own skills
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug skill issues
- [clawhub-catalog.md](clawhub-catalog.md) — Browsing and evaluating ClawHub
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Skill security considerations

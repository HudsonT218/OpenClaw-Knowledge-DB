# Best Skills

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/tools/clawhub
- https://clawhub.ai (official registry)
- https://openclaw.ai (community testimonials)

## Overview

Skills are markdown files (`SKILL.md`) injected into the agent's system prompt, teaching it how to use tools effectively. They are the primary way to extend and customize OpenClaw's capabilities.

## Skills Registry

Browse all available skills at: **https://clawhub.ai**

## Installing Skills

```bash
# Install a skill into your workspace
openclaw skills install <skill-slug>

# Update all installed skills
openclaw skills update --all

# List installed skills
openclaw skills list
```

## Top Community-Recommended Skills

Based on community discussion and official documentation:

### Development & Coding

| Skill | Description | Install |
|-------|-------------|---------|
| `github` | GitHub integration — PRs, issues, repos | `openclaw skills install github` |
| `git` | Advanced git operations | `openclaw skills install git` |
| `code-review` | Code review workflows | Community skill |
| `sentry` | Auto-resolve Sentry errors + open PRs | Community — mentioned by @nateliason |

### Productivity

| Skill | Description | Install |
|-------|-------------|---------|
| `obsidian` | Read/write Obsidian notes | `openclaw skills install obsidian` |
| `calendar` | Calendar management | Available via Google Calendar integration |
| `tasks` | Task management workflows | `openclaw skills install tasks` |
| `email` | Email drafting and management | Channel-based |

### Home & Life Automation

| Skill | Description | Install |
|-------|-------------|---------|
| `home-assistant` | Home Assistant integration | Community skill |
| `iot-controls` | Generic IoT device control | Community skill |

### Research & Web

| Skill | description | Install |
|-------|-------------|---------|
| `web-research` | Structured web research | Built-in web tools |
| `brave-search` | Brave Search web search | Plugin: `openclaw plugins install brave` |
| `perplexity` | Perplexity web search | Provider-based |

### Media

| Skill | Description | Notes |
|-------|-------------|-------|
| `image-gen` | Image generation workflows | Via `image_generate` tool |
| `music-gen` | Music generation | Via `music_generate` tool |
| `video-gen` | Video generation | Via `video_generate` tool |
| `tts` | Text-to-speech | Built-in `tts` tool |

## Community-Highlighted Use Cases

From real users:
- "Set up a proxy to route CoPilot subscription as API endpoint" — @jonahships_
- "Sentry webhook → auto-resolve errors + open PRs" — @nateliason
- "Obsidian second brain that builds while I chat" — @christinetyip
- "Controlling Winix air purifier and room air quality" — @antonplex
- "Lemonade Insurance dispute resolution" — @Hormold (autonomous!)

## Skill Precedence Order

When the same skill name exists in multiple locations, this order applies (highest priority first):

1. `<workspace>/skills/` — project-specific skills
2. `<workspace>/.agents/skills/` — project agent skills
3. `~/.agents/skills/` — personal agent skills
4. `~/.openclaw/skills/` — shared/managed skills
5. Bundled skills (shipped with OpenClaw)
6. `skills.load.extraDirs` — extra directories (lowest)

## Security Warning

> "Treat third-party skills as **untrusted code**. Read them before enabling."

Always review a SKILL.md file before installing. Skills are injected into the system prompt and can influence agent behavior.

## Related Topics
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills
- [custom-skill-creation.md](custom-skill-creation.md) — Write your own skills
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug skill issues
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Skill security

# ClawHub Skills Catalog

**Last Updated**: 2026-04-08 (Cycle 3 — added ecosystem scale data and top community skills)
**Confidence**: Verified (install mechanics, publishing workflow) + Community-reported (specific skill slugs)
**Sources**:
- https://clawhub.ai
- https://docs.openclaw.ai/tools/clawhub
- https://docs.openclaw.ai/tools/skills
- https://github.com/VoltAgent/awesome-openclaw-skills (5,200+ curated skills)
- https://openclaw.ai (community testimonials mentioning skills by name)

## Overview

ClawHub (`clawhub.ai`) is the official skills registry for OpenClaw. It hosts community-published and officially maintained skills that can be installed via:

```bash
openclaw skills install <skill-slug>
```

Browse the full live catalog at: **https://clawhub.ai**

---

## Ecosystem Scale (as of April 2026)

- **Total skills on ClawHub**: 13,729
- **Curated (quality-filtered) skills**: ~5,200 (source: awesome-openclaw-skills repo)
- **Filtered out**: 7,215+ (spam, duplicates, crypto, confirmed malicious)
- **Skills by category** (approximate, from awesome-openclaw-skills):

| Category | Count |
|----------|-------|
| Coding Agents and IDEs | 1,184 |
| Web and Frontend Development | 919 |
| Search and Research | 345 |
| DevOps and Cloud | 393 |
| Browser and Automation | 322 |
| Other categories | ~2,000+ |

The ClawHavoc incident (Jan–Feb 2026) resulted in 1,184+ malicious skills reaching ClawHub — see [../04-security/hardening-guide.md](../04-security/hardening-guide.md) for full details.

---

## How to Use the Catalog

```bash
# Install a skill
openclaw skills install github

# Install a specific version
openclaw skills install github@1.2.0

# Update all skills
openclaw skills update --all

# List installed skills
openclaw skills list

# Remove a skill
openclaw skills remove github
```

---

## Official / Bundled Skills

These ship with OpenClaw or are maintained by the core team:

| Slug | Description | Notes |
|------|-------------|-------|
| `github` | GitHub integration — PRs, issues, repos, CI | Official; widely used |
| `git` | Advanced git operations, blame, log analysis | Official |
| `tasks` | Task management within workspace | Official |
| `obsidian` | Read/write Obsidian vault notes | Official; community favorite |
| `web-research` | Structured web research + citation | Official |
| `calendar` | Calendar management via Google Calendar | Official |
| `email` | Email drafting and management | Via channel integration |
| `code-review` | Structured code review workflows | Official |
| `home-assistant` | Home Assistant integration | Official |
| `brave-search` | Brave Search web search integration | Requires Brave plugin |
| `perplexity` | Perplexity web search (answers with citations) | Via Perplexity provider |
| `image-gen` | Image generation workflows | Via `image_generate` tool |
| `music-gen` | Music generation workflows | Via `music_generate` tool |
| `video-gen` | Video generation workflows | Via `video_generate` tool |
| `tts` | Text-to-speech narration | Via built-in `tts` tool |

---

## Top Community Skills (From awesome-openclaw-skills)

These skills appear frequently in community discussions and have strong install counts. Slugs verified against the curated repository.

### Coding and Agent Infrastructure

| Slug | Description | Category |
|------|-------------|----------|
| `agent-commons` | Consult, commit, extend, and challenge reasoning chains | Agent infrastructure |
| `agent-team-orchestration` | Multi-agent team management with defined roles | Orchestration |
| `active-maintenance` | Automated system health monitoring for OpenClaw itself | Meta/monitoring |
| `agentic-devops` | Production-grade DevOps toolkit with Docker and log analysis | DevOps |
| `agentkeys` | Secure credential proxy for agents | Security |
| `agentmemory` | End-to-end encrypted cloud memory | Memory |

### Web, Research, and Automation

| Slug | Description | Category |
|------|-------------|----------|
| `actionbook` | Website interaction and automation | Browser automation |
| `agent-analytics` | Agent-controlled website analytics | Analytics |
| `agent-chat` | Real-time chat rooms for AI agents | Communication |
| `agent-step-sequencer` | Multi-step scheduler for complex requests | Automation |
| `arxiv-search-collector` | Model-driven academic paper retrieval | Research |
| `aeo-prompt-research-free` | Answer Engine Optimization discovery | Research/SEO |
| `Agent Browser` | Fast Rust-based headless browser automation | Browser |

### Security

| Slug | Description | Source |
|------|-------------|--------|
| `clawsec/clawsec` | Complete security skill suite: drift detection, audits, skill integrity | prompt-security/clawsec |

### CI/CD and Development Workflow

| Slug | Description | Source |
|------|-------------|--------|
| `gitgoodordietrying/cicd-pipeline` | CI/CD pipeline creation with GitHub Actions | ClawHub |
| `lobehub/ci-gen` | Auto-generate GitHub Actions CI/CD workflows from repo analysis | Lobehub |
| `alirezarezvani/senior-devops` | Comprehensive DevOps: IaC, containers, cloud deployment | ClawHub |

---

## Community Skills (Reported by Users)

Skills known from community mentions and testimonials. Slugs may vary — verify on clawhub.ai.

| Skill | Source | Community Use Case |
|-------|--------|-------------------|
| Sentry integration | @nateliason | Webhook → auto-resolve errors → open PRs |
| Winix air purifier control | @antonplex | IoT air quality management |
| Obsidian second brain | @christinetyip | Notes that build while you chat |
| CoPilot proxy | @jonahships_ | Route CoPilot as API endpoint |
| Home automation combo | community | Lights, thermostat, calendar-aware |
| Lemonade Insurance | @Hormold | Dispute resolution — autonomous |

---

## Skill Categories on ClawHub

Based on the documented skills taxonomy:

### Development
- GitHub, git, code-review, sentry, CI/CD integrations

### Productivity
- Tasks, calendar, email, Obsidian, notes

### Research
- web-research, brave-search, perplexity, academic-search

### Home & IoT
- home-assistant, IoT device controllers, environmental sensors

### Media & Creative
- image-gen, music-gen, video-gen, TTS

### Communication
- Slack summaries, email, messaging integrations

### Finance & Business
- Invoice tracking, expense management

---

## Installing from ClawHub vs Manually

| Method | When to Use |
|--------|------------|
| `openclaw skills install <slug>` | Official ClawHub skills — automatic VirusTotal scanning |
| `openclaw skills install ./local-path/` | Custom/private skills you've written |
| Copy to `~/.openclaw/skills/` | Quick local deployment, no version tracking |
| Copy to `<workspace>/skills/` | Project-specific skills with highest precedence |

---

## Security: VirusTotal Integration

Skills installed from ClawHub are automatically scanned by VirusTotal before installation. The scan result is shown during install and on the skill's ClawHub page.

This does NOT mean the skill is safe — VirusTotal catches malware but not logic-level prompt injection or privacy concerns. Always read the `SKILL.md` of any third-party skill.

```bash
# After installing, review the skill
cat ~/.openclaw/skills/<skill-name>/SKILL.md
```

---

## Publishing Your Own Skill to ClawHub

```bash
# Install the clawhub CLI
npm install -g clawhub

# Authenticate
clawhub login

# Validate your skill before publishing
clawhub validate ./my-skill/

# Publish
clawhub publish ./my-skill/

# Update after changes
clawhub sync --all
```

Skills must use the AgentSkills-compatible `SKILL.md` format with valid frontmatter.

---

## Searching ClawHub from CLI [Unconfirmed]

There may be a search command for the catalog:

```bash
# Unconfirmed — verify against live clawhub.ai docs
clawhub search "home automation"
clawhub list --category development
```

---

## Skill Anatomy: What's in a SKILL.md

Every skill is a single `SKILL.md` file with a YAML frontmatter header followed by markdown body content. The body is injected verbatim into the agent's system prompt when the skill is active.

### Frontmatter Fields

```yaml
---
name: My Skill Name
version: 1.0.0
description: One-line description for ClawHub catalog
author: yourname
slug: my-skill-name
tags: [development, productivity]
requires:
  tools: [exec, web_search]     # Tools this skill needs
  skills: []                    # Dependent skills (optional)
config:
  - key: MY_SKILL_API_KEY
    description: API key for the external service
    required: true
---
```

### Body Content

The body is pure markdown — instructions for the agent:

```markdown
# My Skill Name

You have access to [service/tool]. When the user asks about [topic]:

1. [What to do first]
2. [How to call the tool or service]
3. [How to format the response]

## Available Commands

- `action one`: [description]
- `action two`: [description]

## Configuration

This skill requires `MY_SKILL_API_KEY` to be set in your environment.
```

### Key Design Principles

- **Be specific**: Vague instructions produce vague behavior. Tell the agent exactly what to do.
- **Provide examples**: Include example inputs and expected outputs in the SKILL.md.
- **Declare tool requirements**: If your skill needs `exec` or `browser`, declare it in `requires.tools` so users know what permissions are needed.
- **Handle failure gracefully**: Include instructions for what to do when tools fail or return errors.

---

## Skill Size Guidelines

Skills are injected into the system prompt on every agent invocation where the skill is active. Larger skills = more tokens = higher cost and latency.

| Skill Size | Tokens (approx) | Recommended For |
|-----------|-----------------|-----------------|
| Micro (<100 lines) | 500-1,000 | Simple integrations, single-purpose tools |
| Standard (100-300 lines) | 1,000-3,000 | Full-featured skills with multiple workflows |
| Large (300-600 lines) | 3,000-6,000 | Complex domain skills (GitHub, Obsidian) |
| Oversized (>600 lines) | 6,000+ | Consider splitting into multiple skills |

**Tip**: The official docs warn that skills "are part of every agent invocation" — keep them focused. Split multi-domain skills into separate files.

---

## Skill Discovery: Finding Skills Beyond ClawHub

Skills don't have to come from ClawHub. Community sources:

| Source | How to Find |
|--------|------------|
| GitHub search | Search `SKILL.md openclaw` or `AgentSkills` |
| Discord `#skills` channel | https://discord.gg/clawd — community shares custom skills |
| GitHub Gists | Search gists for `SKILL.md` |
| Personal repos | Many power users publish their skill collections |

---

## Skill Versioning and Updates

```bash
# Check installed skill versions
openclaw skills list --versions

# Update a specific skill
openclaw skills update github

# Update all skills (checks ClawHub for newer versions)
openclaw skills update --all

# Pin a skill to a specific version
openclaw skills install github@1.2.0

# View a skill's changelog
openclaw skills changelog github
```

When a skill update changes the behavior significantly, review the diff before applying:

```bash
# Compare current vs new version
openclaw skills diff github
```

---

## Managing Skills Per Agent

Skills can be scoped globally or per-agent:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        // This agent gets only work-relevant skills
        skills: ["github", "calendar", "code-review", "tasks"],
      },
      {
        id: "personal",
        // Personal agent gets different skill set
        skills: ["obsidian", "home-assistant", "music-gen"],
      },
      {
        id: "research",
        // Research agent
        skills: ["web-research", "brave-search", "perplexity"],
      },
    ],
  },
}
```

Skills not in the `skills` list are NOT active for that agent, even if installed globally. This is important for both performance (fewer tokens) and security (limited tool surface).

---

## Related Topics
- [best-skills.md](best-skills.md) — Top recommended skills
- [custom-skill-creation.md](custom-skill-creation.md) — Write your own
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug skill issues
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Skill security
- [../03-optimal-setups/tools-reference.md](../03-optimal-setups/tools-reference.md) — Tools skills can use

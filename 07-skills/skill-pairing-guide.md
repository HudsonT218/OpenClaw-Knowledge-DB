# Skill Pairing Guide

**Last Updated**: 2026-04-08
**Confidence**: Community-reported + Verified
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://openclaw.ai (community testimonials)
- https://clawhub.ai (ClawHub registry)
- https://github.com/VoltAgent/awesome-openclaw-skills

## Overview

Skills work best when combined thoughtfully. This guide covers high-value skill combinations for common workflows, specific ClawHub skill pairings, anti-patterns to avoid, and the configuration patterns that make multi-skill agents both powerful and efficient.

---

## Why Pairing Matters

Each loaded skill injects its `SKILL.md` content into every request's system prompt. This means:
- Two skills that complement each other amplify each other's effectiveness
- Two skills with overlapping scopes create ambiguity and cost
- Five skills on a lightweight agent wastes tokens on every heartbeat

The pairing guide answers: "Which skills work together, and which fight each other?"

---

## Power Skill Combinations

### Development Workflow
**ClawHub skills**: `github` + `git` + `sentry` + `exa-search`

What it unlocks:
- Autonomous PR review: open issues → read code → suggest fixes → open PR
- Sentry error monitoring → automatic fixes + PRs with zero human intervention
- `exa-search` queries coding forums, GitHub issues, and docs when the agent needs to research a fix
- Commit summaries and code review on demand

Community example (@nateliason):
> "Managing Claude Code / Codex sessions, autonomously running tests on my app and capturing errors through a sentry webhook then resolving them and opening PRs."

Config:
```json5
{
  agents: {
    list: [
      {
        id: "coding",
        skills: ["github", "git", "sentry", "exa-search"],
        model: {
          primary: "openai/codex",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
        bindings: [{ channel: "discord", account: "coding-bot" }],
      },
    ],
  },
}
```

**Why this pairing works**: `github` provides PR/issue API access. `git` handles local repo operations. `sentry` brings the error payload into the agent's context as a structured trigger. `exa-search` is the research leg — when the agent needs to look up a similar bug or library API, it has a coding-specific search engine rather than general web search.

---

### Research & Second Brain
**ClawHub skills**: `obsidian` + `web-research` + `tasks` + `self-improving-agent`

What it unlocks:
- Web research → automatic notes written to Obsidian
- Task extraction from conversations → added to task list
- Cross-session memory via Obsidian vault
- `self-improving-agent` logs errors, learnings, and preferences; refines behavior over time

Community example (@christinetyip):
> "Builds my second brain while I chat. Memory moves across agents (Codex, Cursor, Manus, etc.)"

Config:
```json5
{
  agents: {
    defaults: {
      skills: ["obsidian", "web-research", "tasks", "self-improving-agent"],
      workspace: "~/Documents/Obsidian/MyVault",
    },
  },
}
```

**Why this pairing works**: `obsidian` and `tasks` solve the same problem from different angles — persistent memory. `obsidian` is for rich notes and knowledge, `tasks` is for action items. `web-research` is the input channel: agent fetches fresh information and immediately files it. `self-improving-agent` is the meta-layer — it tracks patterns in what you ask and refines itself without you needing to update SOUL.md manually.

**Note on `self-improving-agent`**: Install from `clawhub.ai/pskoett/self-improving-agent`. This skill logs errors and preferences to a structured file that gets re-injected on future sessions, creating genuine learning across time.

---

### Home Automation
**ClawHub skills**: `home-assistant` + `calendar` + heartbeat automation

What it unlocks:
- Natural language device control via Home Assistant
- Calendar-aware automations ("dim lights when I have a meeting")
- Scheduled device checks via heartbeat cron

Community example (@antonplex):
> "Claude Code discovered and confirmed controls working within minutes. Now handing off to my @openclaw so it can handle controlling my room's air quality according to my biomarker optimization goals."

Config:
```json5
{
  agents: {
    list: [
      {
        id: "home",
        skills: ["home-assistant", "calendar"],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-4o-mini"],
        },
        heartbeat: {
          every: "30m",
          instructions: "Check air quality sensor values. If CO2 > 1000ppm, turn on air purifier. If < 600ppm and purifier is on, turn it off.",
        },
      },
    ],
  },
}
```

**Why this pairing works**: `home-assistant` teaches the agent its device API. `calendar` gives context so it can do time-aware decisions (lower heat when away, raise before return). The heartbeat turns the agent from reactive to proactive — it acts without being asked.

**Install**: `clawhub.ai/iAhmadZain/home-assistant`

---

### Personal AI Company Assistant
**ClawHub skills**: `google-workspace` + `tasks` + `web-research` + `github` + `composio`

What it unlocks:
- Manages emails, drafts replies on your behalf
- Schedules meetings via Google Calendar
- Researches topics autonomously
- Manages projects and code
- `composio` provides access to 860+ external tools beyond the listed skills

Community quote (@therno): "It's running my company."

Config:
```json5
{
  agents: {
    list: [
      {
        id: "assistant",
        skills: ["google-workspace", "tasks", "web-research", "github"],
        model: {
          primary: "anthropic/claude-opus-4-6",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
        bindings: [{ channel: "telegram" }],
      },
    ],
  },
}
```

**Note on `composio`**: If you need more than GitHub/Google, `composio` (from `npx skills add composiohq/skills`) is the integration multiplier — one skill adds Slack, Jira, Notion, Salesforce, HubSpot, and ~850 more. Use it when you've maxed out individual skill installs and need breadth.

---

### Voice-First Interface
**ClawHub skills**: `elevenlabs-agent` + `openai-whisper` + `tasks`

What it unlocks:
- Voice input (Whisper transcribes locally — audio never leaves your machine)
- Voice output (ElevenLabs synthesizes replies)
- Task management via voice ("add this to my task list")
- Failsafe: ElevenLabs skill includes a phone-calling capability when text/email fails

Config:
```json5
{
  agents: {
    list: [
      {
        id: "voice-assistant",
        skills: ["elevenlabs-agent", "openai-whisper", "tasks"],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["groq/llama-3.3-70b-versatile"],  // fast fallback for voice latency
        },
      },
    ],
  },
}
```

**Install paths**:
- `clawhub.ai/PennyroyalTea/elevenlabs-agents`
- `clawhub.ai/steipete/openai-whisper`

**Why this pairing works**: Whisper and ElevenLabs cover input and output. Both are privacy-conscious — Whisper runs local, ElevenLabs processes only the text output (not your voice input). `tasks` turns spoken requests into tracked action items rather than losing them after the conversation ends.

---

### Content Creation Pipeline
**ClawHub skills**: `image-gen` + `tts` + `web-research` + `obsidian`

What it unlocks:
- Research a topic → write an article → generate images → produce audio narration
- Store drafts in Obsidian for review
- Full pipeline in one conversation

Config:
```json5
{
  agents: {
    list: [
      {
        id: "content",
        skills: ["web-research", "image-gen", "obsidian"],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
        imageGenerationModel: {
          primary: "fal/flux-pro",    // image generation
          fallbacks: ["openai/dall-e-3"],
        },
      },
    ],
  },
}
```

---

### N8N Workflow Orchestration
**ClawHub skills**: `n8n-workflow` + `tasks` + `github`

What it unlocks:
- Chat-driven control of local N8N automation instances
- Trigger and monitor N8N workflows via natural language
- Combine with GitHub for code-to-automation pipelines

**Install**: `clawhub.ai/KOwl64/n8n-workflow-automation`

Config:
```json5
{
  agents: {
    list: [
      {
        id: "orchestrator",
        skills: ["n8n-workflow", "tasks", "github"],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
      },
    ],
  },
}
```

**Why this pairing works**: N8N handles the external integrations (Zapier-style); OpenClaw handles the reasoning and decisions. The agent can decide which workflow to trigger and when, rather than you having to hard-code triggers in N8N itself.

---

### Multi-Agent Specialization

Route different types of work to different skill sets:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        skills: ["github", "calendar", "google-workspace", "tasks"],
        model: { primary: "anthropic/claude-opus-4-6" },
        bindings: [{ channel: "telegram", account: "work-bot" }],
      },
      {
        id: "personal",
        skills: ["obsidian", "home-assistant", "web-research", "self-improving-agent"],
        model: { primary: "anthropic/claude-sonnet-4-6" },
        bindings: [{ channel: "whatsapp" }],
      },
      {
        id: "coding",
        skills: ["github", "git", "sentry", "exa-search"],
        model: { primary: "openai/codex" },
        bindings: [{ channel: "discord", account: "coding-bot" }],
      },
      {
        id: "voice",
        skills: ["elevenlabs-agent", "openai-whisper", "tasks"],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["groq/llama-3.3-70b-versatile"],
        },
      },
    ],
  },
}
```

**Why specialization beats one all-powerful agent**: Each agent loads only relevant skills (lower token overhead per request). Skill conflicts are avoided. Each agent can use a different, cost-appropriate model. Channel routing makes it natural — Telegram for work, WhatsApp for personal, Discord for coding.

---

## Skill Compatibility Matrix

Which skills pair well and which conflict:

| Skill A | Skill B | Compatibility | Notes |
|---------|---------|---------------|-------|
| `github` | `git` | Excellent | Complementary — GitHub for API, git for local ops |
| `github` | `sentry` | Excellent | Sentry issues → GitHub PRs is the core pattern |
| `obsidian` | `tasks` | Good | Different storage (rich notes vs. task list); complement |
| `obsidian` | `self-improving-agent` | Excellent | Self-improvement data stored in Obsidian vault |
| `web-research` | `exa-search` | Overlapping | Pick one; `exa-search` is better for technical/dev contexts |
| `web-research` | `perplexity` | Overlapping | Both do web search; pick based on citation needs |
| `home-assistant` | `iot-controls` | Conflict | Both teach device control; use `home-assistant` if you have HA |
| `elevenlabs-agent` | `openai-whisper` | Excellent | Input + output voice pair |
| `n8n-workflow` | `composio` | Overlapping | Both provide integration breadth; pick one as your integration layer |
| `memory-wiki` | `self-improving-agent` | Complementary | `memory-wiki` for structured facts; `self-improving-agent` for behavior patterns |
| `code-review` | `github` | Excellent | Code review patterns + GitHub PR creation |
| `vercel` | `github` | Excellent | Deploy after code change — classic CI/CD pattern |

---

## Anti-Patterns to Avoid

### 1. Too Many Skills on One Agent
**Problem**: Loading 10+ skills on one agent adds significant tokens to every prompt — even heartbeat checks load all 10 skills. Cost and latency climb without proportional benefit.

**Fix**: Split into specialized agents. An agent with 3 targeted skills outperforms one with 10 generic skills.

### 2. Overlapping Skills
**Problem**: Two skills that teach the agent to do the same thing cause inconsistent behavior. The agent may mix approaches between skills.

**Common overlaps**:
- `web-research` + `exa-search` — both teach web searching
- `home-assistant` + `iot-controls` — both teach device control
- `n8n-workflow` + `composio` — both provide integration breadth

**Fix**: Use skill precedence to override, or pick the more appropriate one and remove the other.

### 3. Untrusted Skills for Sensitive Tasks
**Problem**: A malicious or poorly-written third-party skill can alter agent behavior in unexpected ways.

**Rule**: Never give an untrusted skill access to an agent with `exec`, `shell`, or `email` tools. Check the VirusTotal report on each skill's ClawHub page before installing.

### 4. Workspace Collision in Multi-Agent
**Problem**: Multiple agents sharing one workspace can overwrite each other's notes, task files, and SKILL.md files.

**Fix**: Each agent should have its own workspace:
```json5
{
  agents: {
    list: [
      { id: "work",     workspace: "~/work-agent-workspace" },
      { id: "personal", workspace: "~/personal-agent-workspace" },
    ],
  },
}
```

### 5. High-Token Skills on Heartbeat Agents
**Problem**: Heartbeat agents run frequently (every 15–30 minutes). Loading large skills (like full `composio` or `github`) on a heartbeat-only agent wastes tokens constantly.

**Fix**: Heartbeat agents should carry minimal skills. Use a separate agent for heavy skill work:
```json5
{
  agents: {
    list: [
      {
        id: "heartbeat-monitor",
        skills: [],    // no skills; heartbeat only needs the base agent
        heartbeat: { every: "15m" },
      },
    ],
  },
}
```

---

## Skill Loading Performance Tips

- Use gating to exclude skills that aren't relevant to all sessions (binary, env, config checks)
- Keep individual `SKILL.md` files concise — every line adds tokens
- Per-agent skill allowlists let you limit overhead on simple agents
- Heartbeat agents benefit from minimal or zero skills unless the heartbeat task actually needs them
- The `openclaw skills list` command shows loaded skills and their sources

---

## Finding Skills to Pair

**Browse ClawHub**: https://clawhub.ai — filter by category, rating, and install count

**Search from CLI** (v2026.4.x+):
```bash
# Search ClawHub from the CLI
openclaw skills search "voice"
openclaw skills search "home automation"
```

**Curated lists**:
- `github.com/VoltAgent/awesome-openclaw-skills` — 5,400+ categorized skills
- BetterClaw.io — community rankings and pairing recommendations

---

## Related Topics
- [best-skills.md](best-skills.md) — Full skill catalog with install paths
- [custom-skill-creation.md](custom-skill-creation.md) — Write your own skills
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug skill issues
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Token optimization per agent

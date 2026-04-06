# Skill Pairing Guide

**Last Updated**: 2026-04-06
**Confidence**: Community-reported + Verified
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://openclaw.ai (community testimonials)

## Overview

Skills work best when combined thoughtfully. This guide covers high-value skill combinations for common workflows.

## Power Skill Combinations

### Development Workflow
**Skills**: `github` + `git` + code execution tools + `sentry`

What it unlocks:
- Autonomous PR review: open issues → read code → suggest fixes → open PR
- Sentry error monitoring → automatic fixes + PRs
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
        skills: ["github", "git", "code-review"],
        model: { primary: "openai/codex" },
      },
    ],
  },
}
```

---

### Research & Second Brain
**Skills**: `obsidian` + `web-research` + `tasks`

What it unlocks:
- Web research → automatic notes in Obsidian
- Task extraction from conversations
- Memory that persists across sessions via Obsidian notes

Community example (@christinetyip):
> "Builds my second brain while I chat. Memory moves across agents (Codex, Cursor, Manus, etc.)"

Config:
```json5
{
  agents: {
    defaults: {
      skills: ["obsidian", "web-research", "tasks"],
      workspace: "~/Documents/Obsidian/MyVault",
    },
  },
}
```

---

### Home Automation
**Skills**: IoT control skills + `calendar` + heartbeat automation

What it unlocks:
- Scheduled device control (air purifier, lights, etc.)
- Calendar-aware automations
- Biomarker/goal-driven home optimization

Community example (@antonplex):
> "Claude Code discovered and confirmed controls working within minutes. Now handing off to my @openclaw so it can handle controlling my room's air quality according to my biomarker optimization goals."

---

### Personal AI Company Assistant
**Skills**: `email` + `calendar` + `tasks` + `web-research` + `github`

What it unlocks:
- Manages emails, drafts replies
- Schedules meetings
- Researches topics autonomously
- Manages projects and code

Community quote (@therno): "It's running my company."

---

### Multi-Agent Specialization

Route different types of work to different skill sets:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        skills: ["github", "calendar", "email", "tasks"],
        model: { primary: "anthropic/claude-opus-4-6" },
        bindings: [{ channel: "telegram", account: "work-bot" }],
      },
      {
        id: "personal",
        skills: ["obsidian", "home-assistant", "web-research"],
        model: { primary: "anthropic/claude-sonnet-4-6" },
        bindings: [{ channel: "whatsapp" }],
      },
      {
        id: "coding",
        skills: ["github", "git", "sentry"],
        model: { primary: "openai/codex" },
        bindings: [{ channel: "discord", account: "coding-bot" }],
      },
    ],
  },
}
```

---

## Anti-Patterns to Avoid

1. **Too many skills on one agent** — adds tokens to every prompt, increases cost and latency. Split into specialized agents instead.

2. **Overlapping skills** — two skills that teach the agent to do the same thing can cause inconsistent behavior. Use skill precedence to override.

3. **Untrusted skills for sensitive tasks** — never give an untrusted third-party skill access to an agent with `exec` or email tools.

4. **Workspace collision in multi-agent** — each agent should have its own workspace. Sharing a workspace can cause agents to overwrite each other's notes.

---

## Skill Loading Performance Tips

- Use gating to exclude skills that aren't relevant to all sessions (binary, env, config checks)
- Keep individual SKILL.md files concise
- Per-agent skill allowlists let you limit overhead on simple agents

---

## Related Topics
- [best-skills.md](best-skills.md) — Skill catalog
- [custom-skill-creation.md](custom-skill-creation.md) — Write your own
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug issues
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns

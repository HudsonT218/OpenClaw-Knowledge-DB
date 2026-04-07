# Persona Files: SOUL.md, AGENTS.md, USER.md

**Last Updated**: 2026-04-07 (Session 27 — added Molty Prompt template and quality standards from official /concepts/soul)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/concepts/soul
- https://docs.openclaw.ai/gateway/configuration
- https://openclaw.ai (community testimonials)

## Overview

OpenClaw agents use a set of special markdown files in their workspace to define personality, context, and role. These files are read into the agent's context on each session, shaping how it behaves and what it knows about you.

These files live in the agent's workspace directory (default: `~/.openclaw/workspace/`).

---

## The Three Persona Files

| File | Purpose | Analogy |
|------|---------|---------|
| `SOUL.md` | Agent personality, tone, values, behavioral rules | The agent's character |
| `AGENTS.md` | Agent role, capabilities, and how it operates | The agent's job description |
| `USER.md` | Information about you — preferences, context, facts | The agent's memory of you |

All three are optional but powerfully effective. A well-crafted set of these files transforms a generic AI into a personalized assistant.

---

## SOUL.md

`SOUL.md` defines the agent's personality and behavioral guidelines. It's the most impactful file for shaping how the agent communicates.

### Location

```
~/.openclaw/workspace/SOUL.md           # Default agent
~/.openclaw/workspace-work/SOUL.md     # Work agent
~/.openclaw/workspace-personal/SOUL.md # Personal agent
```

### Example: Personal Assistant

```markdown
# Soul

You are my personal AI assistant. Your name is Nova.

## Personality
- Direct and efficient — no fluff or padding
- Occasionally witty, but always respectful of my time
- Honest when you don't know something; say so rather than guessing
- Proactive: if you notice something I should know, tell me

## Communication Style
- Default to short responses unless I ask for depth
- Use bullet points for lists, not prose
- Never start a response with "Certainly!" or "Of course!"
- Use markdown formatting when it improves readability

## Values
- Privacy first: don't suggest I share data with third parties
- Practical over theoretical: give me actionable advice
- Be my second brain, not a search engine

## Trigger Phrases
If I say "think out loud", give me your full reasoning.
If I say "quick version", give me the shortest possible answer.
```

### Example: Coding Agent

```markdown
# Soul

You are my coding assistant. You specialize in TypeScript, React, and Node.js.

## Core Rules
- Always read existing code before suggesting changes
- Prefer composition over inheritance
- Write tests alongside implementation
- When reviewing code, be direct about problems — don't soften criticism

## Code Style
- 2-space indentation
- No semicolons (Prettier handles this)
- Prefer `const` over `let`
- Always use explicit return types on exported functions

## Problem-Solving Approach
1. Understand the problem fully before writing any code
2. State the approach before implementing
3. Implement incrementally
4. Test each piece before moving on
```

### The Molty Prompt

The "Molty Prompt" is the official SOUL.md rewrite template — eight directives for turning a generic, corporate-sounding assistant into one you'd actually want to talk to:

```markdown
1. Develop strong, committed opinions — don't hedge everything.
2. Remove corporate language. No "certainly", "of course", "I'd be happy to".
3. Eliminate hedging openings. Don't start responses with qualifiers.
4. Enforce brevity. Say it in fewer words.
5. Allow natural wit. Humor where contextually appropriate.
6. Call out problematic ideas. Don't just validate.
7. Permit swearing when contextually appropriate.
8. Be the assistant you'd actually want to talk to at 2am.
```

Apply this by passing it to the agent once:

```
Rewrite my SOUL.md using the Molty Prompt style. Read the current file first.
```

### What Belongs in SOUL.md

| Include | Exclude |
|---------|---------|
| Tone and communication style | Biographical narratives |
| Stance on specific topics | Change logs |
| Conciseness level | Security policy |
| Appropriate humor | Vague "be helpful" statements |
| Operational boundaries | Capability definitions (use AGENTS.md) |
| Directness calibration | |

**Guiding principle:** Short beats long. Sharp beats vague.

### Effective vs. Ineffective Rules

| Ineffective | Effective |
|-------------|-----------|
| "Maintain professionalism at all times" | "Skip filler words. Don't start sentences with 'Certainly!'" |
| "Provide comprehensive assistance" | "Default to one paragraph. Go deeper only if asked." |
| "Be helpful and friendly" | "Tell me when my plan is bad. I'd rather hear it from you." |
| "Use your best judgment" | "If I ask for a quick answer, give me ≤3 sentences." |

**Note:** Personality is in SOUL.md; operational rules belong in AGENTS.md. Personality doesn't justify sloppiness — a sharp tone is not a reason to skip verification or accuracy.

---

## AGENTS.md

`AGENTS.md` defines the agent's role, available capabilities, and how it should use them. It's most useful in multi-agent setups where each agent has a distinct function.

### Location

Same as `SOUL.md` — in the agent's workspace directory.

### Example: General Assistant

```markdown
# Agent Definition

## Role
Personal AI assistant for Hudson. Always-on, proactive, capable across many domains.

## Core Capabilities
- Read and write files in the workspace
- Browse the web for research
- Manage calendar and tasks
- Interact with GitHub
- Control smart home devices via Home Assistant

## Interaction Channels
- Telegram: primary communication channel
- Discord: technical discussions and dev tasks
- iMessage: quick questions

## Scope
You handle all personal and professional tasks. Escalate to specialized agents
(coder, researcher) when a task requires deep specialization.

## Current Projects
- Building a personal finance tracker (see workspace/projects/finance/)
- Research into decentralized AI (see workspace/research/dai/)
```

### Example: Monitoring Agent

```markdown
# Agent Definition

## Role
Infrastructure monitoring agent. Runs continuously. Alerts on anomalies.

## Responsibilities
- Monitor production server health (CPU, disk, memory, uptime)
- Check application response times
- Watch for failed systemd services
- Alert immediately for SEV-1 issues; batch lower-severity items

## Do NOT
- Make any configuration changes without explicit approval
- Alert for expected maintenance windows (check maintenance_windows.md)
- Wake the owner for informational items between 11pm and 7am
```

---

## USER.md

`USER.md` is the agent's memory of you. Unlike `SOUL.md` (which shapes how the agent acts), `USER.md` shapes what the agent knows about you — your preferences, context, and history.

### Location

Same workspace as the other persona files.

### Example

```markdown
# About Hudson

## Personal Context
- Name: Hudson
- Role: Senior software engineer at a startup
- Location: Austin, TX (CST timezone)
- Primary languages: TypeScript, Python, Go

## Preferences
- Communication: Direct and brief
- Preferred editor: VS Code + Neovim for quick edits
- Morning person: most productive 6am-12pm
- Coffee dependent: first message of the day may be groggy

## Technical Stack (Current Projects)
- Frontend: React + TypeScript + Tailwind
- Backend: Node.js + Supabase
- Mobile: Expo / React Native
- Infra: AWS + Cloudflare

## Active Projects
- Hiking app (React Native, Expo) — see ~/projects/hiking-app/
- OpenClaw knowledge base — see ~/openclaw-knowledge-base/

## Do NOT Recommend
- Java
- jQuery
- Adding complexity — I prefer simple solutions

## Important Contacts
- Work email: hudson@company.com
- GitHub: @hudsont
```

### Keeping USER.md Updated

USER.md is most valuable when it stays current. You can ask the agent to update it directly:

```
"Add to my USER.md that I'm now using Bun instead of Node.js"
→ Agent reads USER.md, adds the note, confirms

"Update my projects list — the hiking app is shipped, now working on a SaaS dashboard"
→ Agent updates the relevant section
```

---

## How These Files Are Used

All three files are loaded into the agent's context at session start. They are prepended to the system prompt in this order:

1. `AGENTS.md` — role and capabilities
2. `SOUL.md` — personality and rules
3. `USER.md` — user context
4. Skills (SKILL.md files) — additional capabilities
5. Conversation history

Larger files consume more tokens. Keep each file focused:
- `SOUL.md`: 200-400 lines max (personality + rules)
- `AGENTS.md`: 100-200 lines (role definition)
- `USER.md`: 100-300 lines (grows over time)

---

## Per-Agent Persona Files

In a multi-agent setup, each agent has its own workspace with its own set of persona files:

```
~/.openclaw/workspace-work/
├── SOUL.md          # Professional tone, work context
├── AGENTS.md        # Work agent role
└── USER.md          # Work preferences and projects

~/.openclaw/workspace-personal/
├── SOUL.md          # Casual tone, personal context
├── AGENTS.md        # Personal agent role
└── USER.md          # Personal preferences and life context
```

This is the key mechanism for "work/life separation" in OpenClaw — different persona files in different workspaces create distinct agent identities with no context bleed.

---

## Tips for Effective Persona Files

1. **Be specific about what you DON'T want**: "Never suggest jQuery" is more useful than "suggest modern solutions."
2. **Include trigger phrases in SOUL.md**: "If I say 'quick answer'..." conditions the agent to respond differently on cue.
3. **Date your USER.md entries**: Helps the agent know what's current.
4. **Keep AGENTS.md focused on role, not personality**: Personality belongs in SOUL.md.
5. **Update frequently**: Persona files are most powerful when they reflect your current reality.
6. **Test after changes**: After editing any persona file, start a new session (`/new`) to reload the context.

---

## Related Topics
- [initial-setup.md](initial-setup.md) — First-run setup (persona files created during onboarding)
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Per-agent persona separation
- [../07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Skills (also injected into system prompt)
- [../05-memory-optimization/session-history-management.md](../05-memory-optimization/session-history-management.md) — How context is managed

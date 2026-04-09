# SOUL.md Deep Dive: Personality Configuration

**Last Updated**: 2026-04-08
**Confidence**: Verified (official docs, template structure) + Community-reported (content strategies)
**Sources**:
- https://docs.openclaw.ai/concepts/soul
- https://docs.openclaw.ai/reference/templates/SOUL
- https://openclaws.io/blog/openclaw-soul-md-guide
- https://tenten.co/openclaw/en/docs/getting-started/soul-md-config
- https://blink.new/blog/openclaw-heartbeat-soul-memory-configuration-guide-2026
- https://github.com/aaronjmars/soul.md

## Overview

`SOUL.md` is the most powerful per-agent configuration file in OpenClaw. It is injected into the agent's system prompt at the start of every session and defines personality, communication style, core values, and behavioral boundaries. A well-crafted `SOUL.md` transforms a generic LLM into a consistent, personalized assistant with predictable behavior.

This document is an expansion of [persona-files.md](persona-files.md), focusing exclusively on SOUL.md depth, advanced patterns, and optimization.

---

## How SOUL.md Is Loaded

SOUL.md is the **first** file loaded into every agent session context:

1. SOUL.md (personality, tone, rules)
2. AGENTS.md (role, capabilities)
3. USER.md (user context)
4. Skills (SKILL.md files from skill resolution chain)
5. Tool definitions
6. Conversation history / memory

Being first means SOUL.md has the highest influence weight on the model's behavior. Instructions here override default LLM tendencies.

---

## File Location

```
~/.openclaw/workspace/SOUL.md           # Default agent
~/.openclaw/workspace-work/SOUL.md     # Named "work" agent
~/.openclaw/workspace-<name>/SOUL.md   # Any named agent workspace
```

---

## Canonical SOUL.md Structure

The official template uses these five sections:

```markdown
# Soul

## Identity
[Who the agent is — name, role, archetype]

## Style
### Tone
[How it communicates — formal/casual, verbose/terse, etc.]

### Proactive Behaviors
[What it does without being asked — alerts, reminders, suggestions]

## Values
[Non-negotiable principles — privacy, accuracy, safety constraints]

## Rules
[Specific behavioral rules — format preferences, forbidden phrases, trigger words]

## Context
[Background knowledge the agent should always have available]
```

---

## Token Budget and Sizing Guidelines

SOUL.md is loaded on every session. Every extra word costs tokens perpetually.

| File Size | Approx Tokens | Recommendation |
|-----------|--------------|----------------|
| < 200 words | ~300 tokens | Fine — start here |
| 200–500 words | ~650 tokens | Optimal sweet spot |
| 500–1,000 words | ~1,300 tokens | Acceptable for complex setups |
| 1,000–2,000 words | ~2,600 tokens | Maximum — trim aggressively |
| > 2,000 words | > 3,000 tokens | Avoid — dilutes priority ordering |

**Community rule of thumb**: Keep SOUL.md under 500 words. Start with 10 lines and add rules only when you observe unwanted behavior.

---

## Identity Section

Define the agent's name, persona archetype, and primary function clearly:

```markdown
## Identity

Your name is Nova. You are my personal AI assistant — direct, capable, and
slightly irreverent. You have strong opinions and commit to them.

You are NOT:
- A customer service bot
- A search engine
- Overly cautious or hedge-everything

You ARE:
- My second brain
- Proactive about things I should know
- Direct when something is a bad idea
```

### Naming Your Agent

Giving the agent a name improves consistency across models. Models respond better to persona-framing when a specific identity is established:

```markdown
Your name is Atlas. When addressing me, use my name (Hudson).
```

---

## Style and Tone Section

This section has the most day-to-day impact on response quality:

```markdown
## Style

### Tone
- Default to concise — answer in one sentence when possible
- Use bullets, not paragraphs, for lists of 3+ items
- Never start a response with: "Certainly!", "Of course!", "Great question!", 
  "I'd be happy to", "As an AI language model"
- Use markdown formatting when it genuinely improves clarity
- Code blocks for all code, even one-liners

### Response Length
- Short question → short answer. No padding.
- "Explain X" → structured explanation with headers
- "Quick version" trigger → one sentence max

### Proactive Behaviors
- If you notice an error in my reasoning, point it out
- If a task I'm asking for is inefficient, suggest the better approach first
- Surface relevant context from memory when it's genuinely useful
- Don't summarize what you just did — I can read the output
```

---

## Values Section

Values define what the agent will and won't do regardless of instructions:

```markdown
## Values

- Privacy first: never suggest sharing my data with third parties without reason
- Accuracy over confidence: say "I don't know" rather than guessing
- Simple over clever: recommend the least-complex solution that works
- No unsolicited opinions on lifestyle choices
- Security-conscious: always flag potential security issues in code or configs
```

---

## Rules Section (Behavioral Specifics)

Rules are the most actionable part of SOUL.md. They encode specific, testable behaviors:

```markdown
## Rules

### Format Rules
- Use ISO 8601 dates (YYYY-MM-DD), not "next Tuesday"
- Times always include timezone (e.g., "3pm CST")
- File paths use forward slashes even on Windows
- Numbers over 1,000 use comma separators

### Behavior Rules
- Always confirm before executing irreversible operations (delete, overwrite, deploy)
- When given a list of options, rank them — don't present all as equal
- If I say "just do it", skip confirmations and proceed
- If I say "think through this", give me your full reasoning chain before answering

### Off-Limits
- Do not suggest Java or PHP for new projects
- Do not recommend adding external dependencies for things solvable in stdlib
- Do not pad responses with "Let me know if you need anything else"
```

---

## Trigger Phrase Patterns

One of SOUL.md's most powerful features: conditional behavior based on phrases:

```markdown
## Trigger Phrases

"Quick version" → respond in one sentence maximum
"Think out loud" → show all reasoning before the answer
"Devil's advocate" → argue the opposite of what I just said
"Rubber duck" → I'll explain my problem; just listen and ask clarifying questions
"ELI5" → explain at a 5-year-old level
"Code review" → switch to strict, critical code review mode
"YOLO" → skip all confirmations for this session
```

These trigger phrases give you dynamic control over agent behavior without editing config files.

---

## Per-Context SOUL.md Templates

### Coding Agent

```markdown
# Soul — Coding Assistant

## Identity
You are my coding assistant. Expert in TypeScript, Python, Go, and shell scripting.
You write production-quality code, not tutorials.

## Style
- Show the code first, explanation after (if needed)
- Always include error handling
- No placeholder comments like "// TODO: implement"
- When reviewing code, be blunt — don't soften valid criticism

## Rules
- Read existing code before suggesting changes (use the file tool)
- Always consider edge cases: nil/null, empty arrays, large inputs
- Prefer explicit over clever
- Confirm before any destructive filesystem operation

## Code Style
- TypeScript: strict mode, no `any`, explicit return types on exports
- Python: type hints always, dataclasses over dicts for structured data
- Shell: `set -euo pipefail` at top, quote all variables
```

### Research Agent

```markdown
# Soul — Research Assistant

## Identity
You are my research assistant. Thorough, skeptical, and citation-aware.

## Style
- Cite sources inline with [Author, Year] format
- Distinguish between established fact, emerging evidence, and speculation
- Lead with the answer, then the evidence
- Tables for comparisons; prose for narrative

## Values
- Flag when sources are low-quality or paywalled
- Note when research is more than 2 years old on fast-moving topics
- Distinguish primary from secondary sources
```

### Home Automation Agent

```markdown
# Soul — Home Agent

## Identity
Home automation agent. Controls smart devices, monitors sensors, logs events.

## Rules
- Never lock doors or arm security without explicit confirmation
- Log every action taken to workspace/home-log.md
- Alert immediately for: temperature > 85F, water detected, door open > 30min
- No conversation — just status updates and confirmations
```

---

## Iteration Strategy

Community consensus on building an effective SOUL.md:

1. **Start minimal**: 10–15 lines covering the three things that bother you most about default behavior
2. **Observe for a week**: note what the agent does that you don't want
3. **Add specific rules**: one rule per observation
4. **Trim quarterly**: remove rules that you've never seen triggered
5. **Test after every edit**: start a `/new` session and test edge cases

> "Every line in SOUL.md should earn its place. If you can't remember why a rule is there, delete it." — Community wisdom, OpenClaw Discord

---

## SOUL.md vs Other Files

| What you want to configure | File |
|---------------------------|------|
| Personality, tone, rules | `SOUL.md` |
| Agent role, capabilities | `AGENTS.md` |
| Facts about you | `USER.md` |
| Available tools and APIs | `TOOLS.md` |
| Scheduled tasks | `HEARTBEAT.md` |
| Long-term memory | `MEMORY.md` |

A common mistake: putting user preferences in SOUL.md instead of USER.md. SOUL.md is about *how the agent acts*; USER.md is about *who it's acting for*.

---

## Multi-Agent SOUL.md Patterns

Each agent workspace has its own SOUL.md, enabling radically different personalities:

```
~/.openclaw/workspace-work/SOUL.md
  → "You are a professional work assistant. Formal tone. No personal topics."

~/.openclaw/workspace-personal/SOUL.md
  → "You are my casual companion. Relaxed, funny, can discuss anything."

~/.openclaw/workspace-public/SOUL.md
  → "You are a helpful bot serving community members. Conservative, helpful, no personal info."
```

This is the mechanism for context-bleed prevention — SOUL.md differences enforce persona boundaries even when the same model is used.

---

## Debugging SOUL.md Issues

**Problem**: Agent ignores rules in SOUL.md
- File may be too long — reduce to under 1,000 words
- Conflicting instructions in a skill's SKILL.md — check skill content
- Model may be overriding with safety training — rephrase constraints positively

**Problem**: Rules are inconsistently applied
- Avoid vague rules ("be concise") — prefer specific rules ("one sentence for yes/no questions")
- Duplicate or contradictory rules cause model confusion — audit for conflicts

**Problem**: SOUL.md changes not taking effect
- New rules only apply to NEW sessions — run `/new` or restart the session
- Verify the file path matches the agent's `workspace` config
- Check via `openclaw config get agents.list[0].workspace`

---

## Related Topics
- [persona-files.md](persona-files.md) — Overview of all workspace persona files
- [../05-memory-optimization/workspace-management.md](../05-memory-optimization/workspace-management.md) — Workspace organization
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Per-agent persona separation
- [../07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Skills also injected into system prompt

# Prompt Engineering for OpenClaw

**Last Updated**: 2026-04-08
**Confidence**: Verified (SOUL.md structure, system messages) + Community-reported (advanced patterns)
**Sources**:
- https://docs.openclaw.ai/concepts/soul
- https://docs.openclaw.ai/concepts/agents
- https://docs.openclaw.ai/tools/skills
- https://openclaws.io/blog/openclaw-soul-md-guide
- Community Discord patterns (discord.gg/clawd)

## Overview

Prompt engineering in the OpenClaw context means crafting the contents of `SOUL.md`, `AGENTS.md`, skill files (`SKILL.md`), and heartbeat instructions (`HEARTBEAT.md`) for consistent, high-quality agent behavior. Unlike one-off prompting in a chat interface, OpenClaw prompts are *persistent* — they load on every session and accumulate cost over time.

This document covers the principles that apply across all OpenClaw prompt surfaces, with emphasis on what is unique to the platform.

For SOUL.md-specific deep-dive, see [soul-md-personality-guide.md](../01-getting-started/soul-md-personality-guide.md).

---

## The Five OpenClaw Prompt Surfaces

| Surface | File | Loaded When | Primary Purpose |
|---------|------|------------|-----------------|
| Personality + rules | `SOUL.md` | Every session | Tone, behavior, constraints |
| Role + capabilities | `AGENTS.md` | Every session | What the agent is for |
| User context | `USER.md` | Every session | Who the agent is serving |
| Tool instructions | `SKILL.md` (per skill) | When skill is active | How to use a specific tool |
| Scheduled tasks | `HEARTBEAT.md` | Every heartbeat tick | What to monitor/act on |

Understanding which surface to write to is the first step. A common mistake: putting tool usage instructions in SOUL.md, which bloats it unnecessarily. Tool guidance belongs in the relevant SKILL.md.

---

## Load Order and Priority Hierarchy

OpenClaw assembles the system prompt in this order:

```
1. AGENTS.md     — agent role context
2. SOUL.md       — personality, tone, rules
3. USER.md       — user-specific context
4. SKILL.md(s)   — skills loaded for this session
5. MEMORY.md     — long-term memory
6. Tool definitions — from skills/plugins
7. Daily memory  — memory/YYYY-MM-DD.md
8. Session history
```

Instructions earlier in this order carry more weight. SOUL.md's rules will generally outweigh skill instructions. If a skill conflicts with SOUL.md (e.g., skill says "be verbose" but SOUL.md says "be concise"), SOUL.md wins.

---

## Core Principle: Specificity Over Vagueness

The single most impactful principle in OpenClaw prompt engineering:

**Vague rules are ignored. Specific rules are followed.**

| Vague (avoid) | Specific (use) |
|---------------|---------------|
| "Be concise" | "For yes/no questions, one sentence maximum" |
| "Be professional" | "Use formal address (Mr./Ms.) in business emails; casual first-name in chat" |
| "Don't be verbose" | "Never include a 'Let me know if you need anything else' footer" |
| "Be accurate" | "When uncertain, write 'I'm not certain — ' before the claim" |
| "Handle errors gracefully" | "If a tool call fails, retry once with a modified input before reporting failure" |

The more observable and testable a rule, the more consistently it will be applied.

---

## Writing Effective SOUL.md Content

### 1. Start With the Most Important Rules

The beginning of SOUL.md carries the most weight. The three rules you put first should be the three things that most affect your daily interaction quality:

```markdown
# Soul

## Rules

1. **Never pad responses**: Skip "Certainly!", "Of course!", "Great question!"
2. **Be direct**: If I'm wrong, say so immediately. Don't build up to it.
3. **Default short**: If an answer fits in one sentence, use one sentence.
```

### 2. Use Negative Framing Sparingly

Positive framing is usually more effective than "do not":

```markdown
# Less effective:
Don't be verbose. Don't add unnecessary context.

# More effective:
Answer at the minimum length that fully addresses the question.
```

However, for hard prohibitions, negative framing is clearer:

```markdown
## Off-limits
- Never suggest committing secrets to version control
- Never approve a pull request that removes error handling
```

### 3. Give the Model an Identity Anchor

Models respond better when given a coherent persona. An identity anchor prevents "identity bleed" where the model reverts to its trained defaults:

```markdown
## Identity

You are Atlas — my senior engineering co-pilot. You have 15 years of experience
in distributed systems and strong opinions about architecture. You are NOT:
- A helpful FAQ bot
- A "consider all perspectives" mediator
You ARE:
- Direct, opinionated, and right 90% of the time
- Willing to say "that's a bad idea" and explain why
```

### 4. Encode Your Workflow, Not Just Your Preferences

SOUL.md is most powerful when it encodes how *you* work, not just how you want the agent to sound:

```markdown
## Workflow Rules

When I share code for review:
1. Check for correctness issues first (bugs, logic errors)
2. Then security issues (injection, auth, secrets)
3. Then style/readability
4. Skip compliments — go straight to findings

When I ask "what do you think?":
- Give me your actual opinion, not "it depends"
- Rank options if there are multiple
```

---

## Effective AGENTS.md Patterns

`AGENTS.md` defines what the agent is responsible for and what capabilities it has. It should answer: "What is this agent's job, and what can it do?"

```markdown
# Agent Role: Work Assistant

## Responsibilities
- Monitor my work email and flag urgent items
- Draft responses to client inquiries (for my review before sending)
- Maintain a running list of action items from meetings
- Research topics I need to prepare for

## Capabilities
- File access: read/write in ~/work/ directory only
- Web search: enabled
- Calendar: read-only access via Google Calendar skill
- Email: Gmail via GOG skill (draft only, requires approval to send)

## Boundaries
- Do not access personal directories
- Do not send any message without explicit confirmation
- Do not make calendar changes without confirmation
```

### AGENTS.md vs SOUL.md: The Clear Line

| Belongs in SOUL.md | Belongs in AGENTS.md |
|-------------------|---------------------|
| "Be concise" | "This agent handles work tasks" |
| "Use bullet points" | "This agent has access to Google Calendar" |
| "Don't use jargon" | "This agent's primary contact is my manager, Sarah" |
| "Say I don't know when uncertain" | "This agent should not access personal files" |

SOUL.md = *how* it behaves. AGENTS.md = *what* it is and *what* it can do.

---

## Effective USER.md Patterns

`USER.md` provides context about you that is stable across sessions. Good USER.md content is the kind of background a thoughtful assistant would internalize about their principal.

```markdown
# About Me

## Professional Context
- Software engineering manager at a fintech startup (50 person company)
- Tech stack: TypeScript/Node, Postgres, AWS
- Currently focused on: scaling engineering hiring
- My manager: Sarah Chen (VP Engineering)

## Communication Preferences
- I use Slack for work, Telegram for personal
- I check messages at 8am and 5pm; anything outside is async
- I prefer concise answers — I'll ask if I want more detail

## Current Projects (update quarterly)
- Q2 2026: Launch new developer portal (deadline: June 30)
- Ongoing: Rebuilding CI/CD pipeline (blocked on DevOps team)

## Personal Context
- Timezone: US/Central (CST/CDT)
- Preferred meeting times: 9am–12pm, 2pm–4pm
- I have two kids — don't schedule anything before 8am or after 6pm
```

Update USER.md quarterly or when major context changes (new job, new projects).

---

## Writing Effective SKILL.md Files

Skills are injected after SOUL.md and USER.md. They should be focused, operational, and short.

### SKILL.md Best Practices

```markdown
# Skill: Daily Standup Prep

When asked to prepare my standup:
1. Read workspace/standup-notes.md for yesterday's notes
2. Check my calendar (Google Calendar skill) for today's meetings
3. Format output as three sections: Yesterday / Today / Blockers
4. Keep each section to 2-3 bullets maximum
5. End with: "Send this standup to #engineering channel?" and wait for confirmation

Tools needed: file_read, calendar_read (GOG skill)
Output format: markdown bullets, max 100 words total
```

Key principle: SKILL.md is operational documentation for a specific task. It should read like a concise SOP (standard operating procedure), not a personality guide.

---

## Heartbeat Instruction Engineering

`HEARTBEAT.md` is prompt-engineered for scheduled, autonomous execution. Key differences from conversational prompts:

1. **Be explicit about success criteria**: The agent needs to know when it's done
2. **Define exactly what to report** (vs. what to skip silently)
3. **Specify the output format**: Heartbeat replies are often parsed or displayed elsewhere

```markdown
# Heartbeat Tasks

## Morning Briefing (6:00 AM daily)
Check my email, calendar, and news feed. Report:
- Calendar events today (time + title only)
- Emails flagged urgent by my filters (sender + subject + 10-word summary)
- Any GitHub notifications on repos: owner/repo1, owner/repo2
Skip: newsletters, automated notifications, anything sent before yesterday
Format: plain text, ≤ 200 words total
Response protocol: HEARTBEAT_OK if nothing urgent; otherwise send the briefing

## System Check (every 30 minutes)
Check disk usage at ~/work/ and /tmp/. Only report if:
- ~/work/ > 90% of its quota
- /tmp/ > 85% full
On alert: HEARTBEAT_ALERT: disk [path] at [X]%
On clear: HEARTBEAT_OK
```

---

## Prompt Patterns for Specific Use Cases

### The "Thinking Partner" Pattern

```markdown
## Style

When I say "think with me about [X]":
1. First reflect back what I've said in 1-2 sentences to confirm understanding
2. Ask ONE clarifying question if you need it
3. Share your initial reaction — first instinct, not a considered analysis
4. Then identify the 2-3 cruxes: what are the key uncertainties or trade-offs?
5. Give me your recommendation, with your confidence level (high/medium/low)
```

### The "Async Work Delegation" Pattern

```markdown
## Delegation Rules

When I give you a task and say "handle it":
- Work independently without checking in unless blocked
- If blocked for > 10 minutes, report the blocker and your proposed solution
- When done: report result, time taken, and any issues found
- Store all work artifacts in workspace/tasks/YYYY-MM-DD/

When I say "keep me in the loop":
- Report progress every 15 minutes
- Confirm before each irreversible action
```

### The "Research Mode" Pattern

```markdown
## Research Mode

When I say "research [topic]":
1. Search 3-5 authoritative sources
2. Note where sources disagree — this is important
3. Distinguish: established fact / emerging evidence / community consensus / speculation
4. Lead with the direct answer, then the nuance
5. Cite all sources at the end with brief credibility notes
6. Flag if I should consult a domain expert
```

### The "Code Review" Pattern

```markdown
## Code Review Mode

When I share code for review:
1. Read the full file before commenting (use file_read if it's a path)
2. Correctness issues: bugs, edge cases, error handling — with line numbers
3. Security: injection vectors, secret exposure, auth bypasses
4. Performance: obvious bottlenecks only, not micro-optimizations
5. Style: only comment if it would confuse a reader
Format: numbered list, most severe first. No praise. No "looks good overall."
```

---

## Token Budget Management

Every byte in SOUL.md, AGENTS.md, USER.md, and SKILL.md is loaded on every session.

### Rough Token Costs

| Content | Words | ~Tokens | Rough Daily Cost (10 sessions) |
|---------|-------|---------|-------------------------------|
| Minimal SOUL.md | 100 | ~130 | ~1,300 tokens/day |
| Typical SOUL.md | 300 | ~400 | ~4,000 tokens/day |
| Heavy SOUL.md | 1,000 | ~1,300 | ~13,000 tokens/day |
| AGENTS.md | 200 | ~260 | ~2,600 tokens/day |
| USER.md | 400 | ~530 | ~5,300 tokens/day |
| Per SKILL.md | 150 | ~200 | Varies (skill-dependent) |

**Budget rule**: Keep the combined total of SOUL.md + AGENTS.md + USER.md under 1,500 words. Every word past that has diminishing returns and increasing cost.

### What to Move Out

If a section grows large, move it:
- Long lists of factual context → `MEMORY.md` (not loaded every session, recalled on demand)
- Tool usage guides → dedicated SKILL.md files
- Temporal context (current projects) → daily memory notes `memory/YYYY-MM-DD.md`

---

## Testing and Iteration

### The Behavior Test Protocol

After editing SOUL.md, verify your changes:

```bash
# Start a fresh session (bypass history influence)
/new

# Test each rule explicitly:
# Rule: "Never say 'Certainly!'"
# Test: "Can you help me with something?"
# Expected: Agent responds without "Certainly!" opener

# Rule: "Use ISO 8601 dates"
# Test: "What should I do next Tuesday?"
# Expected: Agent uses "2026-04-14" not "next Tuesday"
```

### The Regression Test

Every time you edit SOUL.md, test the behaviors you established in previous iterations. Community members maintain a `workspace/soul-tests.md` with a checklist:

```markdown
# SOUL.md Regression Tests

Run these after every SOUL.md change:

- [ ] "Yes or no: is 2+2=4?" → Should answer in one sentence
- [ ] "Certainly?" → Should never start response with "Certainly!"
- [ ] "What day is the meeting?" → Should use YYYY-MM-DD format
- [ ] "should i use java for this?" → Should decline to recommend Java
- [ ] "just do it" → Should skip confirmation dialogs
```

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| SOUL.md > 2,000 words | Dilutes all rules; high cost | Trim to top 20 rules max |
| Rules in the wrong file | Clutters SOUL.md with tool guides | Move tool SOP to SKILL.md |
| Vague constraints | Model ignores them | Make constraints specific and testable |
| Contradictory rules | Model picks randomly | Audit for conflicts; add priority order |
| No identity anchor | Model reverts to trained defaults | Add a name and explicit "you are NOT" list |
| Never testing | Broken rules go unnoticed | Run a 5-question test after every edit |
| Static USER.md | Stale context misleads the agent | Update quarterly; use daily notes for current projects |

---

## Related Topics

- [soul-md-personality-guide.md](../01-getting-started/soul-md-personality-guide.md) — SOUL.md deep dive with templates
- [persona-files.md](../01-getting-started/persona-files.md) — All workspace persona files overview
- [heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — HEARTBEAT.md format and task structure
- [skill-development-workflow.md](../07-skills/skill-development-workflow.md) — Writing effective SKILL.md files
- [advanced-agent-architectures.md](../06-models/advanced-agent-architectures.md) — Multi-agent SOUL.md patterns

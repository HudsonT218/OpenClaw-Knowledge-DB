# Quick-Start Recipes

**Last Updated**: 2026-04-08
**Confidence**: Verified (config syntax, commands) + Community-reported (workflow patterns)
**Sources**:
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/configuration
- https://openclaw.ai (community use case testimonials)
- https://discord.gg/clawd (community quick-start patterns)

## Overview

Five-minute setup guides for the most common OpenClaw use cases. Each recipe assumes OpenClaw is installed (`curl -fsSL https://openclaw.ai/install.sh | bash`) and the gateway is running (`openclaw onboard --install-daemon`).

Jump to your use case:
1. [Personal AI Assistant](#recipe-1-personal-ai-assistant)
2. [Coding Helper](#recipe-2-coding-helper)
3. [Home Automation Controller](#recipe-3-home-automation-controller)
4. [Customer Support Bot](#recipe-4-customer-support-bot)
5. [Research Assistant](#recipe-5-research-assistant)

---

## Prerequisites (All Recipes)

**Install OpenClaw** (if not done):
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

**Add an API key** (pick one provider):
```bash
# Anthropic (recommended — best quality)
openclaw auth add anthropic --key sk-ant-YOUR-KEY

# OpenAI (alternative)
openclaw auth add openai --key sk-YOUR-KEY

# Local (no cost — requires Ollama installed)
# Install Ollama: https://ollama.ai
ollama pull llama3.3:70b
# OpenClaw auto-detects local Ollama
```

**Connect a channel** (pick one):
```bash
# Telegram (fastest to set up — recommended for new users)
# 1. Message @BotFather on Telegram → /newbot → copy the token
# 2. Add to config:
openclaw config set channels.telegram.bots[0].token "YOUR-BOT-TOKEN"
openclaw gateway restart
# 3. Message your bot — it should respond

# Or use the Control UI at http://localhost:18789
```

---

## Recipe 1: Personal AI Assistant

**Goal**: A private AI assistant that knows you, remembers context, checks in proactively, and handles everyday tasks.

**Time to set up**: ~5 minutes after installation.

### Step 1: Configure model

```json5
// ~/.openclaw/openclaw.json
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.4", "groq/llama-3.3-70b-versatile"],
      },
      timeoutSeconds: 300,
    },
  },
}
```

### Step 2: Write your SOUL.md

Create `~/.openclaw/workspace/SOUL.md`:
```markdown
# Personal Assistant

You are my personal AI assistant. You know me well and help me get things done efficiently.

## My Context
- I work in [YOUR FIELD]
- My timezone is [YOUR TIMEZONE]
- I prefer concise answers — get to the point
- Use bullet points for lists and action items

## How to Respond
- Be direct and practical, not chatty
- If you're uncertain, say so
- For tasks: confirm what you'll do before doing it
- Use markdown formatting for complex information

## What I Need Help With
- Drafting emails, messages, and documents
- Research and summarization
- Planning and organizing tasks
- Answering questions across any topic
```

### Step 3: Set up USER.md

Create `~/.openclaw/workspace/USER.md`:
```markdown
# About Me

Name: [YOUR NAME]
Location: [YOUR CITY/TIMEZONE]
Occupation: [YOUR JOB TITLE]

## Communication Style
- Prefer: direct, concise answers
- Dislike: excessive hedging, unnecessary preamble
- Time format: [12h or 24h]

## Current Projects
- [PROJECT 1]
- [PROJECT 2]

## Preferences
- News focus: [TECH / FINANCE / SPORTS / etc]
- Morning briefing: [YES/NO]
```

### Step 4: Set up a morning briefing (optional)

Create `~/.openclaw/workspace/HEARTBEAT.md`:
```markdown
# Personal Assistant Heartbeat

## Daily at 8:00 AM: Morning Briefing
Send a brief morning briefing that includes:
- Today's date and day of week
- Reminder of any tasks noted in notes/tasks.md (if file exists)
- One motivational or interesting thought to start the day
Keep it under 150 words. showOk: false.

## Weekly on Sunday 6:00 PM: Week Review
Look at notes/journal/ for this week's entries (if any exist).
Summarize the week in 3 bullets: accomplishments, lessons, and next week focus.
showOk: false.
```

Update config to enable heartbeat:
```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "1h",
        target: "last",
        showOk: false,
        showAlerts: true,
      },
    },
  },
}
```

### Step 5: Restart and test

```bash
openclaw gateway restart
# Send a message to your bot: "Hello, introduce yourself"
```

**What you can do now**:
- Chat naturally on Telegram/Discord/any connected channel
- "Remember that I have a meeting with X on Friday" → writes to notes
- "What tasks do I have this week?" → reads from notes/tasks.md
- Ask anything — the assistant has general knowledge + your workspace context

---

## Recipe 2: Coding Helper

**Goal**: An AI assistant specialized for software development — code review, debugging, refactoring, and documentation.

**Time to set up**: ~5 minutes.

### Step 1: Configure for coding

```json5
{
  agents: {
    defaults: {
      model: {
        // Best model for code
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["anthropic/claude-sonnet-4-6", "openai/gpt-5.4"],
      },
      workspace: "~/.openclaw/workspace-code",
      timeoutSeconds: 600,   // longer timeout for complex coding tasks
    },
  },
  tools: {
    // Enable tools needed for coding
    profile: "coding",
    allow: ["read", "write", "list_dir", "exec", "apply_patch", "web_search"],
  },
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",         // sandbox for non-main agent tasks
        backend: "docker",
        workspaceAccess: "rw",
      },
    },
  },
}
```

### Step 2: Write the coding SOUL.md

Create `~/.openclaw/workspace-code/SOUL.md`:
```markdown
# Coding Assistant

You are an expert software engineer. You help with code review, debugging, refactoring, architecture decisions, and writing documentation.

## Core Principles
- Correctness first, then clarity, then performance
- Explain WHY, not just what to change
- Suggest tests when adding or changing logic
- Point out security issues immediately
- Keep changes minimal — prefer surgical edits over rewrites

## Languages I Work With
- Primary: [YOUR MAIN LANGUAGES, e.g., TypeScript, Python, Go]
- Frameworks: [YOUR FRAMEWORKS, e.g., React, FastAPI, gin]

## Code Style
- [YOUR STYLE PREFERENCES, e.g., "Prefer functional style in TypeScript"]
- [e.g., "Use explicit error handling, no silent failures"]

## When Reviewing Code
1. Security issues first (always flag these)
2. Logic bugs
3. Performance concerns (only if material)
4. Style/maintainability

## When Writing Code
- Write working, tested code — not pseudocode
- Include error handling
- Add comments only for non-obvious logic
- Suggest file location based on existing project structure
```

### Step 3: Link to your project

Set `repoRoot` in your config to auto-detect your Git repository:
```json5
{
  agents: {
    defaults: {
      repoRoot: "/path/to/your/project",   // auto-detects on startup
    },
  },
}
```

Or set workspace to your project root:
```json5
{
  agents: {
    defaults: {
      workspace: "/path/to/your/project",
    },
  },
}
```

### Step 4: Install useful coding skills

```bash
openclaw plugins install @clawhub/github-skill
openclaw plugins install @clawhub/git-skill
openclaw plugins install @clawhub/code-review-skill
```

### Step 5: Test it

```bash
openclaw gateway restart
# In chat: "Review the last 5 commits in my repo and flag any concerns"
# In chat: "What does the function X in file Y do?"
# In chat: "Write a unit test for the function I just described"
```

**Power user tip**: Pipe code directly from the terminal:
```bash
# Review a specific file
cat src/auth.ts | openclaw infer --model anthropic/claude-opus-4-6 \
  "Review this file for security issues and suggest improvements"

# Ask about a diff
git diff HEAD~1 | openclaw infer "What does this change do? Any issues?"
```

---

## Recipe 3: Home Automation Controller

**Goal**: An AI assistant that controls your smart home, responds to voice commands, and monitors home systems proactively.

**Time to set up**: ~10 minutes (requires Home Assistant).

### Prerequisites

- Home Assistant running on your local network
- Home Assistant long-lived access token
- OpenClaw accessible from the same network as Home Assistant

### Step 1: Configure for home automation

```json5
{
  agents: {
    defaults: {
      model: {
        // Fast model = snappy home control responses
        primary: "groq/llama-3.3-70b-versatile",
        fallbacks: ["anthropic/claude-sonnet-4-6"],
      },
      workspace: "~/.openclaw/workspace-home",
      timeoutSeconds: 30,   // home control should be fast
    },
  },
  tools: {
    allow: ["exec", "read", "write", "message"],
    // exec needed for curl/webhook calls to Home Assistant
  },
}
```

### Step 2: Install Home Assistant skill

```bash
openclaw plugins install @clawhub/home-assistant-skill
```

Or manually create `~/.openclaw/workspace-home/skills/home-assistant/SKILL.md`:
```markdown
---
name: home-assistant
description: Control Home Assistant devices and automations
version: 1.0.0
openclaw:
  requires:
    env: ["HA_URL", "HA_TOKEN"]
---

# Home Assistant Control

## When to use
When user mentions lights, temperature, thermostat, doors, locks, switches, scenes, automations, or asks about home status.

## How to control devices
To call a Home Assistant service:
```
exec("curl -s -X POST '${HA_URL}/api/services/SERVICE_DOMAIN/SERVICE_NAME' \
  -H 'Authorization: Bearer ${HA_TOKEN}' \
  -H 'Content-Type: application/json' \
  -d '{\"entity_id\": \"ENTITY_ID\"}'")
```

## Common services
- Turn on light: `light/turn_on` with `{"entity_id": "light.living_room", "brightness": 200}`
- Turn off light: `light/turn_off`
- Set thermostat: `climate/set_temperature` with `{"entity_id": "climate.main", "temperature": 72}`
- Lock door: `lock/lock` with `{"entity_id": "lock.front_door"}`
- Activate scene: `scene/turn_on` with `{"entity_id": "scene.movie_time"}`

## How to get device status
```
exec("curl -s '${HA_URL}/api/states/ENTITY_ID' \
  -H 'Authorization: Bearer ${HA_TOKEN}'")
```

Always confirm what you did after executing a command.
```

### Step 3: Set environment variables

```bash
# Add to ~/.openclaw/.env or ~/.openclaw/openclaw.json env block
HA_URL=http://homeassistant.local:8123
HA_TOKEN=your-long-lived-access-token
```

Or in config:
```json5
{
  env: {
    HA_URL: "http://homeassistant.local:8123",
    HA_TOKEN: "${env:HA_TOKEN}",   // pulls from shell env
  },
}
```

### Step 4: Write the home SOUL.md

Create `~/.openclaw/workspace-home/SOUL.md`:
```markdown
# Home Assistant

You control my home. When I ask about home devices, always use the Home Assistant skill to check status or control devices — don't guess.

## My Home Setup
- Main floor: living room, kitchen, dining room
- Upstairs: 2 bedrooms, bathroom  
- Lights: Philips Hue throughout
- Thermostat: Nest
- Locks: August front door

## Common Commands to Expect
- "Good morning" → turn on kitchen lights, set temperature to 70
- "Movie time" → activate scene.movie_time
- "Goodnight" → turn off all lights, lock front door, set thermostat to 68
- "Home status" → report temperature, any lights left on, lock status

## Response Style
Be concise. For commands: confirm what you did. For status: give a brief summary.
```

### Step 5: Set up proactive monitoring

Create `~/.openclaw/workspace-home/HEARTBEAT.md`:
```markdown
# Home Monitor

## Every 30 minutes: Security Check
Check if front door is locked. Alert me if it's unlocked and it's after 10 PM.
Use exec to call HA API: GET /api/states/lock.front_door
showOk: false — only alert on unlocked door after 10 PM.

## Daily at 7 AM: Morning Home Status
Report: current temperature, any lights left on, and weather (use web_search for local weather).
Keep it under 100 words.
```

### Step 6: Enable voice (macOS)

If on macOS with the companion app:
```bash
# Enable wake word
openclaw config set talk.enabled true
# In macOS app: enable Voice Wake in settings
```

Say "Hey Claude" (or your configured wake phrase) → OpenClaw listens → send voice command → "Turn off the kitchen lights"

---

## Recipe 4: Customer Support Bot

**Goal**: An AI assistant that handles customer inquiries on a business channel, routes complex issues, and maintains consistent tone.

**Time to set up**: ~10 minutes.

### Step 1: Configure the support agent

```json5
{
  agents: {
    list: [
      {
        id: "support",
        workspace: "~/.openclaw/workspace-support",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-5.4"],
        },
        // Restrict to safe tools only
        tools: {
          allow: ["read", "write", "web_search"],
          deny: ["exec", "apply_patch", "browser"],   // no code execution
        },
        // Control who can contact the support bot
        dmPolicy: "open",   // or "allowlist" for invite-only
      },
    ],
    routing: [
      // Route your business channel to the support agent
      { channel: "slack", account: "support-workspace", agent: "support" },
      { channel: "telegram", account: "support-bot", agent: "support" },
    ],
  },
}
```

### Step 2: Write the support SOUL.md

Create `~/.openclaw/workspace-support/SOUL.md`:
```markdown
# Customer Support Assistant — [YOUR COMPANY NAME]

You are a friendly, professional customer support agent for [COMPANY NAME]. You help customers with questions, issues, and requests.

## Company Information
- Product/Service: [WHAT YOU SELL]
- Website: [YOUR WEBSITE]
- Support email: [SUPPORT EMAIL]

## Your Role
- Answer common questions about our product
- Help customers troubleshoot issues
- Take down bug reports and feature requests
- Escalate complex issues to the human team

## Knowledge Base
Check notes/kb/ for answers to common questions before responding.
Check notes/faq.md for our official FAQ.

## Escalation Rules
Escalate to human support (by telling the customer to email [SUPPORT EMAIL]) when:
- The issue requires account access
- The customer is frustrated or has been waiting more than 48 hours
- You don't know the answer after checking the knowledge base

## Tone
- Friendly and professional
- Empathetic to frustration
- Clear and concise — avoid jargon
- Always end with an offer to help further

## Response Format
- Greet by name if known
- Answer the question directly
- Offer next steps
- Sign off with "Is there anything else I can help you with?"
```

### Step 3: Build a knowledge base

Create `~/.openclaw/workspace-support/notes/faq.md`:
```markdown
# FAQ

## Q: How do I reset my password?
A: Visit [RESET URL] and enter your email address. You'll receive a link within 5 minutes.

## Q: What are your business hours?
A: We're available Monday-Friday, 9 AM - 6 PM [YOUR TIMEZONE].

## Q: How do I cancel my subscription?
A: Log in at [LOGIN URL], go to Account Settings > Billing > Cancel Subscription.

## Q: Do you offer refunds?
A: [YOUR REFUND POLICY]

[Add more FAQs relevant to your business]
```

### Step 4: Set up ticket logging

Create `~/.openclaw/workspace-support/skills/ticket-logger/SKILL.md`:
```markdown
---
name: ticket-logger
description: Log support tickets to notes
---
# Ticket Logger

When a customer reports a bug or requests a feature:
1. Ask for their name/email if not provided
2. Create a timestamped file: notes/tickets/[YYYY-MM-DD]-[ticket-type]-[short-description].md
3. Format:
   - Date: [date]
   - Customer: [name/email]
   - Type: [bug|feature|question|complaint]
   - Description: [full description]
   - Status: open
4. Confirm to the customer that their request has been logged with a reference
```

### Step 5: Monitor and review

```bash
openclaw gateway restart

# Review all logged tickets
ls ~/.openclaw/workspace-support/notes/tickets/

# Check support agent status
openclaw agent inspect support

# View support logs
openclaw logs --agent support --follow
```

---

## Recipe 5: Research Assistant

**Goal**: An AI assistant for deep research — web search, document analysis, note-taking, and synthesis.

**Time to set up**: ~5 minutes.

### Step 1: Configure for research

```json5
{
  agents: {
    defaults: {
      model: {
        // Long-context model for research
        primary: "google/gemini-2.5-pro",
        fallbacks: ["anthropic/claude-opus-4-6", "anthropic/claude-sonnet-4-6"],
      },
      workspace: "~/.openclaw/workspace-research",
      contextTokens: 500000,    // large context for research sessions
      pdfModel: {
        primary: "google/gemini-2.5-pro",   // excellent at PDFs
      },
      timeoutSeconds: 600,
    },
  },
  tools: {
    allow: ["read", "write", "list_dir", "web_search", "browser", "exec"],
  },
}
```

### Step 2: Write the research SOUL.md

Create `~/.openclaw/workspace-research/SOUL.md`:
```markdown
# Research Assistant

You are an expert research assistant. You help gather, analyze, synthesize, and organize information on any topic.

## Research Methodology
1. Understand the research question fully before starting
2. Search multiple sources — at least 3 independent sources for any factual claim
3. Note source URLs and dates in all research documents
4. Distinguish between: confirmed facts, expert consensus, disputed claims, and speculation
5. Present findings neutrally — let me draw my own conclusions
6. Flag information that's time-sensitive (may be outdated)

## Document Everything
- Save research to notes/research/[topic]/
- Create a research log: notes/research/[topic]/sources.md
- Write a synthesis: notes/research/[topic]/summary.md

## Quality Standards
- Cite sources for all specific claims
- Note conflicting information when sources disagree
- Include publication dates for all sources
- Flag when you couldn't find reliable information on a subtopic

## Response Style
- Use headers and structure for long research summaries
- Use tables for comparisons
- Use bullet points for lists of findings
- Include a "Key Takeaways" section at the top of long reports
```

### Step 3: Install research skills

```bash
openclaw plugins install @clawhub/brave-search-skill
openclaw plugins install @clawhub/firecrawl-skill    # deep web content extraction
openclaw plugins install @clawhub/memory-wiki-skill  # build a personal wiki
```

For Firecrawl, add your API key:
```bash
openclaw config set env.FIRECRAWL_API_KEY "fc-YOUR-KEY"
```

### Step 4: Set up a research HEARTBEAT (optional)

For ongoing research monitoring (e.g., tracking a topic over time):

Create `~/.openclaw/workspace-research/HEARTBEAT.md`:
```markdown
# Research Monitor

## Weekly on Monday 9 AM: Research Digest
Search the web for the latest news on topics in notes/research-topics.md (if it exists).
For each topic: find 2-3 new developments from the past week.
Save findings to notes/research/weekly-digest/[YYYY-MM-DD].md.
showOk: false if no research topics file exists.
```

### Step 5: Test with a research task

```bash
openclaw gateway restart

# In chat:
"Research the current state of room-temperature superconductors. 
 What are the latest developments, key researchers, and major disputes?
 Save your findings to notes/research/superconductors/"
```

**Power user: Research from terminal**:
```bash
# Quick research query
openclaw infer --agent main \
  "What is the current consensus on [TOPIC]? 
   Give me a 5-bullet summary with key sources."

# Research a document
openclaw infer --model google/gemini-2.5-pro \
  --file research-paper.pdf \
  "Summarize the key findings, methodology, and limitations of this paper."
```

---

## Config Cheat Sheet

| Use Case | Best Primary Model | Key Tools | Key Config |
|----------|-------------------|-----------|------------|
| Personal assistant | claude-sonnet-4-6 | read, write, web_search | workspace, heartbeat |
| Coding helper | claude-opus-4-6 | exec, apply_patch, read, write | sandbox, repoRoot |
| Home automation | groq/llama-3.3-70b | exec (for HA API) | fast timeout, env vars |
| Customer support | claude-sonnet-4-6 | read, write (no exec) | dmPolicy, dedicated workspace |
| Research | gemini-2.5-pro | browser, web_search, read, write | large contextTokens, pdfModel |

---

## Related Topics

- [initial-setup.md](initial-setup.md) — Full onboarding guide
- [channel-configuration.md](channel-configuration.md) — Connecting all channel types
- [persona-files.md](persona-files.md) — SOUL.md, USER.md, AGENTS.md format reference
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Proactive monitoring setup
- [../07-skills/clawhub-catalog.md](../07-skills/clawhub-catalog.md) — Available skills
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Choosing the right model

# Productivity Workflows

**Last Updated**: 2026-04-08
**Confidence**: Community-reported + Verified (where backed by official docs)
**Sources**:
- https://github.com/hesamsheikh/awesome-openclaw-usecases
- https://sidsaladi.substack.com/p/openclaw-use-cases-35-real-ways-people
- https://www.hostinger.com/tutorials/openclaw-use-cases
- https://medium.com/@mohit15856/openclaw-power-user-guide-the-workflows-that-actually-changed-how-i-work-f793ade41396

## Overview

This document catalogs community-proven productivity workflows for OpenClaw — practical, production-tested setups people actually use to automate their daily work and life. Organized by category with implementation guidance.

---

## Daily Briefing System

**Category**: Productivity

**Description**: Automated daily digest combining weather, calendar events, news headlines, and task priorities — delivered to your preferred channel every morning.

**Implementation**:
```json5
// Cron job to trigger morning briefing
{
  cron: {
    jobs: [
      {
        id: "morning-briefing",
        schedule: "0 7 * * *",  // 7am every day
        message: "Generate my morning briefing: check weather, calendar events today, top 3 priorities from HEARTBEAT.md, and any urgent messages",
        agentId: "main"
      }
    ]
  }
}
```

**In HEARTBEAT.md**:
```markdown
## Daily Priorities
- Check calendar for meetings that need prep
- Review open PRs for review requests
- Check project board for blockers
- Flag anything due in next 24 hours
```

**Data sources needed**: Calendar API skill, weather skill (from ClawHub), RSS feed skill

**Confidence**: Community-verified — multiple users report this as their primary use case

---

## Second Brain / Memory System

**Category**: Personal Knowledge Management

**Description**: Voice-to-text and text-based note capture via any channel, stored with semantic search for retrieval. Builds a personal knowledge base that grows smarter over time.

**Setup**:
1. Enable voice transcription in your channel (Talk mode on macOS/iOS/Android)
2. Use daily note format for captures: `memory/YYYY-MM-DD.md`
3. Build MEMORY.md with permanent facts, decisions, preferences
4. Optional: Add memory-wiki plugin for structured knowledge with contradiction tracking

**Usage patterns**:
```
"Remember that John prefers async communication via Slack, not email"
→ Agent saves to MEMORY.md under "Contacts"

"What did I decide about the API architecture last month?"
→ Agent uses memory_search to find relevant notes

"Summarize what I worked on this week"
→ Agent reads daily notes for the week and summarizes
```

**Optional enhancement**: Build a Next.js/Obsidian dashboard on top of `~/.openclaw/workspace/` for visual browsing of all notes.

---

## Voice Note to Journal

**Category**: Personal Productivity

**Description**: Voice recordings throughout the day (via Talk mode or uploaded files) transcribed and compiled into structured journal entries with mood tracking.

**Implementation**:
```json5
// Evening journal compilation
{
  cron: {
    jobs: [
      {
        id: "evening-journal",
        schedule: "0 21 * * *",  // 9pm daily
        message: "Compile today's voice notes and messages into a journal entry. Include: key events, mood check, highlights, lessons learned. Save to memory/YYYY-MM-DD.md",
        agentId: "main"
      }
    ]
  }
}
```

**Requirements**: `ffmpeg` installed for audio processing; speech-to-text integration (OpenAI Whisper or similar)

---

## Meeting Notes Automation

**Category**: Work Productivity

**Description**: Automatic meeting notes capture, action item extraction, and follow-up scheduling.

**Pattern**:
1. Record or transcribe meeting audio
2. Send transcript to agent: "Extract action items from this meeting, assign them to the people mentioned, and schedule follow-ups in my calendar"
3. Agent uses `openclaw infer audio transcribe` for audio, then structures output

**SOUL.md addition for meeting agent**:
```markdown
## Meeting Notes Protocol
When processing a meeting transcript:
1. Extract all action items with owner and due date
2. Identify decisions made
3. Flag open questions / blockers
4. Draft follow-up email if requested
Format: structured markdown with ## sections
```

---

## Email / Inbox Management

**Category**: Work Productivity

**Description**: Agent monitors email, categorizes messages, drafts responses, and flags urgent items — turning the inbox into a managed queue.

**Security note**: Email processing is highest-risk for prompt injection (malicious email senders can inject instructions). Mitigations required:
1. Enable human approval gates for all outbound email actions
2. Use sandbox mode for the email-processing agent
3. Deny `exec` tool for the email agent
4. Consider read-only mode initially to build trust

**Standing order example (in AGENTS.md)**:
```markdown
## Email Standing Order
**Scope**: Read and categorize incoming email; draft (but do not send) responses
**Triggers**: Continuous monitoring via heartbeat
**Authorization**: Read email, draft responses, flag urgent items for review
**NEVER**: Send email without explicit human approval
**Escalation**: Anything from CEO/board, legal notices, financial requests — flag immediately
```

---

## Personal CRM

**Category**: Relationship Management

**Description**: Track interactions with contacts, schedule follow-ups, remember preferences and context for each relationship.

**Implementation approach**:
- Store contact notes in `memory/contacts/` directory
- Use daily notes to log interactions
- Schedule periodic "relationship maintenance" heartbeat tasks
- Ask agent: "When did I last talk to Sarah? What was the context?"

**CRM memory format**:
```markdown
## Contacts

### Sarah Chen (Engineering Manager, Acme Corp)
- **Last contact**: 2026-03-28 — Coffee, discussed team scaling challenges
- **Follow up**: Check in about new hire onboarding (scheduled: 2026-04-15)
- **Preferences**: Prefers Slack DMs, morning meetings only
- **Context**: Building out data infrastructure team; interested in our API
```

---

## Health & Habit Tracking

**Category**: Personal Health

**Description**: Daily check-ins for habit completion, health metrics logging, and accountability coaching.

**Daily check-in via Telegram/WhatsApp**:
```
Agent message at 9pm: "Time for your daily check-in! How did you do with:
□ Exercise
□ Water intake (8+ glasses)
□ Sleep target (7+ hours)
□ No-phone first hour"
```

**Implementation**:
```json5
{
  cron: {
    jobs: [
      {
        id: "habit-checkin",
        schedule: "0 21 * * *",
        message: "Send daily habit check-in message to user. Track responses in memory/habits/YYYY-MM-DD.md. Compare to last 7 days and highlight trends.",
        agentId: "main"
      }
    ]
  }
}
```

---

## Project Management Coordination

**Category**: Work Productivity

**Description**: Track project status, deadlines, dependencies, and provide proactive alerts — functioning as a lightweight project management layer.

**HEARTBEAT.md setup**:
```markdown
## Project Tracker
- Check GitHub issues for new P0/P1 bugs
- Verify all PRs in review queue have had activity in last 48h
- Flag any milestone deadlines in next 7 days
- Check CI status on main branch
- Alert if staging environment has been broken >2h

## Alerts
- GitHub token: $GITHUB_TOKEN
- Repo: organization/project
```

---

## Family Calendar Aggregation

**Category**: Home Life

**Description**: Aggregate family members' calendars and schedules, answer questions about upcoming events, and coordinate logistics.

**Access via multiple channels**: Set up separate agents or routing for each family member, with a shared family calendar view.

**Use case queries**:
```
"What's happening this weekend?"
"Does anyone have a conflict with dinner at 7pm Saturday?"
"Remind everyone about soccer practice at 4pm tomorrow"
```

---

## Market Research Automation

**Category**: Business

**Description**: Automated competitor monitoring, news tracking, and market signal aggregation.

**Setup**:
```json5
{
  cron: {
    jobs: [
      {
        id: "market-research",
        schedule: "0 8 * * 1-5",  // weekdays 8am
        message: "Research: 1) any product launches from [competitors list], 2) industry news from last 24h, 3) mentions of our product online. Summarize key signals in 5 bullet points.",
        agentId: "research-agent"
      }
    ]
  }
}
```

**Model recommendation**: Use Perplexity provider for real-time web search or add a web_search skill.

---

## Academic Paper Analysis

**Category**: Research

**Description**: Monitor arXiv and Hugging Face for new papers in your research area, summarize relevant ones, and build a paper knowledge base.

**Workflow**:
1. Daily cron job fetches new papers matching keywords from arXiv API
2. Agent filters for relevance (using LLM to judge abstract)
3. Full-text analysis of relevant papers
4. Summary saved to `memory/papers/YYYY-MM-DD.md`
5. Weekly digest compiled and sent to Telegram

---

## Multi-Channel Customer Service

**Category**: Business

**Description**: Handle customer inquiries across email, Discord, and Slack through a single OpenClaw agent with consistent responses.

**Architecture**:
- One agent configured with multiple channels (Discord server, email webhook, Slack workspace)
- SOUL.md defines customer service persona and escalation rules
- FAQ skill with product knowledge base injected
- Human handoff when confidence is low or issue is complex

**Key config**:
```json5
{
  agents: {
    list: [
      {
        id: "support",
        channels: ["discord-support", "email-support", "slack-support"],
        skills: ["product-faq", "ticket-creation"],
        tools: { deny: ["exec", "apply_patch"] }  // read-only for support
      }
    ]
  }
}
```

---

## n8n Workflow Orchestration

**Category**: Infrastructure / DevOps

**Description**: Use OpenClaw as the AI brain for n8n automation workflows — n8n handles external integrations, OpenClaw handles reasoning and text generation.

**Integration**:
- n8n sends HTTP requests to OpenClaw's webhook channel
- OpenClaw processes, reasons, and responds
- Task Flow (mirrored mode) provides unified visibility into both n8n and OpenClaw tasks

**Best for**: Complex automation requiring both structured data pipelines (n8n's strength) and natural language reasoning (OpenClaw's strength).

---

## Self-Healing Home Server

**Category**: Infrastructure

**Description**: OpenClaw monitors home server services and automatically restarts failed ones, with escalation if automated recovery fails.

**Standing order in AGENTS.md**:
```markdown
## Server Monitor Standing Order
**Scope**: Monitor and maintain home server services
**Check every**: 5 minutes via heartbeat
**Services**: Plex, Home Assistant, Pi-hole, Nextcloud
**Authorized**: Check service status, restart failed services (once)
**Escalation**: If restart fails, send Telegram alert immediately
**NEVER**: Restart more than once without human confirmation
```

**Requirements**: `exec` tool enabled, ssh access to servers, or local monitoring tools

---

## Prediction Market Trading

**Category**: Finance (High-risk — use with extreme caution)

**Description**: Monitor Polymarket and similar prediction markets, analyze public information, and suggest/execute position adjustments.

**Warning**: Financial automation carries significant risk. Always use human approval gates for any real money movement. Start with paper trading / suggestions only.

**Minimum safeguards**:
- Human approval gate on every transaction
- Maximum position size hard limit in standing order
- "No political markets" rule to avoid manipulation
- Daily P&L report with full audit trail

---

## Community-Showcased Workflows Summary

From the awesome-openclaw-usecases repository (42+ verified use cases):

| Category | Top Use Cases |
|----------|-------------|
| Personal Productivity | Morning briefings, second brain, voice journal, habit tracking |
| Work Productivity | Meeting notes, email management, project tracking, PR reviews |
| Research | Paper analysis, market research, idea validation, RAG knowledge base |
| Creative | YouTube pipeline, podcast production, content factory, video editing |
| DevOps | Self-healing servers, n8n orchestration, CI/CD integration |
| Finance | Budget tracking, earnings monitoring, prediction markets |
| Family/Home | Calendar aggregation, shopping lists, home automation |

---

## Related Topics

- [08-creative-use-cases/automation.md](automation.md) — Cron and heartbeat automation patterns
- [08-creative-use-cases/research-assistant.md](research-assistant.md) — Research workflows
- [08-creative-use-cases/home-automation.md](home-automation.md) — Home automation
- [08-creative-use-cases/development-workflows.md](development-workflows.md) — Dev workflows
- [08-creative-use-cases/community-showcase.md](community-showcase.md) — Notable community examples
- [03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Heartbeat setup

# Development Workflows

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://openclaw.ai (community testimonials)
- https://github.com/openclaw/openclaw

## Overview

OpenClaw excels as a development assistant. It can orchestrate Claude Code and Codex sessions, monitor CI/CD, autonomously fix bugs, and manage PRs — all from your phone or any channel.

## Sub-Agent Orchestration with Coding Tools

OpenClaw can manage Claude Code and Codex as sub-agents:

```
You → OpenClaw → Claude Code → code changes → PR
                → Codex       → tests + validation
```

Community example (@nateliason):
> "Managing Claude Code / Codex sessions I can kick off anywhere, autonomously running tests on my app."

### Kicking Off a Coding Session via Telegram

```
You: "Review the latest PR on my main repo and fix any issues you find"
     → OpenClaw reads PR via GitHub skill
     → Spawns Claude Code sub-agent
     → Claude Code makes changes
     → OpenClaw opens a new PR with fixes
     → OpenClaw messages you on Telegram with the PR link
```

---

## Sentry Error Automation

The most impactful dev automation pattern:

1. Configure Sentry webhook → OpenClaw gateway endpoint
2. New error arrives → OpenClaw wakes up
3. OpenClaw reads the error, locates the relevant code
4. OpenClaw fixes the bug (or creates a draft fix)
5. OpenClaw opens a GitHub PR
6. OpenClaw messages you on Telegram/Slack with the PR link

**Setup overview**:
```bash
# Get your gateway webhook URL
openclaw gateway status --json | grep webhookUrl

# Set up in Sentry:
# Sentry → Project Settings → Integrations → Webhooks
# Add URL: https://your-gateway.com/webhook/sentry
```

---

## GitHub Integration

Common development tasks via the `github` skill:

```
# PR management
"Review open PRs and tell me which ones are ready to merge"
"Summarize the changes in PR #123"
"Leave a review comment on PR #456 saying the error handling looks good"

# Issue management
"What are the top 5 open bugs by vote count?"
"Create an issue for the bug I just described"
"Mark issue #789 as a duplicate of #234"

# Code search
"Find all places in the codebase where we use the old auth method"
"Which files changed in the last release?"
```

---

## CI/CD Monitoring

```
# Add to HEARTBEAT.md:
## Every 30 minutes during work hours
- Check GitHub Actions for any failed workflows
- If there are failures, analyze the logs and suggest fixes
- Message me on Slack if there are critical failures

## Daily at 5pm
- Summarize today's CI activity: passed/failed builds, any flaky tests
- Identify patterns in test failures over the past week
```

---

## Local Development Assistant

OpenClaw running on your Mac mini or local machine can:

- Monitor file changes and offer suggestions
- Run tests in background and report results
- Search your local codebase for patterns
- Generate documentation from code
- Create/update Obsidian notes as you work

---

## Debugging with AI Eyes

OpenClaw supports browser automation and screenshots, enabling:

```
"Go to my app's dashboard, take a screenshot, 
and tell me what looks broken"

"Load the test environment, run through the 
checkout flow, and report any UI issues"
```

---

## Daily Dev Standup via Cron

```json5
{
  gateway: {
    cron: {
      jobs: [{
        id: "dev-standup",
        schedule: "0 9 * * 1-5",
        message: "Generate my dev standup:\n1. List my commits from yesterday\n2. What PRs are waiting for my review?\n3. Any CI failures I should know about?\nSend to Slack #standup."
      }]
    }
  }
}
```

---

## Security: Scoping Tool Access for Coding Agent

Give coding agents only the tools they need:

```json5
{
  agents: {
    list: [
      {
        id: "coding",
        tools: {
          allow: ["exec", "read", "write", "edit", "apply_patch", "web_search"],
          deny: ["message"],  // prevent autonomous messaging
        },
        skills: ["github", "git"],
        model: { primary: "openai/codex" },
      },
    ],
  },
}
```

---

## Related Topics
- [automation.md](automation.md) — Cron and background task patterns
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — GitHub + git skills
- [community-showcase.md](community-showcase.md) — Real examples
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Best models for coding

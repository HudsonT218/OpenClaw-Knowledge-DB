# Development Workflows

**Last Updated**: 2026-04-08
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

## CI/CD Integration Patterns

### GitHub Actions → OpenClaw via Webhook

Trigger OpenClaw from a GitHub Actions workflow on failure:

```yaml
# .github/workflows/notify-on-failure.yml
name: Notify OpenClaw on Failure
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]

jobs:
  notify:
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    runs-on: ubuntu-latest
    steps:
      - name: Notify OpenClaw
        run: |
          curl -X POST ${{ secrets.OPENCLAW_WEBHOOK_URL }} \
            -H "Authorization: Bearer ${{ secrets.OPENCLAW_WEBHOOK_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{
              "message": "CI failed on branch '"'"'${{ github.event.workflow_run.head_branch }}'"'"'. Run: ${{ github.event.workflow_run.html_url }}. Analyze the failure logs and open a fix PR."
            }'
```

Store your gateway webhook URL and token in GitHub Secrets.

---

### Automated PR Review Pipeline

Full automated review flow — triggered on PR open:

```yaml
# .github/workflows/ai-review.yml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - name: Request OpenClaw Review
        run: |
          PR_URL="https://github.com/${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
          curl -X POST ${{ secrets.OPENCLAW_WEBHOOK_URL }} \
            -H "Authorization: Bearer ${{ secrets.OPENCLAW_WEBHOOK_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d "{\"message\": \"Review PR: ${PR_URL}. Check for: security issues, breaking changes, missing tests, type errors. Post review comments on the PR.\"}"
```

OpenClaw receives the message, fetches the PR diff via the GitHub skill, and posts review comments back.

---

### Test Failure Triage Workflow

When tests fail in CI, set up a heartbeat to check and diagnose:

```markdown
# HEARTBEAT.md
## Every 30 minutes (weekdays 9am-7pm)
- Check GitHub Actions: look for workflows that failed in the last 30 minutes
- For each new failure:
  1. Fetch the failed step logs
  2. Identify whether it's a flaky test, environment issue, or real regression
  3. If flaky: leave a comment on the commit noting the flakiness
  4. If real regression: open a GitHub issue with title, failing test name, and log excerpt
  5. Message me on Slack: "#dev-alerts: New test failure — [issue link]"
```

---

## Code Review Patterns

### Structured Review Prompt Template

For consistent agent-driven reviews, add to your agent config:

```markdown
# AGENT.md
## Code Review Checklist
When reviewing PRs or code, check in this order:
1. Security: SQL injection, XSS, unvalidated inputs, secrets in code
2. Logic errors: off-by-one, null dereference, race conditions
3. Breaking changes: API contracts, DB schema, env vars
4. Test coverage: critical paths covered, edge cases
5. Performance: N+1 queries, missing indexes, memory leaks
6. Code style: consistent with project conventions

Format review as:
- [CRITICAL] items that must be fixed before merge
- [SUGGESTION] improvements but not blockers
- [QUESTION] things to clarify
```

---

### PR Summary for Non-Technical Stakeholders

```
"Summarize PR #234 in 3 bullet points suitable for a product manager.
No code jargon. Focus on: what changed, why, user impact."
```

---

### Diff-Based Documentation Update

After a code change, automatically update docs:

```
You: "I just merged PR #456. Update the API documentation in 
     docs/api-reference.md to reflect the changes."

Agent:
1. Fetch the PR diff via GitHub skill
2. Read docs/api-reference.md from workspace
3. Identify endpoints or parameters that changed
4. Write updated documentation
5. Open a follow-up PR: "docs: update API reference for PR #456"
```

---

## Git Workflow Automation

### Commit Message Generation

```
"Look at my staged changes and write a conventional commits message"
→ Agent reads git diff --staged
→ Outputs: "feat(auth): add OAuth2 PKCE flow for mobile clients"
```

### Release Notes Generation

```
"Generate release notes for v2.1.0 — changes since v2.0.0"
→ Agent: git log v2.0.0..HEAD --oneline
→ Groups commits by type (feat, fix, chore)
→ Writes CHANGELOG entry in workspace/CHANGELOG.md
→ Formats for GitHub release description
```

### Stale Branch Cleanup

```markdown
# HEARTBEAT.md
## Weekly on Friday at 4pm
- List branches older than 30 days that have no open PRs
- Check if each branch is merged into main
- Report: "These branches are safe to delete: [list]"
- Wait for my confirmation before deleting anything
```

---

## Multi-Repo Orchestration

For developers managing multiple repos:

```json5
{
  agents: {
    list: [
      {
        id: "repo-frontend",
        workspace: "~/code/frontend",
        skills: ["github", "git"],
        model: { primary: "openai/codex" },
      },
      {
        id: "repo-backend",
        workspace: "~/code/backend",
        skills: ["github", "git", "postgres"],
        model: { primary: "anthropic/claude-sonnet-4-6" },
      },
      {
        id: "repo-infra",
        workspace: "~/code/infra",
        skills: ["github", "git", "terraform"],
        model: { primary: "anthropic/claude-sonnet-4-6" },
      },
    ],
  },
}
```

Then orchestrate cross-repo tasks:
```
"Make the API change in backend that corresponds to the frontend PR #123.
Open a coordinated PR in both repos."
→ Orchestrator spawns repo-frontend and repo-backend agents
→ Each works in its workspace
→ PRs reference each other
```

---

## Workspace Setup for Development

Set workspace to your code directory for direct file access:

```json5
{
  agents: {
    defaults: {
      workspace: "~/code",
    },
  },
}
```

Agents can then directly read, edit, and commit files across all projects under `~/code/`.

**Security note**: Scope carefully. If you have secrets or credentials under `~/code/`, use a dedicated `coding` agent with tighter workspace bounds:

```json5
{
  agents: {
    list: [
      {
        id: "coding",
        workspace: "~/code/my-project",  // scoped to one project
        tools: {
          deny: ["exec"],  // no shell — read/write/edit only
        },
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

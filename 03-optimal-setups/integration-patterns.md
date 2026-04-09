# Integration Patterns

**Last Updated**: 2026-04-08
**Confidence**: Verified (webhook mechanics) + Community-reported (third-party integrations)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/channels/pairing
- https://github.com/openclaw/openclaw

## Overview

OpenClaw becomes dramatically more powerful when integrated with external tools and services. This document covers patterns for connecting OpenClaw to CI/CD pipelines, automation platforms (Zapier, Make), monitoring systems, databases, and other third-party services — all via the webhook channel.

---

## Webhook Channel: The Integration Hub

The webhook channel is the primary integration point for external systems. Any service that can make an HTTP POST request can trigger OpenClaw and receive a response.

### Basic Webhook Config

```json5
{
  channels: {
    webhook: {
      endpoints: [
        {
          id: "automation",
          path: "/webhooks/automation",
          secret: "${env:WEBHOOK_SECRET}",
          agent: "main",
          responseMode: "async",   // async | sync
        },
      ],
    },
  },
}
```

### Response Modes

| Mode | Behavior | Use When |
|------|---------|----------|
| `async` | Gateway returns 202 immediately; processes in background | Long tasks, fire-and-forget |
| `sync` | Gateway waits for model response, returns it in HTTP body | When caller needs the response inline |

For sync mode with a short timeout, keep the task simple. Complex tasks should use async.

---

## Integration Pattern 1: Zapier / Make (No-Code Automation)

Connect any no-code automation tool to OpenClaw via webhook.

### Zapier: New Email → AI Draft Reply

1. **Trigger**: Gmail — new email received
2. **Action**: Webhooks by Zapier — POST to OpenClaw

Zapier POST body:
```json
{
  "message": "Draft a professional reply to this email. Sender: {{sender_email}}. Subject: {{subject}}. Body: {{body_plain}}"
}
```

Endpoint: `http://your-server:18789/webhooks/email-drafts`
Headers: `X-Webhook-Secret: your-secret`

3. If using sync mode, Zapier receives the draft reply in the response and can use it in subsequent steps (e.g., create a Gmail draft).

### Make (Integromat): Notion → Weekly Summary

Scenario: Every Monday, pull Notion database items from last week and generate a summary.

1. **Schedule trigger**: Every Monday 8:00 AM
2. **Notion**: Search pages modified in last 7 days
3. **HTTP Module**: POST to OpenClaw webhook

```json
{
  "message": "Summarize these Notion updates from the past week. Create a concise 5-bullet summary of key activities:\n\n{{notionPageContent}}"
}
```

4. **Action**: Send summary to Slack channel

---

## Integration Pattern 2: CI/CD Pipeline Integration

### GitHub Actions

Trigger OpenClaw on failed deployments or when PRs need review:

```yaml
# .github/workflows/notify-openclaw.yml
name: Notify OpenClaw on Failure
on:
  workflow_run:
    workflows: ["Deploy"]
    types: [completed]

jobs:
  notify:
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    runs-on: ubuntu-latest
    steps:
      - name: Notify OpenClaw
        run: |
          curl -X POST ${{ secrets.OPENCLAW_WEBHOOK_URL }} \
            -H "X-Webhook-Secret: ${{ secrets.OPENCLAW_WEBHOOK_SECRET }}" \
            -H "Content-Type: application/json" \
            -d '{
              "message": "Deploy workflow failed on branch ${{ github.event.workflow_run.head_branch }}. Job URL: ${{ github.event.workflow_run.html_url }}. Please analyze and suggest fixes."
            }'
```

### GitLab CI

```yaml
# .gitlab-ci.yml
notify_failure:
  stage: notify
  when: on_failure
  script:
    - |
      curl -X POST "${OPENCLAW_WEBHOOK_URL}" \
        -H "X-Webhook-Secret: ${OPENCLAW_WEBHOOK_SECRET}" \
        -H "Content-Type: application/json" \
        -d "{\"message\": \"Pipeline ${CI_PIPELINE_URL} failed on job ${CI_JOB_NAME}. Stage: ${CI_JOB_STAGE}. Please investigate.\"}"
```

### PR Review Assistant

```yaml
# Trigger on PR open or update
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - name: Get diff
        run: git diff origin/main...HEAD > /tmp/diff.txt

      - name: Request AI review
        run: |
          DIFF=$(cat /tmp/diff.txt | head -500)
          curl -X POST "${OPENCLAW_WEBHOOK_URL}" \
            -H "X-Webhook-Secret: ${OPENCLAW_WEBHOOK_SECRET}" \
            -H "Content-Type: application/json" \
            -d "{\"message\": \"Review this PR diff for: security issues, code quality, test coverage gaps, and suggest improvements:\n\n${DIFF}\"}" \
            --max-time 120
```

---

## Integration Pattern 3: Monitoring System Integration

### PagerDuty / OpsGenie Webhook Receiver

When a monitoring alert fires, OpenClaw can help diagnose and draft incident communications:

```json5
{
  channels: {
    webhook: {
      endpoints: [
        {
          id: "incidents",
          path: "/webhooks/incidents",
          secret: "${env:INCIDENT_WEBHOOK_SECRET}",
          agent: "ops",
          responseMode: "async",
        },
      ],
    },
  },
}
```

OpsGenie integration URL: `http://your-server:18789/webhooks/incidents`

OpenClaw agent SOUL.md for the `ops` agent:
```markdown
# Ops Agent

When you receive a monitoring alert, you should:
1. Analyze the alert details
2. Look up relevant runbook in notes/runbooks/
3. Draft a Slack incident notification
4. Suggest immediate diagnostic steps
5. Create a timestamped incident note in notes/incidents/
```

### Prometheus Alertmanager

```yaml
# alertmanager.yml
receivers:
  - name: openclaw
    webhook_configs:
      - url: 'http://localhost:18789/webhooks/incidents'
        http_config:
          headers:
            X-Webhook-Secret: 'your-secret'
        send_resolved: true
```

---

## Integration Pattern 4: Database Query Interface

**Use case**: Ask natural language questions that get translated into database queries.

```markdown
<!-- ~/.openclaw/workspace-data/skills/sql-assistant/SKILL.md -->
---
name: sql-assistant
description: Translate natural language questions into SQL queries for our database
version: 1.0.0
openclaw:
  requires:
    binary: ["psql"]
    env: ["DATABASE_URL"]
---

# SQL Assistant

## When to use
When user asks questions about data in the database, or asks to generate/run a SQL query.

## How to use
1. Understand what data the user is asking for
2. Generate the appropriate SQL SELECT query (never DELETE/UPDATE/DROP)
3. Run it via: `exec("psql $DATABASE_URL -c 'YOUR_QUERY'")`
4. Format results as a markdown table
5. Provide a one-sentence summary of what the data shows

## Safety Rules
- Only run SELECT queries
- Add LIMIT 100 to all queries unless user explicitly requests more
- Never expose credentials in the output
```

---

## Integration Pattern 5: Slack Bot Integration

OpenClaw has native Slack channel support, but you can also integrate via webhook for custom flows:

### Post to Slack from Heartbeat

```markdown
<!-- HEARTBEAT.md -->
## Daily at 9am: Morning Briefing
Send a morning briefing to Slack. Use the message tool to post to #general with:
- Today's date
- Any tasks due today (check notes/tasks/)
- A motivational quote (generate one)
```

The OpenClaw agent uses the `message` tool which can route to Slack via the connected channel.

### Receive from Slack via Webhook

Configure a Slack Outgoing Webhook (or Slash Command) to forward messages to OpenClaw:

1. Create a Slack app with an outgoing webhook
2. Set the webhook URL to `http://your-server:18789/webhooks/slack-inbound`
3. OpenClaw processes the message and can respond via Slack API

```json5
{
  channels: {
    webhook: {
      endpoints: [
        {
          id: "slack-inbound",
          path: "/webhooks/slack-inbound",
          secret: "${env:SLACK_WEBHOOK_SECRET}",
          agent: "work",
          responseMode: "sync",   // Slack expects quick response
        },
      ],
    },
  },
}
```

---

## Integration Pattern 6: Reverse Integration (OpenClaw Calls External APIs)

Use OpenClaw's `exec` tool to call external APIs from within the agent:

```markdown
<!-- skills/weather/SKILL.md -->
---
name: weather
description: Fetch current weather and forecast
openclaw:
  requires:
    env: ["WEATHER_API_KEY"]
---

# Weather Skill

## When to use
When user asks about weather, temperature, forecast, or conditions.

## How to use
1. Extract the location from the user's message
2. Call the weather API:
   `exec("curl -s 'https://api.weatherapi.com/v1/current.json?key=${WEATHER_API_KEY}&q=LOCATION'")`
3. Parse the JSON response
4. Report temperature (Celsius and Fahrenheit), conditions, and humidity
```

Other useful external API integrations using `exec` + `curl`:
- Stock prices via Alpha Vantage or Yahoo Finance
- News headlines via NewsAPI
- Sports scores via SportsDataIO
- Flight status via AviationStack
- Cryptocurrency prices via CoinGecko (free tier)

---

## Integration Pattern 7: File-Based Integration

For systems that can write files (like log processors, download managers, or document systems), use the workspace as an integration layer:

**Pattern**: External system writes a file → Heartbeat detects new file → OpenClaw processes it

```markdown
<!-- HEARTBEAT.md -->
## Every 5 minutes: Process Incoming Queue
Check the directory notes/incoming/ for new .txt or .pdf files.
For each new file:
1. Read the file content
2. Process it (summarize / classify / extract data)
3. Write the result to notes/processed/[filename]-result.md
4. Move the original to notes/archive/
If no new files, do nothing (showOk: false).
```

External system writes to `notes/incoming/` → OpenClaw processes it within 5 minutes.

---

## Securing Webhook Endpoints

### Always Use Secrets

```json5
{
  channels: {
    webhook: {
      endpoints: [
        {
          id: "critical",
          secret: "${env:WEBHOOK_SECRET}",   // mandatory for any production endpoint
        },
      ],
    },
  },
}
```

### Rotate Secrets Regularly

```bash
# Generate a new webhook secret
openssl rand -hex 32

# Update in .env
# WEBHOOK_SECRET=new-secret-here

# Restart gateway
openclaw gateway restart

# Update the secret in your external service (Zapier, GitHub, etc.)
```

### Rate Limiting (Reverse Proxy)

Add rate limiting at nginx to prevent webhook abuse:

```nginx
limit_req_zone $binary_remote_addr zone=webhooks:10m rate=10r/m;

location /webhooks/ {
    limit_req zone=webhooks burst=5 nodelay;
    proxy_pass http://127.0.0.1:18789;
}
```

---

## Debugging Webhook Integrations

```bash
# Watch all incoming webhook requests
openclaw logs --follow | grep -i "webhook\|POST"

# Test a webhook locally
curl -X POST http://localhost:18789/webhooks/my-endpoint \
  -H "X-Webhook-Secret: your-secret" \
  -H "Content-Type: application/json" \
  -d '{"message": "test message"}' \
  -v   # verbose: shows request and response headers

# Check webhook channel status
openclaw channels status webhook
```

Common webhook problems:
| Problem | Cause | Fix |
|---------|-------|-----|
| 401 Unauthorized | Wrong secret | Check `X-Webhook-Secret` header matches config |
| 404 Not Found | Wrong path | Check `/webhooks/endpoint-id` matches config `path` |
| 500 Server Error | Agent error | Check `openclaw logs --follow` for the error |
| No response in sync mode | Task too long | Switch to `async` or simplify the task |
| Duplicate triggers | External system retry | Check agent is idempotent; add dedup logic to SOUL.md |

---

## Related Topics

- [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md) — Webhook channel deep dive
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns
- [../08-creative-use-cases/enterprise-workflows.md](../08-creative-use-cases/enterprise-workflows.md) — Business workflows
- [../04-security/network-security.md](../04-security/network-security.md) — Network security
- [../10-tips-and-tricks/advanced-config-patterns.md](../10-tips-and-tricks/advanced-config-patterns.md) — Advanced config

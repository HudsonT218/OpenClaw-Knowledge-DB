# External Automation Integrations: n8n, Zapier, and Make.com

**Last Updated**: 2026-04-08
**Confidence**: Verified (webhook mechanics, payload shapes) + Community-reported (specific workflow patterns)
**Sources**:
- https://docs.openclaw.ai/channels/webhook
- https://docs.openclaw.ai/gateway/configuration
- https://github.com/openclaw/openclaw (integration-patterns community threads)
- https://discord.gg/clawd (community workflow examples)

## Overview

OpenClaw integrates with no-code and low-code automation platforms through its webhook channel. This document provides concrete, ready-to-use workflow patterns for **n8n**, **Zapier**, and **Make.com** — the three platforms most referenced in the OpenClaw community.

The integration model is always the same: the automation platform makes an HTTP POST to OpenClaw's webhook channel. OpenClaw processes the message, optionally returns a response (sync mode), and the automation platform continues.

---

## Webhook Channel: Shared Prerequisites

Before building any workflow in any platform, configure the webhook channel in `~/.openclaw/openclaw.json`:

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
          responseMode: "sync",    // "sync" for workflows that use the response
        },
        {
          id: "async-tasks",
          path: "/webhooks/async",
          secret: "${env:WEBHOOK_SECRET}",
          agent: "main",
          responseMode: "async",   // "async" for fire-and-forget tasks
        },
      ],
    },
  },
}
```

Set `WEBHOOK_SECRET` in your `.env` file:
```bash
WEBHOOK_SECRET=$(openssl rand -hex 32)
```

**Base URL pattern**: `http://YOUR-SERVER:18789/webhooks/ENDPOINT-ID`

---

## n8n

n8n is a self-hostable, open-source automation platform with native HTTP nodes and strong data transformation support. It is the platform of choice for technical OpenClaw users who want to self-host their entire stack.

### n8n Setup Notes

- Install n8n alongside OpenClaw on the same server or network
- The "HTTP Request" node is the primary integration point
- n8n can both **trigger** OpenClaw (send webhooks) and **receive** from OpenClaw (n8n webhook node)

### Workflow 1: RSS Feed → AI Summary → Telegram

This workflow fetches an RSS feed every hour, asks OpenClaw to summarize new items, and routes the summary back through OpenClaw to Telegram.

**Nodes**:
1. **Schedule Trigger** — every 1 hour
2. **RSS Read** — feed URL: `https://news.ycombinator.com/rss`
3. **Split In Batches** — batch size: 5 (process 5 items at a time)
4. **HTTP Request** — POST to OpenClaw
5. (Response flows back inline via sync mode)

**HTTP Request Node Configuration**:
```json
{
  "method": "POST",
  "url": "http://YOUR-SERVER:18789/webhooks/automation",
  "headers": {
    "Content-Type": "application/json",
    "X-Webhook-Secret": "{{ $env.WEBHOOK_SECRET }}"
  },
  "body": {
    "message": "Summarize these HN articles in 3 bullet points each. Be concise.\n\n{{ $json.items.map(i => i.title + ': ' + i.link).join('\n') }}"
  },
  "responseFormat": "json"
}
```

The sync response contains the summary in `response.body`, which can be sent to a Telegram node.

### Workflow 2: n8n Error Alerting → AI Diagnosis

n8n has a built-in error workflow feature. Configure a global error workflow that sends failed execution details to OpenClaw for AI-assisted diagnosis.

**Settings > Workflows > Error Workflow** — set to a dedicated error workflow.

**Error Workflow Nodes**:
1. **Error Trigger** (start)
2. **HTTP Request** — POST to OpenClaw

```json
{
  "method": "POST",
  "url": "http://YOUR-SERVER:18789/webhooks/async",
  "headers": {
    "Content-Type": "application/json",
    "X-Webhook-Secret": "{{ $env.WEBHOOK_SECRET }}"
  },
  "body": {
    "message": "An n8n workflow failed. Workflow: {{ $json.workflow.name }}. Node: {{ $json.execution.lastNodeExecuted }}. Error: {{ $json.execution.data.resultData.error.message }}. Execution ID: {{ $json.execution.id }}. Diagnose the likely cause and suggest a fix."
  }
}
```

OpenClaw sends the diagnosis to your configured notification channel (e.g., Telegram) asynchronously.

### Workflow 3: Form Submission → Personalized Response → Email

For a contact form that generates AI-personalized email responses:

**Nodes**:
1. **Webhook** (n8n receives form POST)
2. **HTTP Request** — POST to OpenClaw (sync mode)
3. **Send Email** — uses OpenClaw's response as the email body

```json
{
  "method": "POST",
  "url": "http://YOUR-SERVER:18789/webhooks/automation",
  "body": {
    "message": "Write a warm, professional reply to this inquiry. Name: {{ $json.name }}. Email: {{ $json.email }}. Message: {{ $json.message }}. Sign it as 'The Team'. Return only the email body text, no subject line."
  }
}
```

### Workflow 4: Database Change → AI Analysis

Use n8n's Postgres or MySQL nodes to trigger on data changes, then pipe to OpenClaw:

**Nodes**:
1. **Postgres Trigger** — fires on INSERT to `orders` table
2. **HTTP Request** — POST to OpenClaw sync

```json
{
  "message": "Analyze this new order for fraud signals. Customer: {{ $json.customer_email }}. Order total: ${{ $json.total }}. Items: {{ $json.items_json }}. Ship-to country: {{ $json.ship_country }}. Account age days: {{ $json.account_age_days }}. Reply with: RISK_LEVEL (LOW/MEDIUM/HIGH) and one sentence explanation."
}
```

**n8n IF node** downstream: route HIGH risk orders to a Slack alert.

### n8n: Receiving from OpenClaw

OpenClaw can call n8n's own webhook endpoint using the `exec` tool or a SKILL.md:

```markdown
<!-- skills/n8n-trigger/SKILL.md -->
# n8n Trigger

When instructed to "trigger workflow", "run automation", or "start n8n job":
1. Identify which workflow to trigger from context
2. Call: `exec("curl -X POST 'http://n8n:5678/webhook/WORKFLOW-ID' -H 'Content-Type: application/json' -d '{\"trigger\": \"openclaw\", \"data\": \"PAYLOAD\"}'")` 
3. Confirm trigger was accepted (HTTP 200)
```

---

## Zapier

Zapier is the most widely used no-code automation platform. OpenClaw community members use it primarily for connecting email, CRM, and calendar tools to OpenClaw.

### Zapier Setup Notes

- Use **"Webhooks by Zapier"** action to POST to OpenClaw
- Sync mode works for Zapier multi-step Zaps (Zapier waits for response)
- Zapier's free tier has a 100ms/request limit — use simple tasks or `async` mode
- Set webhook secret in Zapier's **Custom Request Headers**: `X-Webhook-Secret: YOUR_SECRET`

### Zap 1: Gmail → Draft Reply via OpenClaw

**Trigger**: Gmail — New Email Matching Search (label:inbox -label:replied)

**Action 1**: Webhooks by Zapier — Custom Request
```
Method: POST
URL: http://YOUR-SERVER:18789/webhooks/automation
Headers:
  Content-Type: application/json
  X-Webhook-Secret: YOUR_SECRET
Data Type: JSON
Data:
{
  "message": "Draft a concise professional reply to this email. From: {{from_email}}. Subject: {{subject}}. Body:\n{{body_plain}}\n\nReturn only the reply body text."
}
```

**Action 2**: Gmail — Create Draft
```
To: {{from_email}}
Subject: Re: {{subject}}
Body: {{1. Response}}   ← the HTTP response from OpenClaw
```

### Zap 2: Calendly Booking → Personalized Welcome Email

**Trigger**: Calendly — Invitee Created

**Action 1**: Webhooks by Zapier — Custom Request (sync)
```json
{
  "message": "Write a warm welcome email for a new consultation booking. Name: {{invitee_full_name}}. Event type: {{event_type_name}}. Date: {{start_time}}. Include: confirm the time, what to prepare, and an excited tone. Sign as 'The Team'."
}
```

**Action 2**: Gmail — Send Email using OpenClaw's response

### Zap 3: Stripe Payment → Invoice Summary

**Trigger**: Stripe — New Payment

**Action**: Webhooks by Zapier — Custom Request (async, no response needed)
```json
{
  "message": "Log this payment: Amount ${{amount_formatted}} from {{customer_email}} for {{description}}. Date: {{created}}. Write a 2-sentence summary to notes/payments/{{id}}.md in the workspace."
}
```

This writes directly to the OpenClaw workspace — no response needed.

### Zap 4: HubSpot Lead → AI Qualification

**Trigger**: HubSpot — New Contact

**Action 1**: Webhooks by Zapier — sync mode
```json
{
  "message": "Qualify this sales lead. Name: {{firstname}} {{lastname}}. Company: {{company}}. Title: {{jobtitle}}. Email: {{email}}. Website: {{website}}. Assess: fit score (1-10), estimated deal size, recommended next action. Output as JSON: {score, deal_size_estimate, next_action}"
}
```

**Action 2**: HubSpot — Update Contact — parse the JSON response and fill custom fields.

### Zapier: Handling Async Responses

For long-running tasks, use Zapier's **Delay** step + webhook roundtrip:

1. Zapier POSTs to OpenClaw `async` endpoint
2. OpenClaw processes and uses `exec("curl -X POST ZAPIER_CATCH_HOOK_URL ...")` to push results back
3. Zapier's Catch Hook receives the result and continues the Zap

This pattern is documented in the OpenClaw community as the "async roundtrip" pattern.

---

## Make.com (formerly Integromat)

Make.com offers a visual scenario builder with more advanced data transformation than Zapier and is popular with OpenClaw users for complex multi-step automations.

### Make.com Setup Notes

- Use the **HTTP > Make a request** module to call OpenClaw
- Make supports full JSON body building with its expression language
- Authentication: add `X-Webhook-Secret` in the **Headers** section of the HTTP module
- Make's free tier: 1,000 operations/month — plan accordingly

### Scenario 1: Notion Database → Weekly AI Digest

**Trigger**: Schedule — Every Monday at 08:00

**Module 1**: Notion — Search Objects
```
Database ID: YOUR_NOTION_DB_ID
Filter: last_edited_time after {{addDays(now, -7)}}
```

**Module 2**: Text Aggregator — combine Notion page titles and snippets

**Module 3**: HTTP > Make a request
```
URL: http://YOUR-SERVER:18789/webhooks/automation
Method: POST
Headers:
  X-Webhook-Secret: YOUR_SECRET
  Content-Type: application/json
Body type: Raw
Content:
{
  "message": "Create a weekly digest of these Notion updates. Format as a brief newsletter-style summary with 3-5 bullet points. Keep it under 200 words.\n\n{{3.text}}"
}
```

**Module 4**: Slack — Create a Message (send digest to #weekly-digest channel)

### Scenario 2: Airtable Webhook → AI Data Enrichment

Airtable automation triggers → Make webhook → OpenClaw → back to Airtable.

**Trigger**: Make Webhook (receives Airtable automation POST)

**Module 1**: HTTP > Make a request (sync)
```json
{
  "message": "Research this company and return structured data. Company name: {{company_name}}. Website: {{website}}. Return JSON: {industry, employee_count_estimate, hq_location, funding_stage, one_sentence_description}"
}
```

**Module 2**: JSON > Parse JSON (parse OpenClaw's response)

**Module 3**: Airtable — Update a Record (write enrichment data back)

### Scenario 3: Google Sheets → Batch Content Generation

For generating content rows from a spreadsheet template:

**Trigger**: Schedule — Daily at 06:00

**Module 1**: Google Sheets — Search Rows (status = "pending")

**Module 2**: Iterator (loops over each row)

**Module 3**: HTTP > Make a request (sync, per row)
```json
{
  "message": "Write a 280-character Twitter/X post about: {{topic}}. Tone: {{tone}}. Include relevant hashtags. Return only the post text."
}
```

**Module 4**: Google Sheets — Update a Row (write generated post, set status = "ready")

**Module 5**: Router — if time is 09:00, also post to Buffer/Hootsuite

### Scenario 4: Customer Support Triage

**Trigger**: Make Webhook (connected to Intercom or Zendesk webhook)

**Module 1**: HTTP > Make a request (sync)
```json
{
  "message": "Classify this support ticket. Title: {{subject}}. Body: {{body}}. Return JSON: {priority: 'low|medium|high|urgent', category: 'billing|technical|feature_request|account|other', suggested_response: '...'}"
}
```

**Module 2**: JSON > Parse JSON

**Module 3**: Router — branch by priority
  - urgent: Slack alert to on-call channel
  - high: create Jira ticket with `suggested_response`
  - medium/low: auto-reply using `suggested_response`, mark as pending

### Make.com: Error Handling

Make's built-in error handling modules work well with async OpenClaw tasks:

- **Break** directive: stop scenario on OpenClaw 5xx (server error)
- **Resume** directive: continue with empty data on 429 (rate limit) and retry next cycle
- **Ignore** directive: skip on non-critical enrichment failures

Set a **Break** handler on the HTTP module and use the **Incomplete Executions** queue to replay failed OpenClaw calls.

---

## Cross-Platform: Common Patterns

### Pattern: Idempotency Key

For workflows that may trigger multiple times (retry-on-failure), include an idempotency key in your payload:

```json
{
  "message": "Process order #{{order_id}}...",
  "_idempotency_key": "{{order_id}}-{{created_at}}"
}
```

Add a SOUL.md rule to your agent:
```markdown
Before processing any webhook task, check notes/processed-webhooks.md for the _idempotency_key.
If found, respond "Already processed: {{key}}" and stop.
If not found, append the key to notes/processed-webhooks.md and proceed.
```

### Pattern: Structured JSON Responses

Ask OpenClaw to return structured JSON when the automation platform needs to parse the response:

```json
{
  "message": "Classify this input: {{input}}. Return ONLY valid JSON with no markdown: {\"label\": \"...\", \"confidence\": 0.0-1.0, \"reasoning\": \"...\"}"
}
```

Add to your agent's SOUL.md:
```markdown
When your response message contains "Return ONLY valid JSON", output only the JSON object, no preamble, no markdown code fences, no explanation.
```

### Pattern: Rate Limit Awareness

Automation platforms that fire many calls in bursts can hit OpenClaw's model rate limits. Mitigations:

1. Use `async` mode so the platform doesn't wait for model responses
2. Add a delay module between iterations (n8n: Wait node, Zapier: Delay by Zapier, Make: Sleep module)
3. Configure OpenClaw's `agents.defaults.maxConcurrent` (default: 3) to match your expected concurrency
4. Set up failover models in OpenClaw so rate limits on one provider fall through to another

### Pattern: Webhook Security Validation

Every platform supports custom headers. Always send:
```
X-Webhook-Secret: YOUR_SECRET
Content-Type: application/json
```

OpenClaw validates the `X-Webhook-Secret` header and returns 401 if it mismatches. Configure your automation platform to treat 401 as a fatal error (not a retry).

---

## Troubleshooting Automation Platform Integrations

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| 401 Unauthorized | Wrong or missing `X-Webhook-Secret` | Verify header name and value match config |
| 404 Not Found | Wrong endpoint path | Check `path` in config matches URL |
| Timeout (sync mode) | Task too complex for 30s platform timeout | Switch to `async` mode or simplify task |
| Empty response body | `responseMode: "async"` returns 202, no body | Switch to `sync` if platform expects body |
| Duplicate processing | Platform retries on timeout | Add idempotency key pattern |
| JSON parse error | Agent returned markdown around JSON | Add SOUL.md rule: "Return ONLY valid JSON with no markdown fences" |
| Platform webhook secret format differs | Some platforms (Zapier) HMAC-sign the body rather than sending a plain secret | Use the `hooks` system for HMAC validation instead of endpoint `secret` field |

---

## Related Topics

- [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md) — Webhook channel deep dive
- [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — Advanced hook-based processing
- [../10-tips-and-tricks/advanced-webhook-patterns.md](../10-tips-and-tricks/advanced-webhook-patterns.md) — HMAC security, retry logic, idempotency
- [../03-optimal-setups/rate-limiting.md](../03-optimal-setups/rate-limiting.md) — Managing rate limits under automation load
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Broader automation use cases

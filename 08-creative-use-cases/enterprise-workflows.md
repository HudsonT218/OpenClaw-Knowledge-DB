# Enterprise and Business Workflows

**Last Updated**: 2026-04-08
**Confidence**: Community-reported (workflow patterns) + Verified (underlying mechanisms)
**Sources**:
- https://openclaw.ai (community testimonials)
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/gateway/configuration

## Overview

OpenClaw's combination of multi-agent routing, webhooks, cron automation, tool access, and the full cloud AI model ecosystem makes it a capable platform for business process automation. This document covers patterns for teams, freelancers, and small businesses using OpenClaw to automate repetitive workflows.

---

## Architecture for Business Use

A well-structured business OpenClaw deployment typically has:
- **Multiple specialized agents** — one per functional area
- **Webhook endpoints** — for integration with external tools (Zapier, Make, CI/CD)
- **Scheduled tasks** — for daily/weekly recurring workflows
- **Shared team workspace** — for knowledge that spans agents
- **Restricted tool access** — only the tools each agent needs

```json5
// Example: Small agency setup
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-4o-mini"],
      },
    },
    list: [
      {
        id: "client-comms",
        description: "Client-facing communication assistant",
        tools: { deny: ["exec", "shell", "fs_write"] },   // read-only, safe
      },
      {
        id: "ops",
        description: "Operations and project management",
        tools: { allow: ["web_search", "fs_read", "fs_write", "exec"] },
      },
      {
        id: "finance",
        description: "Invoicing and financial tracking",
        tools: { deny: ["exec", "browser", "shell"] },    // data only
      },
      {
        id: "monitor",
        description: "Infrastructure and delivery monitoring",
        tools: { allow: ["exec", "web_search", "message"] },
      },
    ],
  },
}
```

---

## Workflow 1: Client Communication and Follow-Up

**Use case**: Automatically draft responses to client inquiries, track follow-ups, and send reminders.

### Setup

Create a dedicated `client-comms` agent with a SOUL.md that defines your communication style:

```markdown
<!-- ~/.openclaw/workspace-client-comms/SOUL.md -->
# Client Communication Agent

## Role
You handle professional client communications for [Agency Name]. You are the first point of contact for inquiries received via email webhook.

## Communication Style
- Tone: Professional but warm; avoid jargon
- Response time: Acknowledge within 24 hours
- Escalation: Flag urgent requests (contracts, legal, billing disputes) with [URGENT] prefix
- Signature: End every message draft with "Best regards, [Name] | [Agency Name]"

## Standard Workflows
- New inquiries: Acknowledge, ask qualifying questions, propose a 30-min call
- Project status requests: Check notes/projects/ directory for latest status
- Invoice questions: Refer to notes/invoices/ directory
```

### Webhook Integration

Configure a webhook endpoint for email forwarding (e.g., via Zapier, Mailgun, or Postmark):

```json5
{
  channels: {
    webhook: {
      endpoints: [
        {
          id: "client-email",
          path: "/webhooks/client-email",
          secret: "${env:WEBHOOK_SECRET_CLIENT}",
          agent: "client-comms",
          responseMode: "sync",   // returns drafted response to webhook caller
        },
      ],
    },
  },
}
```

Zapier action: Forward new emails to `POST /webhooks/client-email`, then use the response as a draft email.

---

## Workflow 2: Project Status Dashboard

**Use case**: Automatically compile project status reports from various sources.

### HEARTBEAT.md

```markdown
<!-- ~/.openclaw/workspace-ops/HEARTBEAT.md -->
# Operations Heartbeat

## Every Monday at 8am: Weekly Status Report
1. Read all files in notes/projects/ directory
2. For each active project, check if there's been activity this week
3. Check notes/tasks/ for any overdue items (due date passed)
4. Compile a summary report in this format:
   - Active projects: [list with status]
   - Overdue tasks: [list]
   - Risks or blockers: [list]
5. Send the report to the #operations channel via the message tool

## Daily at 6pm: End-of-Day Check
Review today's tasks (notes/tasks/today.md). Mark completed items. Identify anything that needs to roll over. Send a brief end-of-day summary.
```

---

## Workflow 3: Invoice and Billing Automation

**Use case**: Track billable hours, generate invoice drafts, follow up on unpaid invoices.

### Skills for Finance

```markdown
<!-- ~/.openclaw/workspace-finance/skills/invoice-generator/SKILL.md -->
---
name: invoice-generator
description: Generate professional invoice drafts from project hours data
version: 1.0.0
---

# Invoice Generator

## When to use this skill
When the user provides project name, hours worked, and hourly rate and asks to generate an invoice.

## How to use it
1. Read the file notes/clients/[client-name].md for client details (name, address, payment terms)
2. Calculate: total = hours × rate
3. Look up the next invoice number in notes/invoices/invoice-counter.txt
4. Generate an invoice in the standard format (see below)
5. Write the invoice to notes/invoices/INV-[number]-[client].md
6. Increment the invoice counter

## Invoice Format
```
INVOICE #[number]
Date: [date]
Due: [date + 30 days]

From: [Your Company]
To: [Client name and address]

Description: [Project name] - [hours] hours @ $[rate]/hr
Amount: $[total]

Payment terms: Net 30
```
```

---

## Workflow 4: Onboarding Automation

**Use case**: Automatically create onboarding packages for new team members or clients.

### Webhook Trigger

Trigger from your HR system or project management tool:

```bash
# When a new client signs up (triggered by webhook from your CRM)
curl -X POST http://localhost:18789/webhooks/onboarding \
  -H "X-Webhook-Secret: ${WEBHOOK_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "New client onboarding: Acme Corp. Services: Web Design, SEO. Tier: Premium. Contact: john@acme.com",
    "agent": "ops"
  }'
```

The `ops` agent (with appropriate SOUL.md) will:
1. Create a client folder in `notes/clients/acme-corp/`
2. Generate a welcome email draft
3. Create a project brief template
4. Set up recurring billing reminder tasks in HEARTBEAT.md

---

## Workflow 5: Competitive Intelligence Monitoring

**Use case**: Automatically monitor competitor websites, pricing pages, and announcements.

```markdown
<!-- ~/.openclaw/workspace-research/HEARTBEAT.md -->
# Competitive Intelligence Monitor

## Weekly on Monday at 9am: Competitor Check
For each competitor in notes/competitors.md:
1. Use web_search to find their latest news/announcements
2. Check their pricing page (URLs in notes/competitors.md)
3. Look for any product updates, new features, or promotions
4. Compare to our current pricing in notes/pricing.md
5. Note any significant changes in notes/competitive-intel/YYYY-MM-DD.md
6. If any competitor has dropped prices significantly (>10%) or launched a directly competing feature, send an alert immediately via message tool
```

---

## Workflow 6: Content Operations Pipeline

**Use case**: Coordinate content creation from brief to published.

### Multi-Agent Content Pipeline

```
Editorial Agent → Content Agent → SEO Agent → Publishing Agent
      |                |               |              |
 brief review    draft creation   optimization    scheduling
```

Config:
```json5
{
  agents: {
    list: [
      {
        id: "editorial",
        description: "Editorial planning and brief review",
        model: { primary: "anthropic/claude-opus-4-6" },   // high quality for planning
      },
      {
        id: "content",
        description: "Content drafting and writing",
        model: { primary: "anthropic/claude-sonnet-4-6" },
      },
      {
        id: "seo",
        description: "SEO optimization and metadata",
        model: { primary: "anthropic/claude-haiku-3-5" },   // cheap for structured tasks
        tools: { allow: ["web_search", "fs_read", "fs_write"] },
      },
    ],
  },
}
```

Hand-off via webhook (from editorial → content):
```bash
curl -X POST http://localhost:18789/webhooks/content \
  -H "X-Webhook-Secret: ${WEBHOOK_SECRET}" \
  -d '{"message": "Draft a 1500-word blog post on [topic]. Brief: notes/briefs/topic.md"}'
```

---

## Workflow 7: Customer Support Triage

**Use case**: First-level support triage, FAQ answering, escalation routing.

```markdown
<!-- ~/.openclaw/workspace-support/SOUL.md -->
# Support Triage Agent

## Role
You are the first point of contact for customer support inquiries.

## Knowledge Base
All product documentation is in notes/docs/. Refer to it before answering.

## Escalation Rules
- Billing disputes → tag [BILLING] and forward to finance agent
- Security concerns → tag [SECURITY] immediately escalate
- Technical issues unresolvable in FAQ → tag [ENGINEERING]
- Simple FAQ questions → answer directly from docs
- Angry customers → be empathetic, don't argue, escalate to human

## Response Format
1. Acknowledge the issue
2. Provide the answer (or say you're escalating)
3. Confirm: "Does this resolve your issue?"
4. Close: "Thank you for contacting [Company] support."
```

---

## Workflow 8: Legal Document Screening

> **Confidence**: Community-reported pattern. Not a substitute for professional legal review.

**Use case**: First-pass screening of contracts and agreements for obvious red flags before sending to a lawyer.

```markdown
<!-- ~/.openclaw/skills/contract-review/SKILL.md -->
---
name: contract-review
description: Screen contracts for common red flags and unusual clauses
version: 1.0.0
openclaw:
  requires:
    env: ["CONTRACT_REVIEW_ENABLED"]
---

# Contract Review Skill

## When to use
When user shares a document (PDF or text) and asks for a contract review or legal screening.

## How to use
1. Read the document carefully
2. Flag any of these red flags:
   - Unilateral termination rights favoring the other party
   - Unlimited liability clauses
   - IP assignment that includes pre-existing work
   - Non-compete clauses broader than 12 months or 50 miles
   - Automatic renewal clauses with short cancellation windows
   - Exclusivity clauses
   - Vague deliverable definitions
3. List all flagged items with the relevant quote and why it's notable
4. Recommend a licensed attorney review before signing

## Output Format
### Contract Review Summary
**Document**: [name]
**Date Reviewed**: [date]
**Risk Level**: High / Medium / Low

#### Flagged Items
1. [Clause type] — "[Quote]" — [Why this matters]

**Note**: This is an automated first-pass review, not legal advice.
```

---

## Security and Compliance Considerations for Business Use

### Tool Restrictions for Sensitive Agents

Never give untrusted or shared agents more tools than they need:

```json5
{
  agents: {
    list: [
      {
        id: "client-facing",
        tools: {
          // Explicitly deny all system access
          deny: ["exec", "shell", "fs_write", "fs_delete", "process", "git"],
        },
      },
    ],
  },
}
```

### Data Isolation

- Each business function should have its own agent with its own workspace
- Never point business agents at personal workspaces
- Store sensitive files (client data, financials) outside the workspace unless needed — reference them only when required

### API Key Separation

Use separate API keys per business function for billing attribution:

```json5
{
  auth: {
    profiles: [
      { id: "anthropic-ops",    provider: "anthropic", apiKey: "${env:ANTHROPIC_KEY_OPS}" },
      { id: "anthropic-client", provider: "anthropic", apiKey: "${env:ANTHROPIC_KEY_CLIENT}" },
    ],
  },
  agents: {
    list: [
      {
        id: "ops",
        model: { primary: "anthropic/claude-sonnet-4-6@anthropic:anthropic-ops" },
      },
      {
        id: "client-comms",
        model: { primary: "anthropic/claude-sonnet-4-6@anthropic:anthropic-client" },
      },
    ],
  },
}
```

---

## Related Topics

- [automation.md](automation.md) — Cron and automation patterns
- [development-workflows.md](development-workflows.md) — Dev team workflows
- [content-creation.md](content-creation.md) — Content pipeline detail
- [personal-finance.md](personal-finance.md) — Financial automation
- [../03-optimal-setups/multi-tenant-deployments.md](../03-optimal-setups/multi-tenant-deployments.md) — Multi-user setups
- [../04-security/access-control.md](../04-security/access-control.md) — Access control for shared use
- [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md) — Webhook integration

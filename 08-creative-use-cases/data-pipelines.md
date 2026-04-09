# Data Pipelines with OpenClaw

**Last Updated**: 2026-04-08
**Confidence**: Community-reported (ETL patterns) + Verified (cron/hooks mechanism, TaskFlow)
**Sources**:
- https://docs.openclaw.ai/concepts/task-flow
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/tools
- Community Discord discussions (discord.gg/clawd)

## Overview

OpenClaw can serve as a lightweight AI-augmented data pipeline orchestrator. Using its cron system, TaskFlow for durable execution, hooks for event-driven processing, and skills for tool integration, it can handle ETL (Extract, Transform, Load) workflows, scheduled data processing, and intelligent data transformation.

This is not a replacement for Apache Airflow or dbt — but for tasks that benefit from natural language understanding, summarization, classification, or intelligent decision-making at a pipeline step, OpenClaw is uniquely capable.

---

## When OpenClaw Pipelines Make Sense

**Good fits**:
- Extract data from unstructured sources (emails, PDFs, web pages) and load to structured stores
- Classify, tag, or summarize records using LLM capabilities
- Scheduled reports that require synthesizing multiple data sources
- Low-to-medium frequency pipelines (minutes to daily intervals)
- Pipelines requiring human-in-the-loop approval steps

**Not a good fit**:
- High-throughput pipelines (thousands of records per minute) — LLM latency is a bottleneck
- Mission-critical financial data pipelines (use purpose-built ETL tools)
- Pipelines requiring sub-second latency

---

## Architecture Patterns

### Pattern 1: Cron-Triggered Extraction

Use OpenClaw's cron system to trigger a data extraction task on a schedule:

```json5
// openclaw.json
{
  cron: {
    jobs: [
      {
        id: "daily-metrics-pull",
        schedule: "0 6 * * *",   // 6 AM daily
        agent: "data-agent",
        message: "Pull yesterday's metrics from the metrics API, summarize trends, and append to workspace/metrics-log.md. Flag any metrics > 20% outside baseline.",
      },
      {
        id: "weekly-report",
        schedule: "0 8 * * 1",  // 8 AM Monday
        agent: "data-agent",
        message: "Generate weekly report from workspace/metrics-log.md. Post summary to Slack #data-reports channel.",
      },
    ],
  },
}
```

### Pattern 2: TaskFlow for Durable Multi-Step Pipelines

For multi-step pipelines that should survive gateway restarts, use TaskFlow (v2026.4.2+):

```
Step 1: Extract raw data from source API
Step 2: Clean and validate records (reject malformed)
Step 3: Classify/enrich each record using LLM
Step 4: Load to destination (database, file, API)
Step 5: Generate summary report
Step 6: Alert on anomalies or errors
```

```json5
// Standing order for a durable pipeline
{
  cron: {
    jobs: [
      {
        id: "crm-sync-pipeline",
        schedule: "0 */4 * * *",   // Every 4 hours
        agent: "data-agent",
        message: "Run the CRM sync pipeline: (1) fetch new contacts from HubSpot since last sync, (2) classify each contact by industry using the company description, (3) update the contacts JSON file in workspace/crm/, (4) report: N records processed, N classified, N failed.",
        taskFlow: {
          mode: "managed",         // Durable — survives restarts
          retryOnFailure: true,
          maxRetries: 3,
        },
      },
    ],
  },
}
```

### Pattern 3: Webhook-Triggered Processing

Process data as it arrives using the webhook channel as a pipeline input:

```json5
{
  channels: {
    webhook: {
      enabled: true,
      endpoints: [
        {
          id: "form-submissions",
          path: "/pipeline/forms",
          agent: "data-agent",
          // Each POST to this endpoint triggers agent processing
        },
        {
          id: "github-events",
          path: "/pipeline/github",
          agent: "data-agent",
        },
      ],
    },
  },
}
```

Incoming webhook payloads are passed to the agent as message context. The agent can then:
1. Parse the payload
2. Classify or enrich the data
3. Write to workspace files or call external APIs
4. Send confirmation responses

---

## ETL Implementation Examples

### Extract: Web Scraping Pipeline

```markdown
# HEARTBEAT.md (or cron job message)

## Daily News Extraction (8 AM)

Fetch and process tech news:
1. Use the web search tool to find today's top 5 stories about "AI infrastructure"
2. For each story: extract title, URL, 2-sentence summary, and sentiment (positive/negative/neutral)
3. Append to workspace/news-log.md in this format:
   ```
   ## YYYY-MM-DD
   - [Title](URL) — Summary. (Sentiment)
   ```
4. If any story relates to OpenClaw or our infrastructure vendors, flag it with ⚡
5. HEARTBEAT_OK if completed normally; HEARTBEAT_ALERT if >2 stories flagged
```

### Transform: Email Triage Pipeline

```markdown
# HEARTBEAT.md

## Email Triage (every 15 minutes, active hours only)

Using Gmail (GOG skill):
1. Fetch emails received in the last 15 minutes
2. For each email, classify as: URGENT / NORMAL / NEWSLETTER / AUTOMATED
3. For URGENT emails: send me a Telegram message immediately
4. For NORMAL: add to workspace/email-queue.md with summary
5. For NEWSLETTER/AUTOMATED: mark as read, skip
6. HEARTBEAT_OK when no URGENT items; HEARTBEAT_ALERT when URGENT found
```

### Transform: LLM Classification at Scale

For classification tasks across many records, batch them in a single cron run:

```markdown
# Cron job message:

Process the support ticket backlog in workspace/tickets/unprocessed/:
For each .txt file:
1. Read the ticket content
2. Classify by category: BILLING / TECHNICAL / ACCOUNT / OTHER
3. Assign priority 1-5 (5 = most urgent) based on content urgency
4. Write to workspace/tickets/processed/YYYY-MM-DD/<filename>.json:
   {"category": "TECHNICAL", "priority": 3, "summary": "...", "suggested_response": "..."}
5. Move original to workspace/tickets/processed/raw/

Process up to 50 tickets per run. Stop at 50 and report count for next run.
```

### Load: Structured Output to Files

```markdown
# Skill for database-style file storage

When writing records to workspace data files:
- Use JSONL format (one JSON object per line) for easy append and streaming parse
- File naming: workspace/data/<dataset>/<YYYY-MM-DD>.jsonl
- Include timestamp and source in every record:
  {"ts": "2026-04-08T06:00:00Z", "source": "api_metrics", "data": {...}}
- Verify write succeeded by reading back the last line
```

---

## Using the `openclaw infer` CLI in Pipelines

The `openclaw infer` CLI (v2026.4.5+) enables LLM inference in shell scripts, making it easy to build pipelines that don't require the full agent chat interface:

```bash
#!/usr/bin/env bash
# Pipeline step: classify a batch of records

set -euo pipefail

INPUT_DIR="./raw-records"
OUTPUT_DIR="./classified"

for file in "$INPUT_DIR"/*.json; do
  record=$(cat "$file")
  
  # Use openclaw infer to classify
  classification=$(openclaw infer \
    --model "google/gemini-2.0-flash" \
    --system "Classify this support ticket as: BILLING/TECHNICAL/ACCOUNT/OTHER. Respond with only the category word." \
    --message "$record" \
    --output text)
  
  # Combine record with classification
  jq --arg cat "$classification" '. + {category: $cat}' "$file" \
    > "$OUTPUT_DIR/$(basename "$file")"
  
  echo "Classified: $(basename "$file") → $classification"
done
```

This approach is ideal for:
- Integrating LLM steps into existing shell/Python pipelines
- Batch processing without session overhead
- CI/CD pipelines that need LLM-powered validation

---

## Memory and State Between Pipeline Runs

OpenClaw's file-based workspace serves as pipeline state storage:

```
~/.openclaw/workspace/
├── data/
│   ├── metrics/          # Time-series data (JSONL files)
│   ├── contacts/         # CRM sync state
│   └── reports/          # Generated reports
├── pipeline-state.json   # Cursor/checkpoint state for incremental runs
└── pipeline-errors.md    # Error log maintained by the agent
```

### Checkpoint Pattern (Incremental Pipelines)

```markdown
# Cron job message for incremental sync:

Run incremental CRM sync:
1. Read workspace/pipeline-state.json to find last_sync_cursor
2. Fetch all records modified since that cursor from the CRM API
3. Process each record (classify, enrich)
4. Write results to workspace/data/crm/$(date +%Y%m%d).jsonl
5. Update workspace/pipeline-state.json with new cursor value and run timestamp
6. Report: N records synced, cursor updated to <new_value>
```

```json
// workspace/pipeline-state.json
{
  "crm_sync": {
    "last_cursor": "2026-04-07T23:59:59Z",
    "last_run": "2026-04-08T06:00:12Z",
    "records_processed": 1847
  }
}
```

---

## Error Handling in Pipelines

### Retry Pattern

Build retry logic into cron job instructions:

```markdown
# Cron job message with error handling:

Fetch metrics from the API (https://metrics.internal/api/v2/daily):
- If the API returns an error, wait 2 minutes and retry (up to 3 times)
- If all retries fail, write the error to workspace/pipeline-errors.md and send a Telegram alert: "⚠️ Metrics pipeline failed after 3 retries: [error message]"
- If successful, process normally
```

### Dead Letter Pattern

For pipelines that process individual records:

```markdown
Process records from workspace/queue/:
- For each record, attempt processing
- If processing fails, move the file to workspace/queue/dead-letter/ with an error annotation
- Continue with remaining records (don't let one failure block the batch)
- Report at end: N processed, N failed (list failed filenames)
```

---

## Integration with External Data Tools

### Database Integration (via skills/tools)

```markdown
# With a SQL skill or custom tool:

Daily reconciliation pipeline:
1. Connect to the Postgres database (use the postgres tool with DATABASE_URL from env)
2. Run query: SELECT id, status FROM orders WHERE created_at > NOW() - INTERVAL '1 day' AND status = 'pending'
3. For each pending order older than 12 hours, generate a follow-up note
4. Insert notes to workspace/orders/follow-ups-YYYY-MM-DD.md
```

### API Integration Pattern

```markdown
# Standard API extraction pattern in agent instructions:

When fetching from external APIs:
1. Use the appropriate tool (fetch, http_get, or custom API skill)
2. Always include Authorization header from environment variable
3. Handle pagination: check for "next_page" or "cursor" in response
4. If pagination present, fetch all pages before processing
5. Write raw response to workspace/raw/api-name-YYYY-MM-DD.json before processing
   (preserves original data for debugging)
```

---

## Performance Considerations

| Factor | Impact | Mitigation |
|--------|--------|-----------|
| LLM latency per record | ~1-5 seconds/record | Batch in single prompts (classify N records at once) |
| Token cost per classification | ~100-500 tokens/record | Use smaller models (Gemini Flash, GPT-4o mini) for classification |
| Context window limits | ~32K-1M tokens | Process in chunks; use `openclaw infer` for isolated steps |
| Rate limits (provider) | Queuing/failures | Add delays between batches; use model failover |
| Memory (workspace file size) | Slow reads | Rotate large JSONL files; archive monthly |

### Batch Processing in a Single Prompt

Instead of one LLM call per record, batch:

```markdown
Classify the following 20 support tickets. For each, respond with one line:
<ticket_id>: <CATEGORY> | <PRIORITY>

Tickets:
1. [TICKET-001] Customer can't log in after password reset...
2. [TICKET-002] Invoice shows wrong amount...
...
20. [TICKET-020] How do I export my data?
```

This reduces API calls from 20 to 1, cutting both latency and cost by ~80%.

---

## Monitoring Pipeline Health

Use the heartbeat system to monitor pipeline health:

```json5
// openclaw.json heartbeat config for pipeline monitoring
{
  heartbeat: {
    enabled: true,
    interval: 30,
    isolatedSession: true,
    lightContext: true,
    target: "telegram",
    message: "Check workspace/pipeline-errors.md. If there are new errors since last check, report them. Otherwise HEARTBEAT_OK.",
  },
}
```

See [heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) for full heartbeat reference.

---

## Related Topics

- [cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) — Cron scheduling reference
- [task-flow.md](../03-optimal-setups/task-flow.md) — Durable TaskFlow orchestration
- [infer-cli.md](../03-optimal-setups/infer-cli.md) — `openclaw infer` for pipeline shell scripts
- [hooks-system.md](../03-optimal-setups/hooks-system.md) — Event-driven pipeline triggers
- [integration-patterns.md](../03-optimal-setups/integration-patterns.md) — Webhook-driven integrations
- [automation.md](automation.md) — General automation patterns

# Cron Jobs, Hooks, and Automation

**Last Updated**: 2026-04-06 (Session 5 — major rewrite from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation (primary — scraped directly)
- https://docs.openclaw.ai/automation/cron-jobs (primary — scraped directly)
- https://docs.openclaw.ai/automation/hooks (primary — scraped directly)
- https://docs.openclaw.ai/automation/standing-orders (primary — scraped directly)
- https://openclaw.ai (community testimonials)

## Overview

OpenClaw runs work in the background through five automation mechanisms. Choose the right one for your use case:

| Use case | Recommended | Why |
|----------|-------------|-----|
| Send daily report at 9 AM sharp | **Scheduled Tasks (Cron)** | Exact timing, isolated execution |
| Remind me in 20 minutes | **Scheduled Tasks (Cron)** | One-shot with precise timing (`--at`) |
| Check inbox every 30 min | **Heartbeat** | Batches with other checks, context-aware |
| Monitor calendar for events | **Heartbeat** | Natural fit for periodic awareness |
| Run a script on `/new` session | **Hooks** | Event-driven, fires on lifecycle events |
| Execute code on every tool call | **Hooks** | Hooks can filter by event type |
| Always check compliance before replying | **Standing Orders** | Injected into every session automatically |
| Multi-step research + summarize | **Task Flow** | Durable orchestration with revision tracking |

### Scheduled Tasks (Cron) vs Heartbeat

| Dimension | Scheduled Tasks (Cron) | Heartbeat |
|-----------|------------------------|-----------|
| Timing | Exact (cron expressions, one-shot) | Approximate (default every 30 min) |
| Session context | Fresh (isolated) or shared | Full main-session context |
| Task records | Always created | Never created |
| Best for | Reports, reminders, background jobs | Inbox checks, calendar, notifications |

---

## Scheduled Tasks (Cron)

### How Cron Works

- Cron runs **inside the Gateway** process (not inside the model)
- Jobs persist at `~/.openclaw/cron/jobs.json` — restarts do not lose schedules
- All cron executions create background task records
- One-shot jobs (`--at`) auto-delete after success by default

### Schedule Types

| Kind | CLI flag | Description |
|------|----------|-------------|
| One-shot | `--at` | ISO 8601 timestamp or relative (`20m`, `2026-02-01T16:00:00Z`) |
| Fixed interval | `--every` | Duration string (`1h`, `30m`, `4h`) |
| Cron expression | `--cron` | 5-field or 6-field cron expression |

```bash
# One-shot reminder in 20 minutes
openclaw cron add \
  --name "Call reminder" \
  --at "20m" \
  --session main \
  --system-event "Reminder: join the call" \
  --wake now

# Daily isolated job with delivery
openclaw cron add \
  --name "Morning brief" \
  --cron "0 7 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize overnight updates: new GitHub PRs, emails, calendar." \
  --announce \
  --channel slack \
  --to "channel:C1234567890"

# Weekly deep analysis (Monday 6am, Opus model)
openclaw cron add \
  --name "Weekly review" \
  --cron "0 6 * * 1" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Deep analysis of project progress this week." \
  --model "opus" \
  --thinking high \
  --announce
```

**Timezone**: `--tz` flag uses IANA timezone (e.g., `America/New_York`). Without `--tz`, cron uses the gateway host timezone. `--at` without timezone is UTC.

**Staggering**: Recurring top-of-hour expressions are automatically staggered by up to 5 minutes to reduce load spikes. Use `--exact` to force precise timing or `--stagger 30s` for a custom window.

### Execution Styles

| Style | `--session` value | Runs in | Best for |
|-------|-------------------|---------|----------|
| Main session | `main` | Next heartbeat turn | Reminders, system events |
| Isolated | `isolated` | Dedicated `cron:<jobId>` session | Reports, background chores |
| Current session | `current` | Bound at creation time | Context-aware recurring work |
| Custom session | `session:custom-id` | Persistent named session | Workflows that build on history |

**Main session** jobs enqueue a system event and optionally wake the heartbeat (`--wake now` or `--wake next-heartbeat`).

**Isolated** jobs run a dedicated agent turn with a fresh session. Best for reports and long-running analysis.

**Custom sessions** (`session:xxx`) persist context across runs — useful for daily standups that build on previous summaries.

### Payload Options for Isolated Jobs

```bash
openclaw cron add \
  --name "MyJob" \
  --cron "0 8 * * 1-5" \
  --session isolated \
  --message "Your prompt here" \     # required for isolated
  --model "opus" \                   # model override
  --thinking high \                  # thinking level
  --light-context \                  # skip workspace bootstrap injection
  --tools exec,read \                # restrict tool access
  --announce                         # deliver result to channel
```

### Delivery and Output

| Mode | What happens |
|------|-------------|
| `--announce` | Deliver summary to target channel (default for isolated) |
| `--webhook <url>` | POST finished event payload to a URL |
| `--no-deliver` | Internal only; no external delivery |

For channel delivery: `--announce --channel telegram --to "+15551234567"`. Telegram topics: `--to "-1001234567890:topic:123"`. Slack/Discord use prefixes: `channel:<id>`, `user:<id>`.

### Managing Cron Jobs

```bash
# List all jobs
openclaw cron list

# Edit a job
openclaw cron edit <jobId> --message "Updated prompt" --model "opus"

# Force run now
openclaw cron run <jobId>

# Run only if due
openclaw cron run <jobId> --due

# View run history
openclaw cron runs --id <jobId> --limit 50

# Delete a job
openclaw cron remove <jobId>

# Assign to specific agent
openclaw cron add --name "Ops" --cron "0 6 * * *" --session isolated --message "..." --agent ops
```

### Cron Configuration

```json5
{
  cron: {
    enabled: true,
    store: "~/.openclaw/cron/jobs.json",
    maxConcurrentRuns: 1,
    retry: {
      maxAttempts: 3,
      backoffMs: [60000, 120000, 300000],
      retryOn: ["rate_limit", "overloaded", "network", "server_error"],
    },
    sessionRetention: "24h",        // prune isolated run-session entries
    runLog: { maxBytes: "2mb", keepLines: 2000 },
    failureDestination: {           // where to send failure notifications
      channel: "telegram",
      to: "+15551234567",
    },
  },
}
```

Disable cron: `cron.enabled: false` or set env var `OPENCLAW_SKIP_CRON=1`.

### Cron Troubleshooting

```bash
openclaw status
openclaw gateway status
openclaw cron status
openclaw cron list
openclaw cron runs --id <jobId> --limit 20
openclaw logs --follow
openclaw doctor
```

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Cron not firing | `cron.enabled` is false, or Gateway not running | Check `cron.enabled`; ensure Gateway runs continuously |
| Wrong time | Timezone mismatch | Add `--tz` flag with explicit IANA timezone |
| Fires but no delivery | Channel/recipient not configured | Add `--announce --channel <id> --to <recipient>` |
| Model not allowed | `--model` points to disallowed model | Fix model allowlist or remove `--model` override |
| `reason: not-due` | `--due` flag was used and job wasn't due | Remove `--due` for forced runs |

---

## Webhooks

The Gateway exposes HTTP webhook endpoints for external systems to trigger work.

### Enabling Webhooks

```json5
{
  hooks: {
    enabled: true,
    token: "your-shared-secret",
    path: "/hooks",
    allowedAgentIds: ["main", "ops"],   // restrict which agents can be targeted
  },
}
```

### Authentication

Every webhook request must include the hook token:
```
Authorization: Bearer <token>
```
or
```
x-openclaw-token: <token>
```
Query-string tokens are rejected.

### POST /hooks/wake

Enqueue a system event for the main session:

```bash
curl -X POST http://127.0.0.1:18789/hooks/wake \
  -H 'Authorization: Bearer SECRET' \
  -H 'Content-Type: application/json' \
  -d '{"text":"New email received","mode":"now"}'
```

Fields: `text` (required), `mode` (`now` (default) or `next-heartbeat`).

### POST /hooks/agent

Run an isolated agent turn:

```bash
curl -X POST http://127.0.0.1:18789/hooks/agent \
  -H 'Authorization: Bearer SECRET' \
  -H 'Content-Type: application/json' \
  -d '{"message":"Summarize inbox","name":"Email","model":"openai/gpt-5.4-mini"}'
```

Fields: `message` (required), `name`, `agentId`, `wakeMode`, `deliver`, `channel`, `to`, `model`, `thinking`, `timeoutSeconds`.

### Mapped Hooks

Custom hook names resolve via `hooks.mappings` in config. Transform arbitrary payloads into `wake` or `agent` actions with templates or code transforms.

### Webhook Security

- Keep webhook endpoints behind loopback, tailnet, or trusted reverse proxy
- Use a dedicated hook token — do not reuse gateway auth tokens
- Keep `hooks.path` on a dedicated subpath; `/` is rejected
- Set `hooks.allowedAgentIds` to limit agent routing
- Keep `hooks.allowRequestSessionKey=false` unless you require caller-selected sessions

### Gmail PubSub Integration

Wire your Gmail inbox to trigger OpenClaw when new emails arrive:

```bash
# Wizard setup (recommended)
openclaw webhooks gmail setup --account you@gmail.com
```

The wizard writes `hooks.gmail` config, enables the Gmail preset, and uses Tailscale Funnel for the push endpoint. Manual setup requires `gcloud` CLI and `gog` (gogcli).

Use a cheap model for Gmail triggers to control costs:

```json5
{
  hooks: {
    gmail: {
      model: "openrouter/meta-llama/llama-3.3-70b-instruct:free",
      thinking: "off",
    },
  },
}
```

---

## Hooks (Internal)

Hooks are scripts that run when agent lifecycle events fire inside the Gateway.

### Event Types

| Event | When it fires |
|-------|--------------|
| `command:new` | `/new` command issued |
| `command:reset` | `/reset` command issued |
| `command:stop` | `/stop` command issued |
| `command` | Any command event |
| `session:compact:before` | Before compaction summarizes history |
| `session:compact:after` | After compaction completes |
| `agent:bootstrap` | Before workspace bootstrap files are injected |
| `gateway:startup` | After channels start and hooks are loaded |
| `message:received` | Inbound message from any channel |
| `message:transcribed` | After audio transcription completes |
| `message:preprocessed` | After all media/link understanding completes |
| `message:sent` | Outbound message delivered |

### Bundled Hooks

| Hook | Events | What it does |
|------|--------|-------------|
| `session-memory` | `command:new`, `command:reset` | Saves session context to `<workspace>/memory/` |
| `bootstrap-extra-files` | `agent:bootstrap` | Injects additional bootstrap files from glob patterns |
| `command-logger` | `command` | Logs all commands to `~/.openclaw/logs/commands.log` |
| `boot-md` | `gateway:startup` | Runs `BOOT.md` when the gateway starts |

```bash
# Enable a bundled hook
openclaw hooks enable session-memory
openclaw hooks enable boot-md

# List all hooks
openclaw hooks list

# Check eligibility
openclaw hooks check

# View details
openclaw hooks info session-memory
```

### Writing Your Own Hook

Each hook is a directory with two files:

```
my-hook/
├── HOOK.md          # Metadata
└── handler.ts       # Implementation
```

**HOOK.md**:
```yaml
---
name: my-hook
description: "Log inbound messages to a file"
metadata:
  { "openclaw": { "emoji": "📋", "events": ["message:received"] } }
---
```

**handler.ts**:
```typescript
const handler = async (event) => {
  if (event.type !== "message" || event.action !== "received") return;

  const { from, content, channelId } = event.context;
  console.log(`[my-hook] ${channelId} from ${from}: ${content.slice(0, 50)}`);
};

export default handler;
```

### Hook Discovery

Hooks are discovered in order of increasing precedence:
1. Bundled hooks (shipped with OpenClaw)
2. Plugin hooks (bundled inside installed plugins)
3. Managed hooks (`~/.openclaw/hooks/`) — extra dirs via `hooks.internal.load.extraDirs`
4. Workspace hooks (`<workspace>/hooks/`) — per-agent, disabled by default

### Hook Configuration

```json5
{
  hooks: {
    internal: {
      enabled: true,
      entries: {
        "session-memory": { enabled: true },
        "command-logger": { enabled: false },
        "bootstrap-extra-files": {
          enabled: true,
          paths: ["packages/*/AGENTS.md", "packages/*/TOOLS.md"],
        },
        "my-hook": {
          enabled: true,
          env: { MY_CUSTOM_VAR: "value" },
        },
      },
      load: {
        extraDirs: ["/path/to/more/hooks"],
      },
    },
  },
}
```

Bootstrap-extra-files recognized basenames: `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`, `BOOTSTRAP.md`, `MEMORY.md`.

### Best Practices for Hooks

- **Keep handlers fast.** Fire-and-forget heavy work with `void processInBackground(event)`.
- **Handle errors gracefully.** Wrap in try/catch; don't throw so other handlers can run.
- **Filter events early.** Return immediately if the event isn't relevant.
- **Prefer specific events.** `"events": ["command:new"]` over `"events": ["command"]`.

---

## Standing Orders

Standing orders grant your agent **permanent operating authority** for defined programs. Instead of re-prompting every task, you define programs with scope, triggers, and escalation rules — and the agent executes autonomously within those boundaries.

### How They Work

Standing orders live in workspace files — typically `AGENTS.md` (auto-injected every session). Combine with cron jobs for time-based enforcement.

```
Standing Order: "You own the daily inbox triage"
    ↓
Cron Job (8 AM daily): "Execute inbox triage per standing orders"
    ↓
Agent: Reads standing orders → executes steps → reports results
```

### Anatomy of a Standing Order

```markdown
## Program: Weekly Status Report

**Authority:** Compile data, generate report, deliver to stakeholders
**Trigger:** Every Friday at 4 PM (enforced via cron job)
**Approval gate:** None for standard reports. Flag anomalies for review.
**Escalation:** If data source is unavailable or metrics look unusual (>2σ from norm)

### Execution Steps

1. Pull metrics from configured sources
2. Compare to prior week and targets
3. Generate report in Reports/weekly/YYYY-MM-DD.md
4. Deliver summary via configured channel
5. Log completion to Agent/Logs/

### What NOT to Do

- Do not send reports to external parties
- Do not modify source data
- Do not skip delivery if metrics look bad — report accurately
```

### The Execute-Verify-Report Pattern

Every task in a standing order should follow this loop:
1. **Execute** — Do the actual work
2. **Verify** — Confirm the result (file exists, message delivered, data parsed)
3. **Report** — Tell the owner what was done and what was verified

```markdown
## Execution Rules

- Every task follows Execute-Verify-Report. No exceptions.
- "I'll do that" is not execution. Do it, then report.
- "Done" without verification is not acceptable. Prove it.
- 3 attempts max on failure, then escalate.
- Never silently fail.
```

### Cron + Standing Orders Together

```bash
openclaw cron add \
  --name daily-inbox-triage \
  --cron "0 8 * * 1-5" \
  --tz America/New_York \
  --session isolated \
  --timeout-seconds 300 \
  --announce \
  --channel bluebubbles \
  --to "+1XXXXXXXXXX" \
  --message "Execute daily inbox triage per standing orders. Check mail, parse, categorize, report summary. Escalate unknowns."
```

### Real Community Examples

**Sentry → GitHub (via @nateliason)**:
```bash
openclaw cron add \
  --name "sentry-monitor" \
  --cron "*/10 * * * *" \
  --session isolated \
  --message "Check for new Sentry errors. For any new error, attempt to resolve it and open a GitHub PR with the fix." \
  --agent coding
```

**IoT Air Quality Manager (via @antonplex)**:
```bash
openclaw cron add \
  --name "air-quality" \
  --cron "0 * * * *" \
  --session isolated \
  --message "Check current air quality readings. Adjust Winix purifier to optimal setting based on my biomarker goals."
```

---

## Related Topics
- [heartbeat-configuration.md](heartbeat-configuration.md) — Heartbeat scheduling
- [software-config.md](software-config.md) — Full config patterns
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations for automation
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation examples
- [gateway-administration.md](gateway-administration.md) — Gateway management

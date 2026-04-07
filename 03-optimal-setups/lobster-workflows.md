# Lobster Workflow Engine

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/lobster
- https://docs.openclaw.ai/tools/llm-task

## Overview

Lobster is a **workflow shell** that lets OpenClaw run multi-step tool sequences as a single, deterministic operation with explicit approval checkpoints. It fills the gap between individual AI tool calls and full Task Flow orchestration.

**Why Lobster?** Without it, complex workflows require many back-and-forth LLM tool calls — each call costs tokens, and the model orchestrates every step. Lobster moves orchestration into a typed runtime:
- **One call instead of many**: OpenClaw runs one Lobster tool call and gets a structured result.
- **Approvals built in**: Side effects (send email, post comment) halt the workflow until explicitly approved.
- **Resumable**: Halted workflows return a token; approve and resume without re-running everything.

**Architecture position:**
```
Individual tool calls → Lobster (workflow shell) → Task Flow (multi-agent orchestration)
```

---

## How It Works

Lobster runs **in-process** using an embedded runner inside the gateway process. No external CLI subprocess is spawned. If the pipeline pauses for approval, the tool returns a `resumeToken` so you can continue later.

### DSL advantages over plain programs

| Concern | Lobster approach |
|---------|-----------------|
| Approvals | `approve` built into the pipeline step — no custom halt/resume code |
| Auditability | Pipelines are data (YAML/JSON) — easy to log, diff, and replay |
| Safety | Timeouts and output caps enforced by runtime, not each script |
| AI-friendly | Tiny grammar + JSON piping reduces creative code paths |
| Still programmable | Each step can call any CLI or script |

---

## Enable Lobster

Lobster is an **optional plugin tool** (not enabled by default). Recommended additive approach:

```json5
{
  tools: {
    alsoAllow: ["lobster"]
  }
}
```

Or per-agent:

```json5
{
  agents: {
    list: [
      {
        id: "main",
        tools: {
          alsoAllow: ["lobster"]
        }
      }
    ]
  }
}
```

**Note**: Use `alsoAllow` instead of `allow` to avoid entering restrictive allowlist mode (which would block core tools not explicitly listed).

**Standalone CLI** (optional for development): Install from `https://github.com/openclaw/lobster` if you need the external `lobster` binary. Bundled workflows run in-process without it.

---

## Running Pipelines

### Inline pipeline (shell-pipe style)

```json5
{
  "action": "run",
  "pipeline": "inbox list --json | inbox categorize --json | inbox apply --json | approve --preview-from-stdin --limit 5 --prompt 'Apply changes?'",
  "timeoutMs": 30000
}
```

### Workflow file (.lobster)

Pass a file path in `pipeline`:

```json5
{
  "action": "run",
  "pipeline": "/path/to/inbox-triage.lobster",
  "argsJson": "{\"tag\":\"family\"}"
}
```

Full workflow file format:

```yaml
name: inbox-triage
args:
  tag:
    default: "family"
steps:
  - id: collect
    command: inbox list --json
  - id: categorize
    command: inbox categorize --json
    stdin: $collect.stdout
  - id: approve
    command: inbox apply --approve
    stdin: $categorize.stdout
    approval: required
  - id: execute
    command: inbox apply --execute
    stdin: $categorize.stdout
    condition: $approve.approved
```

- `stdin: $step.stdout` / `stdin: $step.json` passes a prior step's output
- `condition` / `when` can gate steps on `$step.approved`

### Resuming after approval

When a pipeline pauses for approval, the output contains a `resumeToken`:

```json5
{
  "action": "resume",
  "token": "<resumeToken>",
  "approve": true  // or false to cancel
}
```

---

## Tool Parameters

### `run`

| Parameter | Type | Description |
|-----------|------|-------------|
| action | string | `"run"` |
| pipeline | string | Inline pipeline string or file path |
| cwd | string | Working directory (must stay within gateway dir) |
| timeoutMs | number | Abort if exceeded (default: 20000) |
| maxStdoutBytes | number | Abort if output exceeds this size (default: 512000) |
| argsJson | string | JSON string passed to workflow file via `--args-json` |

### `resume`

| Parameter | Type | Description |
|-----------|------|-------------|
| action | string | `"resume"` |
| token | string | `resumeToken` from paused workflow |
| approve | boolean | `true` to continue, `false` to cancel |

---

## Output Envelope

Lobster returns a JSON envelope with one of three statuses:

| Status | Meaning |
|--------|---------|
| `ok` | Finished successfully |
| `needs_approval` | Paused; `requiresApproval.resumeToken` required to resume |
| `cancelled` | Explicitly denied or cancelled |

The envelope is available in both `content` (pretty JSON) and `details` (raw object).

Example (paused for approval):

```json
{
  "ok": true,
  "status": "needs_approval",
  "output": [{ "summary": "5 need replies, 2 need action" }],
  "requiresApproval": {
    "type": "approval_request",
    "prompt": "Send 2 draft replies?",
    "items": [],
    "resumeToken": "..."
  }
}
```

---

## Pattern: Small CLI + JSON Pipes + Approvals

Build tiny commands that speak JSON, then chain them:

```bash
inbox list --json
inbox categorize --json
inbox apply --json
```

Map input items into tool calls:

```bash
gog.gmail.search --query 'newer_than:1d' \
  | openclaw.invoke --tool message --action send --each --item-key message --args-json '{"provider":"telegram","to":"..."}'
```

---

## LLM Task: JSON-Only LLM Steps

For workflows that need a **structured LLM step**, use the optional `llm-task` plugin alongside Lobster. This adds AI judgment to deterministic pipelines.

### Enable `llm-task`

```json5
{
  plugins: {
    entries: {
      "llm-task": { enabled: true }
    }
  },
  agents: {
    list: [
      {
        id: "main",
        tools: { allow: ["llm-task"] }
      }
    ]
  }
}
```

### Optional config

```json5
{
  plugins: {
    entries: {
      "llm-task": {
        enabled: true,
        config: {
          defaultProvider: "openai-codex",
          defaultModel: "gpt-5.4",
          defaultAuthProfileId: "main",
          allowedModels: ["openai-codex/gpt-5.4"],  // allowlist — optional
          maxTokens: 800,
          timeoutMs: 30000
        }
      }
    }
  }
}
```

### Tool parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| prompt | string | Required. The LLM instruction. |
| input | any | Optional input context passed to the model |
| schema | object | JSON Schema to validate and structure the output |
| provider | string | Override provider |
| model | string | Override model |
| thinking | string | Reasoning preset: `off`, `low`, `medium`, `high` |
| authProfileId | string | Auth profile to use |
| temperature | number | Temperature override |
| maxTokens | number | Max token override |
| timeoutMs | number | Timeout override |

Returns `details.json` with the parsed JSON, validated against `schema` when provided.

### Example: classify email intent

```bash
openclaw.invoke --tool llm-task --action json --args-json '{
  "prompt": "Given the input email, return intent and draft.",
  "thinking": "low",
  "input": {
    "subject": "Hello",
    "body": "Can you help?"
  },
  "schema": {
    "type": "object",
    "properties": {
      "intent": { "type": "string" },
      "draft": { "type": "string" }
    },
    "required": ["intent", "draft"],
    "additionalProperties": false
  }
}'
```

**Safety notes for `llm-task`**:
- JSON-only output — model is instructed not to emit code fences or commentary
- No tools are exposed to the model during the run
- Treat output as untrusted unless validated with `schema`
- Add approvals before any side-effecting step (send, post, exec)

---

## Approvals

When `requiresApproval` is present, inspect the prompt and decide:
- `approve: true` → resume and continue side effects
- `approve: false` → cancel and finalize the workflow

Use `approve --preview-from-stdin --limit N` to attach a JSON preview to approval requests.

**Resume tokens** are compact — Lobster stores workflow state in its state dir and returns a small token key.

---

## Safety

| Constraint | Details |
|-----------|---------|
| Local only | Workflows run in-process; no network calls from the plugin itself |
| No secrets | Lobster doesn't manage OAuth; it calls OpenClaw tools that do |
| Sandbox-aware | Disabled when the tool context is sandboxed |
| Hardened | Timeouts and output caps enforced by embedded runner |

---

## OpenProse Integration

OpenProse (`/prose`) pairs well with Lobster: use `/prose` to orchestrate multi-agent prep, then run a Lobster pipeline for deterministic approvals. If a Prose program needs Lobster, allow `lobster` for sub-agents via `tools.subagents.tools`.

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `lobster timed out` | Pipeline exceeded `timeoutMs` | Increase `timeoutMs` or split pipeline |
| `lobster output exceeded maxStdoutBytes` | Output too large | Raise `maxStdoutBytes` or reduce output |
| `lobster returned invalid JSON` | Pipeline emitted non-JSON | Ensure steps run in tool mode and print only JSON |
| `lobster failed` | Runner error | Check gateway logs for embedded runner details |

---

## Community Example: Second Brain CLI

A "second brain" CLI + Lobster pipelines managing three Markdown vaults (personal, partner, shared):
- CLI emits JSON for stats, inbox listings, and stale scans
- Lobster chains into workflows: `weekly-review`, `inbox-triage`, `memory-consolidation`, `shared-task-sync`
- Each workflow has approval gates
- AI handles judgment (categorization) and falls back to deterministic rules

Reference: [bloomedai/brain-cli](https://github.com/bloomedai/brain-cli)

---

## Related Topics
- [background-tasks-and-taskflow.md](background-tasks-and-taskflow.md) — Task Flow for above-Lobster orchestration
- [cron-and-automation.md](cron-and-automation.md) — Scheduling Lobster workflows via cron
- [../04-security/exec-tool-and-approvals.md](../04-security/exec-tool-and-approvals.md) — Exec approvals (works alongside Lobster)
- [tools-reference.md](tools-reference.md) — All built-in tools

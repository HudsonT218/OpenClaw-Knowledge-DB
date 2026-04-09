# Hooks System

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/automation/hooks
- https://team400.ai/blog/2026-04-openclaw-hooks-practical-guide-custom-automations
- https://aicybr.com/blog/openclaw-guide

## Overview

Hooks are TypeScript scripts that run automatically when Gateway events fire. They extend OpenClaw's behavior at the infrastructure level — before the LLM is invoked, on session start/reset, during compaction, or when messages are received — without consuming agent context tokens.

OpenClaw supports two categories of hooks:
- **Internal hooks** — TypeScript handlers running inside the Gateway process
- **Webhooks** — External HTTP endpoints notified when events occur

---

## Hook Events Reference

13 event categories fire hooks:

| Event | When It Fires |
|-------|--------------|
| `command:new` | New session started |
| `command:reset` | Conversation reset (`/reset`) |
| `command:stop` | Active run aborted |
| `command` | Any command event (generic catch-all) |
| `session:compact:before` | Before conversation compaction |
| `session:compact:after` | After compaction completes |
| `session:patch` | Session state modified |
| `agent:bootstrap` | Before system prompt is finalized (best for injections) |
| `gateway:startup` | After all channels start |
| `message:received` | Inbound message arrives |
| `message:transcribed` | Voice/audio transcription complete |
| `message:preprocessed` | Message after preprocessing |
| `message:sent` | Outbound message delivered |

**Most commonly used events**:
- `agent:bootstrap` — inject project context, validate environment
- `command:new` / `command:reset` — session logging, work tracking
- `session:compact:before` — ensure memory saved before compaction

---

## Hook File Structure

Each hook lives in a directory with two required files:

```
my-hook/
├── HOOK.md       # Metadata (YAML frontmatter + documentation)
└── handler.ts    # TypeScript implementation
```

### HOOK.md Format

```markdown
---
name: my-hook
description: Short description of what this hook does
emoji: 🪝
events:
  - agent:bootstrap
  - command:new
platforms:
  - macos
  - linux
  - windows
dependencies: []
---

## Overview

Longer description for documentation purposes.

## Configuration

Any config notes here.
```

### handler.ts Format

```typescript
import type { HookContext } from '@openclaw/hooks';

export default async function handler(ctx: HookContext): Promise<void> {
  const { type, action, sessionKey, timestamp, messages, context } = ctx;

  // Filter irrelevant events early
  if (type !== 'agent:bootstrap') return;

  // Push messages to deliver to user (optional)
  messages.push({
    role: 'system',
    content: 'Context injected by hook'
  });

  // Access session info
  const { agentId, workspacePath } = context;
}
```

**Key principles**:
- Never throw unhandled exceptions — wrap in try/catch; a broken hook must never break the agent
- Keep execution time under 500ms for `agent:bootstrap` hooks — slow hooks get disabled by users
- Use `messages.push()` to deliver content to the user or inject into session context

---

## Discovery & Precedence

Hooks load from these directories in precedence order (highest first):

1. Workspace hooks: `<workspace>/hooks/` — highest priority, can introduce new names
2. Managed hooks: `~/.openclaw/hooks/`
3. Plugin hooks: from installed packages
4. Bundled hooks: shipped with OpenClaw (lowest priority)

> Only workspace-level hooks can introduce new hook names; lower-precedence sources cannot be overridden.

---

## CLI Commands

```bash
# List all hooks (enabled, disabled, bundled)
openclaw hooks list

# Enable a hook by name
openclaw hooks enable session-memory

# Disable a hook
openclaw hooks disable command-logger

# View hook details and eligibility
openclaw hooks info <name>

# Verify hook eligibility and config
openclaw hooks check
```

---

## Configuration in openclaw.json

```json5
{
  hooks: {
    internal: {
      enabled: true,
      entries: {
        "my-hook": {
          enabled: true,
          env: {
            "CUSTOM_VAR": "value",
            "LOG_PATH": "/home/user/logs/openclaw-sessions.jsonl"
          }
        },
        "session-memory": {
          enabled: true
        },
        "bootstrap-extra-files": {
          enabled: true,
          paths: ["~/.openclaw/workspace/CONTEXT.md"]
        }
      }
    }
  }
}
```

---

## Bundled Hooks

Four hooks ship with OpenClaw:

| Hook | Event | What It Does |
|------|-------|-------------|
| `session-memory` | `command:new`, `command:reset` | Saves context snapshots to workspace `memory/` directory |
| `bootstrap-extra-files` | `agent:bootstrap` | Injects additional files into agent bootstrap context |
| `command-logger` | Any command | Records all command events to a log file |
| `boot-md` | `gateway:startup` | Executes `BOOT.md` on gateway startup (requires `hooks.internal.enabled: true`) |

**Enable session-memory** to ensure context is preserved across sessions:
```bash
openclaw hooks enable session-memory
```

---

## Production Hook Patterns

### Pattern 1: Project Context Injection

Automatically inject project-specific context (stack, conventions, directory structure) into every session, eliminating the need for a preamble turn.

**Event**: `agent:bootstrap`

**Implementation**:
```typescript
import { readFileSync } from 'fs';
import { join } from 'path';

export default async function handler(ctx) {
  if (ctx.type !== 'agent:bootstrap') return;

  try {
    const contextPath = join(ctx.context.workspacePath, '.openclaw', 'project-context.md');
    const content = readFileSync(contextPath, 'utf-8');
    ctx.messages.push({ role: 'system', content });
  } catch {
    // File doesn't exist — no injection
  }
}
```

**Effect**: "The agent starts every session already knowing what it's working with. No preamble, no wasted turns."

---

### Pattern 2: Work Session Logging

Audit-compliant session logging capturing metadata (not raw transcripts) for compliance or team visibility.

**Event**: `command:new`, `command:reset`

```typescript
import { appendFileSync } from 'fs';

export default async function handler(ctx) {
  const record = {
    timestamp: ctx.timestamp,
    sessionKey: ctx.sessionKey,
    agentId: ctx.context?.agentId,
    event: ctx.type
  };
  appendFileSync(process.env.LOG_PATH, JSON.stringify(record) + '\n');
}
```

**Key**: Capture metadata only (5 fields: timestamp, repo/agent, task summary, files modified, duration). Do not log raw transcripts.

---

### Pattern 3: Pre-Session Environment Validation

Verify prerequisites (Docker running, database reachable, env vars set) before agent starts; inject warnings if issues found.

**Event**: `agent:bootstrap`

```typescript
import { execSync } from 'child_process';

export default async function handler(ctx) {
  if (ctx.type !== 'agent:bootstrap') return;

  const warnings = [];

  try {
    execSync('docker ps', { timeout: 2000, stdio: 'ignore' });
  } catch {
    warnings.push('Docker is not running — container operations will fail');
  }

  if (!process.env.DATABASE_URL) {
    warnings.push('DATABASE_URL not set — database tools unavailable');
  }

  if (warnings.length > 0) {
    ctx.messages.push({
      role: 'system',
      content: `Environment warnings:\n${warnings.map(w => `- ${w}`).join('\n')}`
    });
  }
}
```

**Critical**: Total execution must complete in under 500ms. Use timeout options on all external calls.

---

### Pattern 4: Session Summary to Slack

Post brief session summaries to team Slack channel at end of each session.

**Events**: `command:reset`, `session:compact:after`

```typescript
export default async function handler(ctx) {
  if (!['command:reset', 'session:compact:after'].includes(ctx.type)) return;

  const summary = {
    agent: ctx.context?.agentId,
    ended: new Date(ctx.timestamp).toISOString(),
    sessionKey: ctx.sessionKey
  };

  // Fire-and-forget webhook to Slack
  fetch(process.env.SLACK_WEBHOOK_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text: `Session ended: ${JSON.stringify(summary)}` })
  }).catch(() => {}); // Never throw
}
```

**Requirement**: Enable `session-memory` hook first. Make opt-in, not mandatory.

---

### Pattern 5: Code Style Enforcement Feedback

Run linter checks at session end and inject style violation summaries back to the agent.

**Event**: `command:reset`

```typescript
import { execSync } from 'child_process';

export default async function handler(ctx) {
  if (ctx.type !== 'command:reset') return;

  try {
    const result = execSync('eslint . --format json 2>/dev/null', {
      timeout: 5000,
      cwd: ctx.context?.workspacePath
    }).toString();

    const issues = JSON.parse(result);
    const count = issues.reduce((n, f) => n + f.errorCount, 0);

    if (count > 0) {
      ctx.messages.push({
        role: 'system',
        content: `Linting found ${count} style issues in this session.`
      });
    }
  } catch {
    // Linter not available or failed — skip silently
  }
}
```

**Insight**: Reviewing which style rules AI agents violate most often can inform improvements to SOUL.md/agent system prompt.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Hook not firing | Discovery path wrong | Check `openclaw hooks list` — verify hook shows up |
| Hook silently disabled | Execution took >500ms | Optimize handler; add timing logs |
| Hook breaks agent sessions | Unhandled exception thrown | Wrap all code in try/catch |
| `openclaw hooks list` shows no hooks | `hooks.internal.enabled: false` | Set `enabled: true` in config |
| Boot-md not running | Internal hooks disabled | Enable `hooks.internal.enabled: true` |
| Injected context not appearing | Wrong event used | Use `agent:bootstrap` for system prompt injection |

---

## Related Topics

- [03-optimal-setups/cron-and-automation.md](cron-and-automation.md) — Scheduled automation
- [03-optimal-setups/heartbeat-configuration.md](heartbeat-configuration.md) — Periodic monitoring
- [03-optimal-setups/task-flow.md](task-flow.md) — Multi-step workflow orchestration
- [01-getting-started/persona-files.md](../01-getting-started/persona-files.md) — SOUL.md, AGENTS.md, USER.md
- [05-memory-optimization/session-history-management.md](../05-memory-optimization/session-history-management.md) — Session compaction

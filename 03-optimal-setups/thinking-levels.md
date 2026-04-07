# Thinking Levels and Reasoning Directives

**Last Updated**: 2026-04-07 (Session 10 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/thinking (scraped directly)

## Overview

OpenClaw provides fine-grained control over model reasoning depth through "thinking levels." You can set a level per-message with inline directives, per-session with a directive-only message, or permanently in config. Related directives control fast mode, verbose output, and reasoning visibility.

---

## Thinking Levels

| Level | Aliases | Effect |
|-------|---------|--------|
| `off` | — | No extended thinking |
| `minimal` | `think` | Minimal budget |
| `low` | `think hard` | Low budget |
| `medium` | `think harder` | Medium budget |
| `high` | `ultrathink`, `highest`, `max` | Maximum budget |
| `xhigh` | `ultrathink+`, `x-high`, `x_high`, `extra-high`, `extra_high`, `extra high` | Extended max (GPT-5.2 + Codex models only) |
| `adaptive` | — | Provider-managed adaptive reasoning budget |

**Provider defaults**:
- **Anthropic Claude 4.6 models**: default to `adaptive` when no explicit thinking level is set
- **MiniMax** (`minimax/*`): defaults to `thinking: { type: "disabled" }` unless explicitly set
- **Z.AI** (`zai/*`): binary only (on/off); any non-off level maps to on (treated as `low`)
- **Moonshot** (`moonshot/*`): binary (enabled/disabled); when enabled, only accepts `tool_choice auto|none` (OpenClaw normalizes incompatible values to `auto`)

---

## Directive Syntax

Use any of these inline forms in your message:
```
/t <level>
/think:<level>
/thinking <level>
```

Examples:
```
/t medium  Write a comprehensive analysis of...
/think:high  Debug this complex algorithm
/thinking off  Just tell me the time
```

---

## Resolution Order

1. **Inline directive** on the message (applies only to that one message)
2. **Session override** (set via directive-only message — see below)
3. **Per-agent default** (`agents.list[].thinkingDefault` in config)
4. **Global default** (`agents.defaults.thinkingDefault` in config)
5. **Fallback**: `adaptive` for Anthropic Claude 4.6, `low` for other reasoning-capable models, `off` otherwise

---

## Setting a Session Default

Send a **directive-only message** (nothing else except whitespace) to set the thinking level for the entire session:

```
/think:medium
```
```
/t high
```

OpenClaw replies: `Thinking level set to high.`

To clear: send `/think:off` or wait for session idle reset.

**Invalid levels** are rejected with a hint; the session state is left unchanged.

**Check current level**:
```
/think
/think:
```

---

## Config Reference

### Per-agent thinking default
```json5
{
  agents: {
    list: [
      {
        id: "coding",
        thinkingDefault: "high",
      },
      {
        id: "personal",
        thinkingDefault: "low",
      },
    ],
  },
}
```

### Global thinking default
```json5
{
  agents: {
    defaults: {
      thinkingDefault: "medium",
    },
  },
}
```

---

## Fast Mode (`/fast`)

Fast mode maps to provider-specific "priority processing" features.

### Resolution order
1. Inline `/fast on|off` directive
2. Session override
3. Per-agent default (`agents.list[].fastModeDefault`)
4. Per-model config: `agents.defaults.models["<provider>/<model>"].params.fastMode`
5. Fallback: `off`

### Provider behavior

| Provider | Fast mode effect |
|----------|-----------------|
| `openai/*` | Sends `service_tier=priority` on supported Responses requests |
| `openai-codex/*` | Sends `service_tier=priority` on Codex Responses |
| `anthropic/*` (direct/OAuth to api.anthropic.com) | `/fast on` → `service_tier=auto`; `/fast off` → `service_tier=standard_only` |
| `minimax/*` | Rewrites `MiniMax-M2.7` to `MiniMax-M2.7-highspeed` |

**Note**: Explicit `serviceTier` / `service_tier` model params override fast-mode defaults when both are set.

### Commands
```
/fast on       # enable fast mode for this session
/fast off      # disable fast mode for this session
/fast          # or /fast status — show current effective state
```

---

## Verbose Mode (`/verbose` or `/v`)

Controls how much detail is shown about tool calls.

| Level | Behavior |
|-------|---------|
| `off` | Default — minimal output |
| `on` (minimal) | Each tool call sent back as metadata-only message: `<emoji> <tool-name>: <arg>` |
| `full` | Tool outputs also forwarded after completion (truncated to safe length) |

**Notes**:
- Inline directive affects only that message; session/global defaults apply otherwise
- Tool failure summaries visible in normal mode; raw error detail hidden unless verbose `on` or `full`
- `/verbose off` stores an explicit session override; clear it via the Sessions UI by choosing "inherit"

**Commands**:
```
/verbose on
/verbose full
/verbose off
/verbose         # or /verbose: — show current level
/v on            # alias
```

---

## Reasoning Visibility (`/reasoning`)

Controls whether extended thinking blocks are shown in replies.

| Level | Behavior |
|-------|---------|
| `off` | Default — reasoning not shown |
| `on` | Reasoning sent as a SEPARATE MESSAGE prefixed with `Reasoning:` |
| `stream` | (Telegram only) Streams reasoning into the Telegram draft bubble while generating, sends final answer without reasoning |

**Resolution order**: inline directive → session override → per-agent default (`agents.list[].reasoningDefault`) → fallback (`off`)

**Commands**:
```
/reasoning on
/reasoning off
/reasoning stream    # Telegram only
/reasoning           # or /reasoning: — show current level
/reason on           # alias
```

### Heartbeats + reasoning

By default, heartbeats only deliver the final payload. To also send the `Reasoning:` message when available:

```json5
{
  // Global:
  agents: {
    defaults: {
      heartbeat: { includeReasoning: true },
    },
  },
  // Or per-agent:
  agents: {
    list: [
      {
        id: "main",
        heartbeat: { includeReasoning: true },
      },
    ],
  },
}
```

---

## Web Chat UI

The web chat thinking selector:
- Mirrors the session's stored level on page load
- Picking another level writes the session override immediately (does NOT wait for next send)
- First option always shows **Default (resolved level)**
- Provider-aware:
  - Most providers: `off | minimal | low | medium | high | adaptive`
  - Z.AI: binary `off | on`
- `/think:<level>` directives and the picker stay in sync (both write to the same session level)

---

## Quick Reference

| Goal | Command |
|------|---------|
| Force deep thinking for one message | `/think:high` or `/t high` at start |
| Set session to medium thinking | Send `/think:medium` alone |
| Check current thinking level | `/think` |
| Enable fast/priority processing | `/fast on` |
| Show tool calls | `/verbose on` |
| Show reasoning blocks | `/reasoning on` |
| Stream reasoning (Telegram) | `/reasoning stream` |

---

## Related

- [slash-commands-reference.md](slash-commands-reference.md) — Full slash command reference
- [hidden-features.md](../10-tips-and-tricks/hidden-features.md) — Includes thinking level tips
- [heartbeat-configuration.md](heartbeat-configuration.md) — Heartbeat with reasoning

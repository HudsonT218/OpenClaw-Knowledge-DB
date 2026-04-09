# In-Chat Commands Reference

**Last Updated**: 2026-04-08
**Confidence**: Verified (core commands from FAQ/troubleshooting docs) + Community-reported (extended usage patterns)
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/concepts/models

## Overview

OpenClaw supports slash commands that you type directly in the chat interface. These are processed by the gateway, not the AI model — they affect session state, model selection, and agent behavior immediately without consuming tokens.

---

## Core Session Commands

| Command | Effect |
|---------|--------|
| `/new` | Start a fresh session (preserves workspace but clears chat history) |
| `/reset` | Alias for `/new` — clears current session |
| `/status` | Show current session stats: token counts, active model, session ID |
| `/abort` | Abort a running model inference immediately |
| `/stop` | Stop the current operation (same as /abort in most contexts) |

### Usage Notes

- `/new` and `/reset` do **not** delete the session from history — they start a new one. Previous sessions are still accessible via `openclaw sessions list`.
- `/abort` is useful when a long-running task is stuck or producing bad output. The model receives a cancellation signal and stops generating.
- `/status` is one of the most useful commands — run it to understand context window pressure before sending a complex message.

---

## Model Commands

| Command | Effect |
|---------|--------|
| `/model` | Show the currently active model |
| `/model <name>` | Switch to a different model for this session |
| `/model <alias>` | Switch using a configured model alias |

### Examples

```
/model
# → Current model: anthropic/claude-sonnet-4-6

/model gpt5
# → Switched to openai/gpt-5.4 (alias: gpt5)

/model anthropic/claude-opus-4-6
# → Switched to anthropic/claude-opus-4-6

/model fast
# → Switched to groq/llama-3.3-70b-versatile (alias: fast)
```

### Configuring Model Aliases

Define aliases in config to make `/model` switching fast:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6":       { alias: "opus" },
        "anthropic/claude-sonnet-4-6":     { alias: "sonnet" },
        "anthropic/claude-haiku-3-5":      { alias: "haiku" },
        "openai/gpt-5.4":                  { alias: "gpt5" },
        "openai/gpt-4o-mini":              { alias: "mini" },
        "groq/llama-3.3-70b-versatile":    { alias: "fast" },
        "google/gemini-2.5-pro":           { alias: "gemini" },
        "ollama/llama3.2":                 { alias: "local" },
      },
    },
  },
}
```

### Model Switching Strategy

```
Fast answers:    /model fast    → Groq (fastest)
Code review:     /model opus    → Claude Opus (best reasoning)
Quick drafts:    /model haiku   → Claude Haiku (cheapest)
Long documents:  /model gemini  → Gemini Pro (longest context)
No internet:     /model local   → Ollama (offline)
```

---

## Debug and Diagnostic Commands

| Command | Effect |
|---------|--------|
| `/debug` | Enable debug mode — shows additional model reasoning or system info |
| `/verbose` | Increase verbosity of responses (where supported) |
| `/think` | Show the model's reasoning/thinking process (extended thinking models only) |
| `/logs` | Show recent log entries in chat (gateway logs) |

> **Note**: The availability of `/debug`, `/verbose`, and `/think` depends on your OpenClaw version and which model is active. Extended thinking requires a model that supports it (Claude Opus, certain GPT-4o modes).

---

## Help Commands

| Command | Effect |
|---------|--------|
| `/help` | Show available slash commands |
| `/help <command>` | Show help for a specific command |
| `/commands` | Alias for `/help` |

---

## Skill Commands (Where Available)

| Command | Effect |
|---------|--------|
| `/skills` | List currently active skills for this session |
| `/skill enable <name>` | Enable a skill for this session |
| `/skill disable <name>` | Disable a skill for this session |

> **Community-reported**: In-chat skill enable/disable may not be available in all versions. Verify with `/help skills`. If not available, use config-level skill scoping.

---

## Gateway / Agent Commands

| Command | Effect |
|---------|--------|
| `/pair` | Display pairing code for this channel (Telegram-specific) |
| `/pair pending` | List pending pairing requests (Telegram-specific) |
| `/info` | Show agent information (version, workspace path, agent ID) |
| `/version` | Show OpenClaw version |

---

## Session Memory Commands (Advanced)

| Command | Effect |
|---------|--------|
| `/compact` | Manually trigger session compaction (summarizes history to free context) |
| `/memory` | Show what the agent currently "remembers" (workspace-stored notes) |
| `/forget` | Ask the agent to clear a specific memory (triggers it to delete workspace notes) |

> **Note**: `/compact` is particularly useful when you're in a long session and `/status` shows the context window is getting full. Compaction summarizes old history, freeing space while preserving key context.

---

## Practical Tips for Using Chat Commands

### Check context window before long requests

Before sending a complex multi-step task, check your token usage:
```
/status
# → Session: ses_abc123 | Tokens used: 8,412 / 200,000 | Model: claude-sonnet-4-6
```

If tokens are > 50% of the context window, consider `/compact` first.

### Use `/model` for cost management

Switch to a cheaper model for simple tasks:
```
/model haiku
What's the weather in New York today?

/model sonnet
Now, write me a detailed analysis of...
```

### Abort stuck operations

If a response is taking too long or going in the wrong direction:
```
/abort
# Model stops generating; you can send a new message
```

### Start fresh without losing history

```
/new
# New session starts; old session archived and accessible via CLI
```

---

## Channel-Specific Command Notes

Some channels have limitations on slash commands:

| Channel | Slash Command Support | Notes |
|---------|----------------------|-------|
| Telegram | Full | Native `/command` support; Telegram bots support slash command menus |
| Discord | Full | Works via bot messages |
| Slack | Full | Works via DM or `@mention` in channels |
| WhatsApp | Limited | No native slash command concept; gateway intercepts `/` prefixed messages |
| iMessage | Limited | Same as WhatsApp — gateway pattern match |
| Signal | Limited | Same treatment as WhatsApp |
| Webhook | N/A | Commands sent via JSON payload `command` field |
| WebChat | Full | Web UI has slash command support |

For channels with limited support, the gateway still processes slash commands sent as plain text messages starting with `/`.

---

## In-Chat vs CLI Commands

Slash commands affect only the current session. For persistent changes, use the CLI:

| What you want | In-chat | CLI equivalent |
|---------------|---------|---------------|
| New session | `/new` | `openclaw sessions new` |
| Switch model (session only) | `/model sonnet` | `openclaw config set agents.defaults.model.primary "..."` |
| Abort current run | `/abort` | `openclaw sessions abort <id>` |
| See token usage | `/status` | `openclaw sessions stats` |
| Compact context | `/compact` | `openclaw sessions compact <id>` |
| List skills | `/skills` | `openclaw skills list` |

---

## Related Topics

- [power-user-tips.md](power-user-tips.md) — Power user tips
- [hidden-features.md](hidden-features.md) — Hidden features
- [../03-optimal-setups/cli-reference.md](../03-optimal-setups/cli-reference.md) — Full CLI reference
- [../06-models/model-routing.md](../06-models/model-routing.md) — Model selection and routing
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Context management

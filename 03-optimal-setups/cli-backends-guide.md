# CLI Backends Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/cli-backends.md

---

## Overview

CLI backends let OpenClaw run **local AI CLIs** (Codex CLI, Gemini CLI, Claude CLI) as a text-only fallback when API providers are down, rate-limited, or temporarily misbehaving.

**Key characteristics:**
- OpenClaw tools are not injected directly (unless `bundleMcp: true` is set)
- JSONL streaming for CLIs that support it
- Sessions are supported (follow-up turns stay coherent)
- Images can be passed through if the CLI accepts image paths
- Designed as a **safety net** rather than a primary path

> If you want full ACP session controls, background tasks, thread/conversation binding, and persistent external coding sessions, use [ACP Agents](acp-agents.md) instead. CLI backends are not ACP.

---

## Quick Start: Codex CLI (No Config Needed)

The bundled OpenAI plugin registers a default backend for `codex-cli`. You can use it immediately:

```bash
openclaw agent --message "hi" --model codex-cli/gpt-5.4
```

If your gateway runs under launchd/systemd and PATH is minimal, add just the command path:

```json5
{
  agents: {
    defaults: {
      cliBackends: {
        "codex-cli": {
          command: "/opt/homebrew/bin/codex",
        },
      },
    },
  },
}
```

---

## Using as a Fallback

Add a CLI backend to your fallback list so it only runs when primary models fail:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["codex-cli/gpt-5.4"],
      },
      models: {
        "anthropic/claude-opus-4-6": { alias: "Opus" },
        "codex-cli/gpt-5.4": {},
      },
    },
  },
}
```

**Note:** If you use `agents.defaults.models` (allowlist), you must include CLI backend models there too.

---

## Configuration Reference

All CLI backends live under:
```
agents.defaults.cliBackends
```

Each entry is keyed by a **provider id** (e.g. `codex-cli`, `my-cli`). The provider id becomes the left side of your model ref: `<provider>/<model>`.

```json5
{
  agents: {
    defaults: {
      cliBackends: {
        "codex-cli": {
          command: "/opt/homebrew/bin/codex",
        },
        "my-cli": {
          command: "my-cli",
          args: ["--json"],
          output: "json",          // "json" | "jsonl" | "text"
          input: "arg",            // "arg" | "stdin"
          modelArg: "--model",
          modelAliases: {
            "claude-opus-4-6": "opus",
            "claude-sonnet-4-6": "sonnet",
          },
          sessionArg: "--session",
          sessionMode: "existing", // "always" | "existing" | "none"
          sessionIdFields: ["session_id", "conversation_id"],
          systemPromptArg: "--system",
          systemPromptWhen: "first",
          imageArg: "--image",
          imageMode: "repeat",
          serialize: true,
        },
      },
    },
  },
}
```

---

## How It Works

1. **Selects a backend** based on the provider prefix (`codex-cli/...`)
2. **Builds a system prompt** using the same OpenClaw prompt + workspace context
3. **Executes the CLI** with a session id (if supported) so history stays consistent
4. **Parses output** (JSON, JSONL, or plain text) and returns the final text
5. **Persists session ids** per backend, so follow-ups reuse the same CLI session

---

## Session Modes

| Mode | Behavior |
|------|---------|
| `always` | Always send a session id (new UUID if none stored) |
| `existing` | Only send a session id if one was stored before |
| `none` | Never send a session id |

**Session tips:**
- Set `sessionArg` (e.g. `--session-id`) or `sessionArgs` (placeholder `{sessionId}` for multiple flags)
- For resume subcommands with different flags, set `resumeArgs` and optionally `resumeOutput`
- `serialize: true` keeps same-lane runs ordered
- OpenClaw drops stored CLI session reuse when the backend auth state changes

---

## Input/Output Modes

| Mode | Description |
|------|-------------|
| `output: "json"` (default) | Parse JSON, extract text + session id |
| `output: "jsonl"` | Parse JSONL streams; extract final agent message + session identifiers |
| `output: "text"` | Treat stdout as the final response |
| `input: "arg"` (default) | Pass the prompt as the last CLI arg |
| `input: "stdin"` | Send the prompt via stdin |

**Special behavior:**
- If prompt is very long and `maxPromptArgChars` is set, stdin is used automatically
- Gemini CLI JSON: reads reply text from `response` field and usage from `stats`

---

## Bundled Plugin Defaults

### Codex CLI (bundled via OpenAI plugin)

```json5
{
  command: "codex",
  args: ["exec","--json","--color","never","--sandbox","workspace-write","--skip-git-repo-check"],
  resumeArgs: ["exec","resume","{sessionId}","--color","never","--sandbox","workspace-write","--skip-git-repo-check"],
  output: "jsonl",
  resumeOutput: "text",
  modelArg: "--model",
  imageArg: "--image",
  sessionMode: "existing",
}
```

### Gemini CLI (bundled via Google plugin)

```json5
{
  command: "gemini",
  args: ["--prompt", "--output-format", "json"],
  resumeArgs: ["--resume", "{sessionId}", "--prompt", "--output-format", "json"],
  modelArg: "--model",
  sessionMode: "existing",
  sessionIdFields: ["session_id", "sessionId"],
}
```

**Prerequisite:** Gemini CLI must be installed: `brew install gemini-cli` or `npm install -g @google/gemini-cli`

---

## Bundle MCP Overlays

CLI backends do **not** receive OpenClaw tool calls directly, but a backend can opt into a generated MCP config overlay with `bundleMcp: true`.

When `bundleMcp: true`:
- OpenClaw spawns a loopback HTTP MCP server that exposes gateway tools to the CLI process
- Authenticates the bridge with a per-session token (`OPENCLAW_MCP_TOKEN`)
- Scopes tool access to the current session, account, and channel context
- Merges with any existing backend `--mcp-config`

Current bundled behavior: neither `codex-cli` nor `google-gemini-cli` have bundle MCP enabled by default.

---

## Claude CLI Note

> Anthropic staff told OpenClaw that OpenClaw-style Claude CLI usage is allowed again. OpenClaw treats `claude -p` usage as sanctioned for this integration unless Anthropic publishes a new policy.

---

## Limitations

- **No direct OpenClaw tool calls** unless `bundleMcp: true`
- **Streaming is backend-specific** — some backends stream JSONL; others buffer until exit
- **Codex CLI sessions** resume via text output (less structured than the initial `--json` run)

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| CLI not found | Set `command` to a full path |
| Wrong model name | Use `modelAliases` to map `provider/model` → CLI model |
| No session continuity | Ensure `sessionArg` is set and `sessionMode` is not `none` |
| Images ignored | Set `imageArg` (and verify CLI supports file paths) |

---

## Related Documents

- [ACP Agents](../06-models/acp-agents.md)
- [Model Routing](../06-models/model-routing.md)
- [Multi-Model Setups](../06-models/multi-model-setups.md)

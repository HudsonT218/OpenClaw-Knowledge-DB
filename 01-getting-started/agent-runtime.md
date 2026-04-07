# Agent Runtime

**Last Updated**: 2026-04-07 (Session 40)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/agent.md

---

## Overview

OpenClaw runs a single embedded agent runtime. The runtime sits on top of the Pi agent core (models, tools, prompt pipeline) and adds session management, discovery, tool wiring, and channel delivery as OpenClaw-owned layers.

---

## Workspace

OpenClaw uses a single agent workspace directory (`agents.defaults.workspace`) as the agent's **only** working directory (`cwd`) for tools and context.

- Use `openclaw setup` to create `~/.openclaw/openclaw.json` if missing and initialize the workspace files.
- Full workspace layout and backup guide: [Agent Workspace](agent-workspace.md)

If `agents.defaults.sandbox` is enabled, non-main sessions can override this with per-session workspaces under `agents.defaults.sandbox.workspaceRoot`.

---

## Bootstrap Files (Injected Each Session)

Inside `agents.defaults.workspace`, OpenClaw expects these user-editable files:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Operating instructions and "memory" |
| `SOUL.md` | Persona, boundaries, and tone |
| `TOOLS.md` | User-maintained tool notes (e.g. conventions) |
| `BOOTSTRAP.md` | One-time first-run ritual (deleted after completion) |
| `IDENTITY.md` | Agent name, vibe, and emoji |
| `USER.md` | User profile and preferred address |

On the first turn of every new session, OpenClaw injects the contents of these files directly into the agent context. Blank files are skipped. Large files are trimmed and truncated with a marker so prompts stay lean.

If a file is missing, OpenClaw injects a single "missing file" marker line. `openclaw setup` will create safe default templates for any missing files.

**`BOOTSTRAP.md` behavior:** Only created for a brand-new workspace (no other bootstrap files present). After you complete the first-run ritual, delete it — it will not be recreated on later restarts.

**Disable bootstrap file creation entirely** (for pre-seeded workspaces):
```json5
{ agent: { skipBootstrap: true } }
```

---

## Built-In Tools

Core tools (read, exec, edit, write, and related system tools) are always available, subject to tool policy. `apply_patch` is optional and gated by `tools.exec.applyPatch`.

> **Note:** `TOOLS.md` does **not** control which tools exist — it is guidance for how you want them used.

---

## Skills Loading Order

OpenClaw loads skills from these locations (highest precedence first):

1. Workspace: `<workspace>/skills`
2. Project agent skills: `<workspace>/.agents/skills`
3. Personal agent skills: `~/.agents/skills`
4. Managed/local: `~/.openclaw/skills`
5. Bundled (shipped with the install)
6. Extra skill folders: `skills.load.extraDirs`

Skills can be gated by config or environment variables. See `skills` in [Gateway Configuration](../03-optimal-setups/gateway-configuration.md).

---

## Session Storage

Session transcripts are stored as JSONL:

```
~/.openclaw/agents/<agentId>/sessions/<SessionId>.jsonl
```

The session ID is stable and chosen by OpenClaw. Legacy session folders from other tools are not read.

---

## Steering While Streaming

When queue mode is `steer`, inbound messages are injected into the current run:

- Queued steering is delivered **after the current assistant turn finishes executing its tool calls**, before the next LLM call.
- Steering does **not** skip remaining tool calls from the current assistant message — it injects at the next model boundary.

When queue mode is `followup` or `collect`, inbound messages are held until the current turn ends, then a new agent turn starts with the queued payloads.

See [Command Queue](../03-optimal-setups/command-queue.md) for mode, debounce, and cap behavior.

---

## Block Streaming

Block streaming sends completed assistant blocks as soon as they finish. Off by default.

| Setting | Key | Default |
|---------|-----|---------|
| Enable block streaming | `agents.defaults.blockStreamingDefault` | `"off"` |
| Block boundary | `agents.defaults.blockStreamingBreak` | `"text_end"` (vs `message_end`) |
| Soft chunking | `agents.defaults.blockStreamingChunk` | 800–1200 chars; prefers paragraph breaks → newlines → sentences |
| Coalescing | `agents.defaults.blockStreamingCoalesce` | Idle-based merging before send (reduces single-line spam) |

> Non-Telegram channels require explicit `*.blockStreaming: true` to enable block replies.

More details: [Streaming and Chunking](../03-optimal-setups/streaming-guide.md).

---

## Model Refs

Model refs in config (e.g. `agents.defaults.model` and `agents.defaults.models`) are parsed by splitting on the **first** `/`.

- Format: `provider/model`
- If the model ID itself contains `/` (OpenRouter-style), include the provider prefix: `openrouter/moonshotai/kimi-k2`
- If you omit the provider, OpenClaw tries:
  1. An alias match
  2. A unique configured-provider match for that exact model ID
  3. Falls back to the configured default provider

If that provider no longer exposes the configured default model, OpenClaw falls back to the first configured provider/model (instead of surfacing a stale removed-provider default).

---

## Minimum Configuration

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
    }
  },
  channels: {
    whatsapp: {
      allowFrom: ["Your Name"],  // strongly recommended
    }
  }
}
```

---

## Related Docs

- [Agent Workspace](agent-workspace.md) — workspace layout, backup, and git setup
- [Workspace Templates](workspace-templates.md) — AGENTS.md, SOUL.md, and other bootstrap files
- [Command Queue](../03-optimal-setups/command-queue.md) — queue modes (steer/followup/collect)
- [Streaming and Chunking](../03-optimal-setups/streaming-guide.md) — block streaming details
- [Gateway Configuration](../03-optimal-setups/gateway-configuration.md) — full config reference
- [Sandboxing](../04-security/sandboxing.md) — per-session sandbox workspaces

# Built-in Tools Reference

**Last Updated**: 2026-04-07 (Session 8 — added BTW, loop detection, tool groups)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools (tools overview + full table)
- https://docs.openclaw.ai/tools/skills (skill vs tool distinction)

## Overview

OpenClaw provides built-in tools that the agent can call during runs. These are distinct from skills (which are markdown instructions) — tools are typed functions the agent invokes to take real-world actions.

**Three-tier distinction**:
- **Tool**: A typed function the agent calls (e.g., `exec`, `browser`) — built into the runtime
- **Skill**: A `SKILL.md` file injected into the system prompt — teaches when/how to use tools
- **Plugin**: An npm package that can register any combination of channels, providers, tools, skills, etc.

---

## Core Tools

### `exec`

Runs shell commands on the host machine.

```
Agent: "Let me check the current git status"
→ exec({ command: "git status" })
```

**Security note**: This is the highest-privilege tool. If you don't need it, add to deny list:
```json5
{ tools: { deny: ["exec"] } }
```

**Use cases**: Running tests, file operations, build commands, system administration.

---

### `browser`

Controls a real web browser (Chromium). Can navigate, click, fill forms, screenshot.

```
Agent: "Let me look that up"
→ browser({ action: "navigate", url: "https://..." })
→ browser({ action: "screenshot" })
→ browser({ action: "click", selector: "#submit-btn" })
```

**Security note**: Can access any URL, including authenticated sessions. For high-trust research only.

**Use cases**: Web scraping, form filling, testing web apps, web research.

---

### `web_search`

Performs web searches without full browser control. Returns text results.

```
Agent: "Let me search for that"
→ web_search({ query: "OpenClaw heartbeat configuration" })
```

Safer than `browser` for research tasks. Lower privilege — text-only, no JavaScript execution.

**Use cases**: Factual research, news lookup, documentation search.

---

### `apply_patch`

Applies code patches to files in the workspace.

```
Agent: "I'll fix that bug"
→ apply_patch({ path: "src/app.ts", patch: "..." })
```

**Security note**: Modifies files. Restrict to workspace directory only.

**Use cases**: Code editing, automated refactoring, configuration management.

---

### `image` (vision)

Processes image inputs — used automatically when an image is sent to the agent.

The agent can also use this tool to process images it finds or generates.

---

### `image_generate`

Generates images via a configured image generation model.

```
Agent: "I'll generate an image of that"
→ image_generate({ prompt: "a lobster wearing sunglasses", model: "fal/flux-1.1-pro" })
```

Requires `imageGenerationModel` to be configured in agent defaults.

---

### `music_generate`

Generates music/audio via a configured music generation model.

```
→ music_generate({ prompt: "lo-fi jazz for focus", duration: 60 })
```

Requires `musicGenerationModel` configuration.

---

### `video_generate`

Generates video clips via a configured video generation model.

```
→ video_generate({ prompt: "a wave crashing on a beach", duration: 5 })
```

Requires `videoGenerationModel` configuration.

---

### `tts` (text-to-speech)

Reads text aloud using the built-in TTS system.

```
→ tts({ text: "Your morning briefing is ready." })
```

Available on supported platforms (macOS, iOS, Android, some desktop channels).

---

### `message`

Sends messages to channels/users. Used for proactive outreach and notifications.

```
→ message({ channel: "telegram", text: "Your CI build failed!" })
```

**Security note**: Can send messages to any configured channel. Audit unexpected `message` calls in logs.

---

### `sessions` / `sessions_history`

Manages session history and enables cross-agent memory search (QMD).

```
→ sessions_history({ query: "database migration decisions", crossAgent: true })
```

---

### `subagent`

Spawns sub-agents for parallel or delegated work.

```
→ subagent({ agentId: "coding", task: "Review this PR and leave comments" })
```

Enables multi-agent pipelines and parallel task execution.

---

### `pdf`

Extracts and processes PDF content.

```
→ pdf({ path: "~/Documents/contract.pdf", action: "extract" })
```

Routes to `pdfModel` if configured (Gemini 2.5 Pro is recommended for large PDFs).

---

### `gateway` (owner-only)

The privileged tool that lets the agent modify its own configuration, add cron jobs, restart the gateway, etc.

**Owner-only**: Only available to authenticated owner interactions. Not available to paired devices or group chat members.

```
User: "Add a cron job for a daily briefing at 8am"
→ gateway({ action: "cron.add", schedule: "0 8 * * *", ... })
```

This is what enables OpenClaw to "build upon itself by talking to it."

---

## Configuring Tool Access

### Deny Specific Tools (Blacklist)

```json5
{
  agents: {
    defaults: {
      tools: {
        deny: ["exec", "browser"],  // block these for all agents
      },
    },
  },
}
```

### Allow Only Specific Tools (Whitelist)

```json5
{
  agents: {
    list: [
      {
        id: "safe",
        tools: {
          allow: ["web_search", "message"],  // only these — whitelist
        },
      },
    ],
  },
}
```

### Per-Agent Tool Profiles

```json5
{
  agents: {
    list: [
      {
        id: "coding",
        tools: {
          allow: ["exec", "apply_patch", "web_search", "browser"],
        },
      },
      {
        id: "research",
        tools: {
          allow: ["web_search", "browser", "pdf", "message"],
          deny: ["exec", "apply_patch"],
        },
      },
      {
        id: "safe-chat",
        tools: {
          allow: ["message"],   // can only send messages
        },
      },
    ],
  },
}
```

---

## Plugin-Registered Tools

Plugins (npm packages) can register additional tools beyond the built-ins. Examples:
- Brave Search plugin: registers `brave_search` tool
- Home Assistant plugin: registers `home_control` tool
- Custom plugins can register any tool name

Install plugins via:
```bash
openclaw plugins install <plugin-name>
```

---

## Tool Call Monitoring

```bash
# Watch all tool calls in real time
openclaw logs --follow

# Filter for specific tools
openclaw logs --follow | grep '"exec"'
openclaw logs --follow | grep '"browser"'

# Session history shows all tool calls
openclaw sessions history <session-id>
```

---

---

## BTW Side Questions

`/btw` lets you ask a quick side question about the **current session** without adding to conversation history. It is intentionally ephemeral.

```
/btw what file are we editing?
/btw what does this error mean?
/btw summarize the current task in one sentence
```

**What BTW does:**
1. Snapshots the current session context
2. Runs a separate **tool-less** one-shot model call
3. Answers only the side question
4. Does **not** write the question or answer to session history
5. Emits the answer as a `chat.side_result` event (not normal `chat` event)

**What BTW does NOT do:**
- Create a new durable session
- Continue the unfinished main task
- Run tool loops
- Persist to `chat.history` or survive a reload

**Surface behavior:**
- **TUI**: Rendered inline, visibly distinct, dismissible with `Enter` or `Esc`, not replayed on reload
- **External channels** (Telegram, WhatsApp, Discord): Delivered as a clearly labeled one-off reply, not normal session history
- **Control UI / web**: Gateway protocol is correct (`chat.side_result`), but full browser UX not yet landed

**When to use**: Quick clarification mid-run, factual side answer while a long task is in progress, or any answer you don't want in future session context.

**When NOT to use**: When you want the answer to become part of the session's future working context — ask normally instead.

---

## Tool-Loop Detection

OpenClaw can detect and stop agents stuck in repeated tool-call patterns. The guard is **disabled by default** to avoid blocking legitimate repeated calls.

### Configuration

```json5
{
  tools: {
    loopDetection: {
      enabled: false,          // false by default — opt in to enable
      historySize: 30,         // recent tool calls to analyze
      warningThreshold: 10,    // classify pattern as warning
      criticalThreshold: 20,   // block repetitive loop patterns
      globalCircuitBreakerThreshold: 30,  // global no-progress breaker
      detectors: {
        genericRepeat: true,        // same tool + same params repeated
        knownPollNoProgress: true,  // polling with no state change
        pingPong: true,             // alternating ping-pong patterns
      },
    },
  },
}
```

### Per-agent override

```json5
{
  agents: {
    list: [
      {
        id: "safe-runner",
        tools: {
          loopDetection: {
            enabled: true,
            warningThreshold: 8,
            criticalThreshold: 16,
          },
        },
      },
    ],
  },
}
```

### Field reference

| Field | Description |
|-------|-------------|
| `enabled` | Master switch — `false` means no detection |
| `historySize` | Number of recent tool calls kept for analysis |
| `warningThreshold` | Threshold before classifying pattern as warning-only |
| `criticalThreshold` | Threshold for blocking repetitive loop patterns |
| `globalCircuitBreakerThreshold` | Global no-progress breaker threshold |
| `detectors.genericRepeat` | Detects repeated same-tool + same-params |
| `detectors.knownPollNoProgress` | Detects known polling patterns with no state change |
| `detectors.pingPong` | Detects alternating ping-pong patterns |

### Tuning tips

- Start with `enabled: true`, defaults unchanged
- Keep thresholds ordered: `warningThreshold < criticalThreshold < globalCircuitBreakerThreshold`
- If false positives occur: raise thresholds, disable specific detectors, or reduce `historySize`
- Per-agent config fully overrides or extends global values

---

## Tool Groups (Shorthands)

Tool policies (global, agent, sandbox) support `group:*` shorthands:

```json5
{
  tools: {
    sandbox: {
      tools: {
        allow: ["group:runtime", "group:fs", "group:web"],
      },
    },
  },
}
```

| Group | Expands to |
|-------|-----------|
| `group:runtime` | `exec`, `process`, `code_execution` |
| `group:fs` | `read`, `write`, `edit`, `apply_patch` |
| `group:sessions` | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `sessions_yield`, `subagents`, `session_status` |
| `group:memory` | `memory_search`, `memory_get` |
| `group:web` | `web_search`, `x_search`, `web_fetch` |
| `group:ui` | `browser`, `canvas` |
| `group:automation` | `cron`, `gateway` |
| `group:messaging` | `message` |
| `group:nodes` | `nodes` |
| `group:agents` | `agents_list` |
| `group:media` | `image`, `image_generate`, `video_generate`, `tts` |
| `group:openclaw` | All built-in OpenClaw tools (excludes provider plugins) |

---

## Related Topics
- [../07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Teaching agents when to use tools
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — Restricting tool access
- [../04-security/sandbox-tool-policy-elevated.md](../04-security/sandbox-tool-policy-elevated.md) — Sandbox vs tool policy vs elevated mental model
- [../04-security/prompt-injection-defense.md](../04-security/prompt-injection-defense.md) — Tool security
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Media-type routing
- [lobster-workflows.md](lobster-workflows.md) — Lobster workflow engine

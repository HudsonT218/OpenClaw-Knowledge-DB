# Technical FAQ

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover

## Architecture

### What is the "Gateway"?

The Gateway is the core daemon process. It:
- Listens on port 18789
- Manages agents, sessions, and model connections
- Bridges channels (Telegram, Discord, etc.) to the AI
- Runs cron jobs and heartbeat tasks
- Serves the Control UI dashboard

### What is an "Agent"?

An agent is a fully scoped AI instance with:
- Its own workspace (files, AGENTS.md/SOUL.md/USER.md, notes)
- Its own session store (chat history)
- Its own auth profiles
- Its own model configuration
- Its own skill set

By default, OpenClaw runs one agent (`main`). You can configure multiple agents.

### What is a "Workspace"?

The workspace is the filesystem directory the agent uses as its home base. Default: `~/.openclaw/workspace/`. The agent can read/write files here. The workspace also holds skill directories and persona files.

### What are SOUL.md, AGENTS.md, and USER.md?

Special markdown files in the workspace that define the agent's persona and context:
- `AGENTS.md` — agent role definition and capabilities
- `SOUL.md` — personality and behavioral guidelines
- `USER.md` — information about the user

---

## Models and Auth

### How does model failover work?

1. Primary model + auth profile rotation within that provider
2. Fallback models in order (each also tries auth profile rotation)
3. If all fail: throws a `FallbackSummaryError` with details and soonest cooldown expiry

### What is "session stickiness"?

OpenClaw pins the chosen auth profile per session to keep provider caches warm. It doesn't rotate on every request. The pin is released when: session resets, compaction completes, or profile enters cooldown.

### Why does my model sometimes "look lost" between OAuth and API key?

If you have both OAuth and API key for the same provider, round-robin can switch between them. To fix, pin the profile:
```json5
{
  auth: {
    order: {
      anthropic: ["anthropic:your-oauth-profile"],
    },
  },
}
```

### What is `params.context1m`?

An Anthropic-specific feature flag that routes requests through the 1M context beta. Only works with eligible credentials. If you see HTTP 429 "extra usage required for long context," disable it:
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { context1m: false },
        },
      },
    },
  },
}
```

---

## Skills and Plugins

### What's the difference between a tool, a skill, and a plugin?

- **Tool**: A typed function the agent can call (e.g., `exec`, `browser`, `message`). Built into the runtime.
- **Skill**: A `SKILL.md` markdown file injected into the system prompt. Teaches the agent _when and how_ to use tools.
- **Plugin**: An npm package that can register any combination of channels, model providers, tools, skills, speech, etc.

### Where do skills live?

```
Precedence (highest to lowest):
1. <workspace>/skills/
2. <workspace>/.agents/skills/
3. ~/.agents/skills/
4. ~/.openclaw/skills/
5. Bundled skills (with OpenClaw install)
6. skills.load.extraDirs
```

---

## Configuration

### Is the config file JSON or JSON5?

JSON5 — which means you can use comments (`//` and `/* */`), trailing commas, and unquoted keys. The file is `~/.openclaw/openclaw.json`.

### Why won't the Gateway start after I edited the config?

OpenClaw strictly validates the config schema. Unknown keys, wrong types, or invalid values cause it to refuse to start. Run `openclaw doctor` to see the issues.

### What config changes require a restart?

Most changes hot-reload. These require a restart:
- Port changes
- Plugin registration/removal
- Daemon/service configuration

---

## Multi-Agent

### Can I run multiple agents?

Yes. Create multiple agents:
```bash
openclaw agents add work
openclaw agents add personal
```

Bind each agent to different channels/accounts. Each has its own workspace, sessions, and auth.

### Can agents share credentials?

Not automatically. Each agent reads from its own `auth-profiles.json`. To share: manually copy the file to the other agent's `agentDir`. **Never reuse `agentDir` across agents** — it causes auth/session collisions.

### Can agents cross-search memory?

Yes — via `sessions_history` with QMD (query-based memory) cross-agent search. This returns a sanitized, bounded view across agents (not raw transcripts).

---

## Sessions

### How do I start a fresh session?

```
/new      # in chat
/reset    # in chat
```

Or from CLI:
```bash
openclaw sessions new
```

### What gets stripped from session history?

When agents recall from session history, these are automatically stripped:
- Thinking tags
- `<relevant-memories>` scaffolding
- Plain-text tool-call XML payloads
- Malformed model control tokens
- Truncated tool-call blocks

---

## Related Topics
- [general-faq.md](general-faq.md) — General questions
- [troubleshooting-faq.md](troubleshooting-faq.md) — Troubleshooting
- [../02-error-fixes/common-errors.md](../02-error-fixes/common-errors.md) — Error reference

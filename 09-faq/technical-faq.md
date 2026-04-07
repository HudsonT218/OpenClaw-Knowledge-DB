# Technical FAQ

**Last Updated**: 2026-04-07 (Session 41 — major expansion: file paths reference, auth profiles, gateway ports, chat abort commands, model aliases, skills on Linux, cron debugging)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq.md (scraped 2026-04-07)
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover

---

## Architecture

### What is the "Gateway"?

The Gateway is the core daemon process. It:
- Listens on port 18789 (WebSocket + HTTP multiplexed on one port)
- Manages agents, sessions, and model connections
- Bridges channels (Telegram, Discord, etc.) to the AI
- Runs cron jobs and heartbeat tasks
- Serves the Control UI dashboard

Port precedence: `--port > OPENCLAW_GATEWAY_PORT > gateway.port > default 18789`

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

## Where Things Live on Disk

### Is all data stored locally?

OpenClaw's state is local, but **external services still see what you send them**:
- **Local by default:** sessions, memory files, config, and workspace live on the Gateway host (`~/.openclaw` + workspace directory)
- **Remote by necessity:** messages to model providers and chat platforms go to their servers
- **You control the footprint:** using local models keeps prompts on your machine, but channel traffic still goes through the channel's servers

### Complete file layout

Everything lives under `$OPENCLAW_STATE_DIR` (default: `~/.openclaw`):

| Path | Purpose |
|------|---------|
| `$OPENCLAW_STATE_DIR/openclaw.json` | Main config (JSON5) |
| `$OPENCLAW_STATE_DIR/credentials/oauth.json` | Legacy OAuth import (copied into auth profiles on first use) |
| `$OPENCLAW_STATE_DIR/agents/<agentId>/agent/auth-profiles.json` | Auth profiles (OAuth, API keys, optional `keyRef`/`tokenRef`) |
| `$OPENCLAW_STATE_DIR/secrets.json` | Optional file-backed secret payload for `file` SecretRef providers |
| `$OPENCLAW_STATE_DIR/agents/<agentId>/agent/auth.json` | Legacy compatibility file (static `api_key` entries scrubbed) |
| `$OPENCLAW_STATE_DIR/credentials/` | Provider state (e.g. `whatsapp/<accountId>/creds.json`) |
| `$OPENCLAW_STATE_DIR/agents/` | Per-agent state (agentDir + sessions) |
| `$OPENCLAW_STATE_DIR/agents/<agentId>/sessions/` | Conversation history & state (per agent) |
| `$OPENCLAW_STATE_DIR/agents/<agentId>/sessions/sessions.json` | Session metadata (per agent) |

Legacy single-agent path: `~/.openclaw/agent/*` (migrated by `openclaw doctor`).

Your **workspace** (AGENTS.md, memory files, skills, etc.) is separate and configured via `agents.defaults.workspace` (default: `~/.openclaw/workspace`).

### Where do AGENTS.md, SOUL.md, USER.md, MEMORY.md live?

These files live in the **agent workspace**, not `~/.openclaw`:

- **Workspace** (per agent): `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md` (or legacy fallback `memory.md`), `memory/YYYY-MM-DD.md`, optional `HEARTBEAT.md`
- **State dir (`~/.openclaw`)**: config, channel/provider state, auth profiles, sessions, logs, shared skills (`~/.openclaw/skills`)

To change workspace location:
```json5
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
}
```

> If the bot "forgets" after a restart, confirm the Gateway is using the same workspace on every launch (remote mode uses the **gateway host's** workspace, not your local laptop).

### Recommended backup strategy

Put your **agent workspace** in a **private** git repo. This captures memory + AGENTS/SOUL/USER files.

**Do NOT** commit anything under `~/.openclaw` (credentials, sessions, tokens). For a full restore, back up both the workspace and state directory separately.

---

## Models and Auth

### What is the "default model"?

Set via `agents.defaults.model.primary`. Models are referenced as `provider/model` (e.g. `openai/gpt-5.4`).

If you omit the provider, OpenClaw: (1) tries an alias, (2) tries a unique configured-provider match, (3) deprecated fallback to default provider. Always use explicit `provider/model` format.

### Built-in model aliases

These `/model` aliases work as standalone chat commands or via `openclaw models set`:

| Alias | Maps to |
|-------|---------|
| `/model sonnet` | Latest Anthropic Sonnet |
| `/model opus` | Latest Anthropic Opus |
| `/model gpt` | GPT (latest via OpenAI/Codex) |
| `/model gpt-mini` | GPT mini (cost-optimized) |
| `/model gemini` | Latest Gemini Pro |
| `/model gemini-flash` | Gemini Flash |
| `/model gemini-flash-lite` | Gemini Flash Lite |

Use `/model list` or `/model status` to see available models and add custom aliases via `agents.defaults.models`.

### How do I switch models safely (without wiping config)?

```bash
/model sonnet                           # per-session switch (chat command)
openclaw models set anthropic/claude-sonnet-4-6  # persistent CLI update
openclaw configure --section model     # interactive
```

Edit `agents.defaults.model` in `~/.openclaw/openclaw.json` for permanent changes.

**Avoid** `config.apply` with a partial object — it replaces the whole config. Use `config.patch` for RPC edits.

### How does model failover work?

1. Primary model + auth profile rotation within that provider
2. Fallback models in order (each also tries auth profile rotation)
3. If all fail: throws `FallbackSummaryError` with details and soonest cooldown expiry

### What is "session stickiness"?

OpenClaw pins the chosen auth profile per session to keep provider caches warm. It doesn't rotate on every request. The pin is released when: session resets, compaction completes, or profile enters cooldown.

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

### Why does `openai-codex/gpt-5.4` differ from `openai/gpt-5.4`?

OpenClaw treats the two routes separately:
- `openai-codex/gpt-5.4` = ChatGPT/Codex OAuth
- `openai/gpt-5.4` = direct OpenAI Platform API

ChatGPT sign-in is wired to `openai-codex/*`, not `openai/*`. For the direct API, set `OPENAI_API_KEY`. For ChatGPT/Codex sign-in, use `openai-codex/*`.

### Can I use self-hosted models (Ollama, vLLM, llama.cpp)?

Yes. Ollama is the easiest path:

```bash
# 1. Install Ollama (https://ollama.com/download)
# 2. Pull a model
ollama pull glm-4.7-flash
# 3. Optionally sign in for cloud models
ollama signin
# 4. Run onboarding
openclaw onboard   # choose Ollama → Local or Cloud + Local
```

> **Security warning:** smaller/quantized models are more vulnerable to prompt injection. Use large models for any agent that can use tools. Enable sandboxing and strict tool allowlists with small models.

---

## Auth Profiles

### What is an auth profile?

An auth profile is a named credential record (OAuth or API key) tied to a provider. Profiles live in:

```
~/.openclaw/agents/<agentId>/agent/auth-profiles.json
```

### Typical profile IDs

| Format | Example | When |
|--------|---------|------|
| `provider:default` | `anthropic:default` | No email identity, or generic setup |
| `provider:<email>` | `anthropic:user@example.com` | OAuth identities |
| Custom IDs | `anthropic:work` | User-chosen names |

### Can I control which profile is tried first?

Yes. Use `auth.order.<provider>` in config, or set a per-agent override:

```bash
# View current order
openclaw models auth order get --provider anthropic

# Lock to a single profile (only try this one)
openclaw models auth order set --provider anthropic anthropic:default

# Set explicit fallback order
openclaw models auth order set --provider anthropic anthropic:work anthropic:default

# Clear override (back to config auth.order / round-robin)
openclaw models auth order clear --provider anthropic

# Target a specific agent
openclaw models auth order set --provider anthropic --agent main anthropic:default
```

To verify what will actually be tried: `openclaw models status --probe`

### Profile cooldowns and disabled states

OpenClaw temporarily skips a profile when:
- **Cooldown**: rate limits/timeouts/auth failures — short cooldown
- **Disabled**: billing/insufficient credits — longer cooldown

To inspect: `openclaw models status --json` → check `auth.unusableProfiles`

Rate-limit cooldowns can be **model-scoped**: a profile cooling down for one model can still be usable for a sibling model on the same provider.

### OAuth vs API key — what's the difference?

- **OAuth**: often leverages subscription access (Claude subscription, Codex, Gemini CLI)
- **API keys**: pay-per-token billing

The wizard explicitly supports: Anthropic Claude CLI, OpenAI Codex OAuth, and API keys.

### Can I use Claude subscription auth (Claude Pro or Max)?

Yes. Anthropic staff confirmed OpenClaw-style Claude CLI usage is allowed. OpenClaw treats Claude CLI reuse and `claude -p` usage as sanctioned for this integration. For production or multi-user workloads, an Anthropic API key is the more predictable choice.

---

## Gateway: Ports, "Already Running", and Remote Mode

### What port does the Gateway use?

Port 18789 by default. One port for WebSocket + HTTP (Control UI, hooks, etc.).

Port precedence: `--port > OPENCLAW_GATEWAY_PORT > gateway.port > default 18789`

### Why does `openclaw gateway status` show "Runtime: running" but "RPC probe: failed"?

"Running" is the **supervisor's** view (launchd/systemd). The RPC probe actually connects to the gateway WebSocket.

Check these lines in `openclaw gateway status`:
- `Probe target:` — the URL actually probed
- `Listening:` — what's bound on the port
- `Last gateway error:` — root cause when process is alive but port isn't listening

### Why does gateway status show different "Config (cli)" vs "Config (service)"?

You're editing one config file while the service runs another — usually a `--profile` / `OPENCLAW_STATE_DIR` mismatch.

Fix:
```bash
openclaw gateway install --force   # from the same --profile/env you want the service to use
```

### What does "another gateway instance is already listening" mean?

OpenClaw enforces a runtime lock by binding the WebSocket listener on startup. If bind fails with `EADDRINUSE`, it throws `GatewayLockError`.

Fix: stop the other instance, free the port, or run with a different port:
```bash
openclaw gateway --port 18790
```

### How do I run in remote mode (client connects to a Gateway elsewhere)?

```json5
{
  gateway: {
    mode: "remote",
    remote: {
      url: "ws://gateway.tailnet:18789",
      token: "your-token",
      password: "your-password",
    },
  },
}
```

Notes:
- `openclaw gateway` only starts when `gateway.mode` is `local`
- The macOS app watches config and switches modes live when values change
- `gateway.remote.token`/`.password` are client-side credentials; they don't enable local gateway auth by themselves

### The Control UI says "unauthorized" (or keeps reconnecting)

Fastest fix: `openclaw dashboard` (prints + copies the dashboard URL, tries to open; shows SSH hint if headless)

Other paths:
- **No token yet**: `openclaw doctor --generate-gateway-token`
- **Remote**: tunnel first → `ssh -N -L 18789:127.0.0.1:18789 user@host` then open `http://127.0.0.1:18789/`
- **Shared-secret mode**: set `gateway.auth.token` / `OPENCLAW_GATEWAY_TOKEN` and paste it in Control UI settings
- **Tailscale Serve**: ensure `gateway.auth.allowTailscale` is enabled and you open the Serve URL (not raw loopback)
- **Mismatch persists**: rotate the paired device token: `openclaw devices rotate --device <id> --role operator`

### Can I run multiple Gateways on the same host?

Usually one Gateway handles multiple channels. Multiple Gateways are only for redundancy or hard isolation.

To isolate:
```bash
# Use --profile per instance (auto-creates ~/.openclaw-<name>)
openclaw --profile work gateway start --port 18790

# Install per-profile service
openclaw --profile work gateway install
```

Per-instance isolation requires unique: `OPENCLAW_CONFIG_PATH`, `OPENCLAW_STATE_DIR`, `agents.defaults.workspace`, and `gateway.port`.

---

## Chat Commands / Stopping / Aborting

### How do I stop/cancel a running task?

Send any of these as a **standalone message** (no slash prefix needed):

```
stop
stop action
stop current action
stop run
stop current run
stop agent
stop the agent
stop openclaw
openclaw stop
stop don't do anything
stop do not do anything
stop doing anything
please stop
stop please
abort
esc
wait
exit
interrupt
```

These are abort triggers, not slash commands.

For background processes (from the exec tool), ask the agent to run:
```
process action:kill sessionId:XXX
```

### How do I control queue behavior (bot "ignores" rapid messages)?

Use `/queue` to change modes:

| Mode | Behavior |
|------|---------|
| `steer` | New messages redirect the current task |
| `followup` | Run messages one at a time |
| `collect` | Batch messages and reply once (default) |
| `steer-backlog` | Steer now, then process backlog |
| `interrupt` | Abort current run and start fresh |

You can add options: `/queue followup debounce:2s cap:25 drop:summarize`

### How do I stop system messages / verbose output from showing in chat?

```
/verbose off
/reasoning off
```

If still noisy, set verbose to **inherit** in Control UI session settings. Also check `verboseDefault` in bot profile config.

### How do I send from one channel to another? (cross-context messaging denied)

By default, OpenClaw blocks cross-provider messaging. Enable it:

```json5
{
  tools: {
    message: {
      crossContext: {
        allowAcrossProviders: true,
        marker: { enabled: true, prefix: "[from {channel}] " },
      },
    },
  },
}
```

Restart the gateway after editing config.

---

## Sessions and Multiple Chats

### How do I start a fresh session?

```
/new      # in chat
/reset    # in chat
```

From CLI:
```bash
openclaw sessions new
```

### Do sessions reset automatically?

Sessions can expire after `session.idleMinutes`, but this is **disabled by default** (value 0). Set it to enable idle expiry:

```json5
{
  session: {
    idleMinutes: 240,
  },
}
```

When enabled, the next message after the idle period starts a fresh session ID for that chat key. Transcripts are not deleted — it just starts a new session.

### I'm getting "context too large" errors

Options:
- Use `/compact` before long tasks (keeps conversation but summarizes older turns)
- Use `/new` when switching topics
- Ask the bot to summarize state and write it to a file
- Use sub-agents for long/parallel work so the main chat stays smaller
- Pick a model with a larger context window

### How do I completely reset OpenClaw but keep it installed?

```bash
openclaw reset                                                      # interactive
openclaw reset --scope full --yes --non-interactive                # non-interactive full reset
openclaw onboard --install-daemon                                   # re-setup
```

Scopes: `config` / `config+creds+sessions` (default) / `full` (also removes workspace)

### What gets stripped from session history?

When agents recall from session history, these are automatically stripped:
- Thinking tags
- `<relevant-memories>` scaffolding
- Plain-text tool-call XML payloads
- Malformed model control tokens
- Truncated tool-call blocks

---

## Skills and Plugins

### What's the difference between a tool, a skill, and a plugin?

- **Tool**: A typed function the agent can call (e.g., `exec`, `browser`, `message`). Built into the runtime.
- **Skill**: A `SKILL.md` markdown file injected into the system prompt. Teaches the agent when and how to use tools.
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

To customize without dirtying the repo, put overrides in `~/.openclaw/skills/<name>/SKILL.md` or add `skills.load.extraDirs` in config.

### How do I install skills on Linux?

The macOS Skills UI is not available on Linux. Use CLI:

```bash
openclaw skills search "calendar"
openclaw skills search --limit 20
openclaw skills install <skill-slug>
openclaw skills install <skill-slug> --version <version>
openclaw skills update --all
openclaw skills list --eligible
openclaw skills check
```

Browse skills at https://clawhub.ai

### Can I run macOS-only skills from Linux?

Not directly. Three supported patterns:

**Option A — Run the Gateway on a Mac.** Connect from Linux in remote mode or Tailscale. Skills load normally because the Gateway host is macOS.

**Option B — Use a macOS node.** Run the Gateway on Linux, pair a macOS node (menubar app), set Node Run Commands to "Always Ask" or "Always Allow" on the Mac. OpenClaw can treat macOS-only skills as eligible via the `nodes` tool.

**Option C — Proxy macOS binaries over SSH (advanced).** Create SSH wrapper scripts for macOS binaries, put them on PATH on the Linux host, then override the skill metadata to allow Linux:

```markdown
---
name: apple-notes
description: Manage Apple Notes via the memo CLI on macOS.
metadata: { "openclaw": { "os": ["darwin", "linux"], "requires": { "bins": ["memo"] } } }
---
```

### Can OpenClaw run tasks on a schedule?

Yes. Use the Gateway scheduler:

- **Cron jobs**: scheduled or recurring tasks (persist across restarts)
- **Heartbeat**: periodic checks in the main session
- **Isolated jobs**: autonomous agents that post summaries or deliver to chats

See [Cron jobs](../03-optimal-setups/cron-scheduled-tasks.md) and [Automation](../03-optimal-setups/cron-and-automation.md).

### Cron or reminders do not fire — what should I check?

Cron runs inside the Gateway process. If the Gateway isn't running continuously, scheduled jobs won't run.

Checklist:
- Confirm cron is enabled (`cron.enabled`) and `OPENCLAW_SKIP_CRON` is not set
- Check the Gateway is running 24/7 (no sleep/restarts)
- Verify timezone settings (`--tz` vs host timezone)

Debug:
```bash
openclaw cron run <jobId>
openclaw cron runs --id <jobId> --limit 50
```

### Cron fired but nothing was sent to the channel — why?

Check delivery mode:
- `--no-deliver` / `delivery.mode: "none"` means no external message is expected
- Missing or invalid announce target (`channel` / `to`) = delivery skipped
- Channel auth failures = runner tried but credentials blocked it
- Silent isolated result (`NO_REPLY` / `no_reply`) = intentionally non-deliverable

Debug:
```bash
openclaw cron runs --id <jobId> --limit 50
openclaw tasks show <runId-or-sessionKey>
```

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

### Is a "CEO + many agents" team setup recommended?

It's a fun experiment but often less efficient than using one bot with separate sessions. One bot can spawn sub-agents when needed and is the typical recommended pattern. See [Sub-agents](../03-optimal-setups/streaming-guide.md) and [Multi-agent routing](../06-models/multi-agent-patterns.md).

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

### What does `openclaw doctor` actually do?

- Validates and repairs config schema issues
- Applies config migrations for older config versions
- Repairs gateway service registration (launchd/systemd/scheduled task)
- Runs health checks and reports issues
- Can generate a gateway token with `--generate-gateway-token`

---

## Related Topics

- [general-faq.md](general-faq.md) — General questions
- [troubleshooting-faq.md](troubleshooting-faq.md) — Troubleshooting
- [../02-error-fixes/common-errors.md](../02-error-fixes/common-errors.md) — Error reference
- [../03-optimal-setups/gateway-configuration.md](../03-optimal-setups/gateway-configuration.md) — Config reference
- [../06-models/model-failover.md](../06-models/model-failover.md) — Model failover deep dive

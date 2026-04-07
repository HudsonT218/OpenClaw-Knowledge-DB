# Gateway Configuration Overview

**Last Updated**: 2026-04-07 (Session 17 — configuration overview, hot reload, env vars, RPC)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration.md (2026-04-07)

---

## Overview

OpenClaw reads an optional **JSON5** config from `~/.openclaw/openclaw.json`. If the file is missing, OpenClaw uses safe defaults.

Common reasons to add a config:
- Connect channels and control who can message the bot
- Set models, tools, sandboxing, or automation (cron, hooks)
- Tune sessions, media, networking, or UI

For the full field-by-field reference, see the [Configuration Reference](/gateway/configuration-reference). For copy-paste examples, see [Configuration Examples](gateway-configuration-examples.md).

---

## Minimal Config

```json5
// ~/.openclaw/openclaw.json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

---

## Editing Config

| Method | Command / Notes |
|--------|-----------------|
| **Interactive wizard** | `openclaw onboard` (full flow) or `openclaw configure` (config wizard) |
| **CLI one-liners** | `openclaw config get agents.defaults.workspace` |
| | `openclaw config set agents.defaults.heartbeat.every "2h"` |
| | `openclaw config unset plugins.entries.brave.config.webSearch.apiKey` |
| **Control UI** | http://127.0.0.1:18789 → **Config** tab (schema-driven form + Raw JSON editor) |
| **Direct edit** | Edit `~/.openclaw/openclaw.json` — gateway watches and hot-reloads |

---

## Strict Validation

OpenClaw only accepts configurations that fully match the schema. Unknown keys, malformed types, or invalid values cause the gateway to **refuse to start**.

The only root-level exception is `$schema` (string), so editors can attach JSON Schema metadata.

When validation fails:
- The gateway does not boot
- Only diagnostic commands work: `openclaw doctor`, `openclaw logs`, `openclaw health`, `openclaw status`
- Run `openclaw doctor` to see exact issues
- Run `openclaw doctor --fix` (or `--yes`) to apply repairs

Schema tooling:
```bash
openclaw config schema    # prints the JSON Schema used by Control UI
```

---

## Common Setup Tasks

### Channel Setup

Each channel has its own `channels.<provider>` config section. All channels share the same DM policy pattern:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "123:abc",
      dmPolicy: "pairing",   // pairing | allowlist | open | disabled
      allowFrom: ["tg:123"], // only for allowlist/open
    },
  },
}
```

### Model Config

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.4"],
      },
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.4": { alias: "GPT" },
      },
    },
  },
}
```

`agents.defaults.models` defines the model catalog and acts as the allowlist for `/model`.

### Access Control (dmPolicy)

| Policy | Behavior |
|--------|----------|
| `"pairing"` (default) | Unknown senders get a one-time pairing code to approve |
| `"allowlist"` | Only senders in `allowFrom` (or the paired allow store) |
| `"open"` | Allow all inbound DMs (requires `allowFrom: ["*"]`) |
| `"disabled"` | Ignore all DMs |

For groups: use `groupPolicy` + `groupAllowFrom`.

### Group Mention Gating

```json5
{
  agents: {
    list: [
      {
        id: "main",
        groupChat: {
          mentionPatterns: ["@openclaw", "openclaw"],
        },
      },
    ],
  },
  channels: {
    whatsapp: {
      groups: { "*": { requireMention: true } },
    },
  },
}
```

### Session Config

```json5
{
  session: {
    dmScope: "per-channel-peer",  // recommended for multi-user setups
    threadBindings: {
      enabled: true,
      idleHours: 24,
      maxAgeHours: 0,
    },
    reset: {
      mode: "daily",
      atHour: 4,
      idleMinutes: 120,
    },
  },
}
```

`dmScope` options: `main` (shared) | `per-peer` | `per-channel-peer` | `per-account-channel-peer`

### Sandboxing

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",  // off | non-main | all
        scope: "agent",    // session | agent | shared
      },
    },
  },
}
```

Build the sandbox image first: `scripts/sandbox-setup.sh`

### Skills Per Agent

```json5
{
  agents: {
    defaults: {
      skills: ["github", "weather"],
    },
    list: [
      { id: "writer" },                  // inherits github, weather
      { id: "docs", skills: ["docs-search"] }, // replaces defaults
      { id: "locked-down", skills: [] }, // no skills
    ],
  },
}
```

### Channel Health Monitoring

```json5
{
  gateway: {
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10,
  },
  channels: {
    telegram: {
      healthMonitor: { enabled: false },
      accounts: {
        alerts: {
          healthMonitor: { enabled: true },
        },
      },
    },
  },
}
```

Set `gateway.channelHealthCheckMinutes: 0` to disable health-monitor restarts globally.

### Multi-Agent Routing

```json5
{
  agents: {
    list: [
      { id: "home", default: true, workspace: "~/.openclaw/workspace-home" },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
  },
  bindings: [
    { agentId: "home", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "whatsapp", accountId: "biz" } },
  ],
}
```

### Heartbeat

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last",
        directPolicy: "allow",  // allow (default) | block
      },
    },
  },
}
```

`target` options: `last` | `none` | `<channel-id>` (e.g. `discord`, `telegram`, `whatsapp`)

### Cron Config

```json5
{
  cron: {
    enabled: true,
    maxConcurrentRuns: 2,
    sessionRetention: "24h",
    runLog: {
      maxBytes: "2mb",
      keepLines: 2000,
    },
  },
}
```

### iOS Relay-Backed Push

```json5
{
  gateway: {
    push: {
      apns: {
        relay: {
          baseUrl: "https://relay.example.com",
          timeoutMs: 10000,
        },
      },
    },
  },
}
```

### Split Config Files ($include)

For large configs, split into multiple files:

```json5
// ~/.openclaw/openclaw.json
{
  gateway: { port: 18789 },
  agents: { $include: "./agents.json5" },
  broadcast: {
    $include: ["./clients/a.json5", "./clients/b.json5"],
  },
}
```

- **Single file**: replaces the containing object
- **Array of files**: deep-merged in order (later wins)
- **Nested includes**: supported up to 10 levels deep
- **Relative paths**: resolved relative to the including file

---

## Config Hot Reload

The gateway watches `~/.openclaw/openclaw.json` and applies changes automatically.

### Reload Modes

| Mode | Behavior |
|------|----------|
| `hybrid` (default) | Hot-applies safe changes instantly; auto-restarts for critical changes |
| `hot` | Hot-applies safe changes only; logs warning when restart needed |
| `restart` | Restarts gateway on any config change |
| `off` | Disables file watching; changes take effect on next manual restart |

```json5
{
  gateway: {
    reload: { mode: "hybrid", debounceMs: 300 },
  },
}
```

### What Hot-Applies vs. What Needs Restart

| Category | Fields | Restart needed? |
|----------|--------|-----------------|
| Channels | `channels.*`, `web` | No |
| Agent & models | `agent`, `agents`, `models`, `routing` | No |
| Automation | `hooks`, `cron`, `agent.heartbeat` | No |
| Sessions & messages | `session`, `messages` | No |
| Tools & media | `tools`, `browser`, `skills`, `audio`, `talk` | No |
| UI & misc | `ui`, `logging`, `identity`, `bindings` | No |
| Gateway server | `gateway.*` (port, bind, auth, tailscale, TLS) | **Yes** |
| Infrastructure | `discovery`, `canvasHost`, `plugins` | **Yes** |

Note: `gateway.reload` and `gateway.remote` changes do **not** trigger a restart.

---

## Environment Variables

OpenClaw reads env vars from:
1. Parent process env
2. `.env` from current working directory
3. `~/.openclaw/.env` (global fallback)

Neither file overrides existing env vars.

Inline env in config:
```json5
{
  env: {
    OPENROUTER_API_KEY: "sk-or-...",
    vars: { GROQ_API_KEY: "gsk-..." },
  },
}
```

### Shell Env Import (Optional)

```json5
{
  env: {
    shellEnv: { enabled: true, timeoutMs: 15000 },
  },
}
```

Env var equivalent: `OPENCLAW_LOAD_SHELL_ENV=1`

### Env Var Substitution in Config

```json5
{
  gateway: { auth: { token: "${OPENCLAW_GATEWAY_TOKEN}" } },
  models: { providers: { custom: { apiKey: "${CUSTOM_API_KEY}" } } },
}
```

Rules:
- Only uppercase names: `[A-Z_][A-Z0-9_]*`
- Missing/empty vars throw an error at load time
- Escape with `$${VAR}` for literal output

### Secret Refs

For fields that support SecretRef objects:

```json5
{
  models: {
    providers: {
      openai: { apiKey: { source: "env", provider: "default", id: "OPENAI_API_KEY" } },
    },
  },
  skills: {
    entries: {
      "image-lab": {
        apiKey: { source: "file", provider: "filemain", id: "/skills/entries/image-lab/apiKey" },
      },
    },
  },
  channels: {
    googlechat: {
      serviceAccountRef: { source: "exec", provider: "vault", id: "channels/googlechat/serviceAccount" },
    },
  },
}
```

---

## Config RPC (Programmatic Updates)

Control-plane write RPCs are rate-limited to **3 requests per 60 seconds** per `deviceId+clientIp`.

| RPC | Description |
|-----|-------------|
| `config.schema.lookup` | Inspect one path-scoped config subtree with schema |
| `config.get` | Fetch current snapshot + hash |
| `config.patch` | Preferred partial update (merge patch: objects merge, null deletes, arrays replace) |
| `config.apply` | Full-config replacement only |
| `update.run` | Self-update + restart |

```bash
# Capture config hash first
openclaw gateway call config.get --params '{}'

# Partial update
openclaw gateway call config.patch --params '{
  "raw": "{ channels: { telegram: { groups: { \"*\": { requireMention: false } } } } }",
  "baseHash": "<hash>"
}'

# Full replace
openclaw gateway call config.apply --params '{
  "raw": "{ agents: { defaults: { workspace: \"~/.openclaw/workspace\" } } }",
  "baseHash": "<hash>",
  "sessionKey": "agent:main:whatsapp:direct:+15555550123"
}'
```

---

## Related Topics

- [Configuration Examples](gateway-configuration-examples.md) — copy-paste configs for common setups
- [Environment Variables](environment-variables.md) — full env precedence and sources
- [Session Management](../01-getting-started/session-management.md) — dmScope, session lifecycle
- [Gateway Health Checks](gateway-health-checks.md) — verifying gateway is healthy
- [Gateway Doctor](gateway-doctor.md) — repair and migration tool
- [Secrets Management](../04-security/secrets-management.md) — SecretRef credential management

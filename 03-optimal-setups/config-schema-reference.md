# Configuration Schema Reference

**Last Updated**: 2026-04-09 (Cycle 18 — added auth: top-level block; heartbeat showOk/showAlerts/useIndicator/quiet fields)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration-reference
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/gateway/heartbeat
- `openclaw config schema` command (canonical source)

## Overview

OpenClaw's configuration lives at `~/.openclaw/openclaw.json` and uses **JSON5 format** (comments allowed, trailing commas OK). All fields are optional with safe defaults — the minimal valid config is `{}`.

**To get the authoritative, version-specific schema**:
```bash
openclaw config schema          # prints full JSON Schema
openclaw config schema | jq .   # pretty-print with jq
```

**To validate your config**:
```bash
openclaw config validate
openclaw config get <path>       # e.g., openclaw config get agents.defaults.model
```

Config path overrides via env vars:
- `OPENCLAW_CONFIG_PATH` — use a different config file
- `OPENCLAW_STATE_DIR` — override state directory

---

## Root-Level Structure

```json5
{
  // Agent configuration
  agents: { defaults: {}, list: [] },

  // Channel integrations
  channels: { defaults: {}, whatsapp: {}, telegram: {}, discord: {}, slack: {}, ... },

  // Model and provider configuration
  models: { mode: "merge", providers: {} },

  // Provider auth profiles and rotation order (see auth: block below)
  auth: { profiles: [], order: {} },

  // Gateway settings
  gateway: { port: 18789, auth: {}, controlUi: {}, ... },

  // Session behavior
  session: { scope: "per-sender", dmScope: "main", reset: {}, ... },

  // Message handling
  messages: { queue: {}, tts: {}, ... },

  // Tool policy
  tools: { profile: "messaging", allow: [], deny: [], ... },

  // Automation
  cron: {},

  // Plugins
  plugins: { allow: [], entries: {} },

  // Routing
  bindings: [],

  // Environment variables
  env: {},

  // Commands
  commands: {},

  // Talk/voice mode
  talk: {},

  // Logging
  logging: {},

  // Discovery
  discovery: {},
}
```

---

## `agents.defaults` — Global Agent Defaults

### Workspace

```json5
agents: {
  defaults: {
    workspace: "~/.openclaw/workspace",  // default workspace path
    repoRoot: null,                       // auto-detected if unset
    userTimezone: "America/Chicago",      // fallback: host timezone
    timeFormat: "auto",                   // "auto" | "12" | "24"
  }
}
```

### Model Configuration

```json5
agents: {
  defaults: {
    model: {
      primary: "anthropic/claude-opus-4-5",  // or alias
      fallbacks: ["openai/gpt-5.4", "google/gemini-3-flash"]
    },
    // Specialized models for different modalities
    imageModel: { primary: "...", fallbacks: [] },
    imageGenerationModel: { primary: "...", fallbacks: [] },
    videoGenerationModel: { primary: "...", fallbacks: [] },
    musicGenerationModel: { primary: "...", fallbacks: [] },
    pdfModel: { primary: "...", fallbacks: [] },

    // Per-model parameters
    models: {
      "anthropic/claude-opus-4-5": {
        alias: "main",
        params: {
          thinking: "adaptive",   // "adaptive" | "always" | "never"
          cacheRetention: "short" // "none" | "short" | "long"
        }
      }
    },

    // Global defaults
    contextTokens: 200000,         // default: 200000
    timeoutSeconds: 600,           // default: 600
    maxConcurrent: 3,              // default: 3 (or 4 — verify with schema)
    mediaMaxMb: 5,
    pdfMaxBytesMb: 10,
    pdfMaxPages: 20,
    thinkingDefault: "adaptive",   // "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "adaptive"
    verboseDefault: "off",         // "off" | "on" | "full"
    elevatedDefault: "off",        // "off" | "on" | "ask" | "full"
    imageMaxDimensionPx: 1200,
  }
}
```

### Context Bootstrap

```json5
agents: {
  defaults: {
    skipBootstrap: false,                    // skip SOUL.md/AGENTS.md loading
    contextInjection: "always",              // "always" | "continuation-skip"
    bootstrapMaxChars: 20000,               // max chars per bootstrap file
    bootstrapTotalMaxChars: 150000,         // max total bootstrap chars
    bootstrapPromptTruncationWarning: "once" // "off" | "once" | "always"
  }
}
```

### Heartbeat

```json5
agents: {
  defaults: {
    heartbeat: {
      every: "30m",                // duration; default 30m (API) / 1h (OAuth). "0m" disables.
      model: null,                 // override model for heartbeat sessions
      lightContext: false,         // reduced context: only HEARTBEAT.md injected
      isolatedSession: false,      // isolated session (no conversation history)
      session: null,               // session key override (default: "main")
      to: null,                    // send heartbeat results here
      directPolicy: "allow",       // "allow" | "block"
      target: "last",              // "none" | "last" | channel ID
      prompt: null,                // custom heartbeat prompt (replaces default, not merged)
      ackMaxChars: 300,            // max chars after HEARTBEAT_OK token before silent drop
      accountId: null,             // multi-account channel targeting
      suppressToolErrorWarnings: false,
      includeReasoning: false,
      includeSystemPromptSection: false,

      // Visibility / output control
      showOk: true,                // send message even when HEARTBEAT_OK (no issues)
      showAlerts: true,            // send message when actionable issues found
      useIndicator: false,         // prepend visual status indicator to message

      // Time window — two alternative forms:
      quiet: null,                 // "HH:MM-HH:MM" 24h local; midnight-spanning OK
      activeHours: null,           // { start: "HH:MM", end: "HH:MM", timezone: "..." }
                                   // activeHours takes precedence over quiet if both set
    }
  }
}
```

> **Note on `alerts-disabled` skip reason**: This fires when ALL three of `showOk`, `showAlerts`, and `useIndicator` are false. Setting `showOk: false` and `showAlerts: true` (recommended) will not trigger this skip.

> **`quiet` vs `activeHours`**: `quiet` is the simpler form; `activeHours` adds explicit timezone support. Use `activeHours` in multi-timezone deployments.

### Compaction

```json5
agents: {
  defaults: {
    compaction: {
      mode: "default",             // "default" | "safeguard"
      timeoutSeconds: 900,
      reserveTokensFloor: null,    // default derived from context window
      identifierPolicy: "strict",  // "strict" | "off" | "custom"
      identifierInstructions: null,
      postCompactionSections: null,
      model: null,                 // override model for compaction
      notifyUser: false,
      memoryFlush: {
        enabled: false,
        softThresholdTokens: null,
        systemPrompt: null,
        prompt: null
      }
    }
  }
}
```

### Context Pruning

```json5
agents: {
  defaults: {
    contextPruning: {
      mode: "off",                 // "off" | "cache-ttl"
      ttl: null,                   // duration string
      keepLastAssistants: 2,
      softTrimRatio: 0.3,
      hardClearRatio: 0.7,
      minPrunableToolChars: 500,
      softTrim: { maxChars: null, headChars: null, tailChars: null },
      hardClear: { enabled: true, placeholder: "[cleared]" },
      tools: { deny: [] }
    }
  }
}
```

### Streaming and Typing

```json5
agents: {
  defaults: {
    blockStreamingDefault: "on",     // "on" | "off" — wait for full response before sending
    blockStreamingBreak: "text_end", // "text_end" | "message_end"
    blockStreamingChunk: { minChars: 0, maxChars: null },
    blockStreamingCoalesce: { idleMs: 300 },
    humanDelay: { mode: "off" },     // "off" | "natural" | "custom"
    typingMode: "thinking",          // "never" | "instant" | "thinking" | "message"
    typingIntervalSeconds: 5
  }
}
```

### Sandbox

```json5
agents: {
  defaults: {
    sandbox: {
      mode: "off",              // "off" | "non-main" | "all"
      backend: "docker",        // "docker" | "ssh" | "openshell"
      scope: "agent",           // "agent" | "session" | "shared"
      workspaceAccess: "rw",    // "none" | "ro" | "rw"
      workspaceRoot: null,
      docker: {
        image: "openclaw-sandbox:bookworm-slim",
        containerPrefix: "openclaw-",
        workdir: "/workspace",
        readOnlyRoot: false,
        tmpfs: ["/tmp"],
        network: "none",        // "none" | "host" | "bridge" | custom
        user: "1000",
        capDrop: ["ALL"],
        env: {},
        setupCommand: null,
        pidsLimit: 100,
        memory: "512m",
        memorySwap: "512m",
        cpus: 1.0,
        ulimits: [],
        seccompProfile: null,
        apparmorProfile: null,
        dns: [],
        extraHosts: [],
        binds: []
      },
      ssh: {
        target: null,           // "user@host" or SSH config alias
        command: null,
        workspaceRoot: null,
        strictHostKeyChecking: true,
        updateHostKeys: false,
        identityFile: null,
        certificateFile: null,
        knownHostsFile: null
      },
      browser: {
        enabled: false,
        image: null,
        network: null,
        cdpPort: 9222,
        cdpSourceRange: null,
        vncPort: 5900,
        noVncPort: 6080,
        headless: true,
        enableNoVnc: false,
        allowHostControl: false,
        autoStart: false,
        autoStartTimeoutMs: 30000
      },
      prune: {
        idleHours: 24,
        maxAgeDays: 7
      }
    }
  }
}
```

---

## `agents.list` — Per-Agent Configuration

```json5
agents: {
  list: [
    {
      id: "work",              // required; stable identifier
      default: false,          // first agent with default: true is used for unmatched messages
      name: "Work Assistant",
      workspace: "~/.openclaw/workspace-work",
      agentDir: null,
      model: {
        primary: "anthropic/claude-opus-4-5",
        fallbacks: []
      },
      thinkingDefault: null,   // inherits defaults if null
      reasoningDefault: null,
      fastModeDefault: null,
      params: {},              // merged over defaults.models params
      skills: null,            // replaces defaults.skills when set (not merged)
      identity: {
        name: "Claude",
        theme: "blue",
        emoji: "🤖",
        avatar: null           // workspace-relative path or https URL
      },
      groupChat: {
        mentionPatterns: []
      },
      sandbox: {},             // per-agent override (same keys as defaults.sandbox)
      runtime: {
        type: "acp",           // for ACP agent harness
        acp: {
          agent: null,
          backend: null,
          mode: null,
          cwd: null
        }
      },
      subagents: {
        allowAgents: ["*"],    // or specific agent IDs
        requireAgentId: false
      },
      tools: {
        profile: "coding",     // "minimal" | "coding" | "messaging" | "full"
        allow: [],
        deny: [],
        elevated: { enabled: false },
        loopDetection: {}
      }
    }
  ]
}
```

---

## `models` — Provider Configuration

```json5
models: {
  mode: "merge",               // "merge" | "replace"
  providers: {
    // Custom/additional provider
    lmstudio: {
      baseUrl: "http://127.0.0.1:1234/v1",
      apiKey: "lm-studio",      // any non-empty string
      api: "openai-completions", // "openai-completions" | "openai-responses" | "anthropic-messages" | "google-generative-ai"
      models: [
        {
          id: "lmstudio/mistral-7b",
          name: "Mistral 7B (Local)",
          reasoning: false,
          input: ["text"],
          cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          contextWindow: 8192,
          contextTokens: 8192,
          maxTokens: 4096
        }
      ],
      authHeader: "Authorization",  // optional custom auth header
      headers: {}                   // optional additional headers
    }
  }
}
```

---

## `session` — Session Behavior

```json5
session: {
  scope: "per-sender",          // "per-sender" | "global"
  dmScope: "main",              // "main" | "per-peer" | "per-channel-peer" | "per-account-channel-peer"
  identityLinks: {
    // Link identities across channels
    "telegram:12345": ["discord:67890"]
  },
  reset: {
    mode: "daily",              // "daily" | "idle"
    atHour: 4,                  // for daily: reset at 4:00 AM host time
    idleMinutes: 120            // for idle mode: reset after N minutes idle
  },
  resetByType: {
    thread: { mode: "idle", idleMinutes: 60 },
    direct: { mode: "daily", atHour: 4 },
    group: { mode: "daily", atHour: 4 }
  },
  resetTriggers: ["/new", "/reset"],
  store: null,                  // custom session storage path
  parentForkMaxTokens: null,
  threadBindings: {
    enabled: false,
    idleHours: 24,
    maxAgeHours: 168
  },
  agentToAgent: {
    maxPingPongTurns: 5
  },
  sendPolicy: {
    rules: [],
    default: "allow"            // "allow" | "deny"
  },
  maintenance: {
    mode: "warn",               // "warn" | "enforce"
    pruneAfter: "30d",
    maxEntries: 500,
    rotateBytes: "10mb",
    resetArchiveRetention: null,
    maxDiskBytes: null,
    highWaterBytes: null
  }
}
```

---

## `messages.tts` — Text-to-Speech

```json5
messages: {
  tts: {
    auto: "off",                // "off" | "always" | "inbound" | "tagged"
    mode: "final",              // "final" | "all"
    provider: "openai",         // "openai" | "elevenlabs" | "minimax" | "microsoft"
    summaryModel: null,
    modelOverrides: { enabled: false },
    maxTextLength: null,
    timeoutMs: 10000,
    prefsPath: null,
    elevenlabs: {
      apiKey: "${ELEVENLABS_API_KEY}",
      baseUrl: null,
      voiceId: "21m00Tcm4TlvDq8ikWAM",  // default voice
      modelId: "eleven_v3",
      seed: null,
      applyTextNormalization: "auto",
      languageCode: null,
      voiceSettings: {
        stability: 0.5,
        similarityBoost: 0.75,
        style: 0.0,
        useSpeakerBoost: true,
        speed: 1.0             // 0.5–2.0
      }
    },
    openai: {
      apiKey: "${OPENAI_API_KEY}",
      baseUrl: null,
      model: "tts-1",
      voice: "alloy"           // alloy | echo | fable | onyx | nova | shimmer
    }
    // microsoft and minimax providers also available — see full schema
  }
}
```

---

## `tools` — Tool Policy

```json5
tools: {
  profile: "messaging",         // "minimal" | "coding" | "messaging" | "full"
  allow: [],                    // additional tools to allow
  deny: [],                     // tools to deny
  byProvider: {
    "anthropic/claude-opus-4-5": {
      profile: "coding",
      allow: [],
      deny: []
    }
  },
  elevated: {
    enabled: false,
    allowFrom: {
      discord: ["123456789012345678"]  // user IDs with elevated access
    }
  },
  exec: {
    backgroundMs: 5000,
    timeoutSec: 60,
    cleanupMs: 10000,
    notifyOnExit: false,
    notifyOnExitEmptySuccess: false,
    applyPatch: {
      enabled: false,
      allowModels: []
    }
  },
  loopDetection: {
    enabled: true,
    historySize: 10,
    warningThreshold: 3,
    criticalThreshold: 5,
    globalCircuitBreakerThreshold: 10,
    detectors: {
      genericRepeat: true,
      knownPollNoProgress: true,
      pingPong: true
    }
  },
  web: {
    search: {
      enabled: false,
      apiKey: "${BRAVE_API_KEY}",
      maxResults: 10,
      timeoutSeconds: 10,
      cacheTtlMinutes: 60
    },
    fetch: {
      enabled: true,
      provider: null,           // null = auto; "firecrawl" = use Firecrawl
      maxChars: 50000,
      maxCharsCap: 200000,
      maxResponseBytes: null,
      timeoutSeconds: 30,
      cacheTtlMinutes: 10,
      maxRedirects: 5,
      readability: true,
      userAgent: null
    }
  },
  media: {
    concurrency: 2,
    asyncCompletion: { directSend: false },
    audio: {
      enabled: true,
      maxBytes: 20971520,       // 20 MB
      scope: { default: "all", rules: [] },
      models: []
    },
    video: {
      enabled: false,
      maxBytes: 104857600,      // 100 MB
      models: []
    }
  },
  agentToAgent: {
    enabled: false,
    allow: []
  },
  sessions: {
    visibility: "self"          // "self" | "tree" | "agent" | "all"
  }
}
```

---

## `gateway` — Gateway Settings

```json5
gateway: {
  port: 18789,
  bind: "loopback",            // "loopback" | "lan" | "tailnet" | "custom"
  customBind: null,            // IP/hostname for "custom" bind
  mode: "local",               // "local" | "remote"
  reload: true,                // hot reload config changes
  auth: {
    token: null,               // shared bearer token (use SecretRef or env var)
    mode: "token",             // "token" | "password" | "trusted-proxy"
    password: null,            // for password mode
    allowTailscale: false,     // accept Tailscale identity headers
    trustedProxies: [],        // IPs of trusted reverse proxies
    allowRealIpFallback: false
  },
  controlUi: {
    enabled: true,
    basePath: "/",
    allowedOrigins: [],        // required for non-loopback CORS
    allowInsecureAuth: false,
    dangerouslyDisableDeviceAuth: false
  }
}
```

---

## `auth` — Provider Auth Profiles

Top-level block for configuring multiple authentication profiles per provider and their rotation order. This is the mechanism for multi-key failover and OAuth vs API-key preference.

```json5
auth: {
  profiles: [
    // Each entry: one auth credential for one provider
    { provider: "anthropic", id: "work-key",  type: "api_key", key: "sk-ant-..." },
    { provider: "anthropic", id: "home-key",  type: "api_key", key: "sk-ant-..." },
    { provider: "openai",    id: "oauth",     type: "oauth" },         // browser flow
    { provider: "openai",    id: "api-key",   type: "api_key", key: "sk-proj-..." },
    { provider: "groq",      id: "groq-main", type: "api_key", key: "gsk_..." },
  ],

  order: {
    // Explicit rotation order for a provider (optional — auto-sorted if omitted)
    // Format: "<provider>:<profile-id>"
    anthropic: ["anthropic:work-key", "anthropic:home-key"],
    openai:    ["openai:oauth", "openai:api-key"],   // OAuth tried first
  },
}
```

**Auth type values**:
- `"api_key"` — static API key; `key` field required
- `"oauth"` — OAuth browser flow; no `key` field (OpenClaw stores token after login)
- `"subscription_token"` — for Copilot/GitHub subscription routing

**Default rotation order** (when `order` is not set):
1. OAuth profiles first
2. Then API-key profiles, sorted by `lastUsed` oldest-first (round-robin)
3. Rate-limited/cooldown profiles at end, sorted by soonest expiry

**Session stickiness**: OpenClaw pins the chosen profile for the entire session. Rotation only happens on session reset, compaction, or cooldown entry.

> Note: `auth.profiles` is managed by `openclaw onboard` and `openclaw auth login`. Direct config editing is allowed but not recommended — use the CLI to avoid accidentally breaking stored OAuth tokens.

---

## `env` — Inline Environment Variables

Inline env vars are injected into the Gateway process environment. Supports `${ENV_VAR}` substitution in other config fields:

```json5
env: {
  OPENROUTER_API_KEY: "sk-or-...",
  BRAVE_API_KEY: "${BRAVE_API_KEY}",   // passthrough from process env
  CUSTOM_ENDPOINT: "https://my-api.example.com"
}
```

**Loading precedence** (highest to lowest):
1. Process environment (already set in shell)
2. `~/.openclaw/.env` file
3. `.env` in current directory
4. `env:` block in config (opt-in shell env import: `env.shellEnv.enabled: true`)

---

## Key Default Values Summary

| Setting | Default |
|---------|---------|
| `agents.defaults.workspace` | `~/.openclaw/workspace` |
| `agents.defaults.contextTokens` | `200000` |
| `agents.defaults.timeoutSeconds` | `600` |
| `agents.defaults.maxConcurrent` | `3` |
| `agents.defaults.heartbeat.every` | `30m` (API key) / `1h` (OAuth) |
| `agents.defaults.heartbeat.ackMaxChars` | `300` |
| `agents.defaults.imageMaxDimensionPx` | `1200` |
| `agents.defaults.pdfMaxBytesMb` | `10` |
| `agents.defaults.pdfMaxPages` | `20` |
| `channels.defaults.groupPolicy` | `allowlist` |
| `channels.defaults.dmPolicy` | `pairing` |
| `session.scope` | `per-sender` |
| `session.dmScope` | `main` |
| `session.reset.mode` | `daily` |
| `session.reset.atHour` | `4` (4:00 AM host time) |
| `gateway.port` | `18789` |
| `gateway.bind` | `loopback` |
| `telegram.historyLimit` | `50` |
| `discord.historyLimit` | `20` |
| `slack.historyLimit` | `50` |
| `tools.profile` | `messaging` |

---

## Related Topics

- [environment-variables.md](environment-variables.md) — All env vars OpenClaw supports
- [software-config.md](software-config.md) — Config file examples
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security-focused config
- [../03-optimal-setups/performance-tuning.md](performance-tuning.md) — Performance config settings
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — REST API reference
- [../06-models/provider-authentication.md](../06-models/provider-authentication.md) — auth.profiles setup in detail
- [../03-optimal-setups/heartbeat-configuration.md](heartbeat-configuration.md) — Full heartbeat field reference
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — Sandbox config axes in detail

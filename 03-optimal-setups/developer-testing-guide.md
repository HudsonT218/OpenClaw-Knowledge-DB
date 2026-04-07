# Developer Testing Guide

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/testing.md (2026-04-07)
- https://docs.openclaw.ai/reference/test.md (2026-04-07)

---

## Overview

OpenClaw employs three Vitest suites with increasing realism levels — unit/integration, end-to-end, and live testing — plus Docker runners for validation across environments.

---

## Quick Start Commands

### Daily Workflows

```bash
# Full validation gate
pnpm build && pnpm check && pnpm test

# Faster full-suite on capable machines
pnpm test:max

# Watch loop
pnpm test:watch

# Target a specific file
pnpm test extensions/discord/src/monitor/message-handler.preflight.test.ts

# Docker QA environment
pnpm qa:lab:up
```

### Extra Confidence

```bash
pnpm test:coverage       # Coverage validation
pnpm test:e2e            # E2E suite
pnpm test:force          # Kill lingering gateway processes first
pnpm test:changed        # Expand git diffs into scoped lanes
```

### Real Provider Testing

```bash
pnpm test:live                                               # Live suite
pnpm test:live -- src/gateway/gateway-models.profiles.live.test.ts  # Targeted
pnpm test:live:media video                                   # Video generation
pnpm test:live:media music                                   # Music generation
```

### Local PR Gate

```bash
pnpm check && pnpm build && pnpm test && pnpm check:docs
```

---

## Test Suite Architecture

### Unit & Integration (Default)

**Command:** `pnpm test`

- Pure unit tests, in-process integration tests, deterministic regressions
- Runs across ten sequential shards (`vitest.full-*.config.ts`) to reduce memory overhead
- No real API keys required; fast and stable
- **Coverage scope:** gateway auth, routing, tooling, parsing, configuration

**Advanced routing:**
- File targeting routes through scoped lanes (avoids full root project startup tax)
- Watch mode uses native root project (`vitest.config.ts`)
- Changed-file mode expands git diffs into appropriate scoped lanes

### E2E (Gateway Smoke)

**Command:** `pnpm test:e2e`

- Multi-instance gateway behavior, WebSocket/HTTP surfaces, node pairing
- CI defaults to 2 workers; local defaults to 1

**Environment controls:**
| Variable | Effect |
|----------|--------|
| `OPENCLAW_E2E_WORKERS=<n>` | Force worker count (capped at 16) |
| `OPENCLAW_E2E_VERBOSE=1` | Re-enable verbose output |

**OpenShell backend variant:**
```bash
pnpm test:e2e:openshell   # Requires local openshell CLI + Docker daemon
# Enable with: OPENCLAW_E2E_OPENSHELL=1
# Custom CLI path: OPENCLAW_E2E_OPENSHELL_COMMAND=/path/to/openshell
```

### Live Testing (Real Providers & Models)

**Command:** `pnpm test:live`

- Validates provider/model functionality with real credentials
- Sets `OPENCLAW_LIVE_TEST=1` automatically
- Uses real rate limits and may incur API expenses
- Recommendation: run narrowed subsets rather than comprehensive sweeps

**Credential discovery:**
- Sources `~/.profile` for missing API keys
- Isolates test `HOME` by default; copies auth material into temporary test directory
- Override: `OPENCLAW_LIVE_USE_REAL_HOME=1` (use real home intentionally)
- Quiet mode on by default; disable with `OPENCLAW_LIVE_TEST_QUIET=0`

**API key rotation:**
```bash
# Comma/semicolon separated
OPENAI_API_KEYS="key1,key2"
ANTHROPIC_API_KEYS="key1;key2"
GEMINI_API_KEYS="key1,key2"

# Numbered format
OPENAI_API_KEY_1="key1"
OPENAI_API_KEY_2="key2"
```

Tests retry on rate limit responses automatically.

---

## Live Testing Layers

### Layer 1: Direct Model Completion

**Test:** `src/agents/models.profiles.live.test.ts`

Validates provider/model can answer without gateway involvement.

```bash
# Enable modern model allowlist
OPENCLAW_LIVE_MODELS=modern pnpm test:live src/agents/models.profiles.live.test.ts

# Custom model list
OPENCLAW_LIVE_MODELS="openai/gpt-5.4,anthropic/claude-opus-4-6" pnpm test:live ...

# Provider filtering
OPENCLAW_LIVE_PROVIDERS="google,google-antigravity" pnpm test:live ...
```

**Modern allowlist (default):** Opus/Sonnet 4.6+, GPT-5.x, Gemini 3, GLM 4.7, MiniMax M2.7, Grok 4

### Layer 2: Gateway + Agent Smoke

**Test:** `src/gateway/gateway-models.profiles.live.test.ts`

Spins up in-process gateway, creates `agent:dev:*` session, tests models.

**Assertions per model:**
- Meaningful response without tools
- Real tool invocation (read probe)
- Optional exec+read probe
- OpenAI regression paths (tool-call-only → follow-up)
- Image probe (generates PNG with "CAT" + randomized code; expects model to return matching text)

```bash
# Run with modern allowlist
OPENCLAW_LIVE_GATEWAY_MODELS="openai/gpt-5.4,anthropic/claude-opus-4-6,google/gemini-3-flash-preview" \
  pnpm test:live src/gateway/gateway-models.profiles.live.test.ts

# Full recommended smoke set:
OPENCLAW_LIVE_GATEWAY_MODELS="openai/gpt-5.4,openai-codex/gpt-5.4,anthropic/claude-opus-4-6,google/gemini-3.1-pro-preview,google/gemini-3-flash-preview,google-antigravity/claude-opus-4-6-thinking,google-antigravity/gemini-3-flash,zai/glm-4.7,minimax/MiniMax-M2.7" \
  pnpm test:live src/gateway/gateway-models.profiles.live.test.ts
```

---

## Specialized Live Tests

### Android Node Capability Sweep

```bash
pnpm android:test:integration
# Or: src/gateway/android-node.capabilities.live.test.ts

# Environment variables:
# OPENCLAW_ANDROID_NODE_ID or OPENCLAW_ANDROID_NODE_NAME
# OPENCLAW_ANDROID_GATEWAY_URL, OPENCLAW_ANDROID_GATEWAY_TOKEN
# OPENCLAW_ANDROID_GATEWAY_PASSWORD
```

### CLI Backend Smoke

```bash
OPENCLAW_LIVE_CLI_BACKEND=1 pnpm test:live src/gateway/gateway-cli-backend.live.test.ts

# Overrides:
# OPENCLAW_LIVE_CLI_BACKEND_MODEL (default: codex-cli/gpt-5.4)
# OPENCLAW_LIVE_CLI_BACKEND_COMMAND (default: codex)
# OPENCLAW_LIVE_CLI_BACKEND_ARGS
# OPENCLAW_LIVE_CLI_BACKEND_IMAGE_PROBE=1
# OPENCLAW_LIVE_CLI_BACKEND_RESUME_PROBE=1

# Docker version:
pnpm test:docker:live-cli-backend
```

### ACP Bind Smoke

```bash
OPENCLAW_LIVE_ACP_BIND=1 pnpm test:live src/gateway/gateway-acp-bind.live.test.ts

# Agent selection:
# OPENCLAW_LIVE_ACP_BIND_AGENT=claude  (or codex, gemini)
# OPENCLAW_LIVE_ACP_BIND_AGENTS=claude,codex,gemini

# Docker recipes:
pnpm test:docker:live-acp-bind
pnpm test:docker:live-acp-bind:claude
```

### Media Generation Live Tests

**Image generation:**
```bash
pnpm test:live src/image-generation/runtime.live.test.ts
# Narrowing:
OPENCLAW_LIVE_IMAGE_GENERATION_PROVIDERS="openai,google" pnpm test:live ...
OPENCLAW_LIVE_IMAGE_GENERATION_CASES="google:flash-generate,google:pro-edit" pnpm test:live ...
```

**Music generation:**
```bash
pnpm test:live:media music
# OPENCLAW_LIVE_MUSIC_GENERATION_PROVIDERS="google,minimax"
```

**Video generation:**
```bash
pnpm test:live:media video
# OPENCLAW_LIVE_VIDEO_GENERATION_PROVIDERS="google,openai,runway"
```

**Audio transcription:**
```bash
DEEPGRAM_API_KEY=... DEEPGRAM_LIVE_TEST=1 pnpm test:live src/media-understanding/providers/deepgram/audio.live.test.ts
```

### BytePlus Coding Plan

```bash
BYTEPLUS_API_KEY=... BYTEPLUS_LIVE_TEST=1 pnpm test:live src/agents/byteplus.live.test.ts
# BYTEPLUS_CODING_MODEL=ark-code-latest
```

### ComfyUI Workflows

```bash
OPENCLAW_LIVE_TEST=1 COMFY_LIVE_TEST=1 pnpm test:live extensions/comfy/comfy.live.test.ts
```

---

## Docker Runners

### Live Model Runners

```bash
pnpm test:docker:live-models      # scripts/test-live-models-docker.sh
pnpm test:docker:live-gateway     # scripts/test-live-gateway-models-docker.sh
pnpm test:docker:all              # Build image once, reuse across lanes
```

### Container Smoke Runners

```bash
pnpm test:docker:openwebui        # Open WebUI compatibility smoke
pnpm test:docker:onboard          # Full onboarding wizard TTY test
pnpm test:docker:gateway-network  # Two containers: WS auth + health
pnpm test:docker:mcp-channels     # MCP stdio bridge validation
pnpm test:docker:plugins          # Plugin install + restart semantics
```

### Docker Smoke Defaults

| Variable | Default |
|----------|---------|
| `OPENCLAW_LIVE_MAX_MODELS` | 12 |
| `OPENCLAW_LIVE_GATEWAY_SMOKE` | 1 |
| `OPENCLAW_LIVE_GATEWAY_MAX_MODELS` | 8 |
| `OPENCLAW_LIVE_GATEWAY_STEP_TIMEOUT_MS` | 45000 |
| `OPENCLAW_LIVE_GATEWAY_MODEL_TIMEOUT_MS` | 90000 |

---

## Contract Tests

**Locations:**
- `src/channels/plugins/contracts/*.contract.test.ts`
- `src/plugins/contracts/*.contract.test.ts`

```bash
pnpm test:contracts            # All contracts
pnpm test:contracts:channels   # Channels only
pnpm test:contracts:plugins    # Providers only
```

**Channel contracts:** plugin, setup, session-binding, outbound-payload, inbound, actions, threading, directory, group-policy

**Provider contracts:** auth, auth-choice, catalog, discovery, loader, runtime, shape, wizard

**When to run:**
- After changing plugin-SDK exports
- After adding/modifying a channel or provider plugin
- After refactoring plugin registration

---

## Performance Debugging

```bash
# Import profiling
pnpm test:perf:imports                              # Profile module loading
pnpm test:perf:imports:changed                      # Changed files only

# Benchmarking
pnpm test:perf:changed:bench -- --ref <git-ref>     # Compare against baseline
pnpm test:perf:changed:bench -- --worktree          # Benchmark dirty tree

# CPU/heap profiles
pnpm test:perf:profile:main                         # Main-thread CPU profile
pnpm test:perf:profile:runner                       # Runner CPU+heap profiles
```

| Variable | Effect |
|----------|--------|
| `OPENCLAW_VITEST_ENABLE_MAGLEV=1` | Enable V8 maglev for comparison |
| `OPENCLAW_VITEST_FS_MODULE_CACHE` | File-system module caching |
| `OPENCLAW_VITEST_FS_MODULE_CACHE_PATH=/abs/path` | Explicit cache location |

---

## Coverage

```bash
pnpm test:coverage              # V8 coverage; 70% threshold (lines/branches/functions/statements)
pnpm test:coverage:changed      # Coverage on recently modified files
```

---

## Key Docker Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENCLAW_CONFIG_DIR` | `~/.openclaw` | Config directory |
| `OPENCLAW_WORKSPACE_DIR` | `~/.openclaw/workspace` | Workspace directory |
| `OPENCLAW_PROFILE_FILE` | `~/.profile` | Profile for key sourcing |
| `OPENCLAW_DOCKER_CLI_TOOLS_DIR` | `~/.cache/openclaw/docker-cli-tools` | CLI tools cache |
| `OPENCLAW_DOCKER_AUTH_DIRS` | `.minimax` | Auth dirs to mount (`all` or `none`) |
| `OPENCLAW_OPENWEBUI_MODEL` | — | Override model exposed by gateway |

**Default auth files mounted:**
- `~/.codex/auth.json`, `~/.codex/config.toml`
- `.claude.json`, `~/.claude/.credentials.json`

---

## Adding Regression Tests

**Guidance:**
- Prefer CI-safe regressions (mock/stub providers or capture exact transformations)
- Live-only regressions stay narrow and opt-in via env vars
- Target smallest layer catching the bug:
  - Provider request conversion → direct models test
  - Gateway session/history/tool → gateway live smoke or CI-safe mock
- `SecretRef` traversal guardrail test: `src/secrets/exec-secret-ref-id-parity.test.ts`

---

## Documentation Checks

```bash
pnpm check:docs                     # Post-edit validation
pnpm docs:check-links:anchors       # Full Mintlify anchor validation
```

---

## Related Docs

- [CI Integration](ci-integration.md) — CI pipeline structure and 16 jobs
- [Debugging Guide](debugging-guide.md) — runtime debugging tools

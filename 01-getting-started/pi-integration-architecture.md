# Pi Integration Architecture

**Last Updated**: 2026-04-07 (Session 38)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/pi.md (2026-04-07 — scraped directly)

## Overview

OpenClaw integrates with [pi-coding-agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) and its sibling packages (`pi-ai`, `pi-agent-core`, `pi-tui`) to power its AI agent capabilities.

Instead of spawning pi as a subprocess or using RPC mode, OpenClaw **directly imports and instantiates** pi's `AgentSession` via `createAgentSession()`. This embedded approach provides:

- Full control over session lifecycle and event handling
- Custom tool injection (messaging, sandbox, channel-specific actions)
- System prompt customization per channel/context
- Session persistence with branching/compaction support
- Multi-account auth profile rotation with failover
- Provider-agnostic model switching

---

## Package Dependencies

```json
{
  "@mariozechner/pi-agent-core": "0.64.0",
  "@mariozechner/pi-ai": "0.64.0",
  "@mariozechner/pi-coding-agent": "0.64.0",
  "@mariozechner/pi-tui": "0.64.0"
}
```

| Package | Purpose |
|---------|---------|
| `pi-ai` | Core LLM abstractions: `Model`, `streamSimple`, message types, provider APIs |
| `pi-agent-core` | Agent loop, tool execution, `AgentMessage` types |
| `pi-coding-agent` | High-level SDK: `createAgentSession`, `SessionManager`, `AuthStorage`, `ModelRegistry`, built-in tools |
| `pi-tui` | Terminal UI components (used in OpenClaw's local TUI mode) |

---

## Core Integration Flow

### 1. Running an Embedded Agent

The main entry point is `runEmbeddedPiAgent()` in `pi-embedded-runner/run.ts`:

```typescript
import { runEmbeddedPiAgent } from "./agents/pi-embedded-runner.js";

const result = await runEmbeddedPiAgent({
  sessionId: "user-123",
  sessionKey: "main:whatsapp:+1234567890",
  sessionFile: "/path/to/session.jsonl",
  workspaceDir: "/path/to/workspace",
  config: openclawConfig,
  prompt: "Hello, how are you?",
  provider: "anthropic",
  model: "claude-sonnet-4-6",
  timeoutMs: 120_000,
  runId: "run-abc",
  onBlockReply: async (payload) => {
    await sendToChannel(payload.text, payload.mediaUrls);
  },
});
```

### 2. Session Creation

Inside `runEmbeddedAttempt()`, the pi SDK is used to create an agent session:

```typescript
import {
  createAgentSession,
  DefaultResourceLoader,
  SessionManager,
  SettingsManager,
} from "@mariozechner/pi-coding-agent";

const resourceLoader = new DefaultResourceLoader({
  cwd: resolvedWorkspace,
  agentDir,
  settingsManager,
  additionalExtensionPaths,
});
await resourceLoader.reload();

const { session } = await createAgentSession({
  cwd: resolvedWorkspace,
  agentDir,
  authStorage: params.authStorage,
  modelRegistry: params.modelRegistry,
  model: params.model,
  thinkingLevel: mapThinkingLevel(params.thinkLevel),
  tools: builtInTools,
  customTools: allCustomTools,
  sessionManager,
  settingsManager,
  resourceLoader,
});
```

### 3. Event Subscription

`subscribeEmbeddedPiSession()` subscribes to pi's `AgentSession` events. These events drive OpenClaw's response flow (streaming text, tool execution, compaction, error handling, etc.).

### 4. Tool Injection

`createOpenClawCodingTools()` in `pi-tools.ts` builds the full set of custom tools that OpenClaw injects into the pi session. These include messaging tools, sandbox execution, channel actions, session management, etc.

---

## Key Source Files

### Core Runner

| File | Purpose |
|------|---------|
| `pi-embedded-runner/run.ts` | Main entry: `runEmbeddedPiAgent()` |
| `pi-embedded-runner/run/attempt.ts` | Single attempt logic with session setup |
| `pi-embedded-runner/compact.ts` | Manual/auto compaction logic |
| `pi-embedded-runner/model.ts` | Model resolution via `ModelRegistry` |
| `pi-embedded-runner/sandbox-info.ts` | Sandbox info injection into system prompt |

### Session & Event Handling

| File | Purpose |
|------|---------|
| `pi-embedded-subscribe.ts` | Session event subscription/dispatch |
| `pi-embedded-block-chunker.ts` | Streaming block reply chunking |
| `pi-embedded-messaging.ts` | Messaging tool sent tracking |
| `pi-embedded-helpers.ts` | Error classification, turn validation |

### Tools

| File | Purpose |
|------|---------|
| `pi-tools.ts` | `createOpenClawCodingTools()` — all custom tools |
| `pi-tools.policy.ts` | Tool allowlist/denylist policy |
| `pi-tool-definition-adapter.ts` | `AgentTool` → `ToolDefinition` adapter |
| `channel-tools.ts` | Channel-specific tool injection |
| `openclaw-tools.ts` | OpenClaw-specific tools |
| `bash-tools.ts` | exec/process tools |
| `apply-patch.ts` | `apply_patch` tool (OpenAI) |

### Auth & Models

| File | Purpose |
|------|---------|
| `model-auth.ts` | Auth profile resolution |
| `auth-profiles.ts` | Profile store, cooldown, failover |
| `model-selection.ts` | Default model resolution |
| `model-catalog.ts` | Model catalog cache |

### System Prompt

| File | Purpose |
|------|---------|
| `system-prompt.ts` | `buildAgentSystemPrompt()` |
| `system-prompt-params.ts` | System prompt parameter resolution |
| `system-prompt-report.ts` | Debug report generation |

### Extensions / Hooks

| File | Purpose |
|------|---------|
| `pi-hooks/compaction-safeguard.ts` | Compaction safeguard extension |
| `pi-hooks/context-pruning.ts` | Cache-TTL context pruning extension |

---

## Multi-Agent Failover

OpenClaw wraps pi's session with custom failover logic in `auth-profiles.ts`. If a provider returns an error, the system:
1. Marks the current auth profile on cooldown
2. Rotates to the next profile in the list
3. Re-runs the attempt with the new provider/model

This is powered by the `model.fallbacks[]` config, which defines an ordered fallback list.

---

## Related Topics
- [architecture-overview.md](architecture-overview.md) — High-level gateway architecture
- [pi-dev-workflow.md](pi-dev-workflow.md) — Developer testing workflow on Pi hardware
- [../06-models/delegate-architecture.md](../06-models/delegate-architecture.md) — Multi-agent delegate patterns
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Named multi-agent setup patterns

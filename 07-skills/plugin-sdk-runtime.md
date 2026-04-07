# Plugin SDK: Runtime Helpers

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-runtime.md (2026-04-07)

---

## Overview

The `api.runtime` object is available to plugins during registration and provides access to OpenClaw's internal services. It covers agent management, subagent control, task flows, media processing, configuration, and more.

---

## Accessing the Runtime

The runtime is passed into your plugin's registration callback:

```typescript
import { definePluginEntry } from "openclaw/plugin-sdk";

export default definePluginEntry({
  id: "my-plugin",
  kind: "tool",
  register(api) {
    const { runtime } = api;
    // use runtime here...
  }
});
```

---

## Runtime Storage Pattern

For accessing the runtime *outside* the registration callback (e.g., in tool handlers), use `createPluginRuntimeStore`:

```typescript
import { createPluginRuntimeStore } from "openclaw/plugin-sdk";

const runtimeStore = createPluginRuntimeStore();

export default definePluginEntry({
  id: "my-plugin",
  kind: "tool",
  register(api) {
    runtimeStore.set(api.runtime);

    api.registerTool("my-tool", {
      handler: async (params) => {
        const rt = runtimeStore.getRuntime();  // safe — throws if not set
        // ...
      }
    });
  }
});
```

| Method | Behavior |
|--------|----------|
| `runtimeStore.set(runtime)` | Store the runtime reference |
| `runtimeStore.getRuntime()` | Get runtime — throws if not yet set |
| `runtimeStore.tryGetRuntime()` | Get runtime — returns `null` if not set |

---

## Runtime Namespaces

### Agent Management

```typescript
runtime.agents.resolveDirectory()       // resolve the agent workspace directory
runtime.agents.resolveWorkspace(agentId)  // resolve workspace path for a specific agent
runtime.agents.runEmbedded(config)      // launch an embedded Pi agent run
```

### Subagent Control

```typescript
runtime.subagents.launch(config)        // launch a background subagent run
// config: { agentId?, model?, prompt, ... }
```

Optional model override per subagent run. Subagents run asynchronously in the background.

### Task Flows

```typescript
runtime.taskflows.bind(sessionId)       // bind to a session for taskflow operations
runtime.taskflows.run(config)           // manage workflow operations
```

### Media Services

```typescript
runtime.media.tts(text, options)        // text-to-speech synthesis
runtime.media.analyzeImage(url)         // image analysis / vision
runtime.media.transcribeAudio(url)      // audio transcription (Whisper-compatible)
runtime.media.describeVideo(url)        // video description
```

### Utilities

```typescript
runtime.search.web(query, options)      // web search
runtime.images.generate(prompt, opts)  // image generation
runtime.config.get(key)                // read config values
runtime.config.set(key, value)         // write config values
runtime.log.info(message)              // structured logging
runtime.log.error(message, error)      // error logging
```

---

## Additional `api` Fields

Beyond `api.runtime`, the plugin API object provides:

| Field | Description |
|-------|-------------|
| `api.id` | Plugin ID |
| `api.config` | Plugin config (from `configSchema`) |
| `api.log` | Logger scoped to your plugin |
| `api.resolvePath(rel)` | Resolve a path relative to the plugin directory |
| `api.registerTool(...)` | Register a tool |
| `api.registerProvider(...)` | Register a model provider |
| `api.registerChannel(...)` | Register a channel |
| `api.registerService(...)` | Register a background service |
| `api.registerCli(...)` | Register a CLI subcommand |
| `api.registerGatewayMethod(...)` | Register a gateway RPC method |

---

## Related Guides

- [Plugin SDK Overview](./plugin-sdk-overview.md) — architecture and load pipeline
- [Plugin SDK Entry Points](./plugin-sdk-entrypoints.md) — `definePluginEntry` reference
- [Plugin Building Guide](./plugin-building-guide.md) — quickstart with tool plugin example
- [Plugin Architecture](./plugin-architecture.md) — 4-layer load pipeline and capability shapes

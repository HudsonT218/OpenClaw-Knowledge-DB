# Plugin SDK Overview

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-overview.md

---

## Overview

The plugin SDK is the typed contract between plugins and core. This page is the reference for **what to import** and **what you can register**.

For practical how-to guides:
- First plugin? See [Plugin Architecture](plugin-architecture.md) and [Building Plugins](https://docs.openclaw.ai/plugins/building-plugins)
- Channel plugin? See `plugins/sdk-channel-plugins.md` (official docs)
- Provider plugin? See `plugins/sdk-provider-plugins.md` (official docs)

---

## Import Convention

Always import from a specific subpath:

```typescript
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/channel-core";
```

**Rules:**
- Each subpath is a small, self-contained module — keeps startup fast and prevents circular dependency issues
- For channel-specific entry/build helpers, prefer `openclaw/plugin-sdk/channel-core`
- Keep `openclaw/plugin-sdk/core` for the broader umbrella surface and shared helpers like `buildChannelConfigSchema`
- **Do NOT** add or depend on provider-named convenience seams like `openclaw/plugin-sdk/slack`, `openclaw/plugin-sdk/discord`, etc.

---

## Key Plugin Entry Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/plugin-entry` | `definePluginEntry` |
| `plugin-sdk/core` | `defineChannelPluginEntry`, `createChatChannelPlugin`, `createChannelPluginBase`, `defineSetupPluginEntry`, `buildChannelConfigSchema` |
| `plugin-sdk/config-schema` | `OpenClawSchema` (root `openclaw.json` Zod schema) |
| `plugin-sdk/provider-entry` | `defineSingleProviderPluginEntry` |
| `plugin-sdk/channel-core` | `defineChannelPluginEntry`, `defineSetupPluginEntry`, `createChatChannelPlugin`, `createChannelPluginBase` |

---

## Registration API

The `register(api)` callback receives an `OpenClawPluginApi` object:

### Capability Registration

| Method | What It Registers |
|--------|------------------|
| `api.registerProvider(...)` | Text inference (LLM) |
| `api.registerCliBackend(...)` | Local CLI inference backend |
| `api.registerChannel(...)` | Messaging channel |
| `api.registerSpeechProvider(...)` | Text-to-speech / STT synthesis |
| `api.registerRealtimeTranscriptionProvider(...)` | Streaming realtime transcription |
| `api.registerRealtimeVoiceProvider(...)` | Duplex realtime voice sessions |
| `api.registerMediaUnderstandingProvider(...)` | Image/audio/video understanding |
| `api.registerImageGenerationProvider(...)` | Image generation |
| `api.registerMusicGenerationProvider(...)` | Music generation |
| `api.registerVideoGenerationProvider(...)` | Video generation |
| `api.registerWebFetchProvider(...)` | Web content fetching |
| `api.registerWebSearchProvider(...)` | Web search |
| `api.registerContextEngine(id, factory)` | Custom context engine |
| `api.registerMemoryProvider(...)` | Memory/retrieval provider |

### Other Registration Methods

| Method | Purpose |
|--------|---------|
| `api.registerTool(...)` | Register a custom agent tool |
| `api.registerHook(name, handler)` | Register a typed or custom hook |
| `api.registerCommand(...)` | Register a slash command |
| `api.registerRoute(...)` | Register an HTTP route |
| `api.registerService(...)` | Register a background service |
| `api.registerCli(...)` | Register CLI commands |

---

## Important Provider Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/provider-auth` | `createProviderApiKeyAuthMethod`, `ensureApiKeyFromOptionEnvOrPrompt`, `upsertAuthProfile`, `writeOAuthCredentials` |
| `plugin-sdk/provider-stream` | Stream wrapper builders for Anthropic/Bedrock/Google/OpenAI/OpenRouter/etc. |
| `plugin-sdk/provider-model-shared` | `buildProviderReplayFamilyHooks`, `normalizeModelCompat`, provider-endpoint helpers |
| `plugin-sdk/provider-catalog-shared` | `findCatalogTemplate`, `buildSingleProviderApiKeyCatalog` |
| `plugin-sdk/provider-usage` | `fetchClaudeUsage` and similar |
| `plugin-sdk/provider-tools` | `ProviderToolCompatFamily`, Gemini schema cleanup, xAI compat helpers |

## Important Runtime Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/runtime` | Broad runtime/logging/backup/plugin-install helpers |
| `plugin-sdk/runtime-store` | `createPluginRuntimeStore` |
| `plugin-sdk/routing` | `resolveAgentRoute`, `buildAgentSessionKey`, `resolveDefaultAgentBoundAccountId` |
| `plugin-sdk/reply-runtime` | Shared inbound/reply runtime helpers, chunking, dispatch, heartbeat, reply planner |
| `plugin-sdk/session-store-runtime` | Session store path + updated-at helpers |
| `plugin-sdk/security-runtime` | Shared trust, DM gating, external-content, and secret-collection helpers |
| `plugin-sdk/ssrf-runtime` | SSRF-guarded fetch and SSRF policy helpers |

## Important Channel Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/channel-setup` | Setup wizard helpers, allowlist prompts |
| `plugin-sdk/channel-pairing` | `createChannelPairingController` |
| `plugin-sdk/channel-reply-pipeline` | `createChannelReplyPipeline` |
| `plugin-sdk/channel-policy` | `resolveChannelGroupRequireMention` |
| `plugin-sdk/inbound-envelope` | Shared inbound route + envelope builder helpers |
| `plugin-sdk/channel-inbound` | Debounce, mention matching, envelope helpers |
| `plugin-sdk/channel-contract` | Channel contract types |

## Memory Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/memory-core` | Bundled memory-core helper surface |
| `plugin-sdk/memory-host-core` | Memory host core runtime helpers |
| `plugin-sdk/memory-host-search` | Active memory runtime facade for search-manager access |
| `plugin-sdk/memory-lancedb` | Bundled memory-lancedb helper surface |

---

## Auth and Security Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/command-auth` | `resolveControlCommandGate`, command registry helpers |
| `plugin-sdk/approval-auth-runtime` | Approver resolution and same-chat action-auth helpers |
| `plugin-sdk/ssrf-policy` | Host allowlist and private-network SSRF policy helpers |

---

## Capability and Media Subpaths

| Subpath | Key Exports |
|---------|-------------|
| `plugin-sdk/media-runtime` | Shared media fetch/transform/store helpers |
| `plugin-sdk/speech` | Speech provider types and registry helpers |
| `plugin-sdk/image-generation` | Image generation provider types |
| `plugin-sdk/music-generation` | Music generation provider/request/result types |
| `plugin-sdk/video-generation` | Video generation provider/request/result types |
| `plugin-sdk/media-understanding` | Media understanding provider types |

---

## Reserved Bundled-Helper Subpaths

These subpaths exist for bundled-plugin maintenance and compatibility only — **not recommended for new third-party plugins:**

| Family | Subpaths |
|--------|---------|
| Browser | `plugin-sdk/browser-cdp`, `plugin-sdk/browser-support`, etc. |
| Matrix | `plugin-sdk/matrix`, `plugin-sdk/matrix-helper`, `plugin-sdk/matrix-runtime-shared`, etc. |
| LINE | `plugin-sdk/line`, `plugin-sdk/line-core`, `plugin-sdk/line-runtime` |
| IRC | `plugin-sdk/irc`, `plugin-sdk/irc-surface` |
| Other channels | `plugin-sdk/mattermost`, `plugin-sdk/msteams`, `plugin-sdk/nostr`, `plugin-sdk/tlon`, etc. |

---

## Notes

- The full generated list of 200+ subpaths lives in `scripts/lib/plugin-sdk-entrypoints.json`
- Reserved bundled-plugin helper subpaths appear in that list but are implementation detail — not the recommended path for new third-party plugins
- Import from specific subpaths, not broad barrels, to keep startup fast

---

## Related Documents

- [Plugin Architecture](plugin-architecture.md)
- [Plugin Manifest](plugin-manifest.md)
- [Context Engine](../03-optimal-setups/context-engine.md)
- [CLI Backends Guide](../03-optimal-setups/cli-backends-guide.md)

# Plugin Architecture

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/architecture.md

---

## Overview

OpenClaw's plugin system has four layers:

1. **Manifest + discovery** — OpenClaw finds candidate plugins from configured paths, workspace roots, global extension roots, and bundled extensions. Reads `openclaw.plugin.json` manifests plus supported bundle manifests.
2. **Enablement + validation** — Core decides whether a discovered plugin is enabled, disabled, blocked, or selected for an exclusive slot (e.g. `memory` or `contextEngine`).
3. **Runtime loading** — Native OpenClaw plugins are loaded in-process via jiti and register capabilities into a central registry.
4. **Surface consumption** — The rest of OpenClaw reads the registry to expose tools, channels, provider setup, hooks, HTTP routes, CLI commands, and services.

---

## Capability Model

Every native OpenClaw plugin registers against one or more capability types:

| Capability | Registration Method | Example Plugins |
|-----------|---------------------|----------------|
| Text inference | `api.registerProvider(...)` | `openai`, `anthropic` |
| CLI inference backend | `api.registerCliBackend(...)` | `openai`, `anthropic` |
| Speech | `api.registerSpeechProvider(...)` | `elevenlabs`, `microsoft` |
| Realtime transcription | `api.registerRealtimeTranscriptionProvider(...)` | `openai` |
| Realtime voice | `api.registerRealtimeVoiceProvider(...)` | `openai` |
| Media understanding | `api.registerMediaUnderstandingProvider(...)` | `openai`, `google` |
| Image generation | `api.registerImageGenerationProvider(...)` | `openai`, `google`, `fal`, `minimax` |
| Music generation | `api.registerMusicGenerationProvider(...)` | `google`, `minimax` |
| Video generation | `api.registerVideoGenerationProvider(...)` | `qwen` |
| Web fetch | `api.registerWebFetchProvider(...)` | `firecrawl` |
| Web search | `api.registerWebSearchProvider(...)` | `google` |
| Channel / messaging | `api.registerChannel(...)` | `msteams`, `matrix` |
| Context engine | `api.registerContextEngine(...)` | community plugins |

A plugin that registers zero capabilities but provides hooks, tools, or services is a **legacy hook-only** plugin (still fully supported).

---

## Plugin Shapes

OpenClaw classifies every loaded plugin into a shape based on its actual registration behavior:

| Shape | Description |
|-------|-------------|
| **plain-capability** | Registers exactly one capability type (e.g. `mistral`) |
| **hybrid-capability** | Registers multiple capability types (e.g. `openai` owns text inference, speech, media understanding, image generation) |
| **hook-only** | Registers only hooks (typed or custom), no capabilities, tools, commands, or services |
| **non-capability** | Registers tools, commands, services, or routes but no capabilities |

Use `openclaw plugins inspect <id>` to see a plugin's shape and capability breakdown.

---

## Compatibility Signals

| Signal | Meaning |
|--------|---------|
| **config valid** | Config parses fine and plugins resolve |
| **compatibility advisory** | Plugin uses a supported-but-older pattern (e.g. `hook-only`) |
| **legacy warning** | Plugin uses `before_agent_start`, which is deprecated |
| **hard error** | Config is invalid or plugin failed to load |

These signals appear in `openclaw status --all`, `openclaw doctor`, and `openclaw plugins doctor`.

---

## Capability Ownership Model

OpenClaw treats a native plugin as the ownership boundary for a **company** or a **feature**:

- **Company plugin** — owns all of that company's OpenClaw-facing surfaces
- **Feature plugin** — owns the full feature surface it introduces
- Channels consume shared core capabilities instead of re-implementing provider behavior

**Examples of correct ownership:**
- `openai` plugin owns: OpenAI model-provider behavior + speech + realtime-voice + media-understanding + image-generation
- `elevenlabs` plugin owns: ElevenLabs speech behavior
- `microsoft` plugin owns: Microsoft speech behavior
- `google` plugin owns: Google model-provider + media-understanding + image-generation + web-search
- `firecrawl` plugin owns: Firecrawl web-fetch behavior
- `qwen` plugin owns: Qwen text-provider + media-understanding + video-generation
- `voice-call` plugin (feature plugin): owns call transport, tools, CLI, routes, Twilio media-stream bridging; **consumes** shared speech + realtime-transcription + realtime-voice

---

## Capability Layering

| Layer | What Belongs Here |
|-------|------------------|
| **Core capability layer** | Shared orchestration, policy, fallback, config merge rules, delivery semantics, typed contracts |
| **Vendor plugin layer** | Vendor-specific APIs, auth, model catalogs, speech synthesis, image generation, future video backends |
| **Channel/feature plugin layer** | Slack/Discord/voice-call/etc. integration that consumes core capabilities |

**TTS example following this pattern:**
- Core owns reply-time TTS policy, fallback order, prefs, and channel delivery
- `openai`, `elevenlabs`, `microsoft` own synthesis implementations
- `voice-call` consumes the telephony TTS runtime helper

---

## Channel Plugins and the Shared Message Tool

Channel plugins do not register a separate send/edit/react tool. OpenClaw keeps one shared `message` tool in core:

- **Core** owns the shared `message` tool host, prompt wiring, session/thread bookkeeping, and execution dispatch
- **Channel plugins** own scoped action discovery, capability discovery, and channel-specific schema fragments
- Discovery call: `ChannelMessageActionAdapter.describeMessageTool(...)` — returns visible actions, capabilities, and schema contributions together

Runtime scope fields passed into discovery:
- `accountId`, `currentChannelId`, `currentThreadTs`, `currentMessageId`
- `sessionKey`, `sessionId`, `agentId`
- Trusted inbound `requesterSenderId`

---

## Load Pipeline

1. **Manifest + discovery** — scan configured paths, read manifests, determine enabled/disabled state
2. **Config validation** — validate `plugins.entries.*` against manifest schemas without executing code
3. **Runtime loading** — import plugin modules via jiti, call `register(api)` callback
4. **Capability registration** — capabilities enter the central registry
5. **Surface wiring** — tools, channels, routes, CLI commands, hooks are wired up

**Design boundary:** Discovery + config validation must work from manifest/schema metadata without executing plugin code. This lets OpenClaw validate config, explain missing/disabled plugins, and build UI/schema hints before the full runtime is active.

**CLI command discovery** is split:
- Parse-time metadata from `registerCli(..., { descriptors: [...] })`
- Real plugin CLI module stays lazy and registers on first invocation

---

## Legacy Hooks

The `before_agent_start` hook remains supported as a compatibility path for hook-only plugins.

**Current guidance:**
- Keep it working; document it as legacy
- Prefer `before_model_resolve` for model/provider override work
- Prefer `before_prompt_build` for prompt mutation work
- Remove only after real usage drops and fixture coverage proves migration safety

---

## External Plugin Compatibility

- **Existing external plugins:** keep hook-based integrations working (this is the compatibility baseline)
- **New bundled/native plugins:** prefer explicit capability registration
- **External plugins adopting capability registration:** allowed, but treat capability-specific helper surfaces as evolving unless docs mark a contract as stable

**Practical rule:**
- Capability registration APIs are the intended direction
- Legacy hooks remain the safest no-breakage path for external plugins during the transition
- Exported helper subpaths are not all equal; prefer the narrow documented contract

---

## Related Documents

- [Plugin Manifest](plugin-manifest.md)
- [Plugin SDK Overview](plugin-sdk-overview.md)
- [Custom Skill Creation](custom-skill-creation.md)
- [Context Engine](../03-optimal-setups/context-engine.md)
- [CLI Backends Guide](../03-optimal-setups/cli-backends-guide.md)

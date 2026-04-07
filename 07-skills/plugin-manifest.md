# Plugin Manifest (openclaw.plugin.json)

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/manifest.md

---

## Overview

Every native OpenClaw plugin **must** ship an `openclaw.plugin.json` file in the **plugin root**. OpenClaw uses this manifest to validate configuration **without executing plugin code**.

Missing or invalid manifests are treated as plugin errors and block config validation.

---

## What This File Does

`openclaw.plugin.json` is the metadata OpenClaw reads **before** loading plugin code.

**Use it for:**
- Plugin identity
- Config validation
- Auth and onboarding metadata available without booting plugin runtime
- Alias and auto-enable metadata
- Shorthand model-family ownership metadata (for auto-activation before runtime loads)
- Static capability ownership snapshots
- Channel-specific config metadata
- Config UI hints

**Do NOT use it for:**
- Registering runtime behavior
- Declaring code entrypoints (use `package.json` `openclaw.extensions`)
- npm install metadata (use `package.json`)

---

## Minimal Example

```json
{
  "id": "voice-call",
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {}
  }
}
```

---

## Rich Example

```json
{
  "id": "openrouter",
  "name": "OpenRouter",
  "description": "OpenRouter provider plugin",
  "version": "1.0.0",
  "providers": ["openrouter"],
  "modelSupport": {
    "modelPrefixes": ["router-"]
  },
  "cliBackends": ["openrouter-cli"],
  "providerAuthEnvVars": {
    "openrouter": ["OPENROUTER_API_KEY"]
  },
  "providerAuthChoices": [
    {
      "provider": "openrouter",
      "method": "api-key",
      "choiceId": "openrouter-api-key",
      "choiceLabel": "OpenRouter API key",
      "groupId": "openrouter",
      "groupLabel": "OpenRouter",
      "optionKey": "openrouterApiKey",
      "cliFlag": "--openrouter-api-key",
      "cliOption": "--openrouter-api-key <key>",
      "cliDescription": "OpenRouter API key",
      "onboardingScopes": ["text-inference"]
    }
  ],
  "uiHints": {
    "apiKey": {
      "label": "API key",
      "placeholder": "sk-or-v1-...",
      "sensitive": true
    }
  },
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "apiKey": { "type": "string" }
    }
  }
}
```

---

## Top-Level Field Reference

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `id` | Yes | `string` | Canonical plugin id — used in `plugins.entries.<id>` |
| `configSchema` | Yes | `object` | Inline JSON Schema for this plugin's config |
| `enabledByDefault` | No | `true` | Mark bundled plugin as enabled by default |
| `legacyPluginIds` | No | `string[]` | Legacy ids that normalize to this canonical id |
| `autoEnableWhenConfiguredProviders` | No | `string[]` | Provider ids that auto-enable this plugin |
| `kind` | No | `"memory"` \| `"context-engine"` | Exclusive plugin kind for `plugins.slots.*` |
| `channels` | No | `string[]` | Channel ids owned by this plugin |
| `providers` | No | `string[]` | Provider ids owned by this plugin |
| `modelSupport` | No | `object` | Shorthand model-family metadata for auto-loading |
| `cliBackends` | No | `string[]` | CLI inference backend ids owned by this plugin |
| `providerAuthEnvVars` | No | `Record<string, string[]>` | Provider auth env metadata (no runtime needed) |
| `channelEnvVars` | No | `Record<string, string[]>` | Channel env metadata (no runtime needed) |
| `providerAuthChoices` | No | `object[]` | Auth-choice metadata for onboarding pickers |
| `contracts` | No | `object` | Static capability ownership snapshot |
| `channelConfigs` | No | `Record<string, object>` | Manifest-owned channel config metadata |
| `skills` | No | `string[]` | Skill directories to load (relative to plugin root) |
| `name` | No | `string` | Human-readable plugin name |
| `description` | No | `string` | Short summary shown in plugin surfaces |
| `version` | No | `string` | Informational plugin version |
| `uiHints` | No | `Record<string, object>` | UI labels, placeholders, and sensitivity hints |

---

## contracts Reference

Use `contracts` for static capability ownership metadata that OpenClaw can read without importing plugin runtime:

```json
{
  "contracts": {
    "speechProviders": ["openai"],
    "realtimeTranscriptionProviders": ["openai"],
    "realtimeVoiceProviders": ["openai"],
    "mediaUnderstandingProviders": ["openai", "openai-codex"],
    "imageGenerationProviders": ["openai"],
    "videoGenerationProviders": ["qwen"],
    "webFetchProviders": ["firecrawl"],
    "webSearchProviders": ["gemini"],
    "tools": ["firecrawl_search", "firecrawl_scrape"]
  }
}
```

---

## modelSupport Reference

When OpenClaw should infer your provider plugin from shorthand model ids before plugin runtime loads:

```json
{
  "modelSupport": {
    "modelPrefixes": ["gpt-", "o1", "o3", "o4"],
    "modelPatterns": ["^computer-use-preview"]
  }
}
```

Precedence order:
1. Explicit `provider/model` refs → use owning `providers` manifest metadata
2. `modelPatterns` beat `modelPrefixes`
3. Non-bundled plugin over bundled plugin if both match

---

## uiHints Reference

```json
{
  "uiHints": {
    "apiKey": {
      "label": "API key",
      "help": "Used for OpenRouter requests",
      "placeholder": "sk-or-v1-...",
      "sensitive": true
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `label` | User-facing field label |
| `help` | Short helper text |
| `tags` | Optional UI tags |
| `advanced` | Mark field as advanced |
| `sensitive` | Mark field as secret/sensitive |
| `placeholder` | Placeholder text for form inputs |

---

## Manifest vs package.json

| File | Use it for |
|------|-----------|
| `openclaw.plugin.json` | Discovery, config validation, auth-choice metadata, UI hints (must exist before plugin code runs) |
| `package.json` | npm metadata, dependency installation, entrypoints (`openclaw.extensions`), install gating, setup metadata |

**Key `package.json` `openclaw` block fields:**

| Field | Purpose |
|-------|---------|
| `openclaw.extensions` | Native plugin entrypoints |
| `openclaw.setupEntry` | Lightweight setup-only entrypoint for onboarding |
| `openclaw.channel` | Channel catalog metadata (labels, docs paths, aliases) |
| `openclaw.install.npmSpec` / `openclaw.install.localPath` | Install/update hints |
| `openclaw.install.minHostVersion` | Minimum supported OpenClaw version (semver, e.g. `>=2026.3.22`) |
| `openclaw.channel.persistedAuthState` | Cheap yes/no auth probe module |
| `openclaw.channel.configuredState` | Cheap env-only configured check module |

---

## Validation Behavior

- Unknown `channels.*` keys are **errors** unless the channel id is declared by a plugin manifest
- `plugins.entries.<id>`, `plugins.allow`, `plugins.deny`, and `plugins.slots.*` must reference **discoverable** plugin ids (unknown ids are errors)
- If a plugin has a broken/missing manifest, validation fails and Doctor reports the plugin error
- If plugin config exists but the plugin is **disabled**, the config is kept and a **warning** is surfaced in Doctor + logs

---

## Notes

- The manifest is **required for native OpenClaw plugins**, including local filesystem loads
- Manifests are parsed with JSON5 (comments, trailing commas, unquoted keys allowed)
- Only documented manifest fields are read by the manifest loader — avoid custom top-level keys
- Use `openclaw doctor --fix` to migrate legacy top-level capability keys under `contracts`

---

## Related Documents

- [Plugin Architecture](plugin-architecture.md)
- [Plugin SDK Overview](plugin-sdk-overview.md)
- [Custom Skill Creation](custom-skill-creation.md)
- [ClawHub Catalog](clawhub-catalog.md)

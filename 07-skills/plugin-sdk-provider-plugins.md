# Plugin SDK: Provider Plugins

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-provider-plugins.md

---

## Overview

Provider plugins add model providers (LLMs) to OpenClaw. By the end of this guide you will have a provider with a model catalog, API key auth, and dynamic model resolution.

Read [Building Plugins](plugin-building-guide.md) first for basic package structure and manifest setup.

---

## Walkthrough

### Step 1: Package and Manifest

```json
// package.json
{
  "name": "@myorg/openclaw-acme-ai",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"],
    "providers": ["acme-ai"],
    "compat": {
      "pluginApi": ">=2026.3.24-beta.2",
      "minGatewayVersion": "2026.3.24-beta.2"
    },
    "build": {
      "openclawVersion": "2026.3.24-beta.2",
      "pluginSdkVersion": "2026.3.24-beta.2"
    }
  }
}
```

```json
// openclaw.plugin.json
{
  "id": "acme-ai",
  "name": "Acme AI",
  "description": "Acme AI model provider",
  "providers": ["acme-ai"],
  "modelSupport": {
    "modelPrefixes": ["acme-"]
  },
  "providerAuthEnvVars": {
    "acme-ai": ["ACME_AI_API_KEY"]
  },
  "providerAuthChoices": [
    {
      "provider": "acme-ai",
      "method": "api-key",
      "choiceId": "acme-ai-api-key",
      "choiceLabel": "Acme AI API key",
      "groupId": "acme-ai",
      "groupLabel": "Acme AI",
      "cliFlag": "--acme-ai-api-key",
      "cliOption": "--acme-ai-api-key <key>",
      "cliDescription": "Acme AI API key"
    }
  ],
  "configSchema": {
    "type": "object",
    "additionalProperties": false
  }
}
```

**Manifest fields:**
- `providerAuthEnvVars`: lets OpenClaw detect credentials without loading plugin runtime
- `modelSupport`: lets OpenClaw auto-load your provider plugin from shorthand model IDs like `acme-large`

### Step 2: Register the Provider

A minimal provider needs an `id`, `label`, `auth`, and `catalog`:

```typescript
// index.ts
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { createProviderApiKeyAuthMethod } from "openclaw/plugin-sdk/provider-auth";

export default definePluginEntry({
  id: "acme-ai",
  name: "Acme AI",
  description: "Acme AI model provider",
  register(api) {
    api.registerProvider({
      id: "acme-ai",
      label: "Acme AI",
      docsPath: "/providers/acme-ai",
      envVars: ["ACME_AI_API_KEY"],

      auth: [
        createProviderApiKeyAuthMethod({
          providerId: "acme-ai",
          methodId: "api-key",
          label: "Acme AI API key",
          hint: "API key from your Acme AI dashboard",
          optionKey: "acmeAiApiKey",
          flagName: "--acme-ai-api-key",
          envVar: "ACME_AI_API_KEY",
          promptMessage: "Enter your Acme AI API key",
          defaultModel: "acme-ai/acme-large",
        }),
      ],

      catalog: {
        order: "simple",
        run: async (ctx) => {
          const apiKey = ctx.resolveProviderApiKey("acme-ai").apiKey;
          if (!apiKey) return null;
          return {
            provider: {
              baseUrl: "https://api.acme-ai.com/v1",
              apiKey,
              api: "openai-completions",
              models: [
                {
                  id: "acme-large",
                  name: "Acme Large",
                  reasoning: true,
                  input: ["text", "image"],
                  cost: { input: 3, output: 15, cacheRead: 0.3, cacheWrite: 3.75 },
                  contextWindow: 200000,
                  maxTokens: 32768,
                },
                {
                  id: "acme-small",
                  name: "Acme Small",
                  reasoning: false,
                  input: ["text"],
                  cost: { input: 1, output: 5, cacheRead: 0.1, cacheWrite: 1.25 },
                  contextWindow: 128000,
                  maxTokens: 8192,
                },
              ],
            },
          };
        },
      },
    });
  },
});
```

Users can now `openclaw onboard --acme-ai-api-key <key>` and select `acme-ai/acme-large` as their model.

---

## Simplified Single Provider Entry

For bundled providers that only register one text provider with API-key auth plus a single catalog-backed runtime, prefer `defineSingleProviderPluginEntry(...)`:

```typescript
import { defineSingleProviderPluginEntry } from "openclaw/plugin-sdk/provider-entry";

export default defineSingleProviderPluginEntry({
  id: "acme-ai",
  name: "Acme AI",
  description: "Acme AI model provider",
  provider: {
    label: "Acme AI",
    docsPath: "/providers/acme-ai",
    auth: [
      {
        methodId: "api-key",
        label: "Acme AI API key",
        hint: "API key from your Acme AI dashboard",
        optionKey: "acmeAiApiKey",
        flagName: "--acme-ai-api-key",
        envVar: "ACME_AI_API_KEY",
        promptMessage: "Enter your Acme AI API key",
        defaultModel: "acme-ai/acme-large",
      },
    ],
    catalog: {
      buildProvider: () => ({
        api: "openai-completions",
        baseUrl: "https://api.acme-ai.com/v1",
        models: [{ id: "acme-large", name: "Acme Large" }],
      }),
    },
  },
});
```

---

## Supported API Styles

| Value | Description |
|-------|-------------|
| `"openai-completions"` | OpenAI-compatible completions API |
| `"anthropic"` | Anthropic Claude API |
| Custom | Implement custom `run()` function |

---

## Model Metadata Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Model ID (used as `provider/id`) |
| `name` | string | Display name |
| `reasoning` | boolean | Whether model supports extended thinking |
| `input` | string[] | Supported input types: `"text"`, `"image"`, `"pdf"`, `"audio"` |
| `cost.input` | number | Cost per 1M input tokens (USD) |
| `cost.output` | number | Cost per 1M output tokens (USD) |
| `cost.cacheRead` | number | Cost per 1M cache read tokens |
| `cost.cacheWrite` | number | Cost per 1M cache write tokens |
| `contextWindow` | number | Context window size in tokens |
| `maxTokens` | number | Max output tokens |

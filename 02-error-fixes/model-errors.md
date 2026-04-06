# Model Errors

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/concepts/model-failover

## Overview

Errors related to model selection, authentication, rate limits, and failover behavior.

---

## Error: "Model is not allowed"

**Exact message**:
```
Model "provider/model" is not allowed. Use /model to list available models.
```

**Cause**: `agents.defaults.models` is set (acting as an allowlist), and the requested model is not in it. This happens before a reply is generated, so it can seem like the assistant "didn't respond."

**Fix** — Option 1: Add the model to the allowlist:
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.4": { alias: "GPT" },
      },
    },
  },
}
```

**Fix** — Option 2: Clear the allowlist entirely:
```bash
openclaw config unset agents.defaults.models
```

**Fix** — Option 3: Pick a model from the allowed list:
```
/model list   # in chat
/model 2      # select by number
```

---

## Error: "All Models Failed"

**Symptom**: All providers are exhausted, assistant stops responding.

**Cause**: Primary model and all fallbacks have failed (auth errors, rate limits, or provider outage).

**Diagnosis**:
```bash
openclaw models status
openclaw status
openclaw logs --follow
```

**Fix**:
1. Check that API keys are valid in `openclaw models status`
2. Add additional fallback models:
   ```json5
   {
     agents: {
       defaults: {
         model: {
           primary: "anthropic/claude-sonnet-4-6",
           fallbacks: ["openai/gpt-5.4", "google/gemini-2.5-pro"],
         },
       },
     },
   }
   ```
3. Re-run onboarding to reset credentials: `openclaw onboard`

---

## Error: HTTP 429 — Anthropic Long Context Rate Limit

**Exact log message**:
```
HTTP 429: rate_limit_error: Extra usage is required for long context requests
```

**Cause**: The selected Anthropic model has `params.context1m: true` enabled, but the current credential is not eligible for long-context (1M token) requests.

**Diagnosis**:
```bash
openclaw logs --follow
openclaw models status
openclaw config get agents.defaults.models
```

Look for:
- Selected model has `params.context1m: true`
- Requests fail only on long sessions needing the 1M context beta path

**Fix** — Option 1: Disable `context1m` for the model:
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { context1m: false }
        },
      },
    },
  },
}
```

**Fix** — Option 2: Switch to an Anthropic API key that is eligible for long-context.

**Fix** — Option 3: Configure fallback models so runs continue when long-context requests are rejected.

---

## Error: Model Auth Failing (Invalid API Key)

**Symptom**: Model requests fail immediately with 401 or auth errors.

**Diagnosis**:
```bash
openclaw models status    # shows auth status per provider
```

**Fix**:
```bash
# Re-run onboarding to reset credentials
openclaw onboard

# Or set a specific provider key
openclaw config set providers.anthropic.apiKey "sk-ant-..."
```

---

## Error: `/model` Command Shows Empty List

**Symptom**: `/model list` in chat shows no models.

**Cause**: No models configured in `agents.defaults.models`, or all providers are unhealthy.

**Fix**:
```bash
openclaw models status
openclaw onboard   # set up provider + model
```

---

## Error: Model Switching Not Taking Effect

**Symptom**: `/model switch` command runs but agent still uses old model.

**Cause**: If a run is already active, OpenClaw marks the switch as pending and applies it at the next clean retry point (after the current run completes or tool activity finishes).

**Fix**: Wait for the current run to complete, then the new model takes effect automatically. Or abort the current run:
```
/abort
```

---

## Model Selection Priority (Reference)

OpenClaw selects models in this order:
1. **Primary** — `agents.defaults.model.primary`
2. **Fallbacks** — `agents.defaults.model.fallbacks` (in order)
3. **Provider auth failover** — happens inside a provider before moving to the next model

**Specialty models** (only used when primary can't handle the task):
- `agents.defaults.imageModel` — when primary can't accept images
- `agents.defaults.pdfModel` — used by the `pdf` tool; falls back to `imageModel`, then session default
- `agents.defaults.imageGenerationModel` — for `image_generate` tool
- `agents.defaults.musicGenerationModel` — for `music_generate` tool
- `agents.defaults.videoGenerationModel` — for `video_generate` tool

---

## Related Topics
- [connection-errors.md](connection-errors.md) — Network and channel errors
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Recommended models
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Failover configurations
- [../06-models/model-routing.md](../06-models/model-routing.md) — Routing logic

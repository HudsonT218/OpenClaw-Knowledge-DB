# Fireworks AI Provider

[Fireworks](https://fireworks.ai) exposes open-weight and routed models through an OpenAI-compatible API. OpenClaw includes a bundled Fireworks provider plugin.

## Provider details

| Field | Value |
|-------|-------|
| Provider prefix | `fireworks` |
| Auth env var | `FIREWORKS_API_KEY` |
| API style | OpenAI-compatible chat/completions |
| Base URL | `https://api.fireworks.ai/inference/v1` |
| Default model | `fireworks/accounts/fireworks/routers/kimi-k2p5-turbo` |

## Quick start

Set up Fireworks auth through onboarding:

```bash
openclaw onboard --auth-choice fireworks-api-key
```

This stores your Fireworks key in OpenClaw config and sets the Kimi K2.5 Turbo (Fire Pass) router as the default model.

## Non-interactive setup

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice fireworks-api-key \
  --fireworks-api-key "$FIREWORKS_API_KEY" \
  --skip-health \
  --accept-risk
```

## Environment note

If the Gateway runs as a daemon (launchd/systemd), ensure `FIREWORKS_API_KEY` is available to that process. A key in `~/.profile` will not help a daemon unless explicitly imported (e.g. via `~/.openclaw/.env`).

## Built-in catalog

| Model ref | Name | Input | Context | Max output | Notes |
|-----------|------|-------|---------|------------|-------|
| `fireworks/accounts/fireworks/routers/kimi-k2p5-turbo` | Kimi K2.5 Turbo (Fire Pass) | text, image | 256,000 | 256,000 | Default bundled starter model |

## Custom model IDs

OpenClaw accepts any dynamic Fireworks model or router ID. Prefix with `fireworks/` and use the exact ID shown in the Fireworks console:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "fireworks/accounts/fireworks/routers/kimi-k2p5-turbo",
      },
    },
  },
}
```

If Fireworks publishes a newer model (e.g. a fresh Qwen or Gemma release), switch to it directly via its Fireworks model ID without waiting for a bundled catalog update.

## Config snippet

```json5
{
  env: { FIREWORKS_API_KEY: "fw_..." },
  agents: {
    defaults: {
      model: {
        primary: "fireworks/accounts/fireworks/routers/kimi-k2p5-turbo",
      },
    },
  },
}
```

## See also

- [Providers reference](providers-reference.md)
- [Model routing](model-routing.md)
- [Provider authentication](provider-authentication.md)

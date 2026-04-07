# xAI Provider

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/xai.md (2026-04-07)

---

## Overview

xAI builds the **Grok** model family. OpenClaw includes a bundled xAI provider plugin for accessing Grok models via the xAI API.

**Current models (as of 2026-04):**
- `xai/grok-4` — most capable
- `xai/grok-4-fast` — faster Grok 4 variant
- `xai/grok-3` — standard capability
- `xai/grok-code-fast-1` — optimized for coding tasks
- `xai/grok-4.20-multi-agent-experimental-beta-0304` — **not supported** via normal provider path (API incompatibility)

---

## Authentication

**Auth is API-key only.** There is no xAI OAuth/device-code flow in OpenClaw yet.

### CLI setup

```bash
openclaw onboard --auth-choice xai-api-key
# or non-interactive
openclaw onboard --xai-api-key "$XAI_API_KEY"
```

### Manual config

```json5
{
  env: { XAI_API_KEY: "xai-..." },
  agents: { defaults: { model: { primary: "xai/grok-4" } } },
}
```

Obtain an xAI API key from [console.x.ai](https://console.x.ai).

---

## Fast-Mode Variants

Fast-mode model variants automatically rewrite requests to use optimized versions of base models. Setting `/fast on` in a session routes to the fast variant where available.

---

## Supported Features

| Feature | Supported |
|---------|-----------|
| Chat / text generation | Yes |
| Web search (`x_search`) | Yes |
| Image generation | Yes — `grok-imagine` models |
| Video generation | Yes — `grok-imagine-video` |
| Remote code execution | Yes |
| Streaming | Yes |
| Tool calling | Yes |

### Web Search

xAI's `x_search` integration is powered by xAI infrastructure. Enable in a session with `/search on` or configure in system prompt.

### Image Generation

Grok image models support text-to-image creation. Use the `/imagine` command or image generation tool.

### Video Generation

`grok-imagine-video` enables video generation. Results are returned as video attachment links.

---

## Technical Notes

- OpenClaw applies xAI-specific API compatibility fixes automatically.
- Defaults to `tool_stream: true` for native requests. Can be disabled via plugin config if needed.
- The `grok-4.20-multi-agent-experimental-beta-0304` multi-agent experimental model requires a different API path and is **not available** through the standard xAI provider in OpenClaw.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / invalid API key | Verify `XAI_API_KEY` is set correctly. Run `openclaw models status` to check auth profile. |
| Model not found | Check `openclaw models list xai/` for available models. xAI's catalog updates regularly. |
| Video generation fails | Confirm your xAI plan includes media generation entitlements. |
| `grok-4.20-multi-agent-experimental-beta-0304` errors | This model is not supported on the standard xAI provider path. Use a compatible Grok model instead. |

# xAI Provider

**Last Updated**: 2026-04-07 (Session 47 — image-capable models noted; added known limits)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/xai.md (2026-04-07)

---

## Overview

xAI builds the **Grok** model family. OpenClaw includes a bundled xAI provider plugin using the xAI Responses API. The same `XAI_API_KEY` also powers Grok-backed `web_search`, `x_search`, and remote `code_execution`.

**Current bundled model catalog:**
- `xai/grok-3`, `xai/grok-3-fast`, `xai/grok-3-mini`, `xai/grok-3-mini-fast`
- `xai/grok-4`, `xai/grok-4-0709`
- `xai/grok-4-fast`, `xai/grok-4-fast-non-reasoning`
- `xai/grok-4-1-fast`, `xai/grok-4-1-fast-non-reasoning`
- `xai/grok-4.20-beta-latest-reasoning`, `xai/grok-4.20-beta-latest-non-reasoning`
- `xai/grok-code-fast-1`

The plugin also forward-resolves newer `grok-4*` and `grok-code-fast*` IDs when they follow the same API shape.

**Image-capable models:** `grok-4-fast`, `grok-4-1-fast`, and the `grok-4.20-beta-*` variants are the current image-capable Grok refs in the bundled catalog.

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

Setting `/fast on` (or `agents.defaults.models["xai/<model>"].params.fastMode: true`) rewrites model IDs automatically:

| When using | Routes to |
|-----------|-----------|
| `grok-3` | `grok-3-fast` |
| `grok-3-mini` | `grok-3-mini-fast` |
| `grok-4` | `grok-4-fast` |
| `grok-4-0709` | `grok-4-fast` |

### Legacy aliases

Some legacy model IDs normalize to current bundled IDs:
- `grok-4-fast-reasoning` → `grok-4-fast`
- `grok-4-1-fast-reasoning` → `grok-4-1-fast`
- `grok-4.20-reasoning` → `grok-4.20-beta-latest-reasoning`
- `grok-4.20-non-reasoning` → `grok-4.20-beta-latest-non-reasoning`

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

`grok-imagine-video` enables video generation via the shared `video_generate` tool. Supports text-to-video, image-to-video, and remote video edit/extend flows. Supports `aspectRatio` and `resolution` parameters. Note: local video buffers are not accepted — use remote `http(s)` URLs for video-reference/edit inputs.

To set xAI as the default video provider:

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "xai/grok-imagine-video",
      },
    },
  },
}
```

---

## Technical Notes

- OpenClaw now uses the xAI Responses API as the bundled xAI transport.
- Defaults to `tool_stream: true` for native requests. Can be disabled via plugin config if needed.
- If you store an xAI key under `plugins.entries.xai.config.webSearch.apiKey`, the bundled xAI model provider reuses it as a fallback.
- `code_execution` tuning lives under `plugins.entries.xai.config.codeExecution`.

---

## Known Limits

- Auth is API-key only. There is no xAI OAuth/device-code flow in OpenClaw yet.
- `grok-4.20-multi-agent-experimental-beta-0304` is **not supported** on the normal xAI provider path — it requires a different upstream API surface than the standard OpenClaw xAI transport.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / invalid API key | Verify `XAI_API_KEY` is set correctly. Run `openclaw models status` to check auth profile. |
| Model not found | Check `openclaw models list xai/` for available models. xAI's catalog updates regularly. |
| Video generation fails | Confirm your xAI plan includes media generation entitlements. |
| Legacy `grok-4.20-*` model IDs | Use the canonical IDs: `grok-4.20-beta-latest-reasoning` or `grok-4.20-beta-latest-non-reasoning` (or their aliases work automatically). |

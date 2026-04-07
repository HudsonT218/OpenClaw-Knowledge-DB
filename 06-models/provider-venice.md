# Venice AI Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/venice.md (2026-04-07)

---

## Overview

Venice AI offers privacy-focused inference with two modes: fully **private** (no logging, no storage) and **anonymized** (proxied through Venice with metadata stripped before reaching upstream providers). Venice also provides access to uncensored open-source models.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `venice` |
| Auth env var | `VENICE_API_KEY` |
| API style | OpenAI `/v1` compatible |
| Pricing | Credit-based (via venice.ai) |

---

## CLI Setup

```bash
# Interactive
openclaw onboard --auth-choice venice-api-key

# Or set directly
export VENICE_API_KEY="your-key-from-venice.ai"
openclaw models set venice/kimi-k2.5
```

---

## Config Snippet

```json5
{
  env: { VENICE_API_KEY: "your-key" },
  agents: {
    defaults: {
      model: { primary: "venice/kimi-k2.5" },
    },
  },
}
```

---

## Privacy Modes

| Mode | Description | Logging |
|------|-------------|---------|
| **Private** | Fully ephemeral; prompts/responses never stored | None |
| **Anonymized** | Metadata stripped before reaching OpenAI/Claude/Gemini/Grok | Minimal (Venice routing only) |

---

## Model Catalog (41 total)

### Private Models (26)

Open-source models with full privacy:

| Category | Examples |
|----------|----------|
| Reasoning | Kimi K2.5, DeepSeek-R1 variants |
| General | Qwen3 variants, Llama 3.x |
| Coding | DeepSeek Coder variants |
| Uncensored | Various open-weight uncensored models |

### Anonymized Proxied Models (15)

Proprietary models routed anonymously through Venice:

| Provider | Models |
|----------|--------|
| Anthropic | Claude Opus, Claude Sonnet |
| OpenAI | GPT-4 variants |
| Google | Gemini variants |
| xAI | Grok variants |

---

## Feature Matrix

| Feature | Private | Anonymized |
|---------|---------|------------|
| Streaming | ✓ | ✓ |
| Function calling | Model-dependent | Model-dependent |
| Vision/multimodal | Model-dependent | Model-dependent |
| Added latency | ~0ms | ~10–50ms |

---

## Notes

- Billing routes through Venice credits, not individual provider accounts.
- The anonymized proxy adds 10–50ms latency compared to direct API access.
- Get your API key from venice.ai.
- All endpoints follow OpenAI `/v1` compatibility.

---

## See Also

- [Providers Reference](providers-reference.md)
- [OpenRouter Provider](provider-openrouter.md) — another multi-provider gateway
- [Provider Authentication](provider-authentication.md)

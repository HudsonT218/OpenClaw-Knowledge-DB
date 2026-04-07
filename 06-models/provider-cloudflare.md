# Cloudflare AI Gateway Provider

**Last Updated**: 2026-04-07 (Session 46 — corrected non-interactive flag names)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/cloudflare-ai-gateway.md (2026-04-07)

---

## Overview

Cloudflare AI Gateway sits in front of provider APIs and adds analytics, caching, and controls. OpenClaw's `cloudflare-ai-gateway` provider routes Anthropic-compatible requests through your Cloudflare AI Gateway endpoint.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `cloudflare-ai-gateway` |
| Auth env var | `CLOUDFLARE_AI_GATEWAY_API_KEY` |
| API style | Anthropic Messages compatible |
| Base URL | `https://gateway.ai.cloudflare.com/v1/<account_id>/<gateway_id>/anthropic` |
| Default model | `cloudflare-ai-gateway/claude-sonnet-4-5` |

---

## CLI Setup

Interactive:

```bash
openclaw onboard --auth-choice cloudflare-ai-gateway-api-key
```

Non-interactive:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice cloudflare-ai-gateway-api-key \
  --cloudflare-ai-gateway-account-id "YOUR_ACCOUNT_ID" \
  --cloudflare-ai-gateway-gateway-id "YOUR_GATEWAY_ID" \
  --cloudflare-ai-gateway-api-key "YOUR_ANTHROPIC_KEY"
```

---

## Config Snippet

```json5
{
  env: { CLOUDFLARE_AI_GATEWAY_API_KEY: "sk-ant-..." },
  models: {
    providers: {
      "cloudflare-ai-gateway": {
        baseUrl: "https://gateway.ai.cloudflare.com/v1/ACCOUNT_ID/GATEWAY_ID/anthropic",
      },
    },
  },
  agents: {
    defaults: {
      model: { primary: "cloudflare-ai-gateway/claude-sonnet-4-5" },
    },
  },
}
```

---

## Authenticated Gateways

If your Cloudflare AI Gateway requires authentication, add the `cf-aig-authorization` header:

```json5
{
  models: {
    providers: {
      "cloudflare-ai-gateway": {
        headers: {
          "cf-aig-authorization": "Bearer YOUR_CF_TOKEN",
        },
      },
    },
  },
}
```

---

## Notes

- The underlying API key is your Anthropic (or other provider) key — Cloudflare proxies the request.
- Analytics, caching, and rate limiting are configured in the Cloudflare AI Gateway dashboard, not in OpenClaw.
- The endpoint path ends in `/anthropic` for Anthropic model routing; other provider paths are available in Cloudflare's docs.
- For daemon deployments, ensure `CLOUDFLARE_AI_GATEWAY_API_KEY` is set in `~/.openclaw/.env`.

---

## See Also

- [Anthropic Provider](provider-anthropic.md)
- [LiteLLM Provider](provider-litellm.md) — alternative proxy approach
- [Providers Reference](providers-reference.md)

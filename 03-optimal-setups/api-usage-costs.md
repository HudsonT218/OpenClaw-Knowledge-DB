# API Usage and Costs

**Last Updated**: 2026-04-07 (Session 39)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/api-usage-costs.md

---

## Overview

This document lists features that can invoke API keys and where their costs show up. Focus is on OpenClaw features that generate provider usage or paid API calls.

---

## Where Costs Show Up

### In-Chat Cost Commands

| Command | What It Shows |
|---------|--------------|
| `/status` | Current session model, context usage, last response tokens; estimated cost (API-key auth only) |
| `/usage full` | Appends usage footer to every reply, including estimated cost (API-key only) |
| `/usage tokens` | Shows tokens only; subscription-style OAuth/token flows hide dollar cost |

> **Note:** Anthropic does not expose a per-message dollar estimate, so `/usage full` cannot show cost for Claude via Claude CLI.

### CLI Usage Windows

| Command | What It Shows |
|---------|--------------|
| `openclaw status --usage` | Provider usage windows (quota snapshots, not per-message costs) |
| `openclaw channels list` | Provider usage windows |

Human output is normalized to `X% left` across providers.

**Providers with usage window support:**
- Anthropic
- GitHub Copilot
- Gemini CLI
- OpenAI Codex
- MiniMax
- Xiaomi
- z.ai

---

## Features That Can Spend API Keys

### 1. Core Model Responses (Primary Cost Driver)

Every reply or tool call uses the **current model provider**. This is the primary source of usage and cost.

Includes subscription-style hosted providers that still bill outside OpenClaw's local UI:
- OpenAI Codex
- Alibaba Cloud Model Studio Coding Plan
- MiniMax Coding Plan
- Z.AI / GLM Coding Plan
- Anthropic's OpenClaw Claude-login path with **Extra Usage** enabled

### 2. Media Understanding (Audio/Image/Video)

Inbound media can be summarized/transcribed before the reply runs:

| Media Type | Providers |
|-----------|---------|
| Audio | OpenAI / Groq / Deepgram / Google / Mistral |
| Image | OpenAI / OpenRouter / Anthropic / Google / MiniMax / Moonshot / Qwen / Z.AI |
| Video | Google / Qwen / Moonshot |

### 3. Image and Video Generation

| Feature | Providers |
|---------|---------|
| Image generation | OpenAI / Google / fal / MiniMax |
| Video generation | Qwen |

### 4. Memory Embeddings and Semantic Search

Uses **embedding APIs** when configured for remote providers:

| Provider Config | Billing |
|----------------|---------|
| `memorySearch.provider = "openai"` | OpenAI embeddings |
| `memorySearch.provider = "gemini"` | Gemini embeddings |
| `memorySearch.provider = "voyage"` | Voyage embeddings |
| `memorySearch.provider = "mistral"` | Mistral embeddings |
| `memorySearch.provider = "ollama"` | Ollama (local — typically no API billing) |
| `memorySearch.provider = "local"` | No API usage |

### 5. Web Search Tool

`web_search` may incur usage charges depending on your provider. All web search providers now use `plugins.entries.<name>.config.webSearch.*` as the preferred config path (legacy `tools.web.search.*` still works via compatibility shim but is not the recommended surface):

| Provider | Auth | Notes |
|---------|------|-------|
| Brave Search | `BRAVE_API_KEY` or `plugins.entries.brave.config.webSearch.apiKey` | Free tier: $5/month (1,000 requests). Set usage limit in Brave Dashboard to avoid charges. |
| Exa | `EXA_API_KEY` or `plugins.entries.exa.config.webSearch.apiKey` | Paid API |
| Firecrawl (search) | `FIRECRAWL_API_KEY` or `plugins.entries.firecrawl.config.webSearch.apiKey` | Paid API |
| Gemini (Google Search) | `GEMINI_API_KEY` or `plugins.entries.google.config.webSearch.apiKey` | Paid API |
| Grok (xAI) | `XAI_API_KEY` or `plugins.entries.xai.config.webSearch.apiKey` | Paid API |
| Kimi (Moonshot) | `KIMI_API_KEY`, `MOONSHOT_API_KEY`, or `plugins.entries.moonshot.config.webSearch.apiKey` | Paid API |
| MiniMax Search | `MINIMAX_CODE_PLAN_KEY`, `MINIMAX_CODING_API_KEY`, `MINIMAX_API_KEY`, or `plugins.entries.minimax.config.webSearch.apiKey` | Paid API |
| Perplexity | `PERPLEXITY_API_KEY`, `OPENROUTER_API_KEY` (Sonar compat), or `plugins.entries.perplexity.config.webSearch.apiKey` | Native Search API (`pplx-`) returns structured results; OpenRouter key (`sk-or-`) returns AI-synthesized answers |
| Tavily | `TAVILY_API_KEY` or `plugins.entries.tavily.config.webSearch.apiKey` | Paid API |
| DuckDuckGo | None | Key-free fallback (unofficial, HTML-based) |
| SearXNG | `SEARXNG_BASE_URL` or `plugins.entries.searxng.config.webSearch.baseUrl` | Self-hosted; no hosted API billing |
| Ollama Web Search | None by default | Key-free; requires reachable Ollama host + `ollama signin`; can reuse Ollama bearer auth when the host requires it |

### 6. Web Fetch Tool (Firecrawl)

`web_fetch` calls **Firecrawl** when an API key is present. If Firecrawl is not configured, falls back to direct fetch + readability (no paid API).

Key: `FIRECRAWL_API_KEY` or `plugins.entries.firecrawl.config.webFetch.apiKey`

### 7. Compaction Safeguard Summarization

The compaction safeguard can summarize session history using the **current model**, which invokes provider APIs when it runs.

### 8. Model Scan / Probe

`openclaw models scan` can probe OpenRouter models and uses `OPENROUTER_API_KEY` when probing is enabled.

### 9. Talk Mode (Speech)

Talk mode can invoke **ElevenLabs** when configured:
- `ELEVENLABS_API_KEY` or `talk.providers.elevenlabs.apiKey`

### 10. Skills (Third-Party APIs)

Skills can store `apiKey` in `skills.entries.<name>.apiKey`. If a skill uses that key for external APIs, it can incur costs according to the skill's provider.

---

## How Keys Are Discovered

OpenClaw picks up credentials from (in order):

1. **Auth profiles** (per-agent, stored in `auth-profiles.json`)
2. **Environment variables** (e.g. `OPENAI_API_KEY`, `BRAVE_API_KEY`, `FIRECRAWL_API_KEY`)
3. **Config** (`models.providers.*.apiKey`, `plugins.entries.*.config.webSearch.apiKey`)
4. **Skills** (`skills.entries.<name>.apiKey`)

---

## Cost Reduction Tips

- Use free/self-hosted providers for web search (DuckDuckGo, SearXNG, local Ollama) to eliminate search API costs
- Set `memorySearch.provider = "local"` for zero embedding costs
- Enable [Session Pruning](../05-memory-optimization/session-pruning.md) for Anthropic profiles to reduce cache-write costs
- Use [Prompt Caching](../05-memory-optimization/prompt-caching.md) to reduce input token costs on long contexts
- Use `/usage tokens` instead of `/usage full` to avoid visible cost tracking overhead

---

## Related Documents

- [Token Use](../05-memory-optimization/token-use.md)
- [Prompt Caching](../05-memory-optimization/prompt-caching.md)
- [Session Pruning](../05-memory-optimization/session-pruning.md)
- [Providers Reference](../06-models/providers-reference.md)
- [Web Search Guide](web-search-guide.md)

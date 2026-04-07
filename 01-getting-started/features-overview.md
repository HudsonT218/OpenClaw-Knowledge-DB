# Features Overview

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/features.md

## Overview

OpenClaw is a self-hosted personal AI gateway that connects to dozens of chat channels and model providers. This page summarizes the full feature set.

---

## Highlights

| Feature | Description |
|---------|-------------|
| **Channels** | Discord, iMessage, Signal, Slack, Telegram, WhatsApp, WebChat, and more with a single Gateway |
| **Plugins** | Bundled plugins add Matrix, Nextcloud Talk, Nostr, Twitch, Zalo, and more |
| **Routing** | Multi-agent routing with isolated sessions |
| **Media** | Images, audio, video, documents, and image/video generation |
| **Apps and UI** | Web Control UI and macOS companion app |
| **Mobile nodes** | iOS and Android nodes with pairing, voice/chat, and rich device commands |

---

## Full Feature List

### Channels

**Built-in channels:**
- Discord, Google Chat, iMessage (legacy), IRC, Signal, Slack, Telegram, WebChat, WhatsApp

**Bundled plugin channels:**
- BlueBubbles for iMessage, Feishu, LINE, Matrix, Mattermost, Microsoft Teams, Nextcloud Talk, Nostr, QQ Bot, Synology Chat, Tlon, Twitch, Zalo, Zalo Personal

**Optional separately-installed channel plugins:**
- Voice Call, WeChat (third-party), and other community packages

**Group and DM features:**
- Group chat support with mention-based activation
- DM safety with allowlists and pairing

### Agent

- Embedded agent runtime with tool streaming
- Multi-agent routing with isolated sessions per workspace or sender
- Sessions: direct chats collapse into shared `main`; groups are isolated
- Streaming and chunking for long responses

### Auth and Providers

- 35+ model providers (Anthropic, OpenAI, Google, and more)
- Subscription auth via OAuth (e.g. OpenAI Codex)
- Custom and self-hosted provider support (vLLM, SGLang, Ollama, and any OpenAI-compatible or Anthropic-compatible endpoint)

### Media

- Images, audio, video, and documents in and out
- Shared image generation and video generation capability surfaces
- Voice note transcription
- Text-to-speech with multiple providers (ElevenLabs, Microsoft, MiniMax, OpenAI)

### Media Generation Providers

| Capability | Providers |
|------------|-----------|
| Image generation | ComfyUI, fal, Google, MiniMax, OpenAI, Vydra |
| Video generation | Alibaba, BytePlus, ComfyUI, fal, Google, MiniMax, OpenAI, Qwen, Runway, Together, Vydra, xAI |
| Music generation | ComfyUI, Google, MiniMax |

### Apps and Interfaces

- WebChat and browser Control UI
- macOS menu bar companion app
- iOS node with pairing, Canvas, camera, screen recording, location, and voice
- Android node with pairing, chat, voice, Canvas, camera, and device commands

### Tools and Automation

- Browser automation, exec tool, sandboxing
- Web search: Brave, DuckDuckGo, Exa, Firecrawl, Gemini, Grok, Kimi, MiniMax Search, Ollama Web Search, Perplexity, SearXNG, Tavily
- Cron jobs and heartbeat scheduling
- Skills, plugins, and workflow pipelines (Lobster)

---

## Related Docs

- [Architecture Overview](architecture-overview.md) — gateway components and wire protocol
- [Channel Configuration](channel-configuration.md) — setting up channels
- [Media Overview](../03-optimal-setups/media-overview.md) — media capabilities in detail
- [Search Providers Reference](../03-optimal-setups/search-providers-reference.md) — all web search providers

# Ollama Provider

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/ollama.md (2026-04-07)

---

## Overview

Ollama runs open-source LLMs locally on your hardware. OpenClaw integrates with Ollama's **native API** (not the OpenAI-compatible `/v1` endpoint), supporting streaming, tool calling, and model auto-discovery.

**Key benefit:** Zero-cost local inference. No external API calls, no usage fees.

> **Critical Warning:** Do **not** use the `/v1` OpenAI-compatible URL with OpenClaw. This **breaks tool calling**. Always use the native Ollama API URL (e.g., `http://localhost:11434` without `/v1`).

---

## Prerequisites

- Ollama installed and running on the host: [ollama.com/download](https://ollama.com/download)
- At least one model pulled: `ollama pull llama3.3`
- OpenClaw gateway running on the same host (or network-accessible remote Ollama)

---

## Quick Setup

```bash
openclaw onboard
# Select: Ollama (local)
```

Or non-interactive:

```bash
openclaw onboard --auth-choice ollama --ollama-base-url "http://localhost:11434"
```

---

## Manual Config

```json5
{
  plugins: {
    entries: {
      ollama: {
        config: {
          baseUrl: "http://localhost:11434",  // native API URL — no /v1
        }
      }
    }
  },
  agents: {
    defaults: {
      model: { primary: "ollama/llama3.3" }
    }
  }
}
```

---

## Model Auto-Discovery

OpenClaw auto-discovers locally available models via Ollama's `/api/tags` endpoint. Run to check:

```bash
openclaw models list ollama/
```

If a model doesn't appear, pull it first:

```bash
ollama pull llama3.3
```

---

## Reasoning Model Support

OpenClaw automatically identifies reasoning/thinking models by checking if the model name contains:
- `r1`
- `reasoning`
- `think`

These models get appropriate thinking-level handling in the agent loop.

---

## Remote Ollama Support

For Ollama running on a remote host (e.g., a home server), specify the base URL with the remote address:

```json5
{
  plugins: {
    entries: {
      ollama: {
        config: {
          baseUrl: "http://192.168.1.100:11434",
        }
      }
    }
  }
}
```

> **Security note:** Ollama by default listens on `127.0.0.1`. To expose it on the network, set `OLLAMA_HOST=0.0.0.0` and secure access with a firewall or VPN (e.g., Tailscale).

---

## Cloud Model Access

OpenClaw's Ollama integration also supports cloud model access through Ollama Web Search integration for hybrid local+cloud setups.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| "Connection refused" | Verify Ollama is running: `curl http://localhost:11434/api/tags` |
| Models not appearing in list | Pull the model first: `ollama pull <model-name>` |
| Tool calling broken | Ensure you're using the native API URL — **not** `http://localhost:11434/v1` |
| Slow inference | Ensure GPU layers are being used: check `ollama ps` for GPU utilization |
| Remote Ollama unreachable | Set `OLLAMA_HOST=0.0.0.0` on the remote host and check firewall rules |

# NVIDIA Provider

NVIDIA provides an OpenAI-compatible API at `https://integrate.api.nvidia.com/v1` for Nemotron and NeMo models. Authenticate with an API key from [NVIDIA NGC](https://catalog.ngc.nvidia.com/).

## Provider details

| Field | Value |
|-------|-------|
| Provider prefix | `nvidia` |
| Auth env var | `NVIDIA_API_KEY` |
| API style | OpenAI-compatible (`/v1`) |
| Base URL | `https://integrate.api.nvidia.com/v1` |

## CLI setup

Export the key, then set an NVIDIA model:

```bash
export NVIDIA_API_KEY="nvapi-..."
openclaw onboard --auth-choice skip
openclaw models set nvidia/nvidia/llama-3.1-nemotron-70b-instruct
```

> **Note:** Avoid passing `--token` — it lands in shell history and `ps` output. Prefer the env var or `~/.openclaw/.env`.

## Config snippet

```json5
{
  env: { NVIDIA_API_KEY: "nvapi-..." },
  models: {
    providers: {
      nvidia: {
        baseUrl: "https://integrate.api.nvidia.com/v1",
        api: "openai-completions",
      },
    },
  },
  agents: {
    defaults: {
      model: { primary: "nvidia/nvidia/llama-3.1-nemotron-70b-instruct" },
    },
  },
}
```

## Built-in catalog

| Model ref | Name | Context | Max output |
|-----------|------|---------|------------|
| `nvidia/nvidia/llama-3.1-nemotron-70b-instruct` | NVIDIA Llama 3.1 Nemotron 70B Instruct | 131,072 | 4,096 |
| `nvidia/meta/llama-3.3-70b-instruct` | Meta Llama 3.3 70B Instruct | 131,072 | 4,096 |
| `nvidia/nvidia/mistral-nemo-minitron-8b-8k-instruct` | NVIDIA Mistral NeMo Minitron 8B Instruct | 8,192 | 2,048 |

## Notes

- Provider auto-enables when `NVIDIA_API_KEY` is set.
- The bundled catalog is static; costs default to `0` in source.
- Uses OpenAI-compatible `/v1` endpoint — same configuration pattern as other OpenAI-compat providers.
- Get your API key from [NVIDIA NGC Catalog](https://catalog.ngc.nvidia.com/).

## See also

- [Providers reference](providers-reference.md)
- [Model routing](model-routing.md)
- [Provider authentication](provider-authentication.md)

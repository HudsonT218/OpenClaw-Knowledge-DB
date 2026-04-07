# LLM Task Tool

**Last Updated**: 2026-04-07 (Session 29 — new doc from official llm-task reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/llm-task.md

## Overview

`llm-task` is an optional OpenClaw plugin that executes JSON-only LLM requests with structured output validation. It's designed for deterministic, schema-validated LLM steps inside [Lobster workflows](lobster-workflows.md) or standalone agent tasks.

Unlike the main agent (which streams, uses tools, and maintains conversation context), `llm-task` makes a single LLM call and returns a validated JSON object.

---

## Enabling

`llm-task` is an optional plugin. Enable it and allowlist the tool for the relevant agent:

```json5
{
  plugins: {
    entries: {
      "llm-task": {
        enabled: true,
      },
    },
  },
  agents: {
    defaults: {
      tools: {
        allowed: ["llm_task"],
      },
    },
  },
}
```

---

## Plugin Configuration

```json5
{
  plugins: {
    entries: {
      "llm-task": {
        config: {
          defaultProvider: "openai-codex",    // optional
          defaultModel: "gpt-5.4",            // optional
          defaultAuthProfileId: "my-key",     // optional
          allowedModels: [                    // optional allowlist
            "anthropic/claude-sonnet-4-6",
            "openai/gpt-5.4",
          ],
          maxTokens: 4096,                    // optional output limit
          timeoutMs: 30000,                   // optional timeout
        },
      },
    },
  },
}
```

---

## Tool Parameters

When called by the agent, `llm_task` accepts:

| Parameter | Required | Description |
|-----------|---------|-------------|
| `prompt` | Yes | Task instruction string |
| `input` | No | Any data structure to process |
| `schema` | No | JSON Schema for output validation |
| `provider` | No | Override default provider |
| `model` | No | Override default model |
| `thinking` | No | Enable extended thinking |
| `authProfileId` | No | Override auth profile |
| `temperature` | No | Sampling temperature |
| `maxTokens` | No | Output token limit override |
| `timeoutMs` | No | Request timeout override |

---

## Output Format

Returns a `details.json` containing parsed JSON. If a `schema` is provided, the output is validated against it before being returned to the agent.

---

## Lobster Workflow Integration

`llm-task` is the recommended tool for JSON-only LLM steps inside [Lobster workflows](lobster-workflows.md):

```bash
openclaw.invoke --tool llm-task --action json --args-json '{
  "prompt": "Classify the intent of this email and draft a reply",
  "input": { "subject": "Invoice #1234 is overdue", "body": "..." },
  "schema": {
    "type": "object",
    "properties": {
      "intent": { "type": "string" },
      "draftReply": { "type": "string" }
    },
    "required": ["intent", "draftReply"]
  }
}'
```

---

## Security Model

- Enforces **JSON-only output** — no freeform text
- Does **not** expose tool list to the LLM
- Treats LLM output as **untrusted** until schema-validated
- `allowedModels` restricts which provider/model pairs can be called
- Consequential operations should be gated behind approval steps

---

## Related Topics
- [lobster-workflows.md](lobster-workflows.md) — Lobster workflow orchestration
- [agent-loop.md](agent-loop.md) — Main agent execution loop
- [subagents-guide.md](../06-models/subagents-guide.md) — Multi-agent spawning

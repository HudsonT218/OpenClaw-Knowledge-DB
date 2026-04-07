# Code Execution Tool (xAI Remote Sandbox)

**Last Updated**: 2026-04-07 (Session 9 — code execution tool reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/code-execution

---

## Overview

`code_execution` runs sandboxed remote Python analysis on xAI's Responses API. This is **different** from the local `exec` tool:

| Tool | Where it runs | What for |
|------|---------------|----------|
| `exec` | Your machine or node | Shell commands, local files, your repo |
| `code_execution` | xAI's remote sandbox | Calculations, tabulation, quick stats, data analysis |

---

## Setup

You need an xAI API key. Either of these will work:

- `XAI_API_KEY` environment variable
- `plugins.entries.xai.config.webSearch.apiKey` in config

```json5
{
  plugins: {
    entries: {
      xai: {
        config: {
          webSearch: {
            apiKey: "xai-...",
          },
          codeExecution: {
            enabled: true,
            model: "grok-4-1-fast",
            maxTurns: 2,
            timeoutSeconds: 30,
          },
        },
      },
    },
  },
}
```

---

## How To Use It

Ask naturally and make the analysis intent explicit:

```
Use code_execution to calculate the 7-day moving average for these numbers: ...
```

```
Use x_search to find posts mentioning OpenClaw this week,
then use code_execution to count them by day.
```

```
Use web_search to gather the latest AI benchmark numbers,
then use code_execution to compare percent changes.
```

The tool takes a single `task` parameter internally — the agent should send the full analysis request and any inline data in one prompt.

---

## Limits

- This is **remote xAI execution**, not local process execution.
- Treat as **ephemeral analysis**, not a persistent notebook.
- No access to local files or workspace.
- For fresh X/Twitter data, use `x_search` first, then pipe results to `code_execution`.

---

## Good Use Cases

- Mathematical calculations and statistical analysis
- Tabulating data returned by `x_search` or `web_search`
- Quick comparisons (e.g., percent changes between benchmark numbers)
- Chart-style analysis

## Bad Use Cases (use `exec` instead)

- Running shell commands
- Reading/writing local files
- Interacting with your repository
- Controlling paired devices

---

## Related

- [Exec Tool and Approvals](../04-security/exec-tool-and-approvals.md) — local exec
- [Tools Reference](tools-reference.md) — all built-in tools
- [Providers Reference](../06-models/providers-reference.md) — xAI provider config

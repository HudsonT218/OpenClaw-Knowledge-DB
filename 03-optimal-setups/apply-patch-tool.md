# apply_patch Tool

**Last Updated**: 2026-04-07 (Session 9 — apply_patch tool reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/apply-patch

---

## Overview

`apply_patch` applies file changes using a structured patch format. It is ideal for multi-file or multi-hunk edits where a single `edit` call would be brittle. The tool accepts a single `input` string that wraps one or more file operations.

`apply_patch` is a subtool of `exec` — its config lives under `tools.exec`.

---

## Patch Format

```
*** Begin Patch
*** Add File: path/to/file.txt
+line 1
+line 2
*** Update File: src/app.ts
@@
-old line
+new line
*** Delete File: obsolete.txt
*** End Patch
```

**Supported operations:**
- `*** Add File: <path>` — create a new file
- `*** Update File: <path>` — modify an existing file using diff hunks
- `*** Delete File: <path>` — delete a file
- `*** Move to: <newpath>` — rename a file (used inside an `*** Update File:` block)
- `*** End of File` — mark an EOF-only insert when needed

---

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `input` | Yes | Full patch contents including `*** Begin Patch` and `*** End Patch` |

---

## Example

```json
{
  "tool": "apply_patch",
  "input": "*** Begin Patch\n*** Update File: src/index.ts\n@@\n-const foo = 1\n+const foo = 2\n*** End Patch"
}
```

---

## Configuration

All config lives under `tools.exec`:

```json5
{
  tools: {
    exec: {
      applyPatch: {
        workspaceOnly: true,     // default: true (workspace-contained)
        enabled: true,           // set false to disable apply_patch entirely
        allowModels: ["openai"], // optional: gate by model prefix
      },
    },
  },
}
```

**Key config notes:**
- `workspaceOnly: true` (default) — `apply_patch` cannot write/delete outside the workspace directory.
- `workspaceOnly: false` — allows writing/deleting outside workspace. Set intentionally.
- `enabled: false` — disables the tool entirely.
- `allowModels` — optionally gate availability to specific model providers.
- Available by default for **OpenAI and OpenAI Codex** models.

---

## Patch Path Rules

- Relative paths are resolved from the workspace directory.
- Absolute paths are supported.
- In workspace-only mode, paths outside the workspace root are rejected.

---

## When to Use apply_patch vs exec

| Scenario | Use |
|----------|-----|
| Multi-file changes | `apply_patch` |
| Multi-hunk edits within one file | `apply_patch` |
| Precise diff-style updates | `apply_patch` |
| Running shell commands | `exec` |
| Single-location text replacement | `edit` tool |

---

## Related

- [Exec Tool and Approvals](../04-security/exec-tool-and-approvals.md) — parent tool and approval flow
- [Tools Reference](tools-reference.md) — all built-in tools overview

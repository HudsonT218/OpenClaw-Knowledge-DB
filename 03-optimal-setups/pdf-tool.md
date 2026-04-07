# PDF Tool

**Last Updated**: 2026-04-07 (Session 9 — PDF tool reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/pdf

---

## Overview

The `pdf` tool analyzes one or more PDF documents and returns text. It supports two execution modes: native (for Anthropic and Google models) and extraction fallback (for all other providers).

**Quick facts:**
- Native provider mode for Anthropic and Google — sends raw PDF bytes directly to provider APIs.
- Extraction fallback mode for all other providers — extracts text first, then renders page images if needed.
- Supports single (`pdf`) or multi (`pdfs`) input, max 10 PDFs per call.

---

## Availability

The `pdf` tool is only registered when OpenClaw can resolve a PDF-capable model config. Resolution order:

1. `agents.defaults.pdfModel`
2. Fallback to `agents.defaults.imageModel`
3. Fallback to the agent's resolved session/default model
4. If native-PDF providers are auth-backed, prefer them ahead of generic image fallback candidates

If no usable model can be resolved, the `pdf` tool is **not exposed**.

**Native PDF providers:** Currently only **Anthropic** and **Google**.

---

## Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pdf` | `string` | One PDF path or URL |
| `pdfs` | `string[]` | Multiple PDF paths or URLs, up to 10 total |
| `prompt` | `string` | Analysis prompt (default: `"Analyze this PDF document."`) |
| `pages` | `string` | Page filter like `1-5` or `1,3,7-9` |
| `model` | `string` | Optional model override (`provider/model`) |
| `maxBytesMb` | `number` | Per-PDF size cap in MB (default: `agents.defaults.pdfMaxBytesMb` or `10`) |

**Notes:**
- `pdf` and `pdfs` are merged and deduplicated before loading.
- `pages` is 1-based, deduped, sorted, and clamped to configured max pages.
- `pages` is **not** supported in native provider mode — use it with fallback providers only.

---

## Supported PDF References

- Local file path (including `~` expansion)
- `file://` URL
- `http://` and `https://` URL

**Not supported:** Other URI schemes (e.g., `ftp://`) — rejected with `unsupported_pdf_reference`.
**In sandbox mode:** Remote `http(s)` URLs are rejected.
**Workspace-only policy:** Local paths outside allowed roots are rejected.

---

## Execution Modes

### Native Provider Mode (Anthropic, Google)

- Sends raw PDF bytes directly to provider APIs.
- `pages` is NOT supported — returns error if set.
- Multi-PDF input: each PDF is sent as a native document block before the prompt.

### Extraction Fallback Mode (All Other Providers)

1. Extract text from selected pages (up to `agents.defaults.pdfMaxPages`, default `20`).
2. If extracted text is below 200 chars, render pages to PNG images.
3. Send extracted content + prompt to the selected model.

**Fallback details:**
- Page image extraction uses a pixel budget of 4,000,000.
- If target model doesn't support image input and there's no extractable text → tool errors.
- If text extraction succeeds but vision isn't available → drops rendered images, continues with text.
- Requires `pdfjs-dist` (and `@napi-rs/canvas` for image rendering).

---

## Config

```json5
{
  agents: {
    defaults: {
      pdfModel: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4-mini"],
      },
      pdfMaxBytesMb: 10,
      pdfMaxPages: 20,
    },
  },
}
```

---

## Examples

**Single PDF:**
```json
{
  "pdf": "/tmp/report.pdf",
  "prompt": "Summarize this report in 5 bullets"
}
```

**Multiple PDFs:**
```json
{
  "pdfs": ["/tmp/q1.pdf", "/tmp/q2.pdf"],
  "prompt": "Compare risks and timeline changes across both documents"
}
```

**Page-filtered with fallback model:**
```json
{
  "pdf": "https://example.com/report.pdf",
  "pages": "1-3,7",
  "model": "openai/gpt-5.4-mini",
  "prompt": "Extract only customer-impacting incidents"
}
```

---

## Output Details

The tool returns text in `content[0].text` and structured metadata in `details`:

| Field | Description |
|-------|-------------|
| `model` | Resolved model ref (`provider/model`) |
| `native` | `true` for native provider mode, `false` for fallback |
| `attempts` | Fallback attempts that failed before success |
| `details.pdf` | For single PDF input |
| `details.pdfs[]` | For multiple PDF inputs, with `pdf` entries |
| `rewrittenFrom` | Sandbox path rewrite metadata (when applicable) |

---

## Error Behavior

| Error | Cause |
|-------|-------|
| `pdf required: provide a path or URL to a PDF document` | Missing PDF input |
| `details.error = "too_many_pdfs"` | More than 10 PDFs in one call |
| `details.error = "unsupported_pdf_reference"` | Unsupported URI scheme |
| `pages is not supported with native PDF providers` | Using `pages` with Anthropic/Google |

---

## Related

- [Tools Reference](tools-reference.md) — all built-in tools overview
- [Media Generation](../08-creative-use-cases/media-generation.md) — image/video/music tools

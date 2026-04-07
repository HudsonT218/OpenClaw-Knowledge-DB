# OpenProse

**Last Updated**: 2026-04-07 (Session 9 — OpenProse plugin from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/prose
- https://www.prose.md

---

## Overview

OpenProse is a portable, markdown-first workflow format for orchestrating AI sessions. In OpenClaw it ships as a bundled plugin that installs an OpenProse skill pack plus a `/prose` slash command. Programs live in `.prose` files and can spawn multiple sub-agents with explicit control flow.

**Use it for:**
- Multi-agent research + synthesis with explicit parallelism.
- Repeatable approval-safe workflows (code review, incident triage, content pipelines).
- Reusable `.prose` programs you can run across supported agent runtimes.

**Compare with Lobster:** For deterministic, approval-gated workflows with YAML pipelines, use [Lobster](../03-optimal-setups/lobster-workflows.md). For flexible, markdown-defined multi-agent orchestration, use OpenProse.

---

## Install + Enable

OpenProse is a bundled plugin, disabled by default.

```bash
openclaw plugins enable open-prose
```

Restart the Gateway after enabling. For local checkout:

```bash
openclaw plugins install ./path/to/local/open-prose-plugin
```

---

## Slash Command

OpenProse registers `/prose` as a user-invocable skill command:

```
/prose help
/prose run <file.prose>
/prose run <handle/slug>
/prose run <https://example.com/file.prose>
/prose compile <file.prose>
/prose examples
/prose update
```

`/prose run <handle/slug>` resolves to `https://p.prose.md/<handle>/<slug>`. Direct URLs are fetched as-is via the `web_fetch` tool.

---

## Example: A Simple `.prose` File

```yaml
# Research + synthesis with two agents running in parallel.

input topic: "What should we research?"

agent researcher:
  model: sonnet
  prompt: "You research thoroughly and cite sources."

agent writer:
  model: opus
  prompt: "You write a concise summary."

parallel:
  findings = session: researcher
    prompt: "Research {topic}."
  draft = session: writer
    prompt: "Summarize {topic}."

session "Merge the findings + draft into a final answer."
context: { findings, draft }
```

---

## File Locations

OpenProse keeps state under `.prose/` in your workspace:

```
.prose/
├── .env
├── runs/
│   └── {YYYYMMDD}-{HHMMSS}-{random}/
│       ├── program.prose
│       ├── state.md
│       ├── bindings/
│       └── agents/
└── agents/
```

User-level persistent agents live at `~/.prose/agents/`.

---

## State Modes

| Mode | Description | Status |
|------|-------------|--------|
| `filesystem` | Default — `.prose/runs/...` | Stable |
| `in-context` | Transient, for small programs | Stable |
| `sqlite` | Requires `sqlite3` binary | Experimental |
| `postgres` | Requires `psql` + connection string | Experimental |

**Notes:**
- sqlite/postgres are opt-in and experimental.
- postgres credentials flow into subagent logs — use a dedicated, least-privileged DB.

---

## OpenClaw Runtime Mapping

| OpenProse Concept | OpenClaw Tool |
|-------------------|---------------|
| Spawn session / Task tool | `sessions_spawn` |
| File read/write | `read` / `write` |
| Web fetch | `web_fetch` |

If your tool allowlist blocks these tools, OpenProse programs will fail. Check [Skills Config](https://docs.openclaw.ai/tools/skills-config).

---

## Security + Approvals

Treat `.prose` files like code — review before running. Use OpenClaw tool allowlists and approval gates to control side effects.

**Key risks:**
- Remote `.prose` files are fetched and executed — only `/prose run <url>` from trusted sources.
- Programs can spawn multiple sub-agents with broad tool access.
- postgres state backend leaks DB credentials into logs.

---

## Remote Programs

`/prose run <handle/slug>` resolves to `https://p.prose.md/<handle>/<slug>`. Direct URLs are fetched as-is. This uses the `web_fetch` tool (or `exec` for POST).

---

## Related

- [Lobster Workflows](../03-optimal-setups/lobster-workflows.md) — deterministic YAML pipelines with approval gates
- [Slash Commands Reference](../03-optimal-setups/slash-commands-reference.md) — how `/prose` is invoked
- [Skills Guide](custom-skill-creation.md) — creating custom skills
- [ClawHub Catalog](clawhub-catalog.md) — skill ecosystem
- [Sub-Agents Guide](../06-models/subagents-guide.md) — how OpenProse spawns sub-agents under the hood

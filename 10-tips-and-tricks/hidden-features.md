# Hidden Features

**Last Updated**: 2026-04-07 (Session 7 — added thinking levels, fast mode, verbose/reasoning directives)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/tools/thinking

## Overview

Lesser-known but powerful OpenClaw features worth knowing about.

---

## 1. Self-Modifying Configuration

OpenClaw can modify its own config through conversation. The `gateway` tool (owner-only) gives the agent access to restart itself and update config:

```
"Add a new cron job that runs a daily briefing at 8am"
→ Agent uses `cron` tool to add the job directly
→ Reloads config without restart
```

This is how "claw can build upon itself" — it has the tools to self-configure.

---

## 2. Custom Control UI

You can completely replace the built-in dashboard with a custom build:

```json5
{
  gateway: {
    controlUi: {
      enabled: true,
      root: "$HOME/.openclaw/control-ui-custom"
    }
  }
}
```

The custom path needs an `index.html` and built static assets. Then:
```bash
openclaw gateway restart
openclaw dashboard
```

---

## 3. OpenRouter Free Model Scanning

OpenClaw can scan OpenRouter for free models automatically:

```bash
openclaw models list --scan-openrouter-free
```

This enumerates available free-tier models you can add to your fallback chain.

---

## 4. Device Pairing Code via Telegram

The `/pair` Telegram command is the official way to pair iOS devices, but it's also a clean way to get the bootstrap code with copy-paste support:

```
# In Telegram:
/pair            → sends setup code
/pair pending    → review pending device requests
```

The setup code is a base64-encoded JSON with gateway URL + bootstrap token.

---

## 5. Per-Session Model Overrides

Use `session_status` tool or `/status` to set a model just for the current session:

```
/model anthropic/claude-opus-4-6   # this session only
```

The session model override resets when you start a new session (`/new`).

---

## 6. Cross-Agent Memory Search

Agents can search across each other's session history using QMD (query-based memory) cross-agent search. This is what makes memory "move across agents" — it returns a bounded, sanitized view.

Community example (@christinetyip):
> "Memory moves across agents (Codex, Cursor, Manus, etc.)"

This requires multi-agent setup. The `sessions_history` tool with cross-agent mode enabled.

---

## 7. Compound Profile Targeting

Target a specific auth profile when switching models:

```
/model anthropic/claude-sonnet-4-6@anthropic:my-account
```

This pins the session to both the model AND the specific auth profile.

---

## 8. `openclaw doctor --fix`

The doctor command can auto-repair common issues:

```bash
openclaw doctor --fix    # interactive
openclaw doctor --yes    # auto-apply all repairs
```

What it can fix:
- Missing workspace directories
- Stale service registration
- Config validation issues
- Auth profile migration

---

## 9. Config Schema Lookup

Get field-level documentation for any config path:

```bash
openclaw config schema                          # full schema
openclaw config schema lookup agents.defaults.model  # path-specific
```

The gateway also exposes `config.schema.lookup` for programmatic schema queries. Useful for building tooling around the config.

---

## 10. Shared Skills via extraDirs

Share a single skill directory across multiple agents or machines:

```json5
{
  skills: {
    load: {
      extraDirs: [
        "/shared/team-skills/",
        "~/common-skills/",
      ],
    },
  },
}
```

This is useful for team setups or keeping a curated skill collection synced.

---

## 11. Tailscale Serve Integration

For the Control UI, OpenClaw has an async Tailscale Serve path for secure remote access without exposing public ports.

```bash
tailscale serve https:443 / http://127.0.0.1:18789
```

The UI will work over Tailscale's HTTPS with device identity automatically.

---

## 12. Auth Profile Round-Robin for Cost Optimization

Set up multiple API keys from the same provider to distribute load and stay within rate limits:

```json5
{
  auth: {
    profiles: [
      { provider: "anthropic", id: "work-key", type: "api_key", key: "sk-..." },
      { provider: "anthropic", id: "personal-key", type: "api_key", key: "sk-..." },
    ],
    // OAuth profiles are tried before API keys by default
  },
}
```

---

## 13. OPENCLAW_PROFILE for Multiple Workspaces

Run different workspace profiles with the same gateway:

```bash
OPENCLAW_PROFILE=work openclaw dashboard     # work workspace
OPENCLAW_PROFILE=personal openclaw dashboard  # personal workspace
```

Workspaces land at `~/.openclaw/workspace-<profile>`.

---

---

## 14. Thinking Levels (`/think` Directives)

OpenClaw can tune how much reasoning effort the model applies, using thinking levels:

```
/t medium           # or /think:medium or /thinking medium
/t high             # "ultrathink" — max budget
/t adaptive         # provider-managed (default for Claude 4.6)
/t off              # disable thinking
/think              # show current level
```

Levels: `off | minimal | low | medium | high | xhigh | adaptive`

- `high` = "ultrathink" (max budget)
- `xhigh` = "ultrathink+" (GPT-5.2 + Codex models only)
- `adaptive` = provider-managed budget (Anthropic Claude 4.6 default)
- Inline: `/t high Can you figure out why this test is flaky?` (applies once only)
- Session: send directive-only message to stick for the session

Resolution order: inline → session override → per-agent config → global default → fallback

Configure a permanent per-agent default:
```json5
{
  agents: {
    list: [{ thinkingDefault: "medium" }],
    defaults: { thinkingDefault: "low" }
  }
}
```

---

## 15. Fast Mode (`/fast`)

Enables provider-level priority processing for faster responses:

```
/fast on       # enable (slower reply routing → faster priority lanes)
/fast off
/fast          # show current state
```

Provider behavior:
- **Anthropic**: maps to `service_tier=auto` (on) vs `service_tier=standard_only` (off)
- **OpenAI / Codex**: sends `service_tier=priority` on Responses API
- **MiniMax M2.7**: rewrites model to `MiniMax-M2.7-highspeed` when fast on

---

## 16. Verbose and Reasoning Visibility

```
/verbose on    # show tool call summaries as separate messages
/verbose full  # also show tool outputs (truncated)
/verbose off

/reasoning on    # show reasoning as separate "Reasoning:" messages
/reasoning stream # Telegram only: stream reasoning into draft bubble
/reasoning off
```

These are session-level toggles that persist until reset:
- `/verbose off` stores an explicit override (clear it in Sessions UI by choosing "inherit")
- `/reasoning on` sends each thinking block as a separate message before the reply
- `/reason` is an alias for `/reasoning`

---

## Related Topics
- [power-user-tips.md](power-user-tips.md) — CLI tips
- [community-wisdom.md](community-wisdom.md) — Community tips
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Auth profiles

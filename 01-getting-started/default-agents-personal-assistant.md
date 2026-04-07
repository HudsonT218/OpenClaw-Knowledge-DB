# Default AGENTS.md — Personal Assistant

**Last Updated**: 2026-04-07 (Session 44 — new document from official AGENTS.default reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/AGENTS.default.md

---

## Overview

OpenClaw ships two AGENTS.md variants:

- `reference/templates/AGENTS.md` — minimal starting template
- `reference/AGENTS.default.md` — full personal assistant default

The personal assistant default is a full-featured AGENTS.md for users who want a ready-to-go setup with opinionated defaults for heartbeats, group chats, memory management, and safety rules.

To use the personal assistant default:

```bash
cp docs/reference/AGENTS.default.md ~/.openclaw/workspace/AGENTS.md
```

---

## First Run Setup

1. Create workspace: `mkdir -p ~/.openclaw/workspace`
2. Copy base templates: `cp docs/reference/templates/AGENTS.md ~/.openclaw/workspace/AGENTS.md` etc.
3. Optional: replace AGENTS.md with the personal assistant version (see above)
4. Optional: configure workspace path in config: `agents: { defaults: { workspace: "~/.openclaw/workspace" } }`

---

## Safety Defaults

- Don't dump directories or secrets into chat
- Don't run destructive commands unless explicitly asked
- Don't send partial/streaming replies to messaging surfaces (only final replies)

---

## Session Start (required)

- Read SOUL.md, USER.md, and today + yesterday in memory/
- Read MEMORY.md when present; only fall back to lowercase memory.md when MEMORY.md is absent
- Do it before responding

---

## What OpenClaw Does

- Runs a WhatsApp gateway + Pi coding agent so the assistant can read/write chats, fetch context, and run skills via the host Mac
- The macOS app manages permissions (screen recording, notifications, microphone) and exposes the `openclaw` CLI via its bundled binary
- Direct chats collapse into the agent's `main` session by default; groups stay isolated as `agent:<agentId>:<channel>:group:<id>` (rooms/channels: `agent:<agentId>:<channel>:channel:<id>`); heartbeats keep background tasks alive

---

## Core Skills

Enable in Settings → Skills:

| Skill | Description |
|-------|-------------|
| `mcporter` | Tool server runtime/CLI for managing external skill backends |
| Peekaboo | Fast macOS screenshots with optional AI vision analysis |
| `camsnap` | Capture frames, clips, or motion alerts from RTSP/ONVIF security cams |
| `oracle` | OpenAI-ready agent CLI with session replay and browser control |
| `eightctl` | Control your sleep, from the terminal |
| `imsg` | Send, read, stream iMessage & SMS |
| `wacli` | WhatsApp CLI: sync, search, send |
| `discord` | Discord actions: react, stickers, polls. Use `user:<id>` or `channel:<id>` targets (bare numeric ids are ambiguous) |
| `gog` | Google Suite CLI: Gmail, Calendar, Drive, Contacts |
| `spotify-player` | Terminal Spotify client to search/queue/control playback |
| `sag` | ElevenLabs speech with mac-style say UX; streams to speakers by default |
| Sonos CLI | Control Sonos speakers (discover/status/playback/volume/grouping) from scripts |
| `blucli` | Play, group, and automate BluOS players from scripts |
| OpenHue CLI | Philips Hue lighting control for scenes and automations |
| OpenAI Whisper | Local speech-to-text for quick dictation and voicemail transcripts |
| Gemini CLI | Google Gemini models from the terminal for fast Q&A |
| `agent-tools` | Utility toolkit for automations and helper scripts |

---

## Usage Notes

- Prefer `openclaw` CLI for scripting; mac app handles permissions
- Run installs from the Skills tab; it hides the button if a binary is already present
- Keep heartbeats enabled so the assistant can schedule reminders, monitor inboxes, and trigger camera captures
- Canvas UI runs full-screen with native overlays. Avoid placing critical controls in the top-left/top-right/bottom edges; add explicit gutters in the layout
- For browser-driven verification, use `openclaw browser` (tabs/status/screenshot) with the OpenClaw-managed Chrome profile
- For DOM inspection, use `openclaw browser eval|query|dom|snapshot` (and `--json`/`--out` when you need machine output)
- For interactions, use `openclaw browser click|type|hover|drag|select|upload|press|wait|navigate|back|evaluate|run` (click/type require snapshot refs; use `evaluate` for CSS selectors)

---

## Backup Tip

If you treat the workspace as the agent's "memory", make it a git repo (ideally private) so AGENTS.md and memory files are backed up:

```bash
cd ~/.openclaw/workspace
git init
git add AGENTS.md
git commit -m "Add Clawd workspace"
# Optional: add a private remote + push
```

---

## Related Docs

- [workspace-templates-reference.md](workspace-templates-reference.md) — All template files reference
- [agent-workspace.md](agent-workspace.md) — Workspace layout
- [soul-md-guide.md](soul-md-guide.md) — Personalizing agent voice

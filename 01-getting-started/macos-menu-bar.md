# macOS Menu Bar Status Logic

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/menu-bar.md (2026-04-07)

---

## Overview

The macOS menu bar displays the current agent work state through an icon and status row. Health information appears when sessions are idle, while work activity takes priority during active processing.

---

## What Gets Displayed

- Current agent work state in menu bar icon and status row
- Health status (hidden during active work; returns when idle)
- "Nodes" block showing only paired devices via `node.list`
- "Usage" section under Context when provider usage snapshots exist

---

## Session Management

**State Model:** Events contain `runId` and `sessionKey`.

**Session priority:**
- The "main" session is preferred; if absent, the system uses the most recently updated session
- Main session always takes precedence — if main is active, its state displays immediately
- When main is idle, the most recently active non-main session shows
- The system avoids switching mid-activity

---

## Activity Types

| Type | Description |
|------|-------------|
| `job` | High-level command execution. States: `started`, `streaming`, `done`, `error` |
| `tool` | Tool invocation. Includes `phase` (start or result), `toolName`, and optional metadata/arguments |

---

## Visual Indicators

### IconState Enum

| State | Visual |
|-------|--------|
| `idle` | Normal appearance |
| `workingMain(ActivityKind)` | Badge with glyph, full tint, animation |
| `workingOther(ActivityKind)` | Muted tint without animation |
| `overridden(ActivityKind)` | Debug override only |

### Glyph Mapping by Tool

| Tool | Glyph |
|------|-------|
| `exec` | 💻 |
| `read` | 📄 |
| `write` | ✍️ |
| `edit` | 📝 |
| `attach` | 📎 |
| (other tools) | 🛠️ |

---

## Status Row Text

**Format during activity:** `"<Session role> · <activity label>"`

Examples:
- `"Main · exec: pnpm test"`
- `"Other · read: /home/user/config.json"`

**Label generation:**
| Tool | Label |
|------|-------|
| `exec` | Command's first line |
| `read` / `write` | Shortened file path |
| `edit` | Path with inferred changes from metadata |
| (other) | Tool name |

---

## Debug Settings

The Settings menu includes a Debug section with an **"Icon override" picker**:

| Option | Behavior |
|--------|----------|
| System (auto) | Normal automatic state |
| Working: main | Force main-session working state |
| Working: other | Force other-session working state |
| Idle | Force idle display |

Setting is stored via `@AppStorage("iconOverride")`.

---

## Verification Steps

When testing menu bar behavior, confirm:
- Main session jobs trigger immediate icon changes
- Non-main jobs display correctly when main is idle
- Main activity overrides other sessions during concurrent work
- Rapid tool bursts do not cause flickering
- Health information reappears after all work completes

---

## Related Docs

- [macOS Icon States](macos-icon.md) — `CritterIconRenderer` animation wiring details
- [macOS Overview](macos-overview.md) — platform capabilities and modes
- [macOS Health](macos-health.md) — health indicator integration

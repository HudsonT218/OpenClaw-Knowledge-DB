# /btw — Side Questions

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/btw.md

---

## Overview

`/btw` lets you ask a quick side question about the current session without adding the exchange to conversation history. "Same session context, separate one-shot side query, no tool calls, no future context pollution, no transcript persistence."

---

## How It Works

When `/btw <question>` is invoked, the system:

1. Captures the active session state
2. Executes a separate model query **without** tool access
3. Returns only the answer to the side question
4. Preserves the main task's integrity
5. Does **not** add the exchange to session records

---

## What It Cannot Do

- Create new persistent sessions
- Resume incomplete main tasks
- Execute tools or run agent loops
- Store exchanges in transcript history
- Appear in `chat.history`
- Persist after page reload

---

## Delivery by Platform

| Platform | Behavior |
|----------|----------|
| **TUI** | Renders inline, dismissible, ephemeral |
| **Telegram / Discord / WhatsApp** | Delivered as labeled one-off replies |
| **Web** | Uses `chat.side_result` event (UI implementation pending) |

---

## Usage Examples

```
/btw what file are we editing?
/btw what does this error mean?
/btw summarize the current task in one sentence
/btw how many tokens have we used?
/btw what was the last thing I asked you to do?
```

**Don't use `/btw`** when the answer should influence future session context — ask normally instead.

---

## Key Distinction from Normal Chat

| Feature | Normal Message | `/btw` |
|---------|----------------|--------|
| Stored in transcript | Yes | No |
| Affects future context | Yes | No |
| Tools available | Yes | No |
| Creates new session turn | Yes | No |
| Persistent | Yes | No |

---

## Related Docs

- [context-guide.md](context-guide.md) — Context window management
- [slash-commands-reference.md](slash-commands-reference.md) — All in-chat slash commands

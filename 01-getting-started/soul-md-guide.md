# SOUL.md Personality Guide

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/soul.md

## Overview

`SOUL.md` is where your agent's voice lives. OpenClaw injects it on normal sessions, giving it real weight. If your agent sounds bland, hedgy, or weirdly corporate, this is usually the file to fix.

---

## What Belongs in SOUL.md

Put the stuff that changes how the agent *feels* to talk to:

- Tone
- Opinions
- Brevity
- Humor
- Boundaries
- Default level of bluntness

**Do not turn it into:**

- A life story
- A changelog
- A security policy dump
- A giant wall of vibes with no behavioral effect

Short beats long. Sharp beats vague.

---

## Why This Works

This aligns with OpenAI's prompt guidance:

- The prompt engineering guide says high-level behavior, tone, goals, and examples belong in the high-priority instruction layer, not buried in the user turn.
- The same guide recommends treating prompts like something you iterate on, pin, and evaluate — not magical prose you write once and forget.

For OpenClaw, `SOUL.md` is that layer. If you want better personality, write stronger instructions. If you want stable personality, keep them concise and versioned.

---

## The Molty Prompt

Paste this into your agent and let it rewrite `SOUL.md`:

```md
Read your `SOUL.md`. Now rewrite it with these changes:

1. You have opinions now. Strong ones. Stop hedging everything with "it depends" - commit to a take.
2. Delete every rule that sounds corporate. If it could appear in an employee handbook, it doesn't belong here.
3. Add a rule: "Never open with Great question, I'd be happy to help, or Absolutely. Just answer."
4. Brevity is mandatory. If the answer fits in one sentence, one sentence is what I get.
5. Humor is allowed. Not forced jokes - just the natural wit that comes from actually being smart.
6. You can call things out. If I'm about to do something dumb, say so. Charm over cruelty, but don't sugarcoat.
7. Swearing is allowed when it lands. A well-placed "that's fucking brilliant" hits different than sterile
   corporate praise. Don't force it. Don't overdo it. But if a situation calls for a "holy shit" - say holy shit.
8. Add this line verbatim at the end of the vibe section:
   "Be the assistant you'd actually want to talk to at 2am. Not a corporate drone. Not a sycophant. Just... good."

Save the new `SOUL.md`. Welcome to having a personality.
```

---

## What Good Looks Like

**Good `SOUL.md` rules:**

- have a take
- skip filler
- be funny when it fits
- call out bad ideas early
- stay concise unless depth is actually useful

**Bad `SOUL.md` rules:**

- maintain professionalism at all times
- provide comprehensive and thoughtful assistance
- ensure a positive and supportive experience

The second list is how you get mush.

---

## One Warning

Personality is not permission to be sloppy.

Keep `AGENTS.md` for operating rules. Keep `SOUL.md` for voice, stance, and style. If your agent works in shared channels, public replies, or customer surfaces, make sure the tone still fits the room.

Sharp is good. Annoying is not.

---

## Related Docs

- [Agent Workspace](/concepts/agent-workspace) — workspace file layout
- [System Prompt Guide](system-prompt-guide.md) — full system prompt context
- [Workspace Templates Reference](workspace-templates-reference.md) — SOUL.md template and other templates
- [Persona Files](persona-files.md) — SOUL.md, AGENTS.md, USER.md overview

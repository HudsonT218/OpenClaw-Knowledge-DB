# Skills (macOS App)

The macOS app surfaces OpenClaw skills via the Gateway — it does not parse skills locally.

---

## Data Source

Skills status comes from the `skills.status` Gateway RPC, which returns:
- All skills with eligibility status
- Missing requirements (including allowlist blocks for bundled skills)
- Requirements derived from `metadata.openclaw.requires` in each `SKILL.md`

---

## Install Actions

Skills are installed on the **gateway host** (not locally on the Mac in Remote mode).

The app calls `skills.install` to run installers on the gateway host. The `metadata.openclaw.install` field in `SKILL.md` defines available install options (brew / node / go / uv).

**Installer preference order:**
1. Homebrew — when `skills.install.preferBrew` is enabled and `brew` is available
2. `uv`
3. Node manager from `skills.install.nodeManager` (reflects configured manager, including `yarn`)
4. Later fallbacks: `go`, `download`

If every install option is `download`, all download choices are surfaced. Otherwise the gateway picks one preferred installer.

**Security note:** Built-in dangerous-code `critical` findings block `skills.install` by default. Suspicious findings still warn only. The dangerous override exists on the gateway request, but the default app flow stays fail-closed.

---

## API Key and Env Configuration

The app stores per-skill keys/env in `~/.openclaw/openclaw.json` under:
```json5
{
  skills: {
    entries: {
      "<skillKey>": {
        enabled: true,
        apiKey: "...",
        env: { FOO: "bar" }
      }
    }
  }
}
```

Patching uses `skills.update` (updates `enabled`, `apiKey`, and `env` fields).

---

## Remote Mode

In Remote mode, install + config updates happen on the **gateway host** — not the local Mac. The macOS app is only the UI front-end.

---

## Related

- [Skills config reference](../03-optimal-setups/skills-config-reference.md) — load.extraDirs, per-agent allow lists, per-skill overrides
- [ClawHub catalog](clawhub-catalog.md) — skill discovery and publishing
- [Creating skills guide](../07-skills/creating-skills-guide.md) — SKILL.md format

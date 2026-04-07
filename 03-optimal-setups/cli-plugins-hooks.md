# Plugins & Hooks CLI

Reference for `openclaw plugins` and `openclaw hooks` — managing Gateway plugins/extensions and automation hooks.

---

## `openclaw plugins`

Manage Gateway plugins/extensions, hook packs, and compatible bundles.

```bash
openclaw plugins list
openclaw plugins list --enabled
openclaw plugins list --verbose
openclaw plugins list --json
openclaw plugins install <path-or-spec>
openclaw plugins inspect <id>
openclaw plugins inspect <id> --json
openclaw plugins inspect --all
openclaw plugins info <id>
openclaw plugins enable <id>
openclaw plugins disable <id>
openclaw plugins uninstall <id>
openclaw plugins doctor
openclaw plugins update <id>
openclaw plugins update --all
openclaw plugins marketplace list <marketplace>
openclaw plugins marketplace list <marketplace> --json
```

**Plugin format note:** `plugins list` shows `Format: openclaw` or `Format: bundle`. Verbose output also shows bundle subtype (`codex`, `claude`, or `cursor`) and detected capabilities.

### Install

```bash
openclaw plugins install <package>                      # ClawHub first, then npm
openclaw plugins install clawhub:<package>              # ClawHub only
openclaw plugins install <package> --force              # overwrite existing
openclaw plugins install <package> --pin                # pin version
openclaw plugins install <package> --dangerously-force-unsafe-install
openclaw plugins install <path>                         # local path
openclaw plugins install <plugin>@<marketplace>         # marketplace
openclaw plugins install <plugin> --marketplace <name>  # explicit marketplace
openclaw plugins install <plugin> --marketplace https://github.com/<owner>/<repo>
```

**Bundled plugins** ship with OpenClaw. Some are enabled by default (model providers, speech providers, browser plugin); others require `plugins enable`.

**Required config for bundled browser plugin:** If `plugins.allow` is set in `openclaw.json`, the browser plugin must be listed explicitly:

```json5
{
  plugins: {
    allow: ["telegram", "browser"],
  }
}
```

---

## `openclaw hooks`

Manage agent hooks (event-driven automations for commands like `/new`, `/reset`, and gateway startup).

Running `openclaw hooks` with no subcommand is equivalent to `openclaw hooks list`.

### List Hooks

```bash
openclaw hooks list
openclaw hooks list --eligible          # only hooks with requirements met
openclaw hooks list --verbose           # include missing requirements
openclaw hooks list --json
```

**Example output:**
```
Hooks (4/4 ready)

Ready:
  🚀 boot-md ✓ - Run BOOT.md on gateway startup
  📎 bootstrap-extra-files ✓ - Inject extra workspace bootstrap files
  📝 command-logger ✓ - Log all command events to a centralized audit file
  💾 session-memory ✓ - Save session context to memory when /new or /reset
```

### Get Hook Information

```bash
openclaw hooks info <name>
openclaw hooks info <name> --json
openclaw hooks info <name> --verbose
```

Shows name, description, eligibility status, missing requirements, event triggers, discovered directory path, and current state.

### Enable / Disable Hooks

```bash
openclaw hooks enable <name>
openclaw hooks disable <name>
openclaw hooks disable <name> --yes     # skip confirmation
```

### Trigger Hooks

```bash
openclaw hooks trigger <name>           # simulate event and run handler
openclaw hooks trigger <name> --event <event-type>
openclaw hooks trigger <name> --payload '{"key": "value"}'
openclaw hooks trigger <name> --dry-run
openclaw hooks trigger <name> --json
```

### Install / Uninstall Hook Packs

```bash
openclaw hooks install <pack-name>
openclaw hooks install <path>
openclaw hooks uninstall <pack-name>
openclaw hooks install <pack-name> --force
```

---

## Related

- [Automation hooks guide](automation-hooks.md)
- [Plugin architecture](../07-skills/plugin-architecture.md)
- [ClawHub CLI](../07-skills/clawhub-cli.md)

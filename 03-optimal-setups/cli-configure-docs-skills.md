# CLI: `openclaw configure`, `openclaw docs`, `openclaw skills`

**Last Updated**: 2026-04-07 (Session 33)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/configure.md (2026-04-07)
- https://docs.openclaw.ai/cli/docs.md (2026-04-07)
- https://docs.openclaw.ai/cli/skills.md (2026-04-07)

---

## `openclaw configure` — Interactive Setup Wizard

The `configure` command launches an interactive wizard to configure credentials, device settings, and agent defaults. It is identical to running `openclaw config` without a subcommand.

### Usage

```bash
openclaw configure                         # Full wizard
openclaw configure --section web           # Configure web search only
openclaw configure --section model         # Configure model allowlist only
openclaw configure --section model --section channels  # Multiple sections
```

### Available Sections

| Section | Configures |
|---------|-----------|
| `workspace` | Workspace directory and agent settings |
| `model` | Model allowlist for `/model` picker and defaults |
| `web` | Web search provider selection and credentials |
| `gateway` | Gateway mode, port, bind address, auth |
| `daemon` | Daemon/LaunchAgent installation |
| `channels` | Channel integration (WhatsApp, Telegram, Discord, etc.) |
| `plugins` | Plugin settings |
| `skills` | Skills configuration |
| `health` | Health check validation |

### Key Behaviors

**Model Selection**: The `model` section provides a multi-select allowlist for `agents.defaults.models`, controlling what appears in `/model` and the model picker.

**Provider Preferences**: Starting from a provider auth choice automatically prefers that provider in model selection. Paired providers (e.g., Volcengine/BytePlus) receive matching preference for their coding-plan variants.

**Web Search (`--section web`)**: Select from all available web search providers and configure API credentials. Provider-specific extras:
- **Grok**: Optional `x_search` setup using `XAI_API_KEY`
- **Kimi**: API region selection and default web-search model choice

**Gateway Mode**: Mode selection updates `gateway.mode`. If both token and password auth are configured, `gateway.auth.mode` must be explicitly set before daemon installation.

**SecretRef Validation**: Token authentication validates `SecretRef` during setup but does not store plaintext values in config.

---

## `openclaw docs` — Search Live Documentation

The `docs` command searches the live OpenClaw documentation index.

### Usage

```bash
openclaw docs                                    # Open interactive search
openclaw docs browser existing-session           # Search multi-word query
openclaw docs sandbox allowHostControl           # Find specific config key
openclaw docs gateway token secretref            # Multi-term search
```

### Arguments

- `[query...]` — One or more search terms sent to the live docs index as a single query

### Key Features

- Running without arguments launches the interactive docs search entrypoint
- Multi-word queries are processed together as a single request
- The complete documentation index is at: `https://docs.openclaw.ai/llms.txt`

---

## `openclaw skills` — Manage Local Skills

The `skills` command manages workspace-local skills and integrates with the ClawHub repository for discovery, installation, and updates.

### Usage

```bash
openclaw skills                                  # Default: list skills
openclaw skills list                             # List skills in current workspace
openclaw skills list --all                       # Include disabled skills
openclaw skills list --json                      # Machine-readable output
openclaw skills info <skill-name>                # Show skill details
openclaw skills check <skill-name>               # Validate skill integrity
```

### ClawHub Integration

```bash
openclaw skills search                           # Browse ClawHub
openclaw skills search "home automation"         # Search by keyword
openclaw skills search --limit 20                # Limit results
openclaw skills install <skill-name>             # Install from ClawHub
openclaw skills install <skill-name>@1.2.3       # Install specific version
openclaw skills install <skill-name> --force     # Overwrite existing
openclaw skills update <skill-name>              # Update tracked skill
openclaw skills update --all                     # Update all tracked skills
```

### Key Behaviors

- **Scope**: `list`, `info`, and `check` commands operate on the current workspace's skills directory
- **ClawHub-first**: Install/search commands query ClawHub first, then fall back to npm
- **No subcommand**: Defaults to `skills list`
- **`--force` flag**: Allows overwriting existing skill folders in workspace
- **JSON output**: All commands support `--json` for scripting and piping

### Skill Precedence

Skills are loaded in this priority order (highest first):
1. `workspace/skills/` — Current workspace local skills
2. Extra skill directories (`load.extraDirs`)
3. Bundled skills (from `allowBundled`)

### Related CLI

The `openclaw plugins` command manages plugins (npm packages), while `skills` manages workspace-local skill definitions. See [Plugins & Hooks CLI](cli-plugins-hooks.md) for plugin management.

---

## Related

- [Skills Configuration Reference](skills-config-reference.md)
- [Creating Skills Guide](../07-skills/creating-skills-guide.md)
- [ClawHub CLI](../07-skills/clawhub-cli.md)
- [CLI: Setup & Misc](cli-setup-misc.md)

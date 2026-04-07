# OpenClaw Release Policy

**Last Updated**: 2026-04-07 (Session 44 — expanded NPM workflow inputs with full parameter list)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/RELEASING.md (2026-04-07)

---

## Release Channels

OpenClaw maintains three public release channels:

| Channel | npm tag | Description |
|---------|---------|-------------|
| `stable` | `latest` | Production releases (explicitly promoted from beta) |
| `beta` | `beta` | Pre-release validation channel |
| `dev` | — | Active development branch (`main`) |

By default, tagged releases publish to npm `beta`. Promotion to `latest` requires explicit operator action.

---

## Version Format

| Type | Format | Example |
|------|--------|---------|
| Stable | `YYYY.M.D` | `v2026.4.2` |
| Stable correction | `YYYY.M.D-N` | `v2026.4.2-1` |
| Beta | `YYYY.M.D-beta.N` | `v2026.4.2-beta.3` |

**Note**: Months and days are **not zero-padded** in version strings.

---

## Release Strategy: Beta-First

Every stable release requires prior validation in the beta channel:

1. Tag a beta release (`v2026.4.2-beta.1`)
2. Run preflight validation
3. Execute live cache tests (both OpenAI and Anthropic keys required)
4. If successful, tag stable (`v2026.4.2`) using the validated preflight run ID

Each release ships **both** the npm package and the macOS app simultaneously.

---

## Preflight Requirements

Before any tagged release, maintainers must:

```bash
pnpm build && pnpm ui:build      # Build all artifacts
pnpm release:check               # Run preflight validation
```

Live cache tests must pass using both OpenAI and Anthropic API keys. The packaged tarball must include the Control UI bundle.

---

## NPM Release Workflow

The `OpenClaw NPM Release` GitHub Actions workflow accepts these operator-controlled inputs:

| Input | Required | Description |
|-------|----------|-------------|
| `tag` | Yes | Release tag, e.g. `v2026.4.2`, `v2026.4.2-1`, or `v2026.4.2-beta.1` |
| `preflight_only` | Yes | `true` for validation/build/package only; `false` for real publish |
| `preflight_run_id` | Real publish only | Reuses the prepared tarball from a successful preflight run |
| `npm_dist_tag` | No | npm target tag; defaults to `beta` |
| `promote_beta_to_latest` | No | `true` to skip publish and move an already-published stable `beta` build to `latest` |

**Rules:**
- Stable and correction tags may publish to either `beta` or `latest`
- Beta prerelease tags may publish **only** to `beta`
- The real publish path must use the same `npm_dist_tag` used during preflight
- Promotion mode requires: stable/correction tag, `preflight_only=false`, empty `preflight_run_id`, `npm_dist_tag=beta`, and a valid `NPM_TOKEN` in the `npm-release` environment

### Stable Release Steps

1. Run `OpenClaw NPM Release` with `preflight_only=true` and `npm_dist_tag=beta`
2. Save the successful `preflight_run_id`
3. Run `OpenClaw NPM Release` again with `preflight_only=false`, same `tag`, same `npm_dist_tag`, and the saved `preflight_run_id`
4. Later, to promote to `latest`: run with same stable `tag`, `promote_beta_to_latest=true`, `preflight_only=false`, empty `preflight_run_id`, `npm_dist_tag=beta`

---

## Switching Release Channels

Users can switch their installation channel:

```bash
openclaw update --channel stable   # Switch to stable channel
openclaw update --channel beta     # Switch to beta
openclaw update --channel dev      # Switch to dev builds
```

The `--channel` flag persists the selection; `--tag` overrides for a single update only.

**Downgrade protection**: Switching from `beta` to `stable` requires explicit confirmation if the stable version is older.

**Plugin sync**: When changing channels, plugins are automatically synced to compatible versions.

---

## Related

- [Version History and Updates](version-history.md)
- [Development Channels](install-development-channels.md)
- [CLI: Maintenance](../03-optimal-setups/cli-maintenance.md)

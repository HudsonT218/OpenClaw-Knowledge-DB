# Security & Secrets CLI

Reference for `openclaw security` and `openclaw secrets` — security auditing, secret management, and SecretRef configuration.

---

## `openclaw security`

Security audit and optional fixes.

```bash
openclaw security audit
openclaw security audit --deep
openclaw security audit --deep --token <token>
openclaw security audit --fix
openclaw security audit --json
```

### What the Audit Checks

The audit covers a comprehensive set of security concerns including:

| Category | What it checks |
|----------|---------------|
| **DM session isolation** | Warns when multiple DM senders share the main session; recommends `dmScope="per-channel-peer"` |
| **Multi-user heuristic** | Flags open DM/group policy or wildcard sender rules (personal-assistant trust model by default) |
| **Small models + tools** | Warns when models ≤300B are used without sandboxing with web/browser tools enabled |
| **Webhook security** | Flags short/reused tokens, `hooks.path="/"`, unset defaultSessionKey, unrestricted allowedAgentIds |
| **Sandbox misconfiguration** | Warns when sandbox Docker settings are configured but sandbox mode is off |
| **Node command filtering** | Flags ineffective `denyCommands` patterns (exact command-name matching only) |
| **Open group exposure** | Warns when open groups expose runtime/filesystem tools without sandbox/workspace guards |
| **Plugin tool reach** | Flags installed extension tools reachable under permissive tool policy |
| **Gateway auth** | Warns when `gateway.auth.mode="none"` leaves APIs unauthenticated |
| **Allowlist stability** | Warns when allowlists use mutable names/emails/tags (Discord, Slack, Google Chat, etc.) |
| **SecretRef proxy auth** | Flags `allowRealIpFallback=true` (header-spoofing risk) |
| **mDNS metadata** | Flags `discovery.mdns.mode="full"` (TXT record metadata leakage) |
| **Browser sandbox** | Warns on Docker bridge network without `sandbox.browser.cdpSourceRange`, dangerous network modes |
| **Plugin integrity** | Warns when npm-based plugin/hook installs are unpinned, missing integrity, or drift from installed |

### SecretRef Behavior

- `security audit` resolves supported SecretRefs in read-only mode for targeted paths.
- If a SecretRef is unavailable, audit continues and reports `secretDiagnostics` (no crash).
- `--token` / `--password` only override deep-probe auth for that invocation, not config.

### JSON Output for CI

```bash
openclaw security audit --json | jq '.summary'
openclaw security audit --deep --json | jq '.findings[] | select(.severity=="critical") | .checkId'
openclaw security audit --fix --json | jq '{fix: .fix.ok, summary: .report.summary}'
```

---

## `openclaw secrets`

Manage SecretRefs and keep the runtime snapshot healthy.

### Command Roles

| Command | Role |
|---------|------|
| `secrets reload` | Gateway RPC (`secrets.reload`) — re-resolves refs, atomically swaps runtime snapshot |
| `secrets audit` | Read-only scan for plaintext, unresolved refs, and precedence drift |
| `secrets configure` | Interactive TTY planner for provider setup and target mapping |
| `secrets apply` | Execute a saved plan (supports `--dry-run`) |

### Recommended Operator Loop

```bash
openclaw secrets audit --check          # 1. scan for issues (exit 1 on findings, 2 on unresolved refs)
openclaw secrets configure              # 2. plan fixes interactively (TTY required)
openclaw secrets apply --from /tmp/openclaw-secrets-plan.json --dry-run  # 3. validate
openclaw secrets apply --from /tmp/openclaw-secrets-plan.json            # 4. apply
openclaw secrets audit --check          # 5. confirm clean
openclaw secrets reload                 # 6. hot-reload runtime snapshot
```

If your plan includes `exec` SecretRefs/providers, pass `--allow-exec` on both dry-run and write apply.

### `secrets reload`

```bash
openclaw secrets reload
openclaw secrets reload --json
openclaw secrets reload --url ws://127.0.0.1:18789 --token <token>
```

- Uses `secrets.reload` gateway RPC.
- If resolution fails, gateway keeps last-known-good snapshot (no partial activation).
- JSON response includes `warningCount`.

Options: `--url`, `--token`, `--timeout`, `--json`

### `secrets audit`

Scan configuration, auth, and generated-model stores for:
- Plaintext credentials that should be SecretRefs
- Unresolved refs
- Precedence drift (where a config value may be overridden by env)

```bash
openclaw secrets audit --check      # exit 1 on findings, 2 on unresolved refs
```

Exec refs are skipped by default; use `--allow-exec` to include them.

### `secrets configure`

Interactive planner (TTY required) that walks through:
- Provider setup (env/file/exec/1Password/Vault/sops)
- Target mapping to config paths
- Preflight validation

### `secrets apply`

Execute a saved plan file:

```bash
openclaw secrets apply --from /tmp/openclaw-secrets-plan.json --dry-run   # validate
openclaw secrets apply --from /tmp/openclaw-secrets-plan.json             # write
openclaw secrets apply --from /tmp/plan.json --allow-exec                 # exec provider plans
```

On success, `apply` scrubs targeted plaintext residues. `--dry-run` skips exec checks by default.

---

## Related

- [Secrets Management guide](../04-security/secrets-management.md)
- [SecretRef Credential Surface](../04-security/secretref-credential-surface.md)
- [Auth Credential Semantics](../04-security/auth-credential-semantics.md)

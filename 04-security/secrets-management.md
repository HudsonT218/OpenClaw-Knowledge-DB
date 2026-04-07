# Secrets Management (SecretRefs)

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/secrets

## Overview

OpenClaw supports **SecretRefs** — additive references that let you store credentials in external sources (env vars, files, or external tools like 1Password/Vault) instead of plaintext in `openclaw.json`. Plaintext still works; SecretRefs are opt-in per credential.

**Runtime model:**
- Secrets are resolved into an **in-memory runtime snapshot** at startup
- Resolution is eager (not lazy on request paths)
- Startup **fails fast** when an effectively active SecretRef cannot be resolved
- Reload uses atomic swap: full success, or keep the last-known-good snapshot
- After the first successful activation, runtime code reads from the snapshot until a successful reload swaps it

---

## SecretRef Contract

Use one object shape everywhere:

```json
{ "source": "env" | "file" | "exec", "provider": "<provider-alias>", "id": "..." }
```

### `source: "env"`

```json
{ "source": "env", "provider": "default", "id": "OPENAI_API_KEY" }
```

- `provider` must match `^[a-z][a-z0-9_-]{0,63}$`
- `id` must match `^[A-Z][A-Z0-9_]{0,127}$`

### `source: "file"`

```json
{ "source": "file", "provider": "filemain", "id": "/providers/openai/apiKey" }
```

- `id` must be an absolute JSON pointer (`/...`)
- RFC6901 escaping: `~` → `~0`, `/` → `~1`

### `source: "exec"`

```json
{ "source": "exec", "provider": "vault", "id": "providers/openai/apiKey" }
```

- `id` must match `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,255}$`
- `id` must not contain `.` or `..` as slash-delimited segments

---

## Provider Configuration

Define providers under `secrets.providers` in `openclaw.json`:

```json5
{
  secrets: {
    providers: {
      default: { source: "env" },
      filemain: {
        source: "file",
        path: "~/.openclaw/secrets.json",
        mode: "json",   // or "singleValue"
      },
      vault: {
        source: "exec",
        command: "/usr/local/bin/openclaw-vault-resolver",
        args: ["--profile", "prod"],
        passEnv: ["PATH", "VAULT_ADDR"],
        jsonOnly: true,
      },
    },
    defaults: {
      env: "default",
      file: "filemain",
      exec: "vault",
    },
    resolution: {
      maxProviderConcurrency: 4,
      maxRefsPerProvider: 512,
      maxBatchBytes: 262144,
    },
  },
}
```

### Env Provider

- Optional `allowlist` to restrict which env vars are readable
- Missing/empty env values fail resolution

### File Provider

- Reads local file from `path`
- `mode: "json"` — expects JSON object, resolves `id` as JSON pointer
- `mode: "singleValue"` — expects ref id `"value"`, returns entire file contents
- Path must pass ownership/permission checks
- Windows: set `allowInsecurePath: true` on the provider to bypass ACL checks for trusted paths

### Exec Provider

- Runs absolute binary path (no shell)
- By default, `command` must point to a regular file (not a symlink)
- Set `allowSymlinkCommand: true` to allow symlink paths (e.g., Homebrew shims); pair with `trustedDirs`
- Request payload (stdin): `{ "protocolVersion": 1, "provider": "vault", "ids": ["providers/openai/apiKey"] }`
- Response payload (stdout): `{ "protocolVersion": 1, "values": { "providers/openai/apiKey": "<value>" } }`

---

## Integration Examples

### 1Password CLI

```json5
{
  secrets: {
    providers: {
      onepassword_openai: {
        source: "exec",
        command: "/opt/homebrew/bin/op",
        allowSymlinkCommand: true,
        trustedDirs: ["/opt/homebrew"],
        args: ["read", "op://Personal/OpenClaw QA API Key/password"],
        passEnv: ["HOME"],
        jsonOnly: false,
      },
    },
  },
  models: {
    providers: {
      openai: {
        apiKey: { source: "exec", provider: "onepassword_openai", id: "value" },
      },
    },
  },
}
```

### HashiCorp Vault CLI

```json5
{
  secrets: {
    providers: {
      vault_openai: {
        source: "exec",
        command: "/opt/homebrew/bin/vault",
        allowSymlinkCommand: true,
        trustedDirs: ["/opt/homebrew"],
        args: ["kv", "get", "-field=OPENAI_API_KEY", "secret/openclaw"],
        passEnv: ["VAULT_ADDR", "VAULT_TOKEN"],
        jsonOnly: false,
      },
    },
  },
  models: {
    providers: {
      openai: {
        apiKey: { source: "exec", provider: "vault_openai", id: "value" },
      },
    },
  },
}
```

### sops

```json5
{
  secrets: {
    providers: {
      sops_openai: {
        source: "exec",
        command: "/opt/homebrew/bin/sops",
        allowSymlinkCommand: true,
        trustedDirs: ["/opt/homebrew"],
        args: ["-d", "--extract", '["providers"]["openai"]["apiKey"]', "/path/to/secrets.enc.json"],
        passEnv: ["SOPS_AGE_KEY_FILE"],
        jsonOnly: false,
      },
    },
  },
  models: {
    providers: {
      openai: {
        apiKey: { source: "exec", provider: "sops_openai", id: "value" },
      },
    },
  },
}
```

---

## MCP Server Environment Variables

MCP server env vars also support SecretRefs — keeps API keys out of plaintext config:

```json5
{
  plugins: {
    entries: {
      acpx: {
        enabled: true,
        config: {
          mcpServers: {
            github: {
              command: "npx",
              args: ["-y", "@modelcontextprotocol/server-github"],
              env: {
                GITHUB_PERSONAL_ACCESS_TOKEN: {
                  source: "env",
                  provider: "default",
                  id: "MCP_GITHUB_PAT",
                },
              },
            },
          },
        },
      },
    },
  },
}
```

---

## Sandbox SSH Auth Material

The `ssh` sandbox backend also supports SecretRefs:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "ssh",
        ssh: {
          target: "user@gateway-host:22",
          identityData: { source: "env", provider: "default", id: "SSH_IDENTITY" },
          certificateData: { source: "env", provider: "default", id: "SSH_CERTIFICATE" },
          knownHostsData: { source: "env", provider: "default", id: "SSH_KNOWN_HOSTS" },
        },
      },
    },
  },
}
```

SSH refs are only active when the effective sandbox backend is `ssh`.

---

## Active-Surface Filtering

SecretRefs are only validated on **effectively active** surfaces. Unresolved refs on inactive surfaces emit non-fatal diagnostics (`SECRETS_REF_IGNORED_INACTIVE_SURFACE`) but don't block startup.

**Inactive surfaces (refs ignored):**
- Disabled channel/account entries
- Disabled tools/features
- Web search provider keys not selected by `tools.web.search.provider`
- Sandbox SSH material when backend is not `ssh`
- `gateway.remote.token/password` when remote mode is not active

---

## Audit + Configure Workflow

```bash
# Full workflow
openclaw secrets audit --check
openclaw secrets configure
openclaw secrets audit --check

# Audit options
openclaw secrets audit           # find plaintext credentials
openclaw secrets audit --check   # exit non-zero on findings
openclaw secrets audit --allow-exec  # also test exec provider resolution

# Configure options
openclaw secrets configure                    # interactive
openclaw secrets configure --providers-only   # only configure providers
openclaw secrets configure --skip-provider-setup
openclaw secrets configure --agent <id>       # scope to one agent
openclaw secrets configure --apply           # apply immediately

# Apply a saved plan
openclaw secrets apply --from /tmp/openclaw-secrets-plan.json
openclaw secrets apply --from /tmp/plan.json --dry-run
openclaw secrets apply --from /tmp/plan.json --allow-exec
```

**Audit findings include:**
- Plaintext values in `openclaw.json`, `auth-profiles.json`, `.env`, `agents/*/agent/models.json`
- Sensitive provider header residues in `models.json`
- Unresolved refs
- Precedence shadowing (`auth-profiles.json` winning over `openclaw.json` refs)
- Legacy residues (`auth.json`, OAuth reminders)

---

## Activation Triggers

Secret activation runs on:
- Startup (preflight + final activation)
- Config reload hot-apply path
- Config reload restart-check path
- Manual reload via `openclaw secrets reload`
- Gateway config write RPC preflight (`config.set`, `config.apply`, `config.patch`)

---

## Degraded State

When reload-time activation fails after a healthy state, OpenClaw enters **degraded secrets state**:
- `SECRETS_RELOADER_DEGRADED` system event logged
- Runtime keeps last-known-good snapshot
- `SECRETS_RELOADER_RECOVERED` emitted once after next successful activation
- Repeated failures log warnings but don't spam events

Trigger a manual reload: `openclaw secrets reload`

---

## Related

- API key management basics: [api-key-management.md](api-key-management.md)
- Hardening guide: [hardening-guide.md](hardening-guide.md)
- CLI reference: [../03-optimal-setups/cli-reference.md](../03-optimal-setups/cli-reference.md) (secrets commands)

# Gateway CLI (`openclaw gateway`)

The `openclaw gateway` command starts and manages the Gateway process (WebSocket server for channels, nodes, sessions, and hooks). `openclaw daemon` is a legacy alias with the same behavior.

---

## Start the Gateway

```bash
openclaw gateway        # run in foreground
openclaw gateway run    # same
```

**Startup notes:**
- Refuses to start unless `gateway.mode=local` is set in `~/.openclaw/openclaw.json`. Use `--allow-unconfigured` for dev/bootstrap.
- Binding beyond loopback without auth is blocked.
- `SIGUSR1` triggers an in-process restart (requires `commands.restart` enabled in config — default: on).
- `SIGINT`/`SIGTERM` stop the Gateway.

**Run options:**

| Flag | Description |
|------|-------------|
| `--port <port>` | WebSocket port (default: 18789) |
| `--bind <loopback\|lan\|tailnet\|auto\|custom>` | Listener bind mode |
| `--auth <token\|password>` | Auth mode override |
| `--token <token>` | Token override (also sets `OPENCLAW_GATEWAY_TOKEN`) |
| `--password <password>` | Password override (visible in process list — avoid) |
| `--password-file <path>` | Read password from a file |
| `--tailscale <off\|serve\|funnel>` | Expose via Tailscale |
| `--tailscale-reset-on-exit` | Reset Tailscale serve/funnel config on shutdown |
| `--allow-unconfigured` | Bypass startup guard (dev/bootstrap only) |
| `--dev` | Create dev config + workspace if missing |
| `--reset` | Reset dev config + creds + sessions + workspace (requires `--dev`) |
| `--force` | Kill existing listener on port before starting |
| `--verbose` | Verbose logs |
| `--ws-log <auto\|full\|compact>` | WebSocket log style |
| `--raw-stream` | Log raw model stream events to JSONL |
| `--raw-stream-path <path>` | Custom raw stream JSONL path |

---

## Service Management (`openclaw gateway` / `openclaw daemon`)

Install and manage the Gateway as a system service (launchd/systemd/schtasks):

```bash
openclaw gateway status
openclaw gateway install
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway uninstall
```

**Install options:**

| Flag | Description |
|------|-------------|
| `--port <port>` | Port for the service |
| `--runtime <node\|bun>` | Runtime to use |
| `--token <token>` | Auth token for the service |
| `--force` | Overwrite existing service config |
| `--json` | Machine-readable output |

**Status notes:**
- `--deep` scans system services for extra gateway installs and warns if found (one Gateway per machine is recommended).
- Token-drift checks compare config token against installed service environment (`Environment=` and `EnvironmentFile=` on systemd).
- If `gateway.auth.token` is SecretRef-managed, install validates the ref is resolvable but does not persist the resolved plaintext.
- If both `gateway.auth.token` and `gateway.auth.password` are configured and `gateway.auth.mode` is unset, install is blocked until mode is set explicitly.

---

## Query a Running Gateway

All query subcommands use WebSocket RPC.

```bash
openclaw gateway health --url ws://127.0.0.1:18789
openclaw gateway usage-cost
openclaw gateway usage-cost --days 7 --json
```

**Shared RPC options:**

| Flag | Description |
|------|-------------|
| `--url <url>` | Gateway WebSocket URL |
| `--token <token>` | Gateway token (required when `--url` is set) |
| `--password <password>` | Gateway password |
| `--timeout <ms>` | Request timeout |
| `--expect-final` | Wait for a final agent-backed response |

> When `--url` is set, the CLI does NOT fall back to config or environment credentials — pass `--token` explicitly.

---

## macOS: `launchctl` Override Troubleshooting

If you previously used `launchctl setenv OPENCLAW_GATEWAY_TOKEN` or `...PASSWORD`, those env overrides persist and can cause "unauthorized" errors after config changes:

```bash
launchctl getenv OPENCLAW_GATEWAY_TOKEN
launchctl unsetenv OPENCLAW_GATEWAY_TOKEN
launchctl unsetenv OPENCLAW_GATEWAY_PASSWORD
```

---

## Multiple Gateways

Running multiple gateways on one host requires isolated ports, config/state directories, and workspaces. See the [Multiple Gateways guide](multiple-gateways.md).

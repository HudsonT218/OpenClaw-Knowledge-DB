# TypeBox Gateway Protocol Schema

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/typebox.md

---

## Overview

OpenClaw uses **TypeBox** — a TypeScript schema library — as the single source of truth for its Gateway WebSocket protocol. TypeBox schemas drive three outputs simultaneously: runtime validation (via AJV), JSON Schema generation, and Swift code generation for the macOS application.

This approach ensures type consistency across the entire system: the same schema definitions used for server-side validation are also compiled into client libraries.

---

## Frame Architecture

All Gateway WebSocket messages use one of three frame types:

| Frame Type | Structure | Usage |
|-----------|-----------|-------|
| **Request** | `{ type: "req", id, method, params }` | Client → Gateway calls |
| **Response** | `{ type: "res", id, ok, payload \| error }` | Gateway → Client replies |
| **Event** | `{ type: "event", event, payload, seq?, stateVersion? }` | Gateway → Client pushes |

**Critical:** The first message on any WebSocket connection **must** be a `connect` request. All other methods require the connection to be established first.

---

## Schema Source Locations

| Component | Path |
|-----------|------|
| TypeBox definitions | `src/gateway/protocol/schema.ts` |
| Runtime validators (AJV) | `src/gateway/protocol/index.ts` |
| Feature discovery registry | `src/gateway/server-methods-list.ts` |
| Method scope declarations | `src/gateway/method-scopes.ts` |
| Server implementation | `src/gateway/server.impl.ts` |
| Generated JSON Schema | `dist/protocol.schema.json` |
| Swift codegen output | `apps/macos/Sources/OpenClawProtocol/GatewayModels.swift` |

The generated JSON Schema is publicly available on GitHub's raw content CDN for reference implementations.

---

## Core Methods

| Method | Description |
|--------|-------------|
| `connect` | Establish connection (must be first message) |
| `health` | Health check |
| `status` | Gateway status |
| `send` | Send message to agent (requires `idempotencyKey`) |
| `agent` | Run agent turn (requires `idempotencyKey`) |
| `chat.send` | Send chat message (requires `idempotencyKey`) |
| `sessions.list` | List sessions |
| `cron.list` | List cron jobs |
| `node.list` | List connected nodes |
| `system-presence` | Query presence data |

Methods with side effects use an **`idempotencyKey`** parameter to prevent duplicate operations.

---

## Core Events

| Event | Description |
|-------|-------------|
| `tick` | Periodic heartbeat tick |
| `presence` | Presence state update |
| `agent` | Agent run progress/completion |
| `chat` | Chat message event |
| `health` | Health status change |
| `shutdown` | Gateway shutting down |

---

## Protocol Versioning

Clients send `minProtocol` and `maxProtocol` values in the `connect` request. The server rejects incompatible versions. The version constant is defined in `src/gateway/protocol/schema.ts`.

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "token": "...",
    "minProtocol": 3,
    "maxProtocol": 3,
    "client": {
      "instanceId": "stable-client-id",
      "mode": "ui"
    }
  }
}
```

---

## Schema Conventions

- All objects enforce `additionalProperties: false` for strict validation
- `NonEmptyString` type used as default for identifiers
- Top-level `GatewayFrame` uses a type discriminator
- **Unknown frame types are preserved in Swift** for forward compatibility — newer server methods won't break older clients

---

## Adding New Methods (Contributor Reference)

Five-step process for extending the protocol:

1. Define TypeBox schemas in `src/gateway/protocol/schema.ts`
2. Export AJV validator in `src/gateway/protocol/index.ts`
3. Implement handler in `src/gateway/server-methods/`
4. Register in `server-methods-list.ts` and `method-scopes.ts`
5. Run `pnpm protocol:check` to regenerate and verify artifacts

---

## Generation Commands

```bash
pnpm protocol:gen          # Generate JSON Schema (draft-07)
pnpm protocol:gen:swift    # Generate Swift models
pnpm protocol:check        # Verify committed outputs match source
```

---

## Related

- [Gateway WebSocket Protocol](gateway-protocol.md)
- [Network Model](network-model.md)
- [Gateway Authentication](gateway-authentication.md)

# Plugin SDK: Testing

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-testing.md (2026-04-07)

---

## Overview

OpenClaw provides testing utilities for plugin development via the `openclaw/plugin-sdk/testing` subpath. These helpers standardize test patterns across channel plugins, provider plugins, and tool plugins.

---

## Testing Utilities

Import from the dedicated testing subpath:

```typescript
import {
  installCommonResolveTargetErrorCases,
  shouldAckReaction,
  removeAckReactionAfterReply,
} from "openclaw/plugin-sdk/testing";
```

| Export | Purpose |
|--------|---------|
| `installCommonResolveTargetErrorCases` | Shared test cases for target resolution error handling |
| `shouldAckReaction` | Determines whether channels should add acknowledgment reactions |
| `removeAckReactionAfterReply` | Handles reaction cleanup after message delivery |

---

## Channel Plugin Testing

Channel plugin tests should verify:
- **Account resolution** — correct parsing of channel account identifiers
- **Configuration inspection** — config schema validation and defaults
- **Target resolution logic** — address-to-target mapping and error cases

### Standard Error Cases

Use `installCommonResolveTargetErrorCases` to add standardized error handling tests without duplicating boilerplate:

```typescript
import { describe } from "vitest";
import { installCommonResolveTargetErrorCases } from "openclaw/plugin-sdk/testing";
import { MyChannelPlugin } from "./my-channel-plugin";

describe("MyChannelPlugin", () => {
  installCommonResolveTargetErrorCases(MyChannelPlugin);

  // Add channel-specific tests here
});
```

---

## Provider Plugin Testing

Provider plugin tests should verify:
- **Dynamic model resolution** — models returned correctly for given auth context
- **Catalog availability** — model list reflects credentials and plan entitlements

Testing dynamic model resolution when API credentials are present requires either a live test (integration) or careful stubbing of the provider's catalog call.

---

## Runtime Store Testing

For code that depends on `createPluginRuntimeStore`, prefer **per-instance stubs** over prototype mutation to avoid unintended side effects:

```typescript
// Good: per-instance stub
const fakeRuntime = {
  search: { web: vi.fn().mockResolvedValue([]) },
  // ... other runtime methods
};

// Do NOT do: prototype mutation
// MyPlugin.prototype.getRuntime = () => fakeRuntime;  // bad
```

---

## Linting Rules (In-Repository Plugins)

Plugins in the OpenClaw repository must comply with three linting rules:

1. **No monolithic root imports** — do not import `from "openclaw/plugin-sdk"` for subpath-specific utilities; use the appropriate subpath instead.
2. **No direct source directory imports** — import from package paths, not `../../src/...`.
3. **No self-imports** — plugins must not import from themselves.

---

## Contract Tests

The test framework includes contract tests that verify:
- **Registration ownership** — each plugin registers its capabilities under the correct ID
- **Runtime contract compliance** — plugins behave correctly at each lifecycle phase

Contract tests run automatically via the Vitest test suite.

---

## Test Framework

OpenClaw plugins use **Vitest** for testing:

```bash
# Run all plugin tests
vitest run

# Run tests for a specific plugin
vitest run --testPathPattern="my-plugin"

# Run with coverage
vitest run --coverage
```

**Memory-constrained environments:** Vitest worker configuration is supported for limiting memory usage during test runs.

**Coverage thresholds:** In-repository plugins are expected to meet minimum coverage thresholds configured in the repo's Vitest config.

---

## Related Guides

- [Plugin Building Guide](./plugin-building-guide.md) — tool plugin quickstart
- [Plugin SDK Entry Points](./plugin-sdk-entrypoints.md) — entry point and registration API
- [Plugin SDK: Channel Plugins](./plugin-sdk-channel-plugins.md) — channel plugin SDK reference
- [Plugin SDK: Provider Plugins](./plugin-sdk-provider-plugins.md) — provider plugin SDK reference
- [Plugin SDK: Runtime Helpers](./plugin-sdk-runtime.md) — `api.runtime` reference

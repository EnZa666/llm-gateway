# Architecture

## Overview

`llm-gateway` is a thin, stateless execution layer that sits between application code and LLM provider SDKs. It handles the mechanical concerns — provider loading, retry, compliance, telemetry — so callers only deal with intent and result.

All provider choices, model identifiers, system prompts, and compliance rules are runtime data. No rebuild is required when switching providers or updating prompts.

```
agents.json / env var / plain object
  │
  └─► GatewayConfigLoader
            │
            └─ get('agent-name') → ConfiguredLLMGateway
                      │  (pre-binds: system_rules, compiledRules, LLMGateway)
                      │
                      ├─ executeTextTask(variables | string, contextPayload?)
                      │    ├─ resolveInstructions() — {{variable}} substitution
                      │    └─► LLMGateway.executeTextTask(systemRules, instructions, ...)
                      │
                      └─ executeStructuredTask(variables | string, schema, contextPayload?)
                           └─► LLMGateway.executeStructuredTask(...)

LLMGateway (also usable directly)
  │
  ├─ initialize() — dynamic import of provider package (once per instance)
  ├─ withRetry() — up to 3 attempts, exponential backoff + jitter
  ├─ generateText() / generateObject() — Vercel AI SDK
  ├─ filler-text strip (text tasks)
  └─ compliance rules (REPLACE → REJECT)
```

## Key design decisions

### Dynamic provider loading

The provider package (`@ai-sdk/anthropic`, `@ai-sdk/openai`, etc.) is loaded at runtime via `await import(provider_package)` rather than at bundle time. This keeps the module provider-agnostic and lets callers install only the provider they need.

The factory method name (`anthropic`, `openai`, …) is resolved from the loaded module, so adding a new provider requires zero changes to this library.

Both values are validated before the `import()` call fires:

- `isValidPackageName` rejects path-traversal strings (e.g. `../evil`) and Node.js built-in modules (e.g. `child_process`, `os`, `fs`) using `node:module`'s `isBuiltin()` check. Either of those in a config file would otherwise redirect `import()` to an OS-level execution path.
- `isValidFactoryMethod` accepts only safe JS identifiers and explicitly blocks `__`-prefixed names (`__proto__`, `__defineGetter__`) and `constructor` (present on all objects; calling it as a factory is a code-execution vector).

These guards fire at both config-load time (via Zod `.refine()` in `GatewayConfigSchema`) and inside `doInitialize()` as defence-in-depth for values that reach `LLMGateway` directly without going through `GatewayConfigLoader`.

### Promise-caching for concurrent init

`initialize()` stores the in-flight `Promise<void>` in `this.initPromise`. Concurrent callers all await the same promise, so the provider is instantiated exactly once per `LLMGateway` instance regardless of call concurrency.

```typescript
private initialize(): Promise<void> {
  if (this.initPromise === null) {
    this.initPromise = this.doInitialize();
  }
  return this.initPromise;
}
```

A new instance always gets a fresh provider; there is no module-level shared state.

### Typed error surface

Provider and execution failures inside `LLMGateway` are converted to a `ForgeGatewayError` with a `GatewayErrorCode`. HTTP status codes are mapped deterministically; ambiguous cases (HTTP 400) fall back to message heuristics before defaulting to `PROVIDER_SERVER_ERROR`. Callers can `switch` on `err.errorCode` without inspecting raw HTTP responses.

Configuration loading and provider setup have separate boundaries:

- `GatewayConfigLoader` schema validation rejects malformed agent definitions and returns configuration errors around file and environment loading.
- `LLMGateway` validates provider package and factory names again as defence in depth for direct construction.
- Invalid regular-expression sources or flags can still throw before a compliance rule is applied. Callers should treat this as configuration failure and validate or restrict rule input.

### Retry scope

Only `PROVIDER_RATE_LIMIT_EXCEEDED` and `PROVIDER_SERVER_ERROR` are retried — conditions that are transient by definition. Authentication errors, quota exhaustion, context-window violations, schema failures, and compliance violations are thrown immediately; retrying them would waste tokens and delay the error signal.

### Constructor-injected delay

The retry sleep function defaults to `setTimeout`-backed `Promise<void>` but is accepted as a constructor parameter. Tests pass a synchronous no-op (or a spy) to avoid real delays while still verifying that the correct delay values are computed.

### Compliance rule ordering

`REPLACE` rules run before `REJECT` rules. This allows a normalisation pass (e.g. `optimize → optimise`) before a content gate fires, avoiding false positives when the substitution itself would have satisfied the gate.

The order of rules in a configuration is preserved. Within that pass, `REPLACE` rules are applied in array order and then `REJECT` rules are tested against the transformed output.

### Trust and security boundaries

The library accepts provider configuration and compliance patterns as application-controlled input. Those inputs form a trust boundary:

- Package names and factory methods are allow-shaped rather than arbitrary code passed to a shell.
- Provider packages are dynamically imported, so only explicitly supported packages should be installed and used.
- Configuration files should not be treated as secret storage; API credentials should remain in environment variables.
- Diagnostics may contain provider payload details and must not be logged directly or returned to end users.
- Compliance rules are output guards, not prompt-injection isolation or general content-safety controls.

## Module structure

```
src/
  index.ts              — public re-exports
  llm-gateway.ts        — LLMGateway class (provider init, retry, compliance)
  configured-gateway.ts — ConfiguredLLMGateway (pre-bound system rules, template resolution)
  config-loader.ts      — GatewayConfigLoader (fromFile / fromEnv / fromObject)
  errors.ts             — ForgeGatewayError (extends Error, correct instanceof)
  types.ts              — all shared types including AgentDefinition, GatewayConfig,
                          SerializedComplianceRule, GatewayResponseEnvelope, GatewayErrorCode
  __tests__/
    llm-gateway.test.ts   — 14 unit tests for LLMGateway
    config-loader.test.ts — 13 unit tests for GatewayConfigLoader and ConfiguredLLMGateway
```

## Testing approach

Tests mock the Vercel AI SDK (`ai`) and provider packages (`@ai-sdk/anthropic`, `@ai-sdk/openai`) at the module level using `jest.unstable_mockModule`. The `LLMGateway` class is then imported dynamically after mock registration, so all provider loading goes through the mock.

The test suite covers:
- Happy-path text and structured responses
- Compliance rule application (REPLACE, REJECT, ordering)
- Every error code path
- Retry mechanics (success on nth attempt, exhaustion)
- Jitter bounds
- Concurrent-call init idempotency (T14)
- Multi-instance isolation (T13)

## Config-file layer design decisions

### SerializedComplianceRule

`TextComplianceRule` uses live `RegExp` objects, which are not JSON-serialisable. `SerializedComplianceRule` stores `pattern` (RegExp source string) and `flags` (e.g. `"gi"`) separately. `ConfiguredLLMGateway` compiles them to `RegExp` once at construction time, not on each call.

### Template resolution

`{{variable}}` substitution uses a single `String.prototype.replace` call with a capture-group regex. Variables that appear in the template but are absent from the supplied map throw immediately with the missing key named in the message — this surfaces misconfigured templates at call time rather than silently producing empty strings.

The presence check uses `Object.hasOwn` rather than the `in` operator. The `in` operator traverses the prototype chain, so a template variable named `toString` or `constructor` would silently resolve to the inherited function's string representation rather than throw; `Object.hasOwn` restricts the lookup to own properties only.

Passing a plain string bypasses the template entirely; this lets callers override a templated agent with a one-off instruction without touching the config.

### Config validation with Zod

All three entry points (`fromFile`, `fromEnv`, `fromObject`) run the config through `GatewayConfigSchema.parse()` before storing it. The schema enforces:

- `provider_package` must be a valid npm package name and not a Node.js built-in
- `provider_factory_method` must be a safe JS identifier (no `__` prefix, no `constructor`)
- `compliance_rules[].pattern` must be ≤ 500 characters (defensive pattern-length limit; it does not prove a pattern is ReDoS-safe)
- All required fields must be present and correctly typed

Removing the `as GatewayConfig` cast after the Zod parse means TypeScript verifies structural compatibility between the schema's inferred type and `GatewayConfig` at compile time; future drift between the two will be a build error rather than a silent runtime mismatch.

### GatewayConfigLoader as a factory

The loader holds the parsed `GatewayConfig` and constructs a fresh `ConfiguredLLMGateway` on each `get()` call. Callers that want to reuse an instance cache it themselves; the library does not maintain a singleton registry.

## Operational considerations

### Retries

Only rate-limit and server errors enter the retry loop. Retry delays are deterministic in code (`2 s`, `4 s`, `8 s`) plus random jitter of up to `1 s`; each provider call therefore has at most three attempts.

Callers using this library behind an HTTP API should set outer request timeouts that account for the full retry window and add an application-level cancellation strategy where possible.

### Telemetry

Every successful text or structured result includes input and output token counts plus wall-clock execution duration. Telemetry is scoped to one gateway call and is not persisted or exported by the library.

For production observability, callers should:

- record telemetry alongside provider/model identifiers,
- add correlation and user/request identifiers at the application boundary,
- track retry and error-code distributions,
- set cost dashboards around token-volume metrics,
- avoid placing provider response diagnostics in ordinary application logs.

### Deployment

- Build for Node.js ≥ 18 and ESM.
- Install provider SDK peer dependencies explicitly.
- Rebuild and redeploy after TypeScript package updates when provider types or runtime SDK behavior may change.
- Read configuration once where practical, but call `get()` for each agent instance intentionally; the loader does not cache gateways.
- Health checks should verify configuration parsing and provider initialization rather than assuming dynamic import success.

### Testing

The unit suite mocks the Vercel AI SDK and provider modules and therefore tests gateway behavior without network credentials. Live integration tests should cover at least:

- provider authentication and model availability,
- actual token usage field shapes,
- provider-specific 400/402/429 responses,
- schema output compatibility,
- finish reasons,
- malformed compliance rules,
- timeout and cancellation behavior.

## What this library does not do

- **Prompt hosting** — the direct API accepts plain `systemRules`, `instructions`, and `contextPayload`; only the configured-gateway layer adds `{{variable}}` template expansion.
- **Conversation history** — stateless; each call is independent.
- **Streaming** — both methods return after the full response is available.
- **Distributed tracing** — telemetry is returned in the response envelope; span creation is the caller's responsibility.
- **Token budgeting** — `max_tokens` is a provider setting passed through `PhaseRuntimeConfig.runtime_execution.settings`.

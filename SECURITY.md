# Security Policy

## Supported versions

The repository does not currently publish a formal version support matrix. Security fixes
should normally be applied to the latest released package and the current `main` branch.
Older releases may not receive fixes.

## Reporting a vulnerability

Do not open a public issue for a suspected security vulnerability.

Please report vulnerabilities privately through GitHub Security Advisories:

1. Open the repository's **Security** tab.
2. Select **Advisories**.
3. Choose **Report a vulnerability**.

Include enough detail to reproduce the issue, including:

- affected version or commit,
- reproduction steps or a minimal proof of concept,
- expected and actual behavior,
- impact and relevant configuration,
- any known mitigations or suggested fixes.

Please avoid accessing other users' data or disrupting the service while investigating a
vulnerability. Do not include credentials or sensitive provider payloads in reports or logs.

## Response targets

These targets are goals, not guarantees:

- acknowledgement within 5 business days,
- triage and severity assessment within 10 business days,
- coordinated disclosure after a fix is available.

Complex fixes may require additional time. Reporters will be credited unless they request
otherwise.

## Security considerations

`llm-gateway` has several trust boundaries that applications must account for:

- **Dynamic imports:** provider packages and factory names are validated before runtime import,
  but packages execute in the application process. Only install dependencies you trust.
- **Configuration:** configuration files are application-controlled input. Do not store API
  keys or long-lived credentials in JSON configuration.
- **Regular expressions:** compliance patterns are applied to generated text. Keep patterns
  narrow and test them for catastrophic backtracking. The 500-character pattern limit is a
  defensive guard, not proof that a pattern is safe.
- **Prompt and output handling:** instruction templates, compliance rules, and filler removal
  do not prevent prompt injection or provide general content safety.
- **Diagnostics:** `ForgeGatewayError.diagnostics` may contain provider response details,
  request identifiers, or partial sensitive payload hints. Treat it as internal debugging data.
- **Dependencies:** keep Node.js, TypeScript, Vercel AI SDK, provider SDKs, and Zod on
  maintained and patched versions.

## Safe deployment practices

- load credentials only from environment variables or a secret manager,
- restrict configuration access to application administrators,
- use network egress controls around provider connections,
- apply request and total retry deadlines,
- log typed error codes rather than raw provider payloads,
- add application-level authentication and authorization before exposing gateway methods,
- pin reviewed versions of provider SDKs and model identifiers,
- run unit and integration tests before production rollout.

# Baseten hardening, 2026-11-26

Baseline `5c6fc17`. Reviewed managed and custom deployment URLs, native credential handling and response envelopes, the pinned AI SDK driver, streaming, and consumer module resolution.

- `5880eb8` validates and canonicalizes the configured HTTPS endpoint, disables native redirects, preserves caller options, and distinguishes malformed successful replies from native error responses. Native errors retain structured details with the configured key redacted.
- `0d16cfc` places bearer auth in the protected descriptor and preserves the resolved model, tool, sampling and stream options. The driver uses the pinned AI SDK's OpenAI-compatible response and SSE normalization. [Baseten OpenAI compatibility](https://www.baseten.co/resources/changelog/baseten-is-fully-openai-compatible/), [Baseten Model APIs example](https://www.baseten.co/resources/changelog/beam-10-available-on-baseten/)

Four deterministic regressions failed against the baseline. All eight final tests passed on published Kujo 1.2.0 and local 1.10.0 with the pinned AI SDK v1.1.0. All eight also passed on 1.10.0 with AI SDK `d69c472`. The archived candidate's public exports resolved in a separate consumer with the pinned dependency. All inference used injected fixture transports.

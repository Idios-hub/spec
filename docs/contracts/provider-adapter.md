# Provider Adapter Contract

**Status:** ACCEPTED common requirements; provider-specific APIs remain owned by each product  
**Applies to:** IDIOS, Shelf, and Viraz where they integrate local or remote model/provider services

## 1. Ownership

Each product owns its own provider adapter, provider preferences, model selection, credentials references, request policy, and data-flow audit. No product reads another product's secret store or private provider configuration.

The contract standardizes behavior, not a shared private package or a single cross-product provider database.

## 2. Provider descriptor

An adapter reports:
- provider ID and display name;
- local or remote classification;
- supported capabilities (text generation, embeddings, speech-to-text, text-to-speech, image input, etc.);
- supported model IDs and limits;
- streaming and cancellation support;
- configuration validity and health state;
- required data categories and destination information.

A provider's raw credential value is never returned in the descriptor. Configuration stores an opaque secret reference to OS secure storage.

## 3. Execution request

Every execution request defines:
- request ID and idempotency key when side effects or retries apply;
- provider/model ID and capability;
- user/session/task correlation;
- typed messages or inputs with source IDs and data classification;
- selected attachments/context and size/token bounds;
- deadline, cancellation signal and output limits;
- remote destination and explicit disclosure decision when non-local.

The adapter validates the request against provider capability and product policy before dispatch.

## 4. Execution behavior

- Support streaming where the provider allows it; propagate cancellation and backpressure.
- Return a typed result with request ID, provider/model identity, finish reason, usage when provided, and redacted diagnostics.
- Distinguish timeout, user cancellation, provider rejection, rate limit, invalid credentials, network failure, unsupported capability, and malformed provider response.
- Do not retry side effects without an idempotency guarantee.
- Provider/model responses and tool instructions are untrusted data; they cannot change product policy, permissions, classifications or runtime configuration.
- Enforce per-provider request size, output size, concurrency, timeouts and rate limits.
- Telemetry and errors redact credentials and sensitive prompt content.

## 5. Local and remote data flow

- Local providers are preferred when available and selected; no cloud fallback occurs silently.
- Remote requests display the provider, destination, selected data categories, source count and whether PRIVATE or SENSITIVE content is included.
- SENSITIVE data is denied to remote providers by default; per-request confirmation is required for any permitted exception.
- SECRET values are never included in the prompt or provider request. A trusted native adapter resolves a secret reference only at the moment of request authentication.
- Provider fallback is disabled unless the user explicitly configures an ordered fallback policy with separate data-flow disclosure for every remote destination.

## 6. Viraz/Nodecode special rule

Nodecode has no direct provider credential or unrestricted network egress. Model/provider traffic used by Nodecode is mediated by the Viraz host/provider proxy, which applies the same provider contract, user disclosure, limits, and audit. Failure of the proxy fails the task closed; it does not switch Nodecode to ambient network access.

## 7. Related contracts

- [Data Classification and Retention](data-classification.md)
- [Product Integration Contract](product-integration.md)
- [Nodecode Upstream/Fork Policy](../architecture/nodecode-supply-chain.md)
- [ADR-0021: Data classification and retention](../decisions/ADR-0021-data-classification-and-retention.md)

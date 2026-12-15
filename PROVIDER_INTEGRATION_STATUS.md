# Provider Integration Status

## Summary

- Provider registration file: `server/src/providers/index.ts`
- Registered provider entries: 114
- Provider adapter files: 75
- Shared chat transport: `server/src/providers/openai-compat.ts`
- Provider implementation remains mixed: OpenAI-compatible shared adapters plus provider-specific adapters for native request/response differences.

## Status rules

- `VERIFIED`: implementation and mock/unit coverage pass.
- `LIVE NOT VERIFIED`: implementation exists but no live provider credential was tested.
- `BLOCKED`: live verification cannot proceed without credentials or provider access.

## NVIDIA NIM

- Status: VERIFIED for local and mock behavior; LIVE NOT VERIFIED.
- Registration: `nvidia` at `https://integrate.api.nvidia.com/v1`.
- Adapter: existing `OpenAICompatProvider`.
- Timeout: 180 seconds with environment override support.
- Tool calls: parallel tool calls are pinned off for NVIDIA.
- Discovery: NVIDIA is an allowlisted candidate, but the default initialized DB contains NVIDIA catalog-owned rows and returns `catalog_managed`; the allowlist only takes effect when the signed catalog no longer manages NVIDIA.
- Tests: provider, discovery, streaming, retry, fallback, and routing coverage passed.

## Other providers

- INSPECTED through the registry and extensive provider/route test suites.
- IMPLEMENTATION is provider-dependent and intentionally retains provider-specific subclasses rather than duplicating adapters.
- Exact live API claims for every provider cannot be made without live credentials.
- Provider-specific official base URLs, authentication methods, discovery behavior, and modal capabilities must remain catalog/adapter evidence rather than inferred defaults.

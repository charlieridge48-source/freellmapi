# Release Readiness

**Decision: NOT LIVE-VERIFIED; CODEBASE TESTS VERIFIED.**

## Ready

- Repository builds and lints.
- Complete mock/unit/integration suites pass under the supported Node runtime.
- NVIDIA built-in discovery is implemented and pushed to a dedicated feature branch.
- Catalog and operator-managed model precedence remain preserved.
- No application-level vulnerability was confirmed; compatible dependency updates cleared the reported npm advisories (`npm audit` and `npm audit --omit=dev`: zero vulnerabilities).
- NVIDIA discovery remains gated on a catalog-unmanaged deployment, which the bundled baseline does not provide.
- Opt-in Watchtower image is digest-pinned; compose plugin validation is unavailable in this environment.

## Blocked

- Authenticated live NVIDIA `/v1/models` and chat-completion verification.
- Live Nemotron streaming and tool-call verification.
- Live pricing/availability evidence.
- Independent external provider live verification.
- Production secret provisioning and deployment credential validation.
- GitHub Actions CI and Docker PR runs are `action_required` and have no jobs, awaiting approval; the root policy reason is inaccessible to this session.

## Release conditions

Do not represent Nemotron or NVIDIA NIM as live-verified until an authenticated API test is performed without exposing credentials.

Do not merge or publish a release without explicit approval.

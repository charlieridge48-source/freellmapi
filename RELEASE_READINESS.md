# Release Readiness

**Decision: NOT LIVE-VERIFIED; CODEBASE TESTS VERIFIED.**

## Ready

- Repository builds and lints.
- Complete mock/unit/integration suites pass under the supported Node runtime.
- NVIDIA built-in discovery is implemented and pushed to a dedicated feature branch.
- Catalog and operator-managed model precedence remain preserved.
- Security review found no verified repository vulnerabilities.

## Blocked

- Authenticated live NVIDIA `/v1/models` and chat-completion verification.
- Live Nemotron streaming and tool-call verification.
- Live pricing/availability evidence.
- Independent external provider live verification.
- Production secret provisioning and deployment credential validation.

## Release conditions

Do not represent Nemotron or NVIDIA NIM as live-verified until an authenticated API test is performed without exposing credentials.

Do not merge or publish a release without explicit approval.

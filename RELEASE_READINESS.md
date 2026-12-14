# Release Readiness

**Decision: NOT LIVE-VERIFIED; CODEBASE TESTS VERIFIED.**

## Ready

- Repository builds and lints.
- Complete mock/unit/integration suites pass under the supported Node runtime.
- NVIDIA built-in discovery is implemented and pushed to a dedicated feature branch.
- Catalog and operator-managed model precedence remain preserved.
- No code vulnerability was confirmed by the security review; dependency audit advisories remain unresolved.
- NVIDIA discovery remains gated on a catalog-unmanaged deployment, which the bundled baseline does not provide.
- Opt-in Watchtower image is digest-pinned; compose plugin validation is unavailable in this environment.

## Blocked

- Authenticated live NVIDIA `/v1/models` and chat-completion verification.
- Live Nemotron streaming and tool-call verification.
- Live pricing/availability evidence.
- Independent external provider live verification.
- Production secret provisioning and deployment credential validation.
- `npm audit` remediation: 27 total advisories (2 critical, 10 high, 15 moderate); production dependency tree has 18 (9 high, 9 moderate). Updates require compatibility review and approval.
- GitHub Actions CI and Docker PR runs are `action_required` and have no jobs, awaiting approval; the root policy reason is inaccessible to this session.

## Release conditions

Do not represent Nemotron or NVIDIA NIM as live-verified until an authenticated API test is performed without exposing credentials.

Do not merge or publish a release without explicit approval.

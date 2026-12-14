# Security Review

**Review status:** The opt-in Watchtower mutable-tag risk is mitigated by pinning its multi-architecture manifest digest. Compatible dependency updates have been applied; both full and production-only `npm audit` runs now report zero vulnerabilities. No application-level exploitability was established.

## Reviewed areas

- Provider and API-key storage
- Key encryption and logging
- Authentication and authorization
- CORS and proxy security
- SSRF protections
- Input validation
- SQL/database access
- Unsafe deserialization and path handling
- Logging and secret redaction
- Dependency manifests
- Container startup and privileges
- GitHub workflow configuration

## Findings

| # | Severity | Evidence | Confidence |
|---|----------|----------|------------|
| 1 | HIGH (mitigated) | `docker-compose.yml:61` now pins `nickfedor/watchtower:1.22.3` to registry manifest `sha256:2f8f2a9bd21a195b3b650409532a20f6aada8ef5834f00d0d7a999dee0779a81`. This prevents silently substituted tag content. The Docker socket remains root-equivalent by design and is opt-in. | 8/10 |
| 2 | CRITICAL (resolved) | The pre-remediation lockfile contained `concurrently@9.2.4` and `shell-quote@1.9.0`; compatible updates now resolve them to `9.2.5` and `1.12.0`. Both are development dependencies. | 10/10 affected-version match; reachability unassessed |
| 3 | HIGH (resolved) | The pre-remediation tree had 10 high advisories (9 production-only), including advisories affecting MCP, `fast-uri`, React Router, and Vite. Compatible lockfile updates were applied; current audit reports zero. | 10/10 affected-version match; reachability unassessed |
| 4 | MEDIUM (resolved) | The pre-remediation tree had 15 moderate advisories (9 production-only). Compatible lockfile updates were applied; current audit reports zero. | 10/10 audit result |

`npm audit fix` was run without `--force` after explicit authorization. It changed only `package-lock.json` and reported 9 packages added, 59 removed, and 51 changed. Both `npm audit` and `npm audit --omit=dev` now report zero vulnerabilities. The full test suite, build, lint, migration tests, and local Docker build passed after the updates.

Advisory presence does not establish that a vulnerable code path is reachable in FreeLLMAPI. A zero-audit result is not a guarantee of security or a substitute for ongoing dependency review.

## Limitations

This review does not replace an independent deployment security audit, penetration test, secret-service rotation review, or live provider credential test. CI and Docker PR runs have `action_required` conclusions with zero jobs and no recorded approvals; the repository Actions permission endpoint returned HTTP 403, so the specific approval policy could not be inspected.

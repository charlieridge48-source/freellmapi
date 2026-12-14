# Security Review

**Review status:** A verified supply-chain risk in the opt-in Watchtower image reference was mitigated by pinning its multi-architecture manifest digest. Automated dependency auditing found unresolved advisories; this is not a clean security bill of health.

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
| 2 | CRITICAL (dependency advisory) | `package-lock.json:5105-5117` locks `concurrently@9.2.4` and transitive `shell-quote@1.9.0` (`:10547-10551`), both covered by critical npm advisories. Both are development dependencies; application exploitability is not established. | 10/10 affected-version match; reachability unassessed |
| 3 | HIGH (dependency advisories) | Full tree: 10 high advisories. Production-only tree: 9 high, including `@modelcontextprotocol/sdk@1.29.0` (`package-lock.json:2750-2754`), `fast-uri@3.1.5` (`:6319-6322`), `react-router@7.18.2` (`:9951-9954`), and `vite@8.2.2` (`:11600-11603`). Fixes reported available. | 10/10 affected-version match; reachability unassessed |
| 4 | MEDIUM (dependency advisories) | Full tree reports 15 moderate advisories; production-only tree reports 9 moderate. | 10/10 affected-version match; reachability unassessed |

The audit was run against the checked-out lockfile with `npm audit` and `npm audit --omit=dev`. Advisory presence does not establish that a vulnerable code path is reachable in FreeLLMAPI. Automated dependency updates were not applied because they may alter dependency versions and require installation and compatibility testing.

An `npm audit fix --dry-run` preview reports 9 packages added, 59 removed, and 51 changed. This is too broad to apply without owner approval and follow-up verification.

## Limitations

This review does not replace an independent deployment security audit, penetration test, secret-service rotation review, or live provider credential test. CI and Docker PR runs have `action_required` conclusions with zero jobs and no recorded approvals; the repository Actions permission endpoint returned HTTP 403, so the specific approval policy could not be inspected.

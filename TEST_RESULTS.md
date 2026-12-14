# Test Results

## Supported runtime

The project declares Node `>=20.18.0 <25.0.0` and `.nvmrc` specifies `22`.

All full-suite results below used Node `22.24.0`.

## Complete suite

| Command | Result |
|---|---|
| `npx --yes -p node@22 -c 'npm test'` | PASS |
| Bootstrap | 2 passed, 3 skipped |
| Hooks | 9 passed |
| Docker | 3 passed |
| Server | 514 files passed; 6,918 passed, 6 skipped |
| CLI | 8 files passed; 215 passed, 1 skipped |
| Client | 91 files passed; 647 passed |
| i18n | 60 locales and 1,437 keys passed |

## Build and lint

| Command | Result |
|---|---|
| `npx --yes -p node@22 -c 'npm run build'` | PASS |
| `npx --yes -p node@22 -c 'npm run lint'` | PASS |
| `npx --yes -p node@22 -c 'npm run test:migrations -w server'` | 1 file passed; 3 tests passed |
| `docker build --tag freellmapi:pr-audit .` | PASS; local image only, no publish |

## NVIDIA-focused suite

| Command | Result |
|---|---|
| `npx --yes -p node@22 -c 'npm test -w server -- --run src/__tests__/services/builtin-model-discovery.test.ts src/__tests__/routes/builtin-model-discovery.test.ts src/__tests__/providers/openai-compat.test.ts'` | 3 files passed; 141 tests passed |

## Known environment note

The first Node 26 aggregate run was blocked by the project's supported-runtime guard. The native `better-sqlite3` module was subsequently rebuilt for Node 22 before the successful rerun.

## Post-remediation verification

| Command | Result |
|---|---|
| `npx --yes -p node@22 -c 'npm audit fix'` | PASS; no `--force`; updated only `package-lock.json` |
| `npx --yes -p node@22 -c 'npm audit'` | PASS; 0 vulnerabilities |
| `npx --yes -p node@22 -c 'npm audit --omit=dev'` | PASS; 0 vulnerabilities |
| `npx --yes -p node@22 -c 'npm test'` | PASS; server 514 files / 6,918 passed and 6 skipped; CLI 8 files / 215 passed and 1 skipped; client 91 files / 647 passed; i18n passed |
| `npx --yes -p node@22 -c 'npm run build && npm run lint && npm run test:migrations -w server'` | PASS; build, lint, and 3 migration tests |
| `docker build --tag freellmapi:pr-audit-remediated .` | PASS; local image only, no publish |

The post-update client build warns that `__dirname` is unsupported by Vite's native config loader and that the main JavaScript chunk is 627 kB, above the 500 kB warning threshold. The build succeeds; these warnings were not suppressed.

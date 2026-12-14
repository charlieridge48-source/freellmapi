# Test Results

## Supported runtime

The project declares Node `>=20.18.0 <25.0.0` and `.nvmrc` specifies `22`.

All full-suite results below used Node `22.24.0`.

## Complete suite

| Command | Result |
|---|---|
| `npm test` | PASS |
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
| `npm run build` | PASS |
| `npm run lint` | PASS |

## NVIDIA-focused suite

| Command | Result |
|---|---|
| Built-in discovery, route, and OpenAI-compatible provider suites | 3 files passed; 141 tests passed |

## Known environment note

The first Node 26 aggregate run was blocked by the project's supported-runtime guard. The native `better-sqlite3` module was subsequently rebuilt for Node 22 before the successful rerun.

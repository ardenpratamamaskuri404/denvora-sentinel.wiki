# CLI Reference

**Executable:** `dvs`

> Note: `version`, `settings`, `rules`, `scan`, `secrets`, and `audit-config` are active in `v0.3`. Remaining commands follow the roadmap milestones below.

## Commands

| Command | Purpose | Target Phase |
|---|---|---:|
| `dvs` | Launch interactive TUI (or help in non-TTY) | `v0.1` (Active) |
| `dvs version` | Print version, commit, build date, Go version | `Phase 0` (Active) |
| `dvs settings` | Print resolved Sentinel config path and non-secret settings | `Phase 0` (Active) |
| `dvs rules` | List active rules (`secrets`, `audit-config`) and rule-set version | `v0.2` / `v0.3` (Active) |
| `dvs scan <path>` | Run enabled local scanners on a project | `v0.2`+ (Active) |
| `dvs secrets <path>` | Run only the Secret Scanner | `v0.2` (Active) |
| `dvs audit-config <path>` | Inspect local configuration files for risky settings | `v0.3` (Active) |
| `dvs deps <path>` | Inspect manifests/lockfiles (`--offline` supported) | `v0.4` |
| `dvs domain <domain>` / `dvs url <url>` | Multi-engine domain/URL safety & passive tech-stack check (`--offline` supported) | `v0.5` |
| `dvs git-history <path>` | Scan Git commit history for leaked secrets | `v0.6` |
| `dvs findings` | Browse findings from a persisted scan | `v0.7` |
| `dvs history` / `dvs history clear` | List or clear saved local scan history | `v0.7` |
| `dvs report` | Export scan results (`json`, `html`, `sarif`) | `v0.2` / `v0.7` |
| `dvs init` | Scaffold a `.dvs.yaml` configuration file | `v0.7` |

## Exit Codes

| Code | Meaning |
|---:|---|
| `0` | Completed with no policy-defined failure |
| `1` | General application error |
| `2` | Invalid arguments or configuration |
| `3` | Findings met or exceeded configured `--fail-on` threshold |
| `4` | Scan could not complete |
| `5` | Requested path or resource unavailable |

See `docs/CLI-SPECIFICATION.md` and `docs/CONFIG-SCHEMA.md` in the repository for full flag, `.dvs.yaml`, and JSON/SARIF output contracts.

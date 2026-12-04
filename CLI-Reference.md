# CLI Reference

**Executable:** `dvs`

> Note: Commands below reflect the frozen baseline contract for `v0.x`–`v1.0` in `docs/CLI-SPECIFICATION.md`.

## Planned Commands

| Command | Purpose | Target Phase |
|---|---|---:|
| `dvs` | Launch interactive TUI (or help in non-TTY) | `v0.1` |
| `dvs version` | Print version, commit, build date, Go version | `Phase 0` |
| `dvs init` | Scaffold a `.dvs.yaml` configuration file | `v0.7` |
| `dvs scan <path>` | Run enabled local scanners on a project | `v0.2` |
| `dvs secrets <path>` | Run only the Secret Scanner | `v0.2` |
| `dvs audit-config <path>` | Inspect local configuration files for risky settings | `v0.3` |
| `dvs deps <path>` | Inspect manifests/lockfiles (`--offline` supported) | `v0.4` |
| `dvs findings` | Browse findings from a scan | `v0.2` / `v0.6` |
| `dvs history` | List saved local scan history (`dvs history clear` to delete) | `v0.6` / `v0.7` |
| `dvs report` | Export scan results (`json`, `html`, `sarif`) | `v0.2` / `v0.6` / `v0.7` |
| `dvs rules` | List active rules and rule-set version | `v0.2` |
| `dvs settings` | Print resolved Sentinel config path and non-secret settings | `v0.1` |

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

# CLI Reference

**Executable:** `dvs`

> **Stable v1.0.0 Contract:** All 15 core CLI commands and `dvs` TUI are active and verified across Linux, Windows, and macOS.

## Commands

| Command | Purpose | Status |
|---|---|---:|
| `dvs` | Launch interactive TUI (or help in non-TTY) | Active (`v1.0`) |
| `dvs version` | Print version, commit, build date, Go version | Active (`v1.0`) |
| `dvs settings` | Print resolved Sentinel config path and non-secret settings | Active (`v1.0`) |
| `dvs rules` | List active rules (`secrets`, `audit-config`, `code`) and rule-set version | Active (`v1.0`) |
| `dvs scan <path>` | Run enabled local scanners (`secrets`, `audit-config`, `deps`, `code`) | Active (`v1.0`) |
| `dvs secrets <path>` | Run only the Secret Scanner (`--show-context` redacted) | Active (`v1.0`) |
| `dvs audit-config <path>` | Inspect Docker/Compose/`.env`/config files for risky settings | Active (`v1.0`) |
| `dvs deps <path>` | Inspect `go.mod`, `package-lock.json`, `requirements.txt` (`--offline` supported) | Active (`v1.0`) |
| `dvs code <path>` | Run scoped heuristic Go, JS/TS, and Python security checks | Active (`v1.0`) |
| `dvs git-history [path]` | Scan Git commit history diffs with redaction + `--print-hook`/`--install-hook` | Active (`v1.0`) |
| `dvs domain <domain>` / `dvs url <url>` | Multi-engine domain/URL safety (`SAFE`/`CAUTION`/`RISKY`) + tech clues (`--offline` supported) | Active (`v1.0`) |
| `dvs findings` | Browse persisted sanitized findings (`--scan-id`, `--severity`) | Active (`v1.0`) |
| `dvs history` / `dvs history clear` | List or prune/clear saved SQLite scan history (`--before`, `--yes`) | Active (`v1.0`) |
| `dvs report` | Export saved or direct reports (`text`, `json`, `html`, `sarif`) | Active (`v1.0`) |
| `dvs init` | Scaffold a `.dvs.yaml` project configuration file | Active (`v1.0`) |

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

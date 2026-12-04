# Usage & System Workflow

## Why Denvora Sentinel Exists

Modern projects collect accidental secrets in `.env` and config files, insecure Docker/Compose defaults, vulnerable third-party dependencies, and risky code patterns. **Denvora Sentinel** (`dvs`) brings defensive inspection into a single, offline-first Go CLI and optional Bubble Tea TUI—with zero telemetry and strict secret redaction.

## Intended Workflows

- **Interactive TUI (`dvs`):** Browse dashboard totals, start scans (`r`), filter findings (`/`), inspect redacted evidence and remediation, and export reports.
- **Direct CLI:**
  - `dvs version` — binary and rule-set metadata
  - `dvs scan .` — run enabled local scanners (`--format text|json|sarif`, `--fail-on <severity>`)
  - `dvs secrets . --show-context` — run Secret Scanner only with redacted line context
  - `dvs audit-config ./deploy` — inspect application configuration files
  - `dvs deps . --offline` — inspect dependency manifests/lockfiles
  - `dvs report --scan-id <id> --format html --output report.html` — export sanitized reports
  - `dvs history` / `dvs history clear` — inspect or prune local SQLite history

## End-to-End Pipeline

1. **Input & Config:** Resolve `CLI flags > DVS_* env > ./.dvs.yaml > user config > defaults`.
2. **Target Validation:** Canonicalize path via `filepath.EvalSymlinks` and verify readable directory.
3. **Safe File Walker:** Enforce default/`.dvsignore` exclusions, skip symlinks (`SKIPPED_SYMLINK`), skip files `> 2 MiB`, and skip binary files (`8 KiB` null-byte check).
4. **Scanner Registry:** Execute `RE2` (`regexp`) patterns and scoped auditors without printing or modifying files.
5. **Redactor & Normalizer:** Mask secrets (`[REDACTED]` / `4****4`), compute deterministic `Finding.ID` (never hashing raw secrets), and emit `Finding` + `Diagnostic` records.
6. **Storage & Presenters:** Persist sanitized history to pure-Go SQLite (`modernc.org/sqlite`) if enabled and render CLI, TUI, JSON, HTML, or SARIF 2.1.0 output.

See `docs/USAGE-AND-WORKFLOW.md` in the repository for diagrams and detailed examples.

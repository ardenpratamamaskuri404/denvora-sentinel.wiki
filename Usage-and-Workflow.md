# Usage & System Workflow

## Why Denvora Sentinel Exists

Modern projects collect accidental secrets in `.env` and config files, insecure Docker/Compose defaults, vulnerable third-party dependencies, and risky code patterns. **Denvora Sentinel** (`dvs`) brings defensive inspection into a single, offline-first Go CLI and optional Bubble Tea TUI—with zero telemetry and strict secret redaction.

## Intended Workflows

- **Interactive TUI (`dvs`):** Browse dashboard totals & scope controls, switch tabs with `1`–`7`, start scans (`s`/`r`), inspect domains (`d`), filter findings (`/`), and view CLI quick-help (`?`).
- **Direct CLI:**
  - `dvs version` — binary and rule-set metadata
  - `dvs check <path|domain|url>` — smart one-command target detection & scan
  - `dvs scan .` — run enabled local scanners including Go AST SAST (`--format text|json|html|sarif`, `--fail-on <severity>`)
  - `dvs secrets . --show-context` — run Secret Scanner only with redacted line context
  - `dvs audit-config ./deploy` — inspect application configuration files
  - `dvs deps . --offline` — inspect dependency manifests/lockfiles
  - `dvs sbom . --format cyclonedx` — export CycloneDX 1.5 or SPDX 2.3 JSON SBOM
  - `dvs domain example.com` / `dvs url https://example.com` — passive safety + Threat-Intel check
  - `dvs report --scan-id <id> --format html --output report.html` — export sanitized reports
  - `dvs history` / `dvs history clear --yes` — inspect or prune local SQLite history
  - `dvs update [--check]` — self-update to latest SHA-256 verified release

## End-to-End Pipeline

1. **Input & Config:** Resolve `CLI flags > DVS_* env > ./.dvs.yaml > user config > defaults`.
2. **Target Validation:** Canonicalize path via `filepath.EvalSymlinks` and verify readable directory.
3. **Safe File Walker:** Enforce default/`.dvsignore` exclusions, skip symlinks (`SKIPPED_SYMLINK`), skip files `> 2 MiB`, and skip binary files (`8 KiB` null-byte check).
4. **Scanner Registry:** Execute `RE2` (`regexp`) patterns and scoped auditors without printing or modifying files.
5. **Redactor & Normalizer:** Mask secrets (`[REDACTED]` / `4****4`), compute deterministic `Finding.ID` (never hashing raw secrets), and emit `Finding` + `Diagnostic` records.
6. **Storage & Presenters:** Persist sanitized history to pure-Go SQLite (`modernc.org/sqlite`) if enabled and render CLI, TUI, JSON, HTML, or SARIF 2.1.0 output.

See `docs/USAGE-AND-WORKFLOW.md` in the repository for diagrams and detailed examples.

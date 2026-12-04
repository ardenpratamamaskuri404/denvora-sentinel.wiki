# System Architecture

**Architecture Style:** Modular monolith, CLI-first  
**Primary Language:** Go (`1.26+`)

## Overview

Both direct CLI commands (`Cobra`) and the optional interactive terminal interface (`Bubble Tea` + `Lipgloss` + `Bubbles`) invoke the same application services in `internal/app`. Scanners never print directly to stdout/stderr or mutate scanned files.

## Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Go (`1.26+`, `CGO_ENABLED=0`) | Single-binary cross-platform distribution |
| CLI | Cobra | Subcommands, flags, predictable help & exit codes |
| TUI | Bubble Tea / Lipgloss / Bubbles | Keyboard-first terminal interface |
| Persistence | Pure-Go SQLite (`modernc.org/sqlite`) | Optional local scan history (sanitized only, zero CGO) |
| Rules & Config | YAML & Go structs | Linear-time `RE2` (`regexp`) patterns |
| Export | JSON, HTML, SARIF 2.1.0, CycloneDX/SPDX SBOM | Versioned schemas for humans and CI pipelines |

## Scanner Contract

Every scanner module must:
- Accept a validated local scan target and cancellation `context.Context`.
- Respect default and user-defined exclusions, file-size limits, binary detection, and symlink containment.
- Emit structured `Finding` and `Diagnostic` records without printing directly.
- Never store or leak unredacted secret material.

See `docs/SYSTEM-ARCHITECTURE.md` in the repository for the full architectural specification.

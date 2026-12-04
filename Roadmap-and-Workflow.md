# Release Roadmap & Git Workflow

## Phased Release Plan

| Phase | Milestone | Focus |
|---|---|---|
| **Phase 0** | Product Foundation | Governance, specs freeze, Go module skeleton, `dvs version`, CI workflow |
| **v0.1** | CLI & TUI Foundation | Cobra command tree, shared `internal/app` interfaces, Bubble Tea TUI shell |
| **v0.2** | Secret Scanner | Safe local walker, RE2 rules, redaction pipeline, JSON v1, fixtures |
| **v0.3** | Configuration Auditor | Scoped local config checks and remediation fixtures |
| **v0.4** | Dependency Auditor | Manifest/lockfile parsing and explicit online/offline advisory lookups |
| **v0.5** | Code Security Analyzer | Scoped pattern checks with confidence labels and false-positive tests |
| **v0.6** | Reporting & History | Pure-Go SQLite sanitized history and accessible HTML export |
| **v0.7** | CI/CD, SARIF & Policy Gates | SARIF 2.1.0, `--fail-on <severity>`, `dvs history clear`, `dvs init` |
| **v0.8** | Quality & Release Candidate | Large-repo benchmarks, multi-size TUI tests, threat review |
| **v1.0** | Stable Release | Frozen contracts, cross-platform binaries, changelog, release notes |

Track live progress on the **[Denvora Sentinel Release Roadmap Project](https://github.com/users/ardenpratamamaskuri404/projects/2)**.

## Mandatory Repository Rules

1. **English by Default:** All source code, comments, documentation, commit messages, and PRs must be written in English.
2. **Pull Requests Required for `main`:** Never develop or push directly to `main`. Every merge to `main` requires a Pull Request.
3. **Commit Every Change:** Commit every addition, edit, fix, or documentation update promptly using focused, atomic Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `security:`).
4. **Apache-2.0 License:** All contributions follow the Apache License 2.0.

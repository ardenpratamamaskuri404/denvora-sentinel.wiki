# Release Roadmap & Git Workflow

## Phased Core Release Plan (`Phase 0` → `v1.0`)

| Phase | Milestone | Focus | Status |
|---|---|---|---|
| **Phase 0** | Product Foundation | Governance, specs freeze, Go module skeleton, `dvs version`, CI workflow | Done |
| **v0.1** | CLI & TUI Foundation | Cobra command tree, shared `internal/app` interfaces, Bubble Tea TUI shell | Done |
| **v0.2** | Secret Scanner | Safe local walker, RE2 rules, redaction pipeline, JSON v1, fixtures | Done |
| **v0.3** | Configuration Auditor | Scoped Dockerfile/Compose/`.env`/app config checks & remediation fixtures | Done |
| **v0.4** | Dependency Auditor | Manifest/lockfile parsing and explicit `--offline` / OSV advisory checks | Done |
| **v0.5** | Domain & URL Safety | Multi-engine check (`Lexical`, `DNS`, `RDAP`, `TLS`, `HTTP`, `Tech Fingerprint`) | Done |
| **v0.6** | Code & Git History | Scoped heuristic code analyzer + `dvs git-history` commit leak scan | Done |
| **v0.7** | History, HTML & SARIF | Pure-Go SQLite history, HTML/SARIF 2.1.0, `--fail-on`, `dvs history clear`, `dvs init` | Done |
| **v0.8** | Quality & Release Candidate | Large-repo benchmarks, multi-size TUI tests, threat model review | Done |
| **v1.0** | Stable Core Release | Frozen contracts, signed binaries, changelog, public release notes | Done |

## Long-Term Cybersecurity Suite (`v1.5` → `v3.0`)

- **v1.5 *(Done — `v1.5.0`–`v1.5.3`)*:** Go AST SAST (`AST-GO-001..003`), SBOM (`CycloneDX 1.5` / `SPDX 2.3` via `dvs sbom`), keyless Cloudflare Security DoH Threat-Intel + HTTP payload malware checks (`DOM-HTTP-*`), smart `dvs check`, hardened `dvs update`, full-screen obsidian-silver TUI + detailed Domain breakdown, and SLSA Build Provenance Attestation (`actions/attest-build-provenance`) + deterministic builds (`TM-10`).
- **v2.0:** Infrastructure & IaC (`Terraform`, `Kubernetes`, `GitHub Actions`), containers, and authorized read-only cloud CSPM.
- **v2.5:** Blue-Team host hardening (`dvs host`), YARA/webshell triage (`dvs yara`), and log forensics (`dvs logs`).
- **v3.0:** Open Plugin SDK (`YAML`, `YARA`, `OPA/Rego`, optional Python AI/DFIR worker) and compliance mapping (`OWASP`, `CIS`, `SOC 2`).

Track live progress on the **[Denvora Sentinel Release Roadmap Project](https://github.com/users/ardenpratamamaskuri404/projects/2)**.

## Mandatory Repository Rules

1. **English by Default:** All source code, comments, documentation, commit messages, and PRs must be written in English.
2. **Pull Requests Required for `main`:** Never develop or push directly to `main`. Every merge to `main` requires a Pull Request (enforced by branch ruleset).
3. **Commit Every Change:** Commit every addition, edit, fix, or documentation update promptly using focused, atomic Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `security:`).
4. **Apache-2.0 License:** All contributions follow the Apache License 2.0 (`LICENSE` + `NOTICE`).

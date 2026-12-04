# Denvora Sentinel Wiki

**Inspect. Understand. Secure.**

Welcome to the official **Denvora Sentinel** (`dvs`) Wiki — a CLI-first application security toolkit built in Go for developers and security practitioners.

> **Current Status:** **`v1.5.3` Hardened Supply-Chain, Full-Screen TUI & Deep Threat-Intel Release** (`Phase 0` → `v1.5.3` complete; Go `1.26+`, monochrome TUI, keyless Cloudflare DoH Threat-Intel + HTTP payload inspection, and SLSA provenance attestations).

## Navigation

- **[Home](Home)** — Overview, design principles, and quick links
- **[Usage & System Workflow](Usage-and-Workflow)** — Purpose, use cases, how to run `dvs`, and internal pipeline
- **[Architecture](Architecture)** — Modular monolith architecture, domain models, and data flow
- **[CLI Reference](CLI-Reference)** — Commands, flags, exit codes, and JSON/SARIF output contracts
- **[Security Model](Security-Model)** — Detection policy, redaction rules, threat model, and safe-use boundaries
- **[Release Process & Workflow](Roadmap-and-Workflow)** — Phased releases (`Phase 0` → `v1.5` + `v2.0`–`v3.0`), `release/*` branches, PR-to-`main` policy, and commit discipline

## Core Principles

1. **CLI-First & Keyboard-Friendly:** Every capability works from direct CLI commands, with an optional Bubble Tea TUI over the exact same core services.
2. **Redacted by Design:** Raw secret values must never appear in terminal output, SQLite history, logs, or exported reports.
3. **Explainable & Honest:** Findings separate **severity** from **confidence**, explain why a pattern matters, and offer practical remediation.
4. **Defensive & Local-First:** Designed strictly for local inspection of repositories and systems you own or are authorized to assess.

## Quick Links

- Repository: https://github.com/ardenpratamamaskuri404/denvora-sentinel
- Releases & Prebuilt Binaries: https://github.com/ardenpratamamaskuri404/denvora-sentinel/releases
- Roadmap Board: https://github.com/users/ardenpratamamaskuri404/projects/2
- Security Policy & Private Reporting: https://github.com/ardenpratamamaskuri404/denvora-sentinel/security/advisories/new
- License: **Apache License 2.0** (`LICENSE` + `NOTICE`)

## Quick Install

```bash
go install github.com/ardenpratamamaskuri404/denvora-sentinel/cmd/dvs@v1.5.3
dvs version
```

Or download prebuilt archives (`SHA256SUMS` verified) from [GitHub Releases](https://github.com/ardenpratamamaskuri404/denvora-sentinel/releases), or upgrade an existing install automatically with `dvs update`.

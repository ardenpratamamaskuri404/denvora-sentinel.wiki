# Security Model & Detection Policy

## Safe-Use Boundary

Denvora Sentinel is strictly a **defensive inspection toolkit**. Use it only against repositories, files, domains, and systems you own or have explicit authorization to assess (or passive public link-safety checks). Sentinel must never add features for unauthorized exploitation, credential brute-forcing, stealth, evasion, or disruption.

## Core Security Guarantees

- **Zero Raw Secret Persistence:** Matched secret values are redacted before reaching terminal output, logs, SQLite storage, JSON, HTML, or SARIF reports.
- **No Network Calls in Local Secret & Config Scanning:** Local secret and configuration inspections execute 100% offline. Dependency advisory and online domain checks support explicit `--offline` modes.
- **SSRF & Passive Safety for `dvs domain` / `dvs url` (`v0.5`):** Enforces private/loopback/metadata IP redirect blocking, strict timeouts, capped response reads, and zero JavaScript execution or payload downloads.
- **ReDoS Prevention:** All built-in and user-defined regex rules run on Go's linear-time `RE2` (`regexp`) engine.
- **Traversal Safeguards:** Binary files, oversized files, and symlink escapes outside the canonical scan root are guarded by default.
- **Separate Severity & Confidence:** Every finding distinguishes potential impact (**Severity**) from pattern certainty (**Confidence**).
- **Cryptographic Supply-Chain Provenance (`v1.5.2`–`v1.5.3` / `TM-10`):** Every official binary archive, CycloneDX/SPDX SBOM, and `ghcr.io` container digest is built deterministically on GitHub Actions from a reviewed `main` commit (`SOURCE_DATE_EPOCH`, `-trimpath -buildvcs=false`, SHA-pinned actions & Docker digests, protected `refs/tags/v*` ruleset) and signed via Sigstore OIDC (`actions/attest-build-provenance`). Verify anytime with:
  - `gh attestation verify denvora-sentinel_1.5.3_windows_amd64.zip --owner ardenpratamamaskuri404`
  - `gh attestation verify oci://ghcr.io/ardenpratamamaskuri404/denvora-sentinel:1.5.3 --owner ardenpratamamaskuri404`
  - Or compile cleanly from audited source (`CGO_ENABLED=0 go build -trimpath -buildvcs=false ./cmd/dvs`).
- **Domain Threat-Intel & Passive Payload Inspection (`v1.5.3`):** `dvs domain`, `dvs url`, and `dvs check` combine keyless Cloudflare Security DoH (`1.1.1.2`) malware/phishing filtering, optional `DVS_URLHAUS_AUTH_KEY` lookups, parent/apex `www.` DNS posture checks, and passive HTTP dropper/hidden-iframe/credential-exfil/cryptominer inspection cleanly with zero script or binary execution.

## Reporting a Security Vulnerability

Never open a public issue for security vulnerabilities in Sentinel itself. Use GitHub Private Vulnerability Reporting:
- https://github.com/ardenpratamamaskuri404/denvora-sentinel/security/advisories/new

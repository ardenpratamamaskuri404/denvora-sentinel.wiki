# Security Model & Detection Policy

## Safe-Use Boundary

Denvora Sentinel is strictly a **defensive inspection toolkit**. Use it only against repositories, files, and systems you own or have explicit authorization to assess. Sentinel must never add features for unauthorized access, credential validation/exploitation, stealth, evasion, or disruption.

## Core Security Guarantees

- **Zero Raw Secret Persistence:** Matched secret values are redacted before reaching terminal output, logs, SQLite storage, JSON, HTML, or SARIF reports.
- **No Network Calls in Local Secret Scanning:** Local secret and config inspections execute 100% offline. Any future dependency advisory lookups require explicit, documented behavior and an `--offline` mode.
- **ReDoS Prevention:** All built-in and user-defined regex rules run on Go's linear-time `RE2` (`regexp`) engine.
- **Traversal Safeguards:** Binary files, oversized files, and symlink escapes outside the canonical scan root are guarded by default.
- **Separate Severity & Confidence:** Every finding distinguishes potential impact (**Severity**) from pattern certainty (**Confidence**).

## Reporting a Security Vulnerability

Never open a public issue for security vulnerabilities in Sentinel itself. Use GitHub Private Vulnerability Reporting:
- https://github.com/ardenpratamamaskuri404/denvora-sentinel/security/advisories/new

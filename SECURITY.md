# Security Policy

## Reporting a Vulnerability
Please report security issues privately by emailing **[mehmetkerempala@gmail.com](mailto:mehmetkerempala@gmail.com)** with the subject line `[Security] jira-secret-pii-scanner`. Do not open public GitHub issues containing suspected credentials, tenant data, or exploit details.

## Response Targets
- Initial acknowledgment: within **2 business days**
- Triage & remediation plan: within **5 business days**

## Core Security Guarantees
- **Zero External Egress:** No outbound `fetch` permissions, remotes, or third-party analytics.
- **Zero Raw Secret Persistence:** Matched secrets/PII values are masked and SHA-256 hashed in memory prior to UI rendering, storage persistence, or Markdown/CSV export.
- **CSV Formula Injection Protection:** Exported CSV cells starting with `=`, `+`, `-`, `@`, tab, or carriage return are neutralized prior to quoting.
- **Least-Privilege Read-Only Scopes:** Only `storage:app` and `read:jira-work`.

# Secret, Token & PII Exposure Scanner for ISO 27001 & GDPR

Public documentation, privacy policy, security policy, and issue tracker for the **Secret, Token & PII Exposure Scanner** app on **Atlassian Marketplace** (Jira Cloud).

> **Note:** This repository hosts public documentation, compliance policies, and support issue tracking. The commercial application runs natively on **Atlassian Forge** inside Atlassian Cloud.

## Architecture: Runs on Atlassian (Zero External Egress)
- **100% Native Forge Execution:** Zero `external.fetch` permissions and zero external servers or third-party data processors.
- **Zero Raw Secrets Stored:** Every detected credential or personal identifier is redacted in memory immediately. Only a masked preview (e.g., `AKIA************MPLE`) and a deterministic SHA-256 fingerprint are returned to the UI or written to tenant-isolated `@forge/kvs`.
- **Read-Only Least Privilege:** Requests only `storage:app` and `read:jira-work`. Never modifies or deletes Jira issues.
- **Bounded JQL Scanning:** Scans recent issue summaries, descriptions (recursive ADF extraction), and comments using bounded JQL queries against `/rest/api/3/search/jql`, either on demand (All Projects or scoped to a single project) or daily via scheduled trigger.

## 12 Detection Rules & Compliance Mappings

| Rule ID | Title | Severity | Standards |
| --- | --- | --- | --- |
| `SEC-AWS-001` | AWS Access Key / Secret Pattern | `CRITICAL` | ISO 27001 A.8.12, SOC 2 CC6.1, SOC 2 CC6.7 |
| `SEC-GH-002` | GitHub Personal Access / App Token | `CRITICAL` | ISO 27001 A.8.12, SOC 2 CC6.1, SOC 2 CC6.7 |
| `SEC-CLOUD-003` | Cloud / SaaS API Token (Stripe, Slack, OpenAI, Google) | `CRITICAL` | ISO 27001 A.8.12, SOC 2 CC6.1, SOC 2 CC6.7 |
| `SEC-PK-004` | PEM Private Key Block | `CRITICAL` | ISO 27001 A.8.24, SOC 2 CC6.1, SOC 2 CC6.7 |
| `SEC-DB-005` | Database Connection URI With Embedded Password | `CRITICAL` | ISO 27001 A.8.12, SOC 2 CC6.1 |
| `SEC-JWT-006` | JSON Web Token (JWT) Bearer Credential | `HIGH` | ISO 27001 A.8.12, SOC 2 CC6.1 |
| `SEC-GEN-007` | High-Entropy Assigned Secret (Shannon H >= 3.8 bits/char) | `HIGH` | ISO 27001 A.8.12, SOC 2 CC6.1 |
| `PII-CC-008` | Payment Card Number (Luhn Mod-10 Verified PAN) | `CRITICAL` | PCI-DSS Req 3.3, GDPR Art. 32, ISO 27001 A.8.12 |
| `PII-IBAN-009` | Bank IBAN (ISO 7064 Mod-97 Verified) | `HIGH` | GDPR Art. 32, ISO 27001 A.8.12 |
| `PII-NID-010` | National ID Number (TCKN Checksum / US SSN) | `HIGH` | GDPR Art. 32, ISO 27001 A.5.34, SOC 2 CC6.7 |
| `PII-EMAIL-011` | Bulk Email List Exposure (>= 5 Distinct Addresses) | `MEDIUM` | GDPR Art. 32, ISO 27001 A.5.34 |
| `INF-INT-012` | Internal Metadata / Embedded Basic Auth URL | `MEDIUM` | ISO 27001 A.8.9, SOC 2 CC6.6 |

## Key Workflows
1. **Open the App:** Go to **Jira Settings → Apps → Secret, Token & PII Exposure Scanner**.
2. **Run Exposure Scan:** Click **Run Exposure Scan** for all projects (up to 25 projects per bounded query, latest 50 issues) or choose a specific project key pill to narrow scope.
3. **SHA-256 Allowlist Suppression:** Click **Mute FP** on any verified false positive. Only the 64-character SHA-256 fingerprint is stored — never the raw value. Restore any entry from the **Allowlist** tab at any time.
4. **Compliance Evidence Export:** Switch to **Compliance Export** to generate a redacted **Markdown** packet or formula-injection-safe **CSV** export stamped with a canonical **SHA-256 integrity hash**.
5. **Automated Daily Monitoring:** A Forge `scheduledTrigger` runs once per day for licensed sites and records the latest 30 scan summaries in **Scan History**.

## Policies & Support
- **Privacy & Security Policy (with Scope Justification):** [PRIVACY.md](PRIVACY.md)
- **Vulnerability Disclosure:** [SECURITY.md](SECURITY.md)
- **Issue Tracker:** [https://github.com/mkpala/jira-secret-pii-scanner/issues](https://github.com/mkpala/jira-secret-pii-scanner/issues)
- **Direct Support:** [mehmetkerempala@gmail.com](mailto:mehmetkerempala@gmail.com)

# Privacy & Security Policy — Secret, Token & PII Exposure Scanner for Jira Cloud

**Last Updated:** December 25, 2026  
**Publisher:** Mehmet Kerem Pala  
**Support Contact:** [mehmetkerempala@gmail.com](mailto:mehmetkerempala@gmail.com)  
**Issue Tracker:** [https://github.com/mkpala/jira-secret-pii-scanner/issues](https://github.com/mkpala/jira-secret-pii-scanner/issues)

## 1. Runs on Atlassian (Zero External Egress)
**Secret, Token & PII Exposure Scanner** runs exclusively on **Atlassian Forge** infrastructure. The application manifest declares **zero** external network permissions (`external.fetch` is not requested). Your Jira issues, comments, and audit findings **never leave Atlassian Cloud**.

## 2. Zero Raw Secrets Stored
Detected secrets and personal identifiers are redacted in memory immediately before any object is returned to the UI or written to storage. Only masked previews (e.g., `AKIA************MPLE`) and deterministic SHA-256 fingerprints are retained in tenant-isolated Forge Key-Value Store (`@forge/kvs`).

## 3. Minimal Read-Only Scopes
The application requests the minimum read-only scopes necessary to scan Jira issues for accidental secret and PII exposure:
- `storage:app` — Stores redacted scan summaries, the latest redacted report, the last 30 scan history metadata entries, and SHA-256 false-positive allowlist fingerprints inside tenant-isolated Forge Key-Value Store (`@forge/kvs`). No raw secrets or full issue text are persisted.
- `read:jira-work` — Read-only access to Jira project keys, issue summaries, descriptions, and comments for on-demand and daily scheduled exposure scanning via `/rest/api/3/project/search` and `/rest/api/3/search/jql`. The app never creates, edits, or deletes Jira issues.

## 4. Data Retention & Deletion
- Only the latest redacted scan report, the most recent 30 summary entries, and the SHA-256 allowlist are stored for your Jira Cloud site.
- Raw issue text is processed strictly in transient execution memory during each scan and discarded immediately after matching and redaction.
- Uninstalling the app from Jira Cloud permanently revokes access and follows Atlassian's standard Forge hosted storage deletion lifecycle.

## 5. Security & Support
If you discover a security concern or need assistance configuring ISO 27001, SOC 2, GDPR, or PCI-DSS evidence exports, email [mehmetkerempala@gmail.com](mailto:mehmetkerempala@gmail.com) or open an issue at [https://github.com/mkpala/jira-secret-pii-scanner/issues](https://github.com/mkpala/jira-secret-pii-scanner/issues).

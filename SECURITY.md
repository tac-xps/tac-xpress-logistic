# Security Policy

**TAC-XPRESS** (`https://tacservice.in`) treats cargo data integrity, statutory billing accuracy, and source-code compartmentalization as foundational operational invariants.

## Scope & Private Infrastructure

This repository ([`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic)) contains **public documentation, sanitized dark-mode screenshots, and brand assets only**. Application runtime source code ([`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress)), encrypted backup capture ([`tac-xps/tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops)), and read-only backup verification ([`tac-xps/tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor)) reside exclusively inside private repositories.

Public testing is limited strictly to responsible reporting of vulnerabilities on the live production domain (`https://tacservice.in`). Please do not run automated denial-of-service scans, credential stuffing, or unauthorized load tests against live customer or staff endpoints.

## Reporting a Vulnerability

If you discover a security or privacy issue affecting **TAC-XPRESS**:

1. **Email:** Send detailed reproduction steps privately to `ops@tac-xpress.com` with subject `[SECURITY] TAC-XPRESS Disclosure`.
2. **Confidentiality:** Do not disclose vulnerability details publicly until the issue has been investigated, patched, and verified.
3. **Response:** We review security reports promptly, prioritize customer PII and statutory billing boundaries first, and coordinate remediation directly with the reporter.

## Core Security Controls

- Live PostgreSQL current-role checks on every protected page, Server Action, and API route.
- Hub-scoped RBAC preventing cross-office edits and locking financial fields to administrators.
- FIDO2/WebAuthn hardware passkeys and TOTP Multi-Factor Authentication for privileged staff accounts.
- Signed webhook verification and scoped short-lived document access tokens.
- Edge request screening (`proxy.ts`, Arcjet), Sentry error monitoring, and zero source-map exposure on client bundles.
- Encrypted offsite Restic backups attested with Ed25519 signatures and independently verified without decryption keys.

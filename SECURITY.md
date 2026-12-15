# Security Policy

**TAC-XPRESS** (`https://tacservice.in`), built and operated under the proprietary ownership of **Oliver Oinam**, treats cargo data integrity, financial security, and source-code protection as foundational operational requirements.

## Scope & Private Infrastructure

This repository (`tac-xps/tac-xpress-logistic`) contains **public documentation and brand assets only**. Application runtime source code, database migrations, payment signature logic, and backup verification scripts reside exclusively inside private repositories.

Public testing is limited strictly to responsible reporting of vulnerabilities on the live production domain (`https://tacservice.in`). Please do not run automated denial-of-service scans, credential stuffing, or unauthorized load tests against live customer or staff endpoints.

## Reporting a Vulnerability

If you discover a security or privacy issue affecting **TAC-XPRESS**:

1. **Email:** Send detailed reproduction steps privately to `ops@tac-xpress.com` with subject `[SECURITY] TAC-XPRESS Disclosure`.
2. **Confidentiality:** Do not disclose vulnerability details publicly until the issue has been investigated, patched, and verified.
3. **Response:** We review security reports promptly, prioritize customer PII and financial boundaries first, and coordinate remediation directly with the reporter.

## Core Security Controls

- Strict server-side authorization checked against live database roles on every operational request.
- Hardware Passkey (WebAuthn) and TOTP Multi-Factor Authentication for privileged staff workflows.
- Cryptographic HMAC-SHA256 verification on payment settlements and webhook callbacks.
- Edge rate limiting, bot defense, and zero source-map exposure on production client bundles.
- Encrypted offsite backups attested with Ed25519 signatures and monitored from an isolated zero-trust verification pipeline.

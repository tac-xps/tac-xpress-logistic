# Security & Reliability

**Author & Copyright Holder:** Oliver Oinam

TAC-XPRESS combines defense-in-depth application security with continuous automated verification before any release reaches production.

## 1. Authentication & Role Governance
- **Staff-Only Workspace Provisioning:** Public self-registration is disabled. Only verified staff, driver, and admin accounts backed by an active database role can access internal routes.
- **Real-Time Role Verification:** Protected pages, server actions, and API handlers re-verify user status and role against the primary database on each request so deactivated staff lose access immediately regardless of cached tokens.
- **Multi-Factor Authentication (MFA):** Administrative workflows support FIDO2/WebAuthn hardware passkeys, TOTP authenticator apps, and hashed single-use recovery backup codes.

## 2. Perimeter & Financial Integrity
- **Request Screening:** Edge middleware screens abuse, automated scraping, and burst traffic before requests reach expensive database or PDF endpoints.
- **Cryptographic Payment Verification:** All Razorpay settlement callbacks and client verifications are validated server-side via constant-time `HMAC-SHA256` signature verification against server-only secrets.
- **Statutory Tax Integrity:** Freight-only GST calculations and serial issuer constraints (`07` Delhi and `14` Manipur series) operate atomically inside server database transactions with audit logging.
- **Client Bundle Protection:** Production browser builds omit server source code, internal identifiers, and Sentry source maps.

## 3. Offsite Backup & Zero-Trust Verification
- **Encrypted Capture (`tac-xpress-ops`):** Automated workflows capture compressed database dumps into an encrypted Restic vault hosted on Cloudflare R2 and publish an Ed25519-signed completion attestation.
- **Independent Monitor (`tac-xpress-monitor`):** Runs on a separate credential boundary without database passwords or vault decryption keys, verifying cryptographic signatures, repository continuity, and backup freshness.

## 4. Continuous Verification Gates
Every commit to `main` is verified through automated quality gates:
- Full TypeScript type generation and strict typecheck (`no any`, strict null safety).
- ESLint + CSS Stylelint + semantic OKLCH design token enforcement.
- `157` Vitest suites (`1,187` unit, security boundary, tax engine, and PGlite database transaction tests).
- Playwright browser E2E, keyboard focus restoration, no-JavaScript progressive tracking, and Axe WCAG 2.1 AA audits.
- Production build verification across static and dynamic routes.

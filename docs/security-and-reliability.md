# Security & Reliability

TAC-XPRESS treats authorization, data minimization, financial integrity, and continuous automated verification as architectural invariants enforced on the server.

## 1. Identity, Authentication & Access Control

- **Provisioned Staff Access:** Public self-registration is disabled for internal workspaces. Operational routes require an authenticated staff, driver, or administrator account.
- **Current-Role Verification:** Protected pages, Server Actions, and Route Handlers verify active user status and role against PostgreSQL on every request rather than trusting stale client claims or hidden UI links.
- **Strong Account Protection:** Privileged staff workflows support Auth.js sessions, FIDO2/WebAuthn hardware passkeys (`@simplewebauthn/server`), TOTP authenticator apps (`otpauth`), and hashed single-use recovery codes.

## 2. Perimeter, Data & Financial Controls

- **Edge Screening:** Next.js 16 edge proxy (`proxy.ts`) and Arcjet perimeter controls screen automated abuse and burst traffic before requests reach database or Chromium PDF endpoints.
- **Customer-Safe Projections:** Public tracking routes return only published milestone and route status fields, omitting internal warehouse remarks, staff identifiers, and commercial totals.
- **Transactional Billing & Payments:** Freight weight calculations, GST invoice numbering (`07` Delhi and `14` Manipur series), and Razorpay `HMAC-SHA256` signature verification execute inside server-side boundaries with idempotency and audit logging.
- **Protected Document Delivery:** Invoice PDFs and shipping labels are generated server-side with selectable vector text and guarded access controls.

## 3. Continuous Quality Verification

Verified on `tac-xps/tac-xpress` as of **2026-12-20** (`main` @ `a3dcb2e`):

| Verification Layer | Tooling & Scope |
| :--- | :--- |
| **Static & Type Safety** | Strict TypeScript (`next typegen && tsc --noEmit`), ESLint, CSS Stylelint, and OKLCH semantic design-token audit (`pnpm audit:tokens`) |
| **Automated Unit & DB Suites** | `171` Vitest test files (`tests/unit/`), including freight STEM formulas, GST billing, authorization boundaries, and embedded PostgreSQL (`PGlite`) transaction tests |
| **Browser & Accessibility Suites** | `13` Playwright E2E specs (`tests/*.spec.ts`) covering public navigation, hero scroll behavior, tracking, checkout, dark mode, keyboard ergonomics, and `@axe-core/playwright` WCAG 2.1 AA checks |
| **Production Build Gate** | Full Next.js 16 production compilation across static and dynamic routes before merge |
| **Backup & Monitor Verification** | Dedicated Vitest CI suites in `tac-xpress-ops` (`6` test files) and `tac-xpress-monitor` (`4` test files) |

> Passing automated verification reduces regression risk; it is not a guarantee of zero defects or absolute security. See [SECURITY.md](../SECURITY.md) for responsible vulnerability disclosure.

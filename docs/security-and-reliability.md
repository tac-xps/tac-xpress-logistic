# Security & Reliability

TAC-XPRESS treats authorization, data minimization, statutory billing integrity, and continuous automated verification as architectural invariants enforced on the server.

## 1. Identity, Authentication & Access Control

- **Provisioned Staff Access:** Public self-registration is disabled for internal workspaces. Operational routes require an authenticated staff, driver, or administrator account.
- **Current-Role Verification:** Every protected page, Server Action, and API route verifies active user status and role against PostgreSQL (`lib/auth/guards.ts`) rather than trusting stale client claims or hidden UI links.
- **Hub-Scoped RBAC & Financial Locks:** Staff are scoped strictly to their assigned origin hub (`DEL` or `IMF`). Operational edits are permitted, while charges, GST rates, invoice voiding, mark-as-paid, and DLQ replay remain admin-only.
- **Strong Account Protection:** Privileged accounts support Auth.js v5 sessions, FIDO2/WebAuthn hardware passkeys (`@simplewebauthn/server`), TOTP authenticator apps (`otpauth`), and hashed single-use recovery codes.

## 2. Perimeter, Data & Billing Controls

- **Edge Screening:** Next.js `16.4.6` edge proxy (`proxy.ts`) and Arcjet shield, bot defense, and sliding-window rate limits protect database and headless Chromium PDF routes.
- **Customer-Safe Projections:** Public tracking routes return only published milestone and route status fields, omitting internal warehouse remarks, staff identifiers, and commercial totals.
- **Transactional Statutory Billing:** Freight weight formulas (`lib/stem/freight.ts`), integer-paise GST splits, and Delhi (`07`) / Manipur (`14`) invoice sequencing run inside PostgreSQL transactions with idempotency keys and audit trails.
- **Signed External Boundaries:** Inbound webhooks verify signatures before processing, carrier webhooks block external custody overrides, and public invoice PDF downloads require short-lived signed document tokens.

## 3. Continuous Quality Verification

Verified on [`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress) (`main` @ `17b139c`):

| Verification Layer | Tooling & Scope |
| :--- | :--- |
| **Static & Type Safety** | Strict TypeScript (`next typegen && tsc --noEmit`), ESLint, CSS Stylelint |
| **Design Token & UI Gates** | `pnpm audit:tokens` (`0` violations), `pnpm audit:ui` (`0` new violations), `pnpm lint:shadcn` (`0` strict errors) |
| **Automated Unit & DB Suites** | **`220` Vitest test files** covering freight STEM math, GST billing, hub RBAC, WhatsApp rules, and embedded PostgreSQL (`PGlite`) transactions |
| **Browser, A11y & Visual Suites** | **`14` Playwright E2E specs** covering navigation, tracking, dark mode, keyboard ergonomics, `@axe-core/playwright` WCAG 2.1 AA, plus Chromatic visual regression |
| **Production Build Gate** | Full Next.js `16.4.6` Turbopack compilation across all static and dynamic routes |
| **Backup & Monitor Verification** | Dedicated Vitest CI suites in [`tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops) (`6` suites) and [`tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor) (`4` suites) |

> Passing automated verification reduces regression risk; it does not guarantee zero defects or absolute security. See [SECURITY.md](../SECURITY.md) for responsible disclosure (`ops@tac-xpress.com`).

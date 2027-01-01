# Project Evolution & Engineering Methodology

TAC-XPRESS evolved iteratively from core freight domain modeling into a production logistics ecosystem spanning customer surfaces, hub-scoped operations, driver mobility, statutory GST billing, automated WhatsApp notifications, and isolated offsite disaster recovery.

## 1. Major Engineering Stages

| Stage | Verified Engineering Milestones |
| :--- | :--- |
| **1. Core Architecture & Domain Modeling** | Next.js App Router foundation, Drizzle ORM PostgreSQL schema (`39` tables), pure freight STEM weight/GST formulas, and All-India booking anchored on `DEL` and `IMF` |
| **2. Operations & Custody Workflows** | Consignment registers, consolidated manifests, HID hardware and mobile camera barcode scanning, offline scan queue, and multi-leg/multi-package custody transitions |
| **3. Statutory Billing & Documents** | Invoice-first booking wizard, Delhi (`07`) and Manipur (`14`) GST issuer series, Bill of Supply mode, selectable vector A4 PDFs (`puppeteer-core`), and `4x3` thermal labels |
| **4. Field Mobility & Communications** | Scoped driver mobile workspace with COD checks and ePoD signature locks, LeminAI/WPBox WhatsApp relays, Resend email, OpenRouter support AI, and DLQ job recovery |
| **5. Security & Business Continuity** | Current-role database guards, WebAuthn Passkeys + TOTP MFA, Arcjet edge screening, Restic encrypted offsite backups ([`tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops)), and Ed25519 independent monitoring ([`tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor)) |
| **6. Regional Infrastructure & Reliability** | Migrated production and staging to Supabase Mumbai (`ap-south-1`) co-located with Vercel Mumbai (`bom1`), paused cold rollback retention, and zero Dependabot alerts |
| **7. Direct Manifest Dispatch & Hub RBAC** | Added direct invoice-to-manifest linking from invoice actions, hub-scoped staff RBAC, server-locked admin financial controls, manual invoice WhatsApp sends, and automated warehouse-arrival alerts (Singjamei Imphal & Kotla New Delhi) |
| **8. Tailwind CSS v4 Hardening & Dark UI** | Completed 3-wave Tailwind CSS v4 migration (`tw-animate-css@1.5.0`, `dvh` dialogs, print CSS), Elevated Charcoal Dark Mode (`#161719` / `#212224` / `#252628`), invoice table overlap fix, high-contrast landing nav, and straight-line `/track` corridor tracker |

## 2. Engineering Methodology

- **Minimal Surgical Changes:** Every PR targets the smallest clean diff without speculative wrapper bloat or premature abstractions.
- **Evidence-Gated Delivery:** Merges require strict TypeScript, ESLint, Stylelint, OKLCH token audits, `lint:shadcn`, `audit:ui`, Vitest/PGlite suites, Playwright/Axe browser checks, Chromatic visual verification, and production build compilation.
- **Clear Scope Boundaries:** Completed capabilities, private infrastructure boundaries, and open operational gates are documented explicitly rather than conflated.

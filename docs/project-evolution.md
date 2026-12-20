# Project Evolution & Engineering Methodology

TAC-XPRESS evolved iteratively from core freight domain modeling into a full commercial logistics ecosystem spanning customer surfaces, staff operations, driver mobility, billing, and offsite disaster recovery.

## 1. Major Engineering Stages

| Stage | Verified Engineering Milestones |
| :--- | :--- |
| **1. Core Architecture & Domain Modeling** | Next.js App Router foundation, Drizzle ORM PostgreSQL schema, pure freight STEM weight/GST formulas, and All-India booking anchored on `DEL` and `IMF` |
| **2. Operations & Custody Workflows** | Consignment registers, consolidated multi-hub manifests, HID hardware and mobile camera barcode scanning, offline scan queue, and multi-leg custody transitions |
| **3. Billing, Payments & Documents** | Invoice-first booking wizard, Delhi (`07`) and Manipur (`14`) GST issuer series, Bill of Supply mode, Razorpay `HMAC-SHA256` checkout verification, copyable vector A4 PDFs, and thermal labels |
| **4. Field Mobility & Communications** | Scoped driver mobile workspace with COD checks and ePoD signature locks, WhatsApp/Resend dispatch relays, AI-assisted support drawer, and DLQ job recovery |
| **5. Security & Business Continuity** | Current-role database guards, WebAuthn Passkeys + TOTP MFA, Arcjet edge screening, Restic encrypted offsite backups (`tac-xpress-ops`), and Ed25519 independent monitoring (`tac-xpress-monitor`) |
| **6. Digital Experience & Brand Systems** | Custom scroll-driven Hero Engine V2, anti-flicker seek throttling, 88.9% WebP asset compression (`76.9 MB` → `8.5 MB`), Production Logo v2 light/dark vectors, and draggable Teddy mascot |

## 2. Engineering Methodology

TAC-XPRESS applies a disciplined, human-directed engineering workflow assisted by specialized coding agents and Model Context Protocol (MCP) tooling:

- **Minimal Surgical Changes:** Every change targets the smallest clean diff without speculative wrapper bloat or premature abstractions.
- **Evidence-Gated Delivery:** Releases require passing strict TypeScript, ESLint, Stylelint, OKLCH token audits, Vitest/PGlite suites, Playwright/Axe browser checks, and production build compilation.
- **Clear Scope Boundaries:** Completed capabilities, active QA gates (such as physical-device scroll decode benchmarks and clean watermark-free hero master replacement), and future explorations are tracked separately rather than conflated.

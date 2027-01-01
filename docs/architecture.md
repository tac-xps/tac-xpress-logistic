# System Architecture

TAC-XPRESS is structured around explicit server-side domain boundaries, relational data integrity, and a four-repository separation model that isolates public presentation, commercial runtime logic, backup capture, and independent verification.

## 1. Four-Repository Ecosystem

![Infrastructure of Trust: conceptual four-repository campus illustration](../assets/infrastructure-of-trust.webp)

```mermaid
flowchart LR
  showcase["tac-xpress-logistic\nPublic Showcase & Audit Docs"]
  core["tac-xpress\nPrivate Next.js 16.4.6 Core"]
  ops["tac-xpress-ops\nPrivate Restic Backup Capture"]
  monitor["tac-xpress-monitor\nPrivate Read-Only Verifier"]
  db[("Supabase PostgreSQL\nMumbai ap-south-1 | 39 Tables")]
  vault[("Cloudflare R2\ntac-xpress-vault")]

  core --> db
  ops -. "read-only dump" .-> db
  ops --> vault
  monitor -. "Ed25519 + freshness check" .-> vault
```

| Repository | Visibility | Architectural Responsibility |
| :--- | :--- | :--- |
| [`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic) | Public | Product showcase, dark-mode screenshots, architectural and API audit docs |
| [`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress) | Private | Commercial Next.js 16 App Router app (`52` pages, `24` APIs, `22` Server Action modules, `39` tables) |
| [`tac-xps/tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops) | Private | Standalone encrypted Restic backup capture with conditional S3/R2 leases and Ed25519 attestations |
| [`tac-xps/tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor) | Private | Minimal `zod`-only independent verifier validating Ed25519 signatures and freshness with zero DB or decryption keys |

## 2. Layered Application Boundary

| Layer | Responsibility |
| :--- | :--- |
| **Presentation** | Server Components for public and authenticated shells; focused client islands for tables, scanners, straight-line tracker, and scroll cinema |
| **Request Perimeter** | Edge request screening (`proxy.ts`), Arcjet shield, bot defense, and Zod runtime validation |
| **Application Orchestration** | `24` API Route Handlers and `22` Server Action modules enforcing live session and database-role checks before any read or write |
| **Domain Services & STEM** | Pure freight formulas (`lib/stem/`), hub-scoped RBAC, custody locks, direct invoice-to-manifest push, and document synthesis |
| **Persistence & Storage** | `39` PostgreSQL tables via Drizzle ORM `0.45.2` with transactional locks and private Supabase Storage |
| **Async & Recovery** | Scheduled cron handlers for communications recovery, SLA checks, cleanup, and admin DLQ replay |

## 3. Server-First Execution Model

- **Zero proprietary logic in client bundles:** Freight pricing formulas, statutory GST invoice sequencing (`07` Delhi and `14` Manipur issuers), webhook verification, and database queries execute strictly on the server.
- **Public data minimization:** Anonymous tracking lookups return a narrowed projection of published route milestones and status, withholding internal warehouse notes, staff names, and commercial totals.
- **Document generation:** Server-side headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) renders selectable vector A4 PDF invoices and `4x3` thermal shipping labels with embedded fonts.

## 4. Hosting & Portability

Production runs on **Vercel Mumbai (`bom1`)** co-located with **Supabase PostgreSQL Mumbai (`ap-south-1`)** for low round-trip latency across India. A separate Mumbai staging project supports pre-production validation. Core dependencies remain portable across standard PostgreSQL, S3-compatible object storage, HTTPS webhooks, and containerized Chromium.

See [API Routes, Data Model & STEM Engine](api-and-data-model.md) for the complete route and schema audit.

# System Architecture

TAC-XPRESS is structured around explicit server-side domain boundaries, relational data integrity, and a four-repository separation model that isolates public presentation, commercial runtime logic, backup capture, and independent verification.

## 1. Four-Repository Ecosystem

![Infrastructure of Trust: conceptual four-repository campus illustration](../assets/infrastructure-of-trust.webp)

```mermaid
flowchart LR
  showcase["tac-xpress-logistic\nPublic Showcase & Docs"]
  core["tac-xpress\nCommercial Next.js 16 App"]
  ops["tac-xpress-ops\nEncrypted Restic Backup Capture"]
  monitor["tac-xpress-monitor\nRead-Only Ed25519 Verifier"]
  db[("PostgreSQL / Supabase\nOperational Records")]
  vault[("S3-Compatible Object Vault\nEncrypted Snapshots & Attestations")]

  core --> db
  ops -. "read-only dump" .-> db
  ops --> vault
  monitor -. "read-only attestation & freshness check" .-> vault
```

| Repository | Architectural Responsibility |
| :--- | :--- |
| `tac-xpress-logistic` | Public-safe product showcase, editorial illustrations, brand presentation, and technical documentation |
| `tac-xpress` | Commercial Next.js App Router application housing customer, staff, driver, billing, and integration workflows |
| `tac-xpress-ops` | Standalone backup capture automation using Restic, conditional object-storage leases, and Ed25519 completion attestations |
| `tac-xpress-monitor` | Minimal `zod`-only independent verifier validating Ed25519 signatures, snapshot freshness, and ciphertext inventory without database or decryption keys |

> Repository roles describe software boundaries and credential compartmentalization. Access policies and repository visibility settings are managed and audited separately from code structure.

## 2. Layered Application Boundary

| Layer | Responsibility |
| :--- | :--- |
| **Presentation** | Server Components for public pages and authenticated layouts; focused client components for interactive tables, scanners, maps, and scroll cinema |
| **Request Perimeter** | Edge request screening (`proxy.ts`), rate limiting, bot defense, and input validation with Zod |
| **Application Orchestration** | Next.js Server Actions and Route Handlers enforcing session and active database-role checks before any read or write |
| **Domain Services** | Pure freight formulas (volumetric/chargeable weight, surcharges, GST treatment), shipment state transitions, custody locks, and document synthesis |
| **Persistence & Storage** | PostgreSQL via Drizzle ORM with transactional writes, idempotency controls, and private document storage |
| **Async & Recovery** | Scheduled cron jobs for communication retries, SLA checks, cleanup, and dead-letter queue (DLQ) replay |

## 3. Server-First Execution Model

- **Zero proprietary rules in client bundles:** Freight pricing formulas, statutory GST invoice sequencing (`07` Delhi and `14` Manipur issuers), payment `HMAC-SHA256` verification, and database queries execute strictly on the server.
- **Public data minimization:** Anonymous tracking lookups return a narrowed projection of published route milestones and status, withholding internal warehouse notes, staff names, and sensitive customer details.
- **Document generation:** Server-side headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) renders vector A4 PDF invoices and thermal labels with embedded fonts and selectable text.

## 4. Hosting & Portability

The commercial platform runs on Vercel (`https://tacservice.in`) co-located with hosted Supabase PostgreSQL in `ap-southeast-2` (`syd1`) to minimize database round-trip latency. Core dependencies remain portable across standard PostgreSQL, S3-compatible object storage, HTTPS webhooks, and containerized Chromium, supporting evaluation on dedicated Linux infrastructure when desired.

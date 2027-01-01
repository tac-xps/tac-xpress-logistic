<p align="center">
  <a href="https://tacservice.in">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/tx_logo_dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/tx_logo.svg" />
      <img src="assets/tx_logo_dark.svg" alt="TAC-XPRESS corporate mark" width="124" />
    </picture>
  </a>
</p>

<h1 align="center">TAC-XPRESS</h1>

<p align="center"><strong>Server-authoritative air cargo, surface freight, warehouse custody, and statutory GST billing.</strong></p>
<p align="center">Anchored on <strong>New Delhi (DEL, 07)</strong> and <strong>Imphal (IMF, 14)</strong> with nationwide All-India bookings.</p>

<p align="center">
  <a href="https://tacservice.in"><img src="https://img.shields.io/badge/LIVE-tacservice.in-0666F5?style=flat-square" alt="Live Platform" /></a>
  <img src="https://img.shields.io/badge/Next.js-16.4.6-161719?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16.4.6" />
  <img src="https://img.shields.io/badge/React-19.2.4-252628?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19.2.4" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-0666F5?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript Strict" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-006B70?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Drizzle_ORM-39_Tables-252628?style=flat-square&logo=drizzle&logoColor=C5F74F" alt="Drizzle ORM 39 Tables" />
  <img src="https://img.shields.io/badge/Region-Mumbai_bom1_%2F_ap--south--1-006B70?style=flat-square" alt="Mumbai Region" />
  <img src="https://img.shields.io/badge/Vitest-220_Suites-FF7900?style=flat-square&logo=vitest&logoColor=white" alt="220 Vitest Suites" />
  <img src="https://img.shields.io/badge/Playwright-14_E2E_%2B_Axe-0666F5?style=flat-square&logo=playwright&logoColor=white" alt="14 Playwright E2E and Axe Specs" />
</p>

<p align="center">
  <a href="https://tacservice.in">Live Platform</a> &nbsp;|&nbsp;
  <a href="#dark-mode-product-showcase">Showcase</a> &nbsp;|&nbsp;
  <a href="#repository-ecosystem">Repositories</a> &nbsp;|&nbsp;
  <a href="#production-architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#api-data-model-and-stem-engine">API &amp; Schema</a> &nbsp;|&nbsp;
  <a href="#distinctive-engineering-contributions">Engineering</a> &nbsp;|&nbsp;
  <a href="#security-continuity-and-verification">Security &amp; QA</a> &nbsp;|&nbsp;
  <a href="#documentation-index">Docs</a>
</p>

[![Illustrated TAC-XPRESS freight terminal showing air cargo and surface freight operations](assets/banner_dashboard.webp)](https://tacservice.in)

## Overview

Commercial freight breaks down between booking spreadsheets, warehouse scans, statutory GST invoicing, manifest loading, and last-mile delivery. **TAC-XPRESS** (`https://tacservice.in`) unifies those workflows into a single server-authoritative platform built for operators, dispatchers, warehouse teams, drivers, and consignors across India.

> This repository ([`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic)) is the **public engineering showcase and architectural audit reference** for TAC-XPRESS. Runtime application code, database credentials, webhook signing keys, and backup secrets stay isolated inside private repositories under [`tac-xps`](https://github.com/tac-xps).

| Verified Footprint (`tac-xpress` `main` @ `17b139c`) | Count | Scope |
| :--- | :--- | :--- |
| **App Router Pages** | `52` | Public site, tracking, staff operations center, driver mobile portal, documents |
| **API Route Handlers** | `24` | Auth, documents/PDF, lookups, fleet telemetry, webhooks, cron recovery, health |
| **Server Action Modules** | `22` | Zod-validated mutations with live database-role authorization |
| **PostgreSQL Tables (Drizzle ORM)** | `39` | 7 bounded domains on Supabase Mumbai (`ap-south-1`) |
| **Automated Verification** | `220` + `14` | `220` Vitest unit/PGlite suites + `14` Playwright E2E/Axe WCAG specs |
| **Hosting & Edge Region** | `bom1` | Vercel Mumbai co-located with Supabase Mumbai (`ap-south-1`) |

## Dark-mode product showcase

Every capture below comes directly from the live **Elevated Charcoal Dark Mode** (`#161719` canvas, `#212224` chrome, `#252628` cards, sharp `0px` `rounded-none` industrial geometry) running at `https://tacservice.in`.

### Operations Control Center (`/dashboard`)

![TAC-XPRESS Operations Control Center dashboard in Elevated Charcoal Dark Mode](assets/screenshots/app-dashboard-dark.webp)

Unified hub workspace featuring sticky navigation chrome, hub-scoped badge (`Hub: DEL-IMF`), command palette search (`Ctrl K`), quick barcode scan launcher, operational shortcuts (`Book & invoice`, `Build a manifest`, `Scan & update`, `Analytics`, `Messages & delivery`), and live corridor telemetry.

### Public Landing & Corridor Hero (`/`)

![TAC-XPRESS public landing hero in dark mode with Cobalt active navigation and Track CTA](assets/screenshots/app-hero-dark.webp)

Custom scroll-driven Hero V2 engine paired with the sharp-geometry navigation rail, Cobalt active indicator, solid Royal Cobalt `Track a shipment` CTA, Meitei Mayek wordmark, and reduced-motion static fallback.

### Staff Gateway & Mobile Barcode Terminal

<table>
  <tr>
    <td width="68%" valign="top">
      <img src="assets/screenshots/app-signin-dark.webp" alt="TAC-XPRESS staff operations gateway in dark mode with Passkey and credential authentication" width="100%" />
      <br />
      <strong>Staff Operations Gateway (<code>/signin</code>)</strong>: Provisioned-only access (public self-registration disabled) supporting email/password credentials, FIDO2/WebAuthn hardware passkeys, TOTP authenticator MFA, and single-use recovery codes.
    </td>
    <td width="32%" valign="top" align="center">
      <img src="assets/screenshots/app-tracking-mobile-dark.webp" alt="Isolated iPhone frame displaying TAC-XPRESS dark-mode tracking and barcode scanner station" width="230" />
      <br />
      <strong>Mobile Scanner Station (<code>/dashboard/tracking</code>)</strong>: Touch-first dark-mode barcode terminal with camera scan, HID scanner input, quick AWB references, and offline-tolerant receiving queue.
    </td>
  </tr>
</table>

## Repository ecosystem

TAC-XPRESS is intentionally split across **four purpose-built repositories** under [`tac-xps`](https://github.com/tac-xps) so documentation, production business logic, backup capture credentials, and read-only verification keys never mix.

| Repository | Visibility | Role & Contents |
| :--- | :--- | :--- |
| **[`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic)** | **Public** | Official engineering showcase, architecture diagrams, API and schema audit docs, design standards, and live dark-mode UI evidence |
| **[`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress)** | **Private** | Production Next.js 16.4.6 commercial platform: 52 pages, 24 API routes, 22 Server Action modules, 39 Postgres tables, pure STEM freight engine, GST invoicing, LeminAI/WPBox WhatsApp, driver mobile portal, 220 Vitest + 14 Playwright specs |
| **[`tac-xps/tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops)** | **Private** | Standalone encrypted Restic offsite backup capture (`tac-xpress-vault`) with conditional object-storage leases, `--env-only --no-prune` discipline, and Ed25519 completion attestations |
| **[`tac-xps/tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor)** | **Private** | Isolated passwordless read-only verifier (`zod` sole runtime dependency) validating Ed25519 signatures, R2 snapshot freshness, ciphertext inventory, and dead-man's switch heartbeats with zero DB or decryption keys |

### What stays private vs. what auditors can review here

| Kept private (security & IP) | Exposed here for client & engineer audit |
| :--- | :--- |
| Database credentials, service-role keys, webhook secrets | Full 4-repository trust boundary and credential isolation model |
| Proprietary GST issuer business logic & client PII | Complete inventory of all **24 API routes** and **39 Postgres tables** |
| Restic vault passphrases and Ed25519 signing keys | Pure **Freight STEM** formulas, state machines, and RBAC invariants |
| Live customer invoices, phone numbers, and staff records | Real dark-mode production captures, CI quality gates, and security policy |

## Production architecture

![Infrastructure of Trust: Japanese industrial architectural illustration representing TAC-XPRESS's four separated software responsibilities](assets/infrastructure-of-trust.webp)

*Infrastructure of Trust: architectural metaphor separating public showcase (left), commercial operations core (center-left), encrypted backup vault (center-right), and independent read-only monitor (right).*

```mermaid
flowchart TB
  subgraph Clients["Clients & Field Operators"]
    Pub["Customer Browser\n(/, /track)"]
    Staff["Staff Workspace\n(/dashboard)"]
    Driver["Driver Mobile Portal\n(/driver)"]
  end

  subgraph Edge["Vercel Mumbai (bom1)"]
    Proxy["proxy.ts\nArcjet Shield, Bot Defense & Rate Limit"]
    App["Next.js 16.4.6 App Router\n52 Pages | 24 APIs | 22 Server Actions"]
    PDF["Server Vector PDF\npuppeteer-core + @sparticuz/chromium"]
  end

  subgraph Data["Supabase Mumbai (ap-south-1)"]
    Auth["Supabase Auth + Auth.js v5\nWebAuthn Passkeys & TOTP MFA"]
    PG[("PostgreSQL (Drizzle ORM)\n39 Tables | Transactional Locks")]
    Storage["Private Object Storage\nPDFs, Labels, Avatars, ePoD"]
  end

  subgraph External["External Relays & AI"]
    WA["WhatsApp Relay\nLeminAI / WPBox"]
    Email["Transactional Email\nResend"]
    AI["Support AI Triage\nOpenRouter + AI SDK"]
    Obs["Observability\nSentry + PostHog"]
  end

  subgraph Continuity["Isolated Backup Plane (GitHub Free)"]
    Ops["tac-xpress-ops\nRestic Vault + Ed25519 Attestation"]
    Vault[("Cloudflare R2\ntac-xpress-vault")]
    Mon["tac-xpress-monitor\nRead-Only Ed25519 Verifier"]
  end

  Pub --> Proxy
  Staff --> Proxy
  Driver --> Proxy
  Proxy --> App
  App --> Auth
  App --> PG
  App --> Storage
  App --> PDF
  App --> WA
  App --> Email
  App --> AI
  App -.-> Obs
  Ops -. "encrypted dump" .-> PG
  Ops --> Vault
  Mon -. "object read-only + sig check" .-> Vault
```

See [System Architecture](docs/architecture.md) for layering rules, request authorization flow, and hosting portability.

## API, data model, and STEM engine

The full engineering audit reference lives in **[docs/api-and-data-model.md](docs/api-and-data-model.md)**. High-level breakdown:

- **24 API Route Handlers** across 7 boundaries: Auth & Session (`/api/auth/[...nextauth]`), Documents & Print (`/api/documents`, `/api/documents/download`, `/api/public/invoice-pdf`, `/api/manifests/[id]/print`, `/api/cargo-documents/[entity]/[id]`, `/api/staff-avatar/[id]`), Operational Lookups (`/api/customers`, `/api/customers/[id]/invoice-profile`, `/api/dashboard/search`, `/api/drivers`, `/api/hubs`, `/api/pincodes/search`, `/api/vehicles`, `/api/workspace-activity`), Fleet Telemetry (`/api/fleet/telemetry`), Support AI (`/api/chat`), Signed Webhooks (`/api/webhooks/carrier`, `/api/webhooks/posthog-alerts`, `/api/webhooks/whatsapp`), Scheduled Cron Recovery (`/api/cron/cleanup`, `/api/cron/communications`, `/api/cron/sla-check`), and Health (`/api/health`).
- **39 PostgreSQL Tables** organized into 7 bounded domains: Identity & MFA (`5`), Core Freight & Multi-Package Custody (`6`), Consolidated Manifests & Handoffs (`7`), Statutory GST Billing & Counters (`3`), Fleet, Hubs & PIN Network (`6`), Communications, WhatsApp & Support (`7`), and Durable Jobs & DLQ (`5`).
- **Pure Freight STEM Engine (`lib/stem/`):** Side-effect-free modules (`freight.ts`, `eway-bill.ts`, `flight-telemetry.ts`, `color-science.ts`) computing volumetric weight (`Air: /5000`, `Surface: /4500`), chargeable weight, fuel surcharges, e-way bill thresholds, and GST strictly in integer paise on the server.

## Platform capabilities

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/hero-console.webp" alt="Operations control console editorial illustration" width="100%" />
      <br />
      <strong>Operations Control</strong>: Invoice-first booking, direct manifest push, hub-scoped RBAC, and financial edit locks
    </td>
    <td width="50%" align="center">
      <img src="assets/fleet-air.webp" alt="Express air cargo editorial illustration" width="100%" />
      <br />
      <strong>Express Air Cargo</strong>: Priority DEL to IMF and nationwide air freight lanes with thermal 4x3 barcoded labels
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/fleet-surface.webp" alt="Surface linehaul convoy editorial illustration" width="100%" />
      <br />
      <strong>Surface Linehaul</strong>: Multi-customer consolidated manifests with container and leg custody tracking
    </td>
    <td width="50%" align="center">
      <img src="assets/how-barcode-telemetry.webp" alt="Warehouse barcode intake editorial illustration" width="100%" />
      <br />
      <strong>Warehouse Intake</strong>: HID keyboard-wedge and mobile camera scanning with offline queue reconciliation
    </td>
  </tr>
</table>

*Editorial illustrations represent TAC-XPRESS's industrial design language; they are not photographs of owned physical facilities.*

## Distinctive engineering contributions

- **Transactional Invoice-First Booking & Hub RBAC:** Atomic PostgreSQL transactions sequence statutory Delhi (`07`) and Manipur (`14`) invoice series alongside shipment creation and idempotency keys. Hub-scoped RBAC restricts staff to their assigned origin office and locks financial fields (charges, GST, mark-as-paid) to admins.
- **Direct Invoice-to-Manifest Dispatch:** Staff link invoices directly into location-scoped manifests from the invoice table action menu with live status indicators (`No`, `In manifest`, `Dispatched`), keeping shipments as the clean backing transport record.
- **Manual Invoice WhatsApp + Automated Self-Pickup Alerts:** Invoice WhatsApp sends remain strictly manual to eliminate duplicates, while warehouse arrival statuses (**Singjamei Warehouse, Imphal** and **Kotla Warehouse, New Delhi**) and live delivery runs trigger approved LeminAI/WPBox WhatsApp templates automatically.
- **Straight-Line Corridor Public Tracking (`/track`):** Zero-PII public lookup displaying a Nordic Mineral straight-line Cobalt rail, `Air Cargo` / `Surface Cargo` mode icon, upright `IST` timestamps, multi-package progress summary, and vertical mobile stepper.
- **Offline-Tolerant Warehouse Scanning:** Hardware HID scanners and mobile cameras (`html5-qrcode`) buffer scans during brief dock connectivity drops and sync with duplicate-scan protection on reconnect.
- **Selectable Vector A4 PDFs & 4x3 Thermal Labels:** Server-rendered headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) produces crisp, copyable (`select-text`) Tax Invoices, Bills of Supply, and barcoded labels stored in private Supabase Storage.
- **Nordic Mineral V3.1 & Elevated Charcoal Dark Mode:** Strict `0px` straight-line geometry (`rounded-none`), Tailwind CSS v4 + `tw-animate-css@1.5.0`, **Inter** + tabular **Geist Mono** typography, proportional Meitei Mayek wordmark, and calibrated dark surfaces (`#161719` canvas, `#212224` chrome, `#252628` cards, opaque hover).
- **Custom V2 Cinematic Scroll Engine:** Demand-driven `rAF` scroll damping, monotone cubic interpolation, `359/24` EOF seek ceiling, single-source responsive media delivery, and static reduced-motion fallback. See [Cinematic Scroll Engine](docs/cinematic-engine.md).

## Security, continuity, and verification

- **Identity & Perimeter:** Provisioned-only staff access, live PostgreSQL current-role checks on every page/action/API route, WebAuthn Passkeys + TOTP MFA, Arcjet shield/bot/rate-limit enforcement in `proxy.ts`, and Sentry error monitoring.
- **Isolated Backup & Monitoring Plane:** [`tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops) captures encrypted Restic snapshots into Cloudflare R2 with Ed25519 completion attestations; [`tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor) independently validates signatures and freshness without database or decryption keys; offline restore rehearsals (`rehearse:restore`) validate real recoverability.
- **Quality Gates (verified on `tac-xpress` `main` @ `17b139c`):**

| Gate | Tooling | Verified Result |
| :--- | :--- | :--- |
| Type & Static Safety | `next typegen && tsc --noEmit`, ESLint, Stylelint | `0` errors |
| Design System & Geometry | `audit:tokens`, `audit:ui`, `lint:shadcn` | `0` new violations, `0` strict errors |
| Unit & DB Transactions | Vitest + `PGlite` embedded PostgreSQL | **`220` test files** |
| Browser, A11y & Visual | Playwright + `@axe-core/playwright` + Chromatic | **`14` E2E specs** + Chromatic green |
| Production Build | Next.js 16.4.6 Turbopack | All static and dynamic routes compiled |
| Backup & Monitor CI | Dedicated Vitest suites | `6` OPS + `4` Monitor suites |

See [Security & Reliability](docs/security-and-reliability.md), [Business Continuity](docs/business-continuity.md), and [SECURITY.md](SECURITY.md).

## Technology stack

| Layer | Technology |
| :--- | :--- |
| **Framework & Language** | Next.js `16.4.6` (App Router, Turbopack), React `19.2.4`, TypeScript `5.9.3` (strict), `pnpm 9.4.0`, Node `>= 22` |
| **Styling & UI** | Tailwind CSS `v4`, `tw-animate-css@1.5.0`, Nordic Mineral V3.1 OKLCH tokens, shadcn/ui + ReUI (`rounded-none`), Radix UI, TanStack Table v8, Motion, Recharts |
| **Typography** | Inter (UI & headings), Geist Mono (tabular IDs, AWBs, currency, timestamps), Noto Sans Meetei Mayek |
| **Data & Auth** | Supabase PostgreSQL (`ap-south-1` Mumbai), Drizzle ORM `0.45.2`, `postgres.js`, Zod `4.6.7`, Auth.js v5 beta, `@simplewebauthn/*`, `otpauth` |
| **Documents & Scanning** | `puppeteer-core` + `@sparticuz/chromium`, `qrcode.react`, `react-barcode`, `html5-qrcode` |
| **Messaging & AI** | LeminAI / WPBox (WhatsApp), Resend (email), OpenRouter + Vercel AI SDK `6` |
| **Edge & Observability** | Vercel (`bom1` Mumbai), Arcjet, Sentry `10`, PostHog |

## Documentation index

| Category | Guides |
| :--- | :--- |
| **Architecture & API Audit** | [System Architecture](docs/architecture.md) &nbsp;|&nbsp; [API Routes, Data Model & STEM Engine](docs/api-and-data-model.md) &nbsp;|&nbsp; [Cinematic Scroll Engine](docs/cinematic-engine.md) |
| **Platform & Operations** | [Platform Surfaces](docs/platform-surfaces.md) &nbsp;|&nbsp; [Shipment Lifecycle](docs/shipment-lifecycle.md) &nbsp;|&nbsp; [Project Evolution](docs/project-evolution.md) |
| **Security & Continuity** | [Security & Reliability](docs/security-and-reliability.md) &nbsp;|&nbsp; [Business Continuity](docs/business-continuity.md) &nbsp;|&nbsp; [SECURITY.md](SECURITY.md) |
| **Design & Reference** | [Design System](docs/design-system.md) &nbsp;|&nbsp; [Logistics Glossary](docs/glossary.md) &nbsp;|&nbsp; [Docs Index](docs/README.md) |

---

<p align="center">
  <strong>TAC-XPRESS</strong> | Tapan Associate Cargo Service<br />
  New Delhi (DEL, 07) &nbsp;|&nbsp; Imphal (IMF, 14) &nbsp;|&nbsp; All-India Freight Network
</p>
<p align="center">
  <a href="https://tacservice.in">tacservice.in</a> &nbsp;|&nbsp;
  <a href="https://tacservice.in/track">Shipment Tracking</a> &nbsp;|&nbsp;
  <a href="https://github.com/tac-xps">GitHub Org</a> &nbsp;|&nbsp;
  <a href="LICENSE">License</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">Security</a>
</p>

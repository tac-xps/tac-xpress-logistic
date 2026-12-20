<p align="center">
  <a href="https://tacservice.in">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/tx_logo_dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/tx_logo.svg" />
      <img src="assets/tx_logo.svg" alt="TAC-XPRESS corporate mark" width="112" />
    </picture>
  </a>
</p>

<h1 align="center">TAC-XPRESS</h1>

<p align="center"><strong>The engineering behind every shipment.</strong></p>
<p align="center">Commercial air cargo, surface freight, warehouse custody, statutory billing, and last-mile delivery—unified in one server-authoritative platform.</p>
<p align="center">New Delhi (DEL) | Imphal (IMF) | All-India Freight Network</p>

<p align="center">
  <a href="https://tacservice.in">Live Platform</a> &nbsp;|&nbsp;
  <a href="#actual-product-experience">Product Evidence</a> &nbsp;|&nbsp;
  <a href="#distinctive-engineering-contributions">Engineering</a> &nbsp;|&nbsp;
  <a href="#production-architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#documentation-and-governance">Documentation</a>
</p>

[![Illustrated TAC-XPRESS freight terminal showing air cargo and surface freight operations](assets/banner_dashboard.webp)](https://tacservice.in)

## Overview

Freight operations routinely break at the seams between booking spreadsheets, warehouse scans, GST invoicing, payment confirmation, and field delivery. **TAC-XPRESS** (`https://tacservice.in`) replaces those disconnected tools with a single commercial logistics platform anchored on flagship hubs in **New Delhi (`DEL`)** and **Imphal (`IMF`)** while supporting nationwide All-India bookings.

For customers, the platform delivers transparent freight estimation, live Server-Sent Events (SSE) parcel tracking without exposing internal data, and mobile-first online settlement. For operations teams and drivers, it enforces transactional invoice-first booking, barcode-backed custody transfers, consolidated manifests, and immutable electronic proof of delivery (ePoD).

> This repository (`tac-xps/tac-xpress-logistic`) is the official public product and engineering showcase for TAC-XPRESS. It presents verified architecture, design standards, and sanitized product evidence; it does not distribute the proprietary application or operational credentials.

## Actual product experience

Every screenshot below is captured directly from the running TAC-XPRESS Next.js application using zero-PII public routes and synthetic sandbox records.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/app-hero-desktop.webp" alt="Live TAC-XPRESS desktop landing hero with Production Logo v2 navbar and Teddy chat launcher" width="100%" />
      <br />
      <strong>Public Landing &amp; Hero V2 (<code>/</code>)</strong> — Scroll-driven windshield cinema, proportional Meitei Mayek wordmark, instant tracking/booking CTAs, and Teddy support dock.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/app-checkout-sandbox.webp" alt="TAC-XPRESS synthetic sandbox invoice checkout interface" width="100%" />
      <br />
      <strong>Online Settlement (<code>/pay</code>, synthetic sandbox)</strong> — Razorpay checkout for UPI, cards, and netbanking with zero-radius Nordic Mineral layout and server <code>HMAC-SHA256</code> verification.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/app-signin-desktop.webp" alt="TAC-XPRESS staff operations gateway with WebAuthn passkey sign-in" width="100%" />
      <br />
      <strong>Staff &amp; Driver Gateway (<code>/signin</code>)</strong> — Provisioned access only (public self-registration disabled), supporting credentials and FIDO2/WebAuthn Passkeys.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/screenshots/app-tracking-mobile.webp" alt="TAC-XPRESS mobile shipment tracking interface on 390px viewport" width="240" />
      <br />
      <strong>Mobile Tracking (<code>/track</code>, 390px)</strong> — Progressive invoice/AWB lookup with PII-redacted live milestone projection.
    </td>
  </tr>
</table>

*Authenticated staff dashboard, invoice wizard, warehouse scanning, and driver mobile captures are intentionally omitted here until captured against a dedicated synthetic staging dataset.*

## Platform capabilities

TAC-XPRESS serves four operational audiences across six integrated routes (detailed in [Platform Surfaces](docs/platform-surfaces.md)):

- **Customer Surfaces (`/`, `/track`, `/pay`):** All-India PIN lookup, volumetric/actual weight estimation, live SSE tracking, Razorpay checkout where enabled, WhatsApp receipts, and AI-assisted support triage.
- **Operations Control Center (`/dashboard`):** Invoice-first booking, consolidated air and surface manifests, customer ledgers, hub and fleet management, SLA monitoring, and dead-letter queue (DLQ) job replay.
- **Warehouse & Field Mobility (`/dashboard/warehouse`, `/driver`):** HID keyboard-wedge and mobile camera barcode scanning, batch receiving, offline scan queues, scoped driver runs, COD checks, and ePoD signature capture.
- **Statutory Documents (`/invoice/[id]`):** Delhi (`07`) and Manipur (`14`) GST Tax Invoices, `0%` Bills of Supply, selectable vector A4 PDFs, and barcoded `4×3` thermal shipping labels.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/hero-console.webp" alt="Operations control console editorial illustration" width="100%" />
      <br />
      <strong>Operations Control</strong> — Dispatch, manifests, and billing
    </td>
    <td width="50%" align="center">
      <img src="assets/fleet-air.webp" alt="Express air cargo editorial illustration" width="100%" />
      <br />
      <strong>Express Air Cargo</strong> — Priority belly and freighter lanes
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/fleet-surface.webp" alt="Surface linehaul convoy editorial illustration" width="100%" />
      <br />
      <strong>Surface Linehaul</strong> — Scheduled multi-hub container transit
    </td>
    <td width="50%" align="center">
      <img src="assets/how-barcode-telemetry.webp" alt="Warehouse barcode intake editorial illustration" width="100%" />
      <br />
      <strong>Warehouse Intake</strong> — Hardware and mobile barcode custody
    </td>
  </tr>
</table>

*Editorial illustrations express TAC-XPRESS's industrial brand universe; they are not application screenshots or depictions of company-owned physical facilities.*

## Complete shipment lifecycle

Every consignment follows an explicit, server-enforced custody sequence rather than ad-hoc status edits:

1. **Inquiry & Estimation:** Shippers calculate chargeable weight and submit structured booking requests.
2. **Invoice-First Registration:** Staff create shipment, GST invoice, and ledger records atomically inside one database transaction.
3. **Warehouse Intake:** Parcels receive barcoded thermal labels and enter custody via HID or camera scans.
4. **Manifest Consolidation:** Compatible consignments group into pickup, air/surface linehaul, or delivery manifests.
5. **Corridor Progression:** Departure and arrival checkpoints advance corridor legs (`pending` -> `in_transit` -> completed) and move the shipment from `pending` to `in-transit`.
6. **Delivery & Immutability Lock:** Drivers confirm applicable COD balances, capture ePoD signatures, and transition the shipment to terminal `delivered` status—blocking further checkpoint mutation.

See [Shipment Lifecycle](docs/shipment-lifecycle.md) for canonical state rules.

## Distinctive engineering contributions

### Transactional invoice-first booking & custody locks

- **Problem:** Separating booking, invoice numbering, and custody updates risks duplicate invoices, numbering gaps, and post-delivery tampering.
- **Architectural decision:** Enforce invoice-first creation and checkpoint state transitions exclusively inside server-side PostgreSQL transactions with idempotency keys.
- **Implementation:** Pure freight STEM formulas compute chargeable weight and GST on the server; Drizzle transactions sequence statutory Delhi (`07`) and Manipur (`14`) series atomically, and delivered shipments reject subsequent checkpoint writes.
- **Business benefit:** Consistent revenue ledgers and tamper-resistant delivery proof across hubs.
- **Verification evidence:** Covered by embedded PostgreSQL (`PGlite`) transaction tests and freight STEM unit suites in `tac-xpress`.

### Offline-tolerant warehouse scanning

- **Problem:** Warehouse bays frequently experience intermittent mobile connectivity during peak loading windows.
- **Architectural decision:** Decouple physical barcode capture from immediate network round-trips without pretending the entire ERP works offline.
- **Implementation:** Hardware HID scanners and mobile camera scanning (`html5-qrcode`) write to a local offline scan queue when disconnected and reconcile upon reconnection with duplicate-scan protection.
- **Business benefit:** Uninterrupted intake throughput at loading docks while preserving server-side custody authority.
- **Verification evidence:** Validated by warehouse intake and scan-deduplication unit tests.

### Copyable vector A4 PDFs & thermal labels

- **Problem:** Rasterized canvas PDFs blur on print and prevent customers and accountants from copying GSTINs, AWBs, or totals.
- **Architectural decision:** Render all statutory invoices and thermal labels server-side through headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) with embedded webfonts and explicit text selectability (`select-text`).
- **Implementation:** A4 Tax Invoices, Bills of Supply, and `4×3` barcoded labels render crisp vector typography with embedded payment checkout links and guarded download routes.
- **Business benefit:** Audit-ready print fidelity and effortless copy-paste for finance teams.
- **Verification evidence:** Verified by invoice document unit tests and production build route checks.

### Custom V2 cinematic scroll engine

- **Problem:** Autoplay background videos waste mobile bandwidth, while generic scroll-hijacking libraries fight browser compositing and cause seek flicker on high-DPI displays.
- **Architectural decision:** Build a minimal, demand-driven scroll engine with capability-aware single-source media selection and static reduced-motion fallbacks.
- **Implementation:** `useScrollProgress` stops its `rAF` loop at rest; `useVideoScrubber` pairs monotone cubic interpolation with throttled frame-center seeking, `preload="metadata"`, and `HeroFallback` for `prefers-reduced-motion` and `Save-Data`. Native `1080p` H.264 MP4 stays the default on desktop so high-DPI screens avoid upscaled VP9 seek jitter.
- **Business benefit:** Cinematic brand storytelling with fast first paint and graceful degradation on constrained devices.
- **Verification evidence:** Verified by `13` hero engine unit tests, Playwright scroll/fallback E2E specs, and Axe accessibility audits (physical mobile hardware benchmarks remain an open follow-up). See [Cinematic Scroll Engine](docs/cinematic-engine.md).

### Interactive Teddy brand companion

<p align="center">
  <img src="assets/tac-mascot-full-256h.webp" alt="Teddy, the TAC-XPRESS uniformed logistics mascot" height="156" />
</p>

Teddy humanizes customer support and operations without obstructing primary workflows. `useDraggableMascot` implements pointer-based dragging with viewport clamping, `localStorage` position/visibility persistence, keyboard-accessible reset/hide controls, and `prefers-reduced-motion` compliance—pairing the full-body uniformed character with the compact vector head emblem (`assets/tac-mascot-head.svg`) on invoices, auth, and chat headers.

## Production architecture

![Infrastructure of Trust: Japanese industrial architectural illustration representing TAC-XPRESS's four separated software responsibilities](assets/infrastructure-of-trust.webp)

*Infrastructure of Trust — editorial metaphor illustrating the separation between public showcase (left), commercial operations core (center-left), encrypted recovery vault (center-right), and independent observation facility (right).*

| Repository | Architectural responsibility |
| :--- | :--- |
| **`tac-xpress-logistic`** | Public product showcase, editorial illustrations, sanitized UI evidence, and technical documentation |
| **`tac-xpress`** | Commercial Next.js 16 application housing public, staff, driver, billing, and integration workflows |
| **`tac-xpress-ops`** | Standalone encrypted offsite backup capture using Restic, conditional storage leases, and Ed25519 attestations |
| **`tac-xpress-monitor`** | Minimal `zod`-only independent verifier validating Ed25519 signatures and backup freshness with zero database or decryption keys |

Separating these four repositories compartmentalizes documentation, runtime business logic, backup credentials, and read-only verification keys. Repository roles express software boundaries; live visibility and access policies are audited independently. See [System Architecture](docs/architecture.md) for the C4-aligned Mermaid system map and hosting portability details.

## Security, reliability, and assurance

- **Application Security:** Provisioned-only staff access, per-request current-role PostgreSQL checks on every protected page/Server Action/API route, WebAuthn Passkeys + TOTP MFA, edge request screening (`proxy.ts`, Arcjet), and PII-redacted public tracking projections.
- **Offsite Continuity (`ops` vs. `monitor` vs. restore):** `tac-xpress-ops` captures encrypted Restic snapshots and signs Ed25519 completion attestations; `tac-xpress-monitor` independently verifies signatures and freshness without holding decryption secrets; periodic offline restore rehearsals (`rehearse:restore` on disposable PostgreSQL 17) validate actual recoverability—because verification alone never proves a clean restore.
- **Continuous Quality Verification (verified `2026-12-20` on `tac-xpress` `main` @ `a3dcb2e`):** Strict TypeScript, ESLint, Stylelint, OKLCH design-token audit (`0` violations), **`171` Vitest unit/PGlite suites**, **`13` Playwright E2E + Axe WCAG 2.1 AA specs**, Next.js 16 production build compilation, plus **`6` OPS** and **`4` Monitor** Vitest suites. Automated tests reduce regression risk; they do not claim zero defects.

See [Security & Reliability](docs/security-and-reliability.md) and [Business Continuity](docs/business-continuity.md).

## Technology and design identity

| Architectural choice | Why it was chosen |
| :--- | :--- |
| **Next.js App Router, React, strict TypeScript** | Server-first execution keeps pricing, GST logic, and secrets out of client bundles |
| **PostgreSQL (Supabase) + Drizzle ORM + Zod** | Transactional integrity, typed schema contracts, and runtime validation at every boundary |
| **Tailwind CSS v4 (OKLCH), ReUI, shadcn/ui** | Perceptual light/dark parity and accessible zero-radius (`rounded-none`) industrial primitives |
| **Auth.js, WebAuthn, TOTP, Arcjet, Sentry** | Provisioned staff identity, hardware MFA, edge abuse screening, and production error visibility |
| **Puppeteer/Chromium, Razorpay, WhatsApp, Resend, AI SDK** | Copyable vector PDFs, signed settlement verification, and durable external communications |
| **Vercel (`syd1`, co-located with Supabase `ap-southeast-2`)** | Low database round-trip latency with portable PostgreSQL/S3/Chromium interfaces |

**Design Identity:** **Nordic Lagom restraint** meets **Japanese industrial technical illustration**—strict `0px` straight-line geometry (`rounded-none`), **Inter** + tabular **IBM Plex Mono** typography, proportional Meitei Mayek (`ꯇꯦꯛ ꯑꯦꯛ꯭ꯁꯄ꯭ꯔꯦꯁ`) brand script, and theme-aware TX vector marks. See [Design System](docs/design-system.md) and [Project Evolution](docs/project-evolution.md).

## Documentation and governance

Supporting documentation is organized by progressive disclosure in [docs/README.md](docs/README.md):

| Diátaxis Quadrant | Guides |
| :--- | :--- |
| **Platform & Workflows** | [Platform Surfaces](docs/platform-surfaces.md) · [Shipment Lifecycle](docs/shipment-lifecycle.md) |
| **Architecture & Explanation** | [System Architecture](docs/architecture.md) · [Cinematic Scroll Engine](docs/cinematic-engine.md) · [Project Evolution](docs/project-evolution.md) |
| **Assurance & Continuity** | [Security & Reliability](docs/security-and-reliability.md) · [Business Continuity](docs/business-continuity.md) |
| **Reference & Standards** | [Design System & Brand Identity](docs/design-system.md) · [Logistics Glossary](docs/glossary.md) |

Commercial application source code, database schemas, and operational credentials are excluded from this repository. Review [LICENSE](LICENSE) for intellectual property terms and [SECURITY.md](SECURITY.md) for responsible disclosure (`ops@tac-xpress.com`).

---

<p align="center">
  <img src="assets/tac-mascot-head.svg" alt="TAC-XPRESS Teddy mascot emblem" height="56" />
</p>
<p align="center">
  <strong>TAC-XPRESS</strong> | Tapan Associate Cargo Service<br />
  The engineering behind every shipment.
</p>
<p align="center">
  <a href="https://tacservice.in">tacservice.in</a> &nbsp;|&nbsp;
  <a href="https://tacservice.in/track">Shipment Tracking</a> &nbsp;|&nbsp;
  <a href="LICENSE">License</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">Security</a>
</p>

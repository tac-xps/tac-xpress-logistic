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
<p align="center">An integrated commercial logistics platform for air cargo, surface freight, warehouse custody, statutory billing, and last-mile delivery.</p>
<p align="center">New Delhi (DEL) | Imphal (IMF) | All-India Freight Network</p>

<p align="center">
  <a href="https://tacservice.in">Live Platform</a> &nbsp;|&nbsp;
  <a href="#operations-control-center">Product Tour</a> &nbsp;|&nbsp;
  <a href="#production-architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#digital-experience-engineering">Engineering</a> &nbsp;|&nbsp;
  <a href="#documentation">Documentation</a>
</p>

[![Illustrated TAC-XPRESS freight terminal showing air cargo and surface freight operations](assets/banner_dashboard.webp)](https://tacservice.in)

## Overview

TAC-XPRESS is a commercial logistics technology platform connecting the operational, financial, and customer-facing responsibilities of freight transportation. Anchored on flagship hubs in **New Delhi (`DEL`)** and **Imphal (`IMF`)**, the platform supports nationwide All-India freight booking and unifies consignment management, warehouse barcode intake, manifest dispatch, statutory GST billing, customer communications, and mobile last-mile delivery.

A consignment is more than a tracking number. It moves through custody handoffs, transport mode decisions, commercial records, and delivery verification. TAC-XPRESS models that complete lifecycle inside one server-authoritative platform—giving shippers transparent milestone visibility while equipping operations teams with structured control.

The ecosystem separates four distinct software responsibilities across public presentation, the commercial Next.js application, encrypted offsite backup capture, and independent cryptographic backup monitoring.

> This repository (`tac-xps/tac-xpress-logistic`) is the official public product and engineering showcase for **[TAC-XPRESS (`tacservice.in`)](https://tacservice.in)**. It documents platform capabilities, architecture, and design standards; it does not distribute the proprietary commercial application or operational credentials.

## Platform at a glance

| Domain | What the platform unifies |
| :--- | :--- |
| **Freight services** | Air cargo, surface linehaul, volumetric/actual weight estimation, and All-India hub booking |
| **Customer experience** | Structured booking inquiries, Indian PIN-code lookup, live SSE shipment tracking, online settlement, and support |
| **Operations control** | Consignments, invoice-first booking, consolidated manifests, hub dispatch, staff governance, and audit logs |
| **Warehouse intelligence** | HID hardware scanners, mobile camera scanning, batch receiving, offline scan queues, and custody audits |
| **Last-mile delivery** | Scoped mobile driver portal, Cash-on-Delivery (COD) checks, and electronic proof of delivery (ePoD) locks |
| **Billing & documents** | Statutory GST invoices (`07` Delhi & `14` Manipur), Bills of Supply, customer ledgers, copyable vector A4 PDFs, and thermal labels |
| **Communications** | WhatsApp dispatch, transactional email, customer inbox, AI-assisted triage, and durable background job retries |
| **Engineering & continuity** | Custom scroll-driven hero engine, server-side authorization, encrypted Restic backups, and independent Ed25519 verification |

Capabilities described here reflect verified implementation across the TAC-XPRESS ecosystem as of December 2026. Provider-dependent integrations and live payment settings depend on deployment configuration.

## The journey of a consignment

TAC-XPRESS coordinates freight through explicit, server-validated operational transitions rather than loosely coupled tools:

1. **Discover and request.** Shippers estimate freight requirements with Indian PIN-code lookup and submit structured booking inquiries.
2. **Register invoice-first.** Authorized staff capture consignor/consignee details, package dimensions, service mode, and GST billing treatment inside a database transaction with idempotency controls.
3. **Receive and identify.** Warehouse teams generate barcoded thermal labels and scan physical cargo via HID keyboard-wedge scanners or mobile cameras.
4. **Consolidate and dispatch.** Compatible consignments are grouped into pickup, inter-hub linehaul, or delivery manifests.
5. **Move across corridor legs.** Departure, arrival, and receiving checkpoints advance each leg (`pending` -> `in_transit` -> completed) and update shipment status (`pending` -> `in-transit`).
6. **Deliver and lock custody.** Assigned drivers verify applicable COD balances, capture an ePoD signature, and transition the shipment to terminal `delivered` status—locking finalized custody records against further checkpoint mutation.
7. **Settle and communicate.** Commercial ledgers, selectable PDF invoices, payment receipts, and customer notifications reflect the recorded outcome.

See [Shipment Lifecycle](docs/shipment-lifecycle.md) for verified state transition rules.

## Customer experience

### Freight discovery and booking

The public platform introduces TAC-XPRESS air cargo and surface freight services, calculates actual versus volumetric chargeable weight, and routes structured booking inquiries to operations. Anchored on New Delhi and Imphal, bidirectional lookup supports nationwide origin and destination bookings.

### Shipment visibility

Customers look up consignments on the [shipment tracking experience](https://tacservice.in/track) by invoice number or Air Waybill (AWB), receiving live Server-Sent Events (SSE) milestone updates. Public tracking enforces a strict data-minimization projection—withholding internal warehouse remarks, staff identifiers, private contact numbers, and commercial totals from anonymous views.

### Online settlement and support

Where enabled, mobile-first online checkout (`/pay`) supports Razorpay Standard Checkout (UPI, cards, netbanking) with server-side `HMAC-SHA256` signature verification and shareable payment confirmations. Customer inquiries, feedback, and AI-assisted support triage are coordinated through the public service drawer.

## Operations control center

![Illustrated logistics control center representing coordinated freight operations](assets/hero-console.webp)

*Coordinated operations across consignment records, dispatch, warehouse activity, and commercial workflows.*

The authenticated operations workspace (`/dashboard`) is the operational core for administrators, dispatchers, warehouse staff, and billing teams.

### Consignment and manifest management

The invoice-first booking wizard unifies customer autocomplete, address parsing, weight formulas, GST classification, and shipment creation inside transactional persistence boundaries. Manifests organize multi-customer freight into consolidated pickup, air/surface linehaul, and delivery movements, linking physical cargo handoffs to auditable digital records.

### Warehouse intelligence

![Illustrated warehouse barcode scanning and cargo identification infrastructure](assets/how-barcode-telemetry.webp)

*Barcode-enabled cargo identification and warehouse custody workflows.*

Warehouse operations support both hardware HID barcode scanners and mobile camera scanning (`html5-qrcode`) for intake, batch receiving, and warehouse audits. An offline scan queue buffers scans during brief connectivity interruptions for deferred synchronization and reconciliation.

### Network, fleet, and operational intelligence

Operations teams monitor hub workloads, fleet records, authorized telemetry views, service-level agreement (SLA) indicators, background jobs, and a dead-letter queue (DLQ) console for inspecting and replaying failed external tasks.

## Air and surface freight

### Express air cargo

![Original Japanese industrial illustration of aircraft cargo handling on an airport apron](assets/fleet-air.webp)

Air cargo workflows manage priority belly and freighter movements across air corridors, pairing volumetric weight rules (`L × W × H × pieces / 5000`) with hub staging, departure scans, and destination receiving.

### Surface linehaul

![Original industrial illustration of commercial freight vehicles transporting cargo through a mountain corridor](assets/fleet-surface.webp)

Surface freight workflows coordinate scheduled multi-hub container transit (`L × W × H × pieces / 4500`), inter-hub consolidation, and corridor checkpoint verification across challenging terrain.

## Last-mile delivery

A dedicated mobile-first driver portal (`/driver`) scopes each driver strictly to assigned pickup and delivery runs. The interface prioritizes touch ergonomics in the field, enforcing Cash-on-Delivery (COD) verification on unpaid consignments, browser-based electronic proof-of-delivery (ePoD) signature capture, and post-delivery immutability once handoff completes.

## Billing and documents

Commercial records are tightly integrated with physical consignment custody:

| Capability | Architectural implementation |
| :--- | :--- |
| **Invoice-first booking** | Atomic server-side creation of shipment, invoice, and ledger records with idempotency controls |
| **Freight STEM formulas** | Pure, side-effect-free calculations for actual, volumetric, and chargeable weight, surcharges, and GST |
| **GST billing modes** | Configurable Tax Invoice (`07` Delhi & `14` Manipur issuer series) and `0%` Bill of Supply workflows |
| **Vector A4 PDFs** | Server-side headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) rendering crisp, selectable, copyable PDF documents |
| **Thermal shipping labels** | Barcoded `4×3` inch labels (`react-barcode`, `qrcode`) for immediate hub intake and sorting |
| **Online settlement** | Razorpay checkout with server-side constant-time `HMAC-SHA256` signature verification where enabled |

Description of tax-related capabilities reflects implemented billing workflows and is not a claim of external regulatory certification.

## Communications and service operations

- **WhatsApp & transactional email:** Server-mediated invoice dispatch, customer notifications, and delivery updates via WhatsApp integrations and Resend.
- **Service inbox & feedback:** Centralized triage for public inquiries, support threads, and verified customer feedback.
- **AI-assisted support:** Configurable server-side support assistance mediated through the Vercel AI SDK with human operational oversight.
- **Durable background jobs:** Scheduled cron retries, SLA checks, and administrative DLQ replay so transient third-party failures never silently drop business events.

## Digital experience engineering

### Cinematic scroll architecture (V2)

Rather than an autoplay background loop or a generic scroll-hijacking library, the public landing hero runs a custom scroll-driven animation engine engineered for deterministic frame timing:

| Engineering concern | Verified V2 implementation |
| :--- | :--- |
| **Scroll pacing** | Demand-driven `useScrollProgress` with refresh-rate-independent exponential damping (`halfLifeMs: 85`) that stops `rAF` at rest |
| **Timeline mapping** | Monotone cubic interpolation across reading plateaus and faster travel zones, symmetric in forward and reverse scroll |
| **Canonical timeline** | `15.0s`, `24 FPS`, `360` frames (`0..359`), `45` keyframes (max `8`-frame GOP), hard seek ceiling at `359/24 = 14.9583s` |
| **Seek scheduling** | `useVideoScrubber` tracks `requested`, `seeking`, and `presented` frames with `32ms` seek throttling, touch-only decoder wakes, tab visibility guards, and `requestVideoFrameCallback` |
| **Responsive media** | `HERO_MEDIA_MANIFEST_V2` selects `720p` H.264 MP4 (`3.46 MB`) on mobile/constrained networks and native `1080p` H.264 MP4 (`6.54 MB`) on desktop by default (`allowUpscaledWebm: false` prevents Lanczos-upscaled `1440p`/`2160p` VP9 seek jitter) |
| **Initial load & fallback** | `preload="metadata"` avoids starving first-paint assets; Next.js-optimized `fetchPriority="high"` WebP posters and `HeroFallback` handle `prefers-reduced-motion`, `Save-Data`, and decode errors |

Full technical details and open hardware-benchmark gates are documented in [Cinematic Scroll Engine](docs/cinematic-engine.md).

### Interactive Teddy digital experience

<p align="center">
  <img src="assets/tac-mascot-full-256h.webp" alt="Teddy, the TAC-XPRESS mascot wearing a branded logistics uniform" height="176" />
</p>

Teddy serves as TAC-XPRESS's approachable secondary brand companion alongside the primary TX corporate monogram. A compact vector head emblem (`assets/tac-mascot-head.svg`) anchors invoices, auth/checkout badges, and compact chat headers, while the full-body uniformed character anchors the support launcher, welcome card, and operations companion.

In the application, `useDraggableMascot` implements a pointer-based drag controller with viewport boundary clamping, `localStorage` position and docked/closed state persistence, keyboard-accessible reset/hide controls, and `prefers-reduced-motion` compliance.

## Production architecture

![Infrastructure of Trust: Japanese industrial architectural illustration representing TAC-XPRESS's four separated software responsibilities](assets/infrastructure-of-trust.webp)

*Infrastructure of Trust — conceptual industrial campus illustrating the separation between public showcase (left), commercial operations core (center-left), encrypted recovery vault (center-right), and independent observation facility (right). This artwork is an editorial metaphor, not a depiction of company-owned physical facilities.*

### Four-repository ecosystem

| Repository | Architectural responsibility |
| :--- | :--- |
| **`tac-xpress-logistic`** | Public product showcase, editorial illustrations, brand presentation, and technical documentation |
| **`tac-xpress`** | Commercial Next.js 16 application housing public, staff, driver, billing, and integration workflows |
| **`tac-xpress-ops`** | Standalone encrypted offsite backup capture using Restic, conditional object-storage leases, and Ed25519 completion attestations |
| **`tac-xpress-monitor`** | Minimal `zod`-only independent verifier validating Ed25519 signatures, snapshot freshness, and ciphertext inventory without database or decryption keys |

Separating these four repositories keeps documentation, runtime business logic, backup credentials, and read-only verification keys strictly compartmentalized. Repository names express architectural roles; repository visibility and access controls are audited independently.

See [System Architecture](docs/architecture.md) for the technical Mermaid system diagram and server-first boundary details.

## Security and governance

| Security domain | Architectural approach |
| :--- | :--- |
| **Provisioned identity** | Public self-registration disabled for internal routes; Auth.js sessions backed by active PostgreSQL staff/driver accounts |
| **Current-role enforcement** | Protected pages, Server Actions, and API routes re-verify active database roles on every request |
| **Multi-factor auth** | WebAuthn hardware passkeys (`@simplewebauthn/server`), TOTP authenticator apps, and hashed single-use recovery codes |
| **Perimeter & data safety** | Edge request screening (`proxy.ts`, Arcjet), Zod schema validation, and PII-redacted public tracking projections |
| **Financial & document controls** | Server-side `HMAC-SHA256` payment verification, transactional invoice sequencing, and guarded PDF delivery |

See [Security & Reliability](docs/security-and-reliability.md) and [SECURITY.md](SECURITY.md).

## Reliability and business continuity

- **Durable operational retries:** Scheduled cron jobs process communication retries, SLA checks, and cleanup, backed by administrative DLQ replay.
- **Encrypted offsite capture (`tac-xpress-ops`):** Automated Restic backup workflows (`6` Vitest suites) write encrypted snapshots to S3-compatible object storage with conditional lease safety and Ed25519 completion attestations.
- **Independent verification (`tac-xpress-monitor`):** Runs on a separate credential boundary (`4` Vitest suites, zero database or decryption secrets) to verify cryptographic signatures, ciphertext inventory, and freshness.
- **Distinct restore assurance:** Backup capture and independent verification do not substitute for actual restoration; periodic offline restore rehearsals (`rehearse:restore` against disposable PostgreSQL 17 instances) validate end-to-end recoverability.

See [Business Continuity](docs/business-continuity.md).

## Technology stack

| Layer | Principal technologies | Purpose |
| :--- | :--- | :--- |
| **Application** | Next.js App Router, React, TypeScript (strict) | Server-first public, staff, and driver interfaces |
| **UI & design system** | Tailwind CSS v4, ReUI, shadcn/ui, Radix UI, Base UI, Phosphor Icons | Semantic OKLCH tokens and zero-radius accessible primitives |
| **Motion & visualization** | Motion, MapLibre GL, Recharts | Purposeful UI transitions, corridor maps, and operational analytics |
| **Data & validation** | PostgreSQL (Supabase), Drizzle ORM, Zod, TanStack Query & Table | Typed relational persistence, transactions, and operational tables |
| **Identity & perimeter** | Auth.js, WebAuthn, TOTP, Arcjet | Provisioned access, MFA, and edge abuse screening |
| **Documents & labels** | Puppeteer, Chromium, `pdf-lib`, `react-barcode`, `qrcode` | Copyable vector A4 GST PDFs and thermal shipping labels |
| **Payments & comms** | Razorpay SDK, WhatsApp integrations, Resend, AI SDK | Settlement verification, notifications, and configurable support triage |
| **Observability & quality** | Sentry, PostHog, Vitest, PGlite, Playwright, Axe, ESLint, Stylelint | Error monitoring, automated verification, and accessibility audits |
| **Delivery & continuity** | Vercel, GitHub Actions, Restic, S3-compatible storage, Ed25519 | Production hosting (`syd1`, co-located with Supabase `ap-southeast-2`), backups, and monitoring |

*Dependency presence in manifests does not imply every optional provider is active in every deployment environment.*

## Continuous quality verification

Verified against `tac-xps/tac-xpress` (`main` @ `a3dcb2e`, **2026-12-20**):

| Verification pillar | Current practice |
| :--- | :--- |
| **Static & token gates** | Strict TypeScript (`next typegen && tsc --noEmit`), ESLint, CSS Stylelint, and OKLCH token audit (`pnpm audit:tokens`) |
| **Unit & transaction tests** | `171` Vitest test files (`tests/unit/`), including pure freight STEM formulas, GST billing, authorization boundaries, and `PGlite` embedded PostgreSQL transactions |
| **Browser & a11y suites** | `13` Playwright E2E specs (`tests/*.spec.ts`) covering responsive viewports, hero scroll behavior, tracking, checkout, dark mode, and `@axe-core/playwright` WCAG 2.1 AA audits |
| **Build & continuity gates** | Full Next.js 16 production build compilation plus dedicated Vitest suites in `tac-xpress-ops` (`6` files) and `tac-xpress-monitor` (`4` files) |

Automated verification substantially reduces regression risk; it is not presented as proof of zero defects or universal compliance.

## Design system and visual identity

TAC-XPRESS pairs **Nordic Lagom restraint** with **Nordic Mineral OKLCH tokens**, **strict `0px` straight-line geometry (`rounded-none`)**, and **Japanese industrial technical illustration**:

- **Typography:** Inter for UI hierarchy, IBM Plex Mono (`tabular-nums`) for AWBs, invoice numbers, weights, and financial figures, and Meitei Mayek (`ꯇꯦꯛ ꯑꯦꯛ꯭ꯁꯄ꯭ꯔꯦꯁ`) proportional sub-wordmark.
- **Theme parity:** Light and dark mode parity across surfaces, semantic status indicators, and theme-aware TX vector marks (`#00399D` light / `#0666F5` dark with `#FF7900` express arrow).
- **Editorial restraint:** Original illustrations express operational context and brand character; they are not application screenshots or depictions of company-owned physical facilities.

See [Design System & Brand Identity](docs/design-system.md).

## Engineering evolution

| Stage | Engineering focus |
| :--- | :--- |
| **Foundation** | App Router architecture, Drizzle PostgreSQL schema, pure freight STEM engine |
| **Operations & custody** | Consignments, consolidated manifests, barcode intake, offline scan queue, multi-leg state machine |
| **Commercial & field** | Invoice-first GST billing, copyable vector PDFs, Razorpay checkout, driver mobile ePoD portal |
| **Reliability & continuity** | Current-role guards, Passkeys/TOTP MFA, DLQ recovery, Restic capture (`ops`), Ed25519 monitor |
| **Experience & identity** | Hero Scroll Engine V2, `88.9%` WebP landing optimization, Production Logo v2 vectors, draggable Teddy |

Development combines human-directed architecture decisions with disciplined AI-assisted engineering, specialist agents, MCP integrations, and strict automated verification gates. See [Project Evolution](docs/project-evolution.md).

## Documentation

| Guide | Focus |
| :--- | :--- |
| [Documentation Index](docs/README.md) | Overview of all public engineering guides |
| [System Architecture](docs/architecture.md) | Four-repository Mermaid diagram, server-first boundaries, and hosting portability |
| [Platform Surfaces](docs/platform-surfaces.md) | Customer site, tracking, checkout, staff control center, driver portal, and documents |
| [Shipment Lifecycle](docs/shipment-lifecycle.md) | Canonical `pending` / `in-transit` / `delivered` state machine and custody locks |
| [Cinematic Scroll Engine](docs/cinematic-engine.md) | Hero V2 interpolation, `359/24` ceiling, capability-aware selection, and fallbacks |
| [Security & Reliability](docs/security-and-reliability.md) | Access control, MFA, perimeter controls, and Continuous Quality Verification |
| [Business Continuity](docs/business-continuity.md) | Restic backup capture, independent Ed25519 monitoring, and restore rehearsals |
| [Design System & Brand Identity](docs/design-system.md) | Nordic Lagom, OKLCH tokens, `rounded-none` geometry, TX marks, and Teddy mascot |
| [Project Evolution](docs/project-evolution.md) | Development milestones and verification-gated engineering methodology |
| [Logistics Glossary](docs/glossary.md) | Standardized domain terminology for corridors, AWB, GST, manifests, and ePoD |

## About this repository

This repository (`tac-xps/tac-xpress-logistic`) provides public product documentation, architectural summaries, and brand visuals for TAC-XPRESS. Commercial application source code, database schemas, operational scripts, and deployment credentials are intentionally excluded.

See [LICENSE](LICENSE) for intellectual property terms and [SECURITY.md](SECURITY.md) for responsible disclosure guidance.

---

<p align="center">
  <img src="assets/tac-mascot-head.svg" alt="TAC-XPRESS Teddy mascot emblem" height="60" />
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

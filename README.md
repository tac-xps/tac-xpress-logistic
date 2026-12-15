<div align="center">
  <p>
    <a href="https://tacservice.in"><img src="assets/lighter_logo.png" alt="TAC-XPRESS logo" height="60" /></a>
    &nbsp;&nbsp;&nbsp;&nbsp;
    <a href="assets/tac_logo.svg"><img src="assets/tac_logo.svg" alt="TAC-XPRESS teddy mascot" height="76" /></a>
  </p>
  <h1 style="margin: 8px 0 4px;">TAC / XPRESS Logistics Platform</h1>
  <p>
    <strong>All-India air and surface freight operations platform anchored on New Delhi (DEL) and Imphal (IMF).</strong>
  </p>
  <p>
    <em>Built and owned by <strong>Oliver Oinam</strong> &bull; All source code and intellectual property rights reserved.</em>
  </p>
  <p>
    <a href="https://tacservice.in">Live Platform</a>
    &bull;
    <a href="#production-architecture">Private Multi-Repo Architecture</a>
    &bull;
    <a href="#platform-surfaces">Platform Surfaces</a>
    &bull;
    <a href="#visual-tour">Visual Tour</a>
    &bull;
    <a href="#engineering-rigor">Engineering Rigor</a>
    &bull;
    <a href="#documentation">Documentation</a>
    &bull;
    <a href="SECURITY.md">Security</a>
  </p>
</div>

<p align="center">
  <a href="https://tacservice.in">
    <img src="assets/banner_dashboard.png" alt="TAC-XPRESS freight corridor operations banner" width="100%" />
  </a>
</p>

> [!IMPORTANT]
> **Notice Regarding Private Core Repositories & Intellectual Property**
>
> This repository (`tac-xps/tac-xpress-logistic`) is the official **public documentation, system architecture, and platform showcase** for **[TAC-XPRESS (`tacservice.in`)](https://tacservice.in)**.
>
> This is **not** a demo or open-source starter template. All proprietary source code, algorithms, database schemas, GST invoicing engines, payment verification handlers, and deployment secrets are strictly protected across **three isolated private GitHub repositories** authored and owned by **Oliver Oinam**:
>
> - **`tac-xps/tac-xpress` (Private):** Full-stack commercial Next.js 16 application housing public booking, live tracking, Razorpay checkout, WhatsApp relay, staff operations control center, driver mobile ePoD portal, and statutory GST billing logic.
> - **`tac-xps/tac-xpress-ops` (Private):** Isolated disaster-recovery capture repository automating encrypted offsite Restic snapshots.
> - **`tac-xps/tac-xpress-monitor` (Private):** Restricted read-only repository performing Ed25519 attestation checks and backup freshness alerting with zero database or encryption credentials.
>
> **Cloning or downloading this public repository yields documentation and brand visuals only.** It contains zero runnable backend logic, client bundles, schemas, or API keys.

---

<h2 id="platform-surfaces">Platform Surfaces</h2>

TAC-XPRESS unifies customer booking, real-time parcel tracking, mobile GST settlement, staff warehouse and hub manifest workflows, and driver last-mile proof-of-delivery in a single commercial operations system.

| Surface | Primary Route | Audience | Core Capabilities |
| :--- | :--- | :--- | :--- |
| **Public Site & Booking** | `/` | Shippers & Public | Scroll-driven 4K hero experience, bidirectional All-India corridor & rate calculator, customer testimonials, booking request desk |
| **Live Parcel Tracking** | `/track`, `/tracking` | Customers | Invoice / AWB lookup, Server-Sent Events (SSE) transit stream, verified milestone progress, zero-PII redaction |
| **Online Payment** | `/pay` | Customers | Mobile-first Razorpay Standard Checkout (UPI, Cards, Netbanking), server HMAC-SHA256 verification, WhatsApp receipt dispatch, PNG receipt download |
| **Operations Control Center** | `/dashboard` | Admins & Staff | Consignment intake, multi-hub consolidated manifests, hardware & camera barcode scanning, GST invoices, fleet telemetry, analytics, SLA & DLQ console, MFA security |
| **Driver Mobile Portal** | `/driver` | Delivery Drivers | Scoped pickup & delivery runs, COD verification gate, digital ePoD signature capture, post-delivery immutability lock |
| **GST Invoices & Labels** | `/invoice/[id]` | Staff & Customers | A4 statutory GST tax invoices (`07` Delhi & `14` Manipur issuers), bill-of-supply toggle, payment QR/links, PDF thermal labels |

<h2 id="visual-tour">Visual Tour</h2>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/hero-console.png" alt="Operations control console" width="100%" />
      <br />
      <strong>Operations Control Center</strong> &middot; Unified dispatch, warehouse, &amp; billing
    </td>
    <td width="50%" align="center">
      <img src="assets/fleet-air.png" alt="Express air cargo tarmac loading" width="100%" />
      <br />
      <strong>Express Air Cargo</strong> &middot; Priority airport belly &amp; freighter corridors
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/fleet-surface.png" alt="Surface linehaul freight convoy" width="100%" />
      <br />
      <strong>Surface Linehaul</strong> &middot; Scheduled multi-hub container transit
    </td>
    <td width="50%" align="center">
      <img src="assets/how-barcode-telemetry.png" alt="Warehouse barcode telemetry archway" width="100%" />
      <br />
      <strong>Warehouse Scanning &amp; ePoD</strong> &middot; HID barcode scanner &amp; camera intake
    </td>
  </tr>
</table>

<h2 id="production-architecture">Production Architecture &amp; Repository Boundary</h2>

TAC-XPRESS separates public presentation from private operational control and disaster recovery across isolated trust boundaries:

```mermaid
flowchart LR
  PublicRepo["tac-xpress-logistic (PUBLIC)\nDocs, Diagrams & Brand Visuals Only"]

  subgraph Private["Private GitHub Organization (Owned by Oliver Oinam)"]
    Core["tac-xpress (PRIVATE)\nCommercial Application, Server Actions,\nGST Engine, Payment Verification & ORM"]
    Ops["tac-xpress-ops (PRIVATE)\nEncrypted Restic Backup Capture"]
    Mon["tac-xpress-monitor (PRIVATE)\nRead-Only Ed25519 Attestation Verifier"]
  end

  subgraph Hosting["Cloud-Portable Production Runtime"]
    Live["Live Commercial Hosting\nhttps://tacservice.in"]
  end

  Core --> Live
  Ops -->|"Encrypted Vault Snapshots"| Vault["Cloudflare R2 Vault"]
  Mon -->|"Signed Attestation Verification"| Vault
```

- **Server-First Proprietary Boundary:** All freight pricing calculations, dimensional weight formulas, statutory GST invoice sequencing, payment HMAC signature validation, database queries, and messaging relays execute exclusively server-side and are never bundled into public client JavaScript.
- **Infrastructure Portability:** Core services rely on standard PostgreSQL connections, HTTPS webhooks, S3-compatible object storage, and containerized browser PDF rendering so production hosting can run seamlessly on Vercel serverless infrastructure or dedicated Linux VPS nodes (Docker + Caddy reverse proxy).

<h2 id="engineering-rigor">Production Engineering &amp; Verification</h2>

| Pillar | Live Standard |
| :--- | :--- |
| **Automated Test Coverage** | `157` Vitest test files (`1,187` unit & embedded PostgreSQL transaction tests) plus Playwright browser end-to-end and WCAG 2.1 AA accessibility suites |
| **Zero-Defect CI Gating** | Strict TypeScript, Next.js production build verification, ESLint, CSS Stylelint, OKLCH design token auditing, and production dependency audits on every push to `main` |
| **Identity & Perimeter Defense** | Auth.js sessions, WebAuthn Passkeys, TOTP MFA, current-database role guards, and edge rate-limiting & bot protection |
| **Cryptographic Backup Attestation** | Scheduled offsite encrypted backups signed with Ed25519 keys and independently verified by a credentials-isolated monitor repository |
| **Design Language** | Nordic Mineral OKLCH light/dark parity, strict `0px` straight-line geometry (`rounded-none`), `Inter` + `IBM Plex Mono` tabular typography |

<h2 id="technology-stack">Technology Stack</h2>

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js App Router, React, TypeScript (Strict Mode) |
| **Styling & Motion** | Tailwind CSS v4 (OKLCH semantic design tokens), ReUI, shadcn/ui, Radix UI, Phosphor Icons, Motion, GSAP ScrollTrigger |
| **Database & Validation** | PostgreSQL (Supabase), Drizzle ORM, Zod, TanStack Table & Query |
| **Auth & Security** | Auth.js, WebAuthn Passkeys, TOTP MFA, Arcjet perimeter protection, Sentry observability |
| **Payments, Comms & Documents** | Razorpay Standard Checkout, WhatsApp relay integration, Resend transactional email, Headless Chromium & PDF synthesis |
| **Testing & Quality** | Vitest, PGlite embedded Postgres, Playwright, Axe Accessibility Engine, ESLint, Stylelint |

<h2 id="documentation">Documentation</h2>

| Guide | Overview |
| :--- | :--- |
| [System Architecture](docs/architecture.md) | Trust boundaries, private multi-repo separation, server-only logic enforcement, and cloud-to-VPS portability |
| [Platform Surfaces](docs/platform-surfaces.md) | End-to-end walkthrough of customer booking, live tracking, mobile checkout, staff dashboard, driver app, and GST billing |
| [Security & Reliability](docs/security-and-reliability.md) | Access control, MFA, payment signature validation, backup attestation, and automated quality gates |
| [Design System](docs/design-system.md) | Nordic Mineral OKLCH tokens, industrial straight-line geometry, typography, and WCAG 2.1 AA standards |
| [Logistics Glossary](docs/glossary.md) | Standardized operational terminology for freight corridors, manifests, GST treatment, and custody checkpoints |

---

<div align="center">
  <img src="assets/tac_logo.svg" alt="TAC-XPRESS mascot" height="68" />
  <p>
    <strong>TAC-XPRESS</strong> &middot; Tapan Associate Cargo Service
    <br />
    Developed and copyrighted by <strong>Oliver Oinam</strong>. All rights reserved. See <a href="LICENSE">LICENSE</a> and <a href="SECURITY.md">SECURITY.md</a>.
  </p>
</div>

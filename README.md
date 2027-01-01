<p align="center">
  <a href="https://tacservice.in">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme-hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/readme-hero-light.svg" />
      <img src="assets/readme-hero-dark.svg" alt="TAC-XPRESS air cargo, surface freight, warehouse custody, and statutory GST billing platform banner with KPI metrics" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://tacservice.in"><strong>Live Platform</strong></a> &nbsp;|&nbsp;
  <a href="#live-dark-mode-product-showcase">Showcase</a> &nbsp;|&nbsp;
  <a href="#four-repository-ecosystem">Repositories</a> &nbsp;|&nbsp;
  <a href="#production-architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#operational-capabilities">Capabilities</a> &nbsp;|&nbsp;
  <a href="#engineering-audit-drawers">Engineering Audit</a> &nbsp;|&nbsp;
  <a href="#documentation-index">Docs</a>
</p>

<p align="center">
  Commercial freight breaks down between booking spreadsheets, warehouse scans, statutory GST invoicing, manifest loading, and last-mile delivery. <strong>TAC-XPRESS</strong> (<a href="https://tacservice.in">tacservice.in</a>) unifies those workflows into a single server-authoritative platform anchored on <strong>New Delhi (DEL, 07)</strong> and <strong>Imphal (IMF, 14)</strong> with nationwide All-India bookings.
</p>

> This repository ([`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic)) is the **public engineering showcase and architectural audit reference** for TAC-XPRESS. Runtime application code, database credentials, webhook signing keys, and backup secrets remain isolated inside private repositories under [`tac-xps`](https://github.com/tac-xps).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

## Live dark-mode product showcase

Every capture below comes from **Elevated Charcoal Dark Mode** (`#161719` canvas, `#212224` chrome, `#252628` cards, sharp `0px` `rounded-none` industrial geometry) running at `https://tacservice.in`, framed inside uniform `0px` dark browser headers.

### Operations Control Center (`/dashboard`)

![TAC-XPRESS Operations Control Center dashboard in Elevated Charcoal Dark Mode](assets/screenshots/app-dashboard-dark.webp)

Unified hub workspace featuring sticky navigation chrome, hub-scoped badge (`Hub: DEL-IMF`), command palette search (`Ctrl K`), quick barcode scan launcher, operational shortcuts (`Book & invoice`, `Build a manifest`, `Scan & update`, `Analytics`, `Messages & delivery`), and live corridor telemetry.

### Public Landing & Corridor Hero (`/`)

![TAC-XPRESS public landing hero in dark mode with Cobalt active navigation and Track CTA](assets/screenshots/app-hero-dark.webp)

Custom scroll-driven Hero V2 engine paired with the sharp-geometry navigation rail, Cobalt active indicator, solid Royal Cobalt `Track a shipment` CTA, Meitei Mayek wordmark, and reduced-motion static fallback.

### Public Tracking & Invoice Operations

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/app-track-dark.webp" alt="TAC-XPRESS public shipment tracking page in dark mode with straight-line Freight Corridor Card" width="100%" />
      <br />
      <strong>Straight-Line Public Tracking (<code>/track</code>)</strong>: Zero-PII lookup rendering a Nordic Mineral straight-line Cobalt rail, <code>Air Cargo</code> / <code>Surface Cargo</code> mode icon, stage progress, and upright <code>IST</code> timestamps.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/app-invoices-dark.webp" alt="TAC-XPRESS invoice ledger in dark mode populated with synthetic demo records" width="100%" />
      <br />
      <strong>Invoice Ledger &amp; Manifest Status (<code>/dashboard/invoices</code>)</strong>: Direct invoice-to-manifest linking with inline status (<code>No</code>, <code>In manifest</code>) and opaque row hover. <em>Public preview uses 100% synthetic non-PII demo rows (<code>SYN-412</code> to <code>SYN-401</code>).</em>
    </td>
  </tr>
</table>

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

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

## Four-repository ecosystem

TAC-XPRESS separates documentation, commercial runtime code, encrypted backup capture, and read-only verification across **four purpose-built repositories** under [`tac-xps`](https://github.com/tac-xps) so credentials and trust boundaries never mix.

| Repository | Visibility | Role & Contents |
| :--- | :--- | :--- |
| **[`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic)** | **Public** | Official engineering showcase, architecture diagrams, API and schema audit docs, design standards, and live dark-mode UI evidence |
| **[`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress)** | **Private** | Production Next.js `16.4.6` platform: `52` pages, `24` API routes, `22` Server Action modules, `39` Postgres tables, pure STEM freight engine, GST invoicing, LeminAI/WPBox WhatsApp, driver mobile portal, `220` Vitest + `14` Playwright specs |
| **[`tac-xps/tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops)** | **Private** | Standalone encrypted Restic offsite backup capture (`tac-xpress-vault`) with conditional object-storage leases, `--env-only --no-prune` discipline, and Ed25519 completion attestations |
| **[`tac-xps/tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor)** | **Private** | Isolated passwordless read-only verifier (`zod` sole runtime dependency) validating Ed25519 signatures, R2 snapshot freshness, ciphertext inventory, and dead-man's switch heartbeats with zero DB or decryption keys |

| Kept private (security & IP) | Exposed here for client & engineer audit |
| :--- | :--- |
| Database credentials, service-role keys, webhook secrets | Full 4-repository trust boundary and credential isolation model |
| Proprietary GST issuer business logic & client PII | Complete inventory of all **24 API routes** and **39 Postgres tables** |
| Restic vault passphrases and Ed25519 signing keys | Sanitized **Freight STEM**, live DB RBAC guard, and attestation verification contracts |
| Live customer invoices, phone numbers, and staff records | Real dark-mode captures (invoices sanitized), CI quality gates, and security policy |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

## Production architecture

![Infrastructure of Trust: Japanese industrial architectural illustration representing TAC-XPRESS's four separated software responsibilities](assets/infrastructure-of-trust.webp)

*Infrastructure of Trust: architectural metaphor separating public showcase (left), commercial operations core (center-left), encrypted backup vault (center-right), and independent read-only monitor (right).*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'darkMode': true, 'background': '#161719', 'primaryColor': '#252628', 'primaryTextColor': '#f4f5f7', 'primaryBorderColor': '#3a3c3f', 'lineColor': '#7aa8ff', 'secondaryColor': '#1f2022', 'tertiaryColor': '#1f2022'}}}%%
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

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

## Operational capabilities

[![Illustrated TAC-XPRESS freight terminal showing air cargo and surface freight operations](assets/banner_dashboard.webp)](https://tacservice.in)

- **Invoice-First Booking & Hub RBAC:** Atomic PostgreSQL transactions sequence statutory Delhi (`07`) and Manipur (`14`) invoice series alongside shipment creation and idempotency keys. Hub-scoped RBAC restricts staff to their assigned origin office and locks financial fields (charges, GST, mark-as-paid) to admins.
- **Direct Invoice-to-Manifest Dispatch:** Staff push invoices straight into location-scoped manifests from the invoice table action menu with live status badges (`No`, `In manifest`, `Dispatched`), keeping shipments as the clean backing transport record.
- **Manual Invoice WhatsApp + Automated Self-Pickup Alerts:** Invoice WhatsApp sends remain strictly manual to eliminate duplicates, while warehouse arrivals (**Singjamei Warehouse, Imphal** and **Kotla Warehouse, New Delhi**) and live delivery runs trigger approved LeminAI/WPBox templates automatically.
- **Offline-Tolerant Warehouse Scanning:** Hardware HID scanners and mobile cameras (`html5-qrcode`) buffer scans during dock connectivity drops and reconcile with duplicate-scan protection on reconnect.
- **Selectable Vector A4 PDFs & 4x3 Thermal Labels:** Server-rendered headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) produces crisp, copyable (`select-text`) Tax Invoices, Bills of Supply, and barcoded labels stored in private Supabase Storage.
- **Nordic Mineral V3.1 & Custom V2 Scroll Engine:** Strict `0px` straight-line geometry (`rounded-none`), Tailwind CSS v4 + `tw-animate-css@1.5.0`, **Inter** + tabular **Geist Mono**, Meitei Mayek wordmark, demand-driven `rAF` scroll damping, and static reduced-motion fallback. See [Cinematic Scroll Engine](docs/cinematic-engine.md).

<details>
<summary><strong>Visual Brand Universe (4 Editorial Illustrations)</strong></summary>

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

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

## Engineering audit drawers

Expand any drawer below to inspect sanitized production contracts, backend route coverage, database domains, and verified CI gates (`tac-xpress` `main` @ `17b139c`).

<details>
<summary><strong>1. Pure Freight STEM Engine (<code>lib/stem/freight.ts</code>)</strong></summary>

Side-effect-free calculation engine enforcing IATA air cargo (`6000`) and surface (`5000`) volumetric divisors, preserving legacy `5000`/`4500` bases on historical issued shipments, and splitting GST strictly in integer paise without odd-paise loss.

```ts
// Active standards (cm^3/kg); legacy bases preserved on pre-change shipments
export const IATA_AIR_CARGO_DIVISOR = 6000
export const AIR_VOLUMETRIC_DIVISOR = IATA_AIR_CARGO_DIVISOR
export const SURFACE_VOLUMETRIC_DIVISOR = 5000
export const LEGACY_AIR_VOLUMETRIC_DIVISOR = 5000
export const LEGACY_SURFACE_VOLUMETRIC_DIVISOR = 4500

export function resolveStoredVolumetricDivisor(params: {
  serviceType: string
  actualWeightKg: number
  totalVolumeCm3: number
  storedChargedWeightKg?: number | null
}): number {
  const isAir = params.serviceType === "express_air" || params.serviceType === "express"
  const activeDivisor = isAir ? AIR_VOLUMETRIC_DIVISOR : SURFACE_VOLUMETRIC_DIVISOR
  const legacyDivisor = isAir ? LEGACY_AIR_VOLUMETRIC_DIVISOR : LEGACY_SURFACE_VOLUMETRIC_DIVISOR
  const stored = Number(params.storedChargedWeightKg ?? 0)
  const volume = Math.max(0, Number(params.totalVolumeCm3 || 0))
  const actual = Math.max(0, Number(params.actualWeightKg || 0))
  if (!(stored > 0) || !(volume > 0)) return activeDivisor

  const round2 = (v: number) => Math.round((v + Number.EPSILON) * 100) / 100
  const activeCharged = Math.max(actual, round2(volume / activeDivisor))
  const legacyCharged = Math.max(actual, round2(volume / legacyDivisor))

  if (Math.abs(stored - legacyCharged) <= 0.01 && Math.abs(stored - activeCharged) > 0.01) {
    return legacyDivisor
  }
  return activeDivisor
}

export function calculateVolumetricWeightByDivisor(
  lengthCm: number,
  widthCm: number,
  heightCm: number,
  divisor: number,
  pieces = 1
): number {
  const l = Math.max(0, lengthCm), w = Math.max(0, widthCm), h = Math.max(0, heightCm)
  const p = Math.max(1, Math.floor(pieces || 1))
  if (l === 0 || w === 0 || h === 0 || divisor <= 0) return 0
  return Math.round(((l * w * h * p) / divisor + Number.EPSILON) * 100) / 100
}

export function calculateGstPaise(
  taxableSubtotalPaise: number,
  gstRatePercent = 18,
  isInterState = false
) {
  const taxablePaise = Math.max(0, Math.round(taxableSubtotalPaise))
  const rate = Math.max(0, Math.min(28, gstRatePercent))
  const totalTaxPaise = Math.round((taxablePaise * rate) / 100)
  const igstPaise = isInterState ? totalTaxPaise : 0
  const cgstPaise = isInterState ? 0 : Math.floor(totalTaxPaise / 2)
  const sgstPaise = isInterState ? 0 : totalTaxPaise - cgstPaise
  return { taxablePaise, gstRatePercent: rate, totalTaxPaise, cgstPaise, sgstPaise, igstPaise, totalPaise: taxablePaise + totalTaxPaise }
}
```

</details>

<details>
<summary><strong>2. Server-Authoritative Auth &amp; Live DB Role Guard (<code>lib/auth/guards.ts</code>)</strong></summary>

Every dashboard page, Server Action, and API route re-validates the caller's live role against PostgreSQL (`deletedAt IS NULL`) via React `cache()` instead of trusting stale session cookies.

```ts
export const DASHBOARD_ROLES = ["admin", "staff"] as const
export const DRIVER_PORTAL_ROLES = ["admin", "staff", "driver"] as const

const currentAllowedRole = cache(
  async (
    session: AuthSession,
    allowedRoles: readonly DriverPortalRole[] = DASHBOARD_ROLES
  ) => {
    if (!session?.user?.id || !isWorkspaceUserId(session.user.id)) return null
    try {
      const [currentUser] = await db
        .select({
          email: users.email,
          role: users.role,
          name: users.name,
          avatarUrl: users.avatarUrl,
          isOnboarded: users.isOnboarded,
        })
        .from(users)
        .where(and(eq(users.id, session.user.id), isNull(users.deletedAt)))
        .limit(1)

      return currentUser && allowedRoles.includes(currentUser.role as DriverPortalRole)
        ? currentUser
        : null
    } catch (error) {
      Sentry.captureException(error, { tags: { area: "authorization" } })
      return null
    }
  }
)

export const requireDashboardSession = cache(
  async (allowedRoles: readonly DashboardRole[] = DASHBOARD_ROLES) => {
    const session = await auth()
    if (!session?.user?.id) throw new Error("Unauthorized")
    const currentUser = await currentAllowedRole(session, allowedRoles)
    if (!currentUser) throw new Error("Forbidden")
    return { ...session, user: { ...session.user, role: currentUser.role as DashboardRole } }
  }
)
```

</details>

<details>
<summary><strong>3. Passwordless Ed25519 Backup Attestation (<code>tac-xpress-monitor</code>)</strong></summary>

Independent read-only verifier contract supporting zero-downtime public key rotation with `zod` as the sole runtime dependency. Contains zero database credentials, decryption keys, or raw project identifiers.

```ts
const sha256Hex = z.string().regex(/^[a-f0-9]{64}$/)

export const attestationClaimsSchema = z.object({
  version: z.literal(1),
  sourceProject: z.literal("<source-project-id>"),
  repositoryId: sha256Hex,
  snapshotId: sha256Hex,
  sourceSnapshotAt: z.string().datetime({ offset: true }),
  completedAt: z.string().datetime({ offset: true }),
  tables: z.number().int().positive(),
  filesVerified: z.number().int().positive(),
  storageObjects: z.number().int().nonnegative(),
  fullRemoteDataCheck: z.literal(true),
  offsiteRestoreVerified: z.literal(true),
  recoveredFileChecksumsMatch: z.literal(true),
})

export const signedAttestationSchema = z.object({
  algorithm: z.literal("ed25519"),
  claims: attestationClaimsSchema,
  signature: z.string().min(64),
})

export function verifyBackupAttestation(
  rawEnvelope: unknown,
  publicKeyPem: string | string[]
):
  | { valid: true; claims: z.infer<typeof attestationClaimsSchema>; matchedKeyIndex: number }
  | { valid: false; reason: string } {
  const parsed = signedAttestationSchema.safeParse(rawEnvelope)
  if (!parsed.success) return { valid: false, reason: "Attestation payload failed schema validation" }
  const keys = (Array.isArray(publicKeyPem) ? publicKeyPem : [publicKeyPem])
    .map((k) => k.replace(/\\n/g, "\n").trim())
    .filter(Boolean)
  if (keys.length === 0) return { valid: false, reason: "No public verification key provided" }

  const payload = Buffer.from(canonicalAttestationMessage(parsed.data.claims), "utf8")
  const sigBytes = Buffer.from(parsed.data.signature, "base64url")
  for (let i = 0; i < keys.length; i += 1) {
    if (verify(null, payload, keys[i], sigBytes)) {
      return { valid: true, claims: parsed.data.claims, matchedKeyIndex: i }
    }
  }
  return { valid: false, reason: "Attestation Ed25519 signature verification failed" }
}
```

</details>

<details>
<summary><strong>4. Complete Backend, Schema &amp; Verified Quality Gates</strong></summary>

#### API Route Summary (`24` Route Handlers)

| Boundary | Count | Endpoints |
| :--- | :--- | :--- |
| **Auth & Health** | `2` | `/api/auth/[...nextauth]`, `/api/health` |
| **Documents, PDFs & Media** | `6` | `/api/documents`, `/api/documents/download`, `/api/public/invoice-pdf`, `/api/manifests/[id]/print`, `/api/cargo-documents/[entity]/[id]`, `/api/staff-avatar/[id]` |
| **Operational Lookups** | `8` | `/api/customers`, `/api/customers/[id]/invoice-profile`, `/api/dashboard/search`, `/api/drivers`, `/api/hubs`, `/api/pincodes/search`, `/api/vehicles`, `/api/workspace-activity` |
| **Fleet Telemetry & AI** | `2` | `/api/fleet/telemetry`, `/api/chat` |
| **Signed Webhooks** | `3` | `/api/webhooks/whatsapp`, `/api/webhooks/carrier`, `/api/webhooks/posthog-alerts` |
| **Scheduled Cron Recovery** | `3` | `/api/cron/communications`, `/api/cron/sla-check`, `/api/cron/cleanup` |

#### PostgreSQL Data Model (`39` Tables, 7 Bounded Domains)

| Domain | Count | Scope |
| :--- | :--- | :--- |
| **Identity, RBAC & MFA** | `5` | `users`, `profiles`, `user_mfa`, `user_passkeys`, `auth_token_consumptions` |
| **Core Freight & Custody** | `6` | `shipments`, `shipment_legs`, `shipment_packages`, `tracking_events`, `checkpoint_events`, `corridor_routes` |
| **Consolidated Manifests & ePoD** | `7` | `manifests`, `manifest_items`, `manifest_item_handoffs`, `manifest_legs`, `manifest_units`, `manifest_unit_handoffs`, `cod_collections` |
| **Consolidation & Proofs** | `4` | `consolidation_containers`, `container_packages`, `delivery_proofs`, `delivery_proof_packages` |
| **Statutory GST Billing** | `3` | `invoices`, `invoice_shipments`, `invoice_issue_counters` |
| **Fleet, Hubs & PIN Network** | `6` | `drivers`, `vehicles`, `fleet_device_tokens`, `hubs`, `pricing_rules`, `indian_pincodes` |
| **Comms, Support & Jobs/DLQ** | `8` | `whatsapp_subscribers`, `message_outbound`, `email_notifications`, `tickets`, `ticket_replies`, `feedback`, `background_jobs`, `dead_letter_queue` |

#### Verified Quality Gates (`tac-xpress` `main` @ `17b139c`)

| Gate | Tooling | Verified Result |
| :--- | :--- | :--- |
| Type & Static Safety | `next typegen && tsc --noEmit`, ESLint, Stylelint | `0` errors |
| Design System & Geometry | `audit:tokens`, `audit:ui`, `lint:shadcn` | `0` new violations, `0` strict errors |
| Unit & DB Transactions | Vitest + `PGlite` embedded PostgreSQL | **`220` test files** |
| Browser, A11y & Visual | Playwright + `@axe-core/playwright` + Chromatic | **`14` E2E specs** + Chromatic green |
| Production Build | Next.js `16.4.6` Turbopack | All static and dynamic routes compiled |
| Backup & Monitor CI | Dedicated Vitest suites | `6` OPS + `4` Monitor suites |

Full reference: [API Routes, Data Model & STEM Engine](docs/api-and-data-model.md) &nbsp;|&nbsp; [Security & Reliability](docs/security-and-reliability.md) &nbsp;|&nbsp; [Business Continuity](docs/business-continuity.md).

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg" />
    <img src="assets/divider-dark.svg" alt="" width="100%" />
  </picture>
</p>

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

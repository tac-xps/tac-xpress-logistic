# API Routes, Data Model & Pure STEM Engine

Complete public-safe engineering inventory for auditing the backend architecture of [`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress) (`main` @ `17b139c`). Sensitive payloads, SQL queries, signing keys, and credential bindings remain private.

## 1. Public vs. Private Repository Boundary

| Repository | Visibility | Responsibility |
| :--- | :--- | :--- |
| [`tac-xps/tac-xpress-logistic`](https://github.com/tac-xps/tac-xpress-logistic) | Public | Showcase, architectural audit docs, design standards, sanitized UI evidence |
| [`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress) | Private | Full Next.js `16.4.6` platform (`52` pages, `24` APIs, `22` Server Action modules, `39` tables) |
| [`tac-xps/tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops) | Private | Encrypted Restic offsite backup capture (`tac-xpress-vault`) with Ed25519 attestations |
| [`tac-xps/tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor) | Private | Passwordless read-only Ed25519 verifier (`zod` sole runtime dependency) |

## 2. API Route Catalogue (`24` Route Handlers)

All mutations and private reads enforce live PostgreSQL role checks (`lib/auth/guards.ts`) in addition to edge screening (`proxy.ts` + Arcjet).

### Authentication & Health (`2`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/auth/[...nextauth]` | Public / Auth.js v5 | Session establishment, credential verification, MFA completion, and callbacks |
| `/api/health` | Public (monitor allow-list) | Liveness and service health probe screened by Arcjet |

### Documents, Vector PDFs & Media (`6`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/documents` | Staff | List and manage authorized private storage document records |
| `/api/documents/download` | Staff / Signed token | Stream guarded invoice PDFs and document assets from private Supabase Storage |
| `/api/public/invoice-pdf` | Signed document token | Customer-safe selectable vector A4 invoice PDF download (`puppeteer-core` + `@sparticuz/chromium`) |
| `/api/manifests/[id]/print` | Staff (hub-checked) | Printable consolidated manifest sheet for pickup, linehaul, and delivery runs |
| `/api/cargo-documents/[entity]/[id]` | Staff | Upload/download cargo attachment files scoped to shipment or invoice entity |
| `/api/staff-avatar/[id]` | Authenticated | Serve staff avatar assets from private object storage |

### Operational Lookups & Workspace Search (`8`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/customers` | Staff | Paginated customer directory lookup and autocomplete |
| `/api/customers/[id]/invoice-profile` | Staff | Prefill customer GSTIN, billing address, and tax profile for invoice creation |
| `/api/dashboard/search` | Staff | Command palette (`Ctrl K`) unified lookup across invoices, shipments, manifests, customers |
| `/api/drivers` | Staff | Active driver roster for dispatch and fleet assignments |
| `/api/hubs` | Staff | Hub registry (`DEL`, `IMF`, and regional nodes) |
| `/api/pincodes/search` | Authenticated / Rate-limited | Bidirectional All-India PIN code lookup (`indian_pincodes`) |
| `/api/vehicles` | Staff | Registered fleet vehicle lookup |
| `/api/workspace-activity` | Staff | Recent operational events feed for the dashboard workspace |

### Fleet Telemetry & Support AI (`2`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/fleet/telemetry` | Bearer device token | Mobile/vehicle GPS telemetry ingestion into `fleet_telemetry` for active vehicles |
| `/api/chat` | Public (rate-limited) | Server-side support assistant powered by OpenRouter + Vercel AI SDK (`6`), reading sanitized tracking projections |

### Signed Inbound Webhooks (`3`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/webhooks/whatsapp` | Signed callback | Inbound Meta/provider WhatsApp messages and delivery-status updates |
| `/api/webhooks/carrier` | Signed callback | External carrier event boundary (rejects unauthorized custody overrides) |
| `/api/webhooks/posthog-alerts` | Signed secret | Operational anomaly alert ingestion from PostHog |

### Scheduled Cron Recovery (`3`)

| Route | Auth Boundary | Responsibility |
| :--- | :--- | :--- |
| `/api/cron/communications` | Cron secret | Lease-based retry processing for durable outbound email and WhatsApp jobs |
| `/api/cron/sla-check` | Cron secret | SLA breach detection and escalation for open support tickets |
| `/api/cron/cleanup` | Cron secret | Expired token, temp record, and maintenance hygiene sweeps |

## 3. PostgreSQL Data Model (`39` Tables, 7 Bounded Domains)

Managed via **Drizzle ORM `0.45.2`** and versioned migrations on **Supabase PostgreSQL (`ap-south-1`, Mumbai)**. All currency values persist as **integer paise** to eliminate floating-point rounding drift.

| Bounded Domain | Count | Tables |
| :--- | :--- | :--- |
| **Identity, RBAC & MFA** | `5` | `users`, `profiles`, `user_mfa`, `user_passkeys`, `auth_token_consumptions` |
| **Core Freight & Multi-Package Custody** | `6` | `shipments`, `shipment_legs`, `shipment_packages`, `tracking_events`, `checkpoint_events`, `corridor_routes` |
| **Consolidated Manifests & ePoD** | `7` | `manifests`, `manifest_items`, `manifest_item_handoffs`, `manifest_legs`, `manifest_units`, `manifest_unit_handoffs`, `cod_collections` |
| **Consolidation & Proof Packages** | `4` | `consolidation_containers`, `container_packages`, `delivery_proofs`, `delivery_proof_packages` |
| **Statutory GST Billing & Counters** | `3` | `invoices`, `invoice_shipments`, `invoice_issue_counters` |
| **Fleet, Hubs, Pricing & PIN Network** | `6` | `drivers`, `vehicles`, `fleet_device_tokens`, `hubs`, `pricing_rules`, `indian_pincodes` |
| **Communications, Support & Jobs/DLQ** | `8` | `whatsapp_subscribers`, `message_outbound`, `email_notifications`, `tickets`, `ticket_replies`, `feedback`, `background_jobs`, `dead_letter_queue` |

Total: **39 tables** (`5 + 6 + 7 + 4 + 3 + 6 + 8 = 39`).

## 4. Server Action Architecture (`22` Modules)

Mutations for booking, manifest linking, warehouse receiving, hub-scoped RBAC updates, staff management, DLQ replay, MFA enrollment, and support triage run through **22 dedicated Next.js Server Action modules** using `next-safe-action`, Zod runtime schemas, and `lib/auth/guards.ts`. Admin-only financial mutations (charges, GST, mark-as-paid, voiding invoices, DLQ replay) reject non-admin callers on the server regardless of UI visibility.

## 5. Pure Freight STEM Engine (`lib/stem/`)

Business math is isolated inside side-effect-free, network-free modules tested exhaustively by Vitest:

| Module | Responsibility |
| :--- | :--- |
| `lib/stem/freight.ts` | Volumetric weight (`Air: IATA 6000 / legacy 5000`, `Surface: 5000 / legacy 4500` via `resolveStoredVolumetricDivisor()`), chargeable weight, fuel surcharges, integer-paise GST splits, and invoice totals |
| `lib/stem/eway-bill.ts` | Statutory Indian e-way bill threshold checks and compliance formatting |
| `lib/stem/flight-telemetry.ts` | Deterministic corridor distance, flight lane interpolation, and ETA helpers |
| `lib/stem/color-science.ts` | Perceptual OKLCH contrast and luminance utilities for token verification |

## 6. Key Engineering Invariants

- **Atomic Statutory Numbering:** `invoice_issue_counters` sequences Delhi (`07`) and Manipur (`14`) invoice series inside PostgreSQL transactions with zero gap/duplicate races.
- **Delivered Immutability:** Shipments in terminal `delivered` status reject subsequent checkpoint writes to protect finalized custody and ePoD records.
- **Public Data Minimization:** Anonymous `/track` lookups project only customer-safe route status and published events, omitting internal warehouse notes, staff names, and commercial totals.
- **Durable Outbound Jobs:** External email and WhatsApp sends execute behind leased `background_jobs` rows with dead-letter escalation (`dead_letter_queue`) for admin inspection and replay.

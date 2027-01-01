# Platform Surfaces

TAC-XPRESS unifies customer-facing freight services, staff hub operations, driver last-mile delivery, automated messaging, and statutory commercial documents within one Next.js `16.4.6` App Router application on `https://tacservice.in`.

## 1. Public Brand Site & Freight Inquiry (`/`)

- **Cinematic Hero V2:** Custom scroll-driven hero experience pairing monotone cubic interpolation with capability-aware responsive media delivery and static reduced-motion fallbacks (see [Cinematic Scroll Engine](cinematic-engine.md)).
- **Nationwide Booking & Rate Estimation:** Bidirectional Indian PIN-code lookup and volumetric/actual weight calculator anchored on **New Delhi (`DEL`)** and **Imphal (`IMF`)** while supporting All-India origin and destination bookings.
- **High-Contrast Navigation Rail:** Sharp `rounded-none` header with Cobalt active indicator, solid Royal Cobalt `Track a shipment` CTA, dark/light theme switcher, and reduced-motion safety.
- **Support & Feedback:** Interactive support assistant powered by OpenRouter + Vercel AI SDK (`6`), structured consignment inquiry intake, and verified customer testimonials.

## 2. Public Shipment Tracking (`/track`, `/tracking`)

- Instant lookup by Invoice number, Air Waybill (AWB), or package barcode with progressive SSR rendering and keyboard accessibility.
- **Nordic Mineral Straight-Line Corridor Card:** Displays a clean horizontal Cobalt progress rail (`Stage X of Y`), ReUI service mode badge (`Air Cargo` or `Surface Cargo`), upright `IST` timestamps, multi-package progress counts, and a vertical mobile stepper.
- Zero-PII public projection omits internal warehouse remarks, staff identifiers, and commercial totals.

## 3. Operations Control Center (`/dashboard`)

Authenticated workspace for administrators, dispatchers, warehouse operators, and billing staff with **hub-scoped RBAC**:

- **Invoice-First Booking & Direct Manifest Dispatch:** Structured booking wizard combining customer autocomplete, PIN lookup, weight calculation, GST billing mode (`07` Delhi / `14` Manipur), and transactional shipment/invoice creation. Staff push invoices directly into location-scoped manifests from the invoice table action menu, with plain `No` / `In manifest` / `Dispatched` indicators.
- **Financial Field Protection:** Non-admin staff can manage operational shipment details and contact fields, while charges, GST rates, invoice voiding, and mark-as-paid mutations remain locked to admins on the server.
- **Warehouse Intake & Audits:** Hardware HID keyboard-wedge barcode scanning, mobile camera scanning (`html5-qrcode`), batch hub receiving, offline scan queue with deferred sync, and warehouse audit logs.
- **Communications & Operations Intelligence:** Manual invoice WhatsApp delivery via LeminAI/WPBox, automated warehouse-arrival alerts for self-pickup customers (**Singjamei Warehouse, Imphal** and **Kotla Warehouse, New Delhi**), Resend email notifications, operational analytics, SLA monitoring, background job inspection, dead-letter queue (DLQ) replay, and MFA/Passkey security settings.

## 4. Driver Mobile Portal (`/driver`)

- Touch-first mobile workspace scoped strictly to each driver's assigned pickup and delivery runs.
- Triggers automated Out for Delivery WhatsApp notifications when a real delivery run starts.
- Enforces COD collection checks on unpaid consignments before final handoff.
- Captures electronic proof of delivery (ePoD) signatures and locks delivered consignments against post-delivery mutation.

## 5. Statutory Invoices & Thermal Shipping Labels (`/invoice/[id]`, `/invoice/[id]/label`)

- Renders selectable vector A4 PDF Tax Invoices (`07` Delhi and `14` Manipur GST issuer series) and `0%` Bill of Supply documents server-side through headless Chromium (`puppeteer-core` / `@sparticuz/chromium`) with embedded fonts and copyable text (`select-text`).
- Produces thermal-ready `4x3` barcoded shipping labels for hub intake and parcel sorting.

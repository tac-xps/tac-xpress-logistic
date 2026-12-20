# Platform Surfaces

TAC-XPRESS unifies customer-facing freight services, staff hub operations, driver last-mile delivery, and statutory commercial documents within one Next.js App Router application on `https://tacservice.in`.

## 1. Public Brand Site & Freight Inquiry (`/`)

- **Cinematic Hero V2:** Custom scroll-driven hero experience pairing monotone cubic interpolation with capability-aware responsive media delivery and static reduced-motion fallbacks (see [Cinematic Scroll Engine](cinematic-engine.md)).
- **Nationwide Booking & Rate Estimation:** Bidirectional Indian PIN-code lookup and volumetric/actual weight calculator anchored on the New Delhi (`DEL`) and Imphal (`IMF`) hubs while supporting All-India origin and destination bookings.
- **Trust & Support:** Client testimonials, interactive Teddy customer support drawer with AI-assisted triage, and structured consignment inquiry and feedback intake.

## 2. Public Shipment Tracking (`/track`, `/tracking`)

- Instant lookup by Invoice number or Air Waybill (AWB) with progressive rendering and keyboard accessibility.
- Live Server-Sent Events (SSE) transit stream displaying published corridor milestones without exposing internal staff remarks, private contact details, or commercial totals.

## 3. Online Payment & Digital Receipts (`/pay`)

- Mobile-first checkout experience designed for rapid settlement on smartphones.
- Integrates Razorpay Standard Checkout (UPI, cards, netbanking) where enabled, paired with server-side `HMAC-SHA256` signature verification before ledger updates.
- Supports WhatsApp payment confirmation sharing and downloadable digital receipt outputs.

## 4. Operations Control Center (`/dashboard`)

Authenticated workspace for administrators, dispatchers, warehouse operators, and billing staff:

- **Consignments & Invoice-First Booking:** Structured wizard combining customer autocomplete, address parsing, weight calculation, GST billing mode selection, and transactional shipment/invoice creation.
- **Warehouse Intake & Audits:** Hardware HID keyboard-wedge barcode scanning, mobile camera scanning (`html5-qrcode`), batch hub receiving, offline scan queue with deferred sync, and warehouse audit logs.
- **Manifests & Dispatch:** Consolidated multi-customer air cargo and surface linehaul manifests, hub management, fleet overview, and authorized telemetry views.
- **Communications & Operations Intelligence:** WhatsApp/email dispatch logs, customer inbox, operational analytics, SLA monitoring, background job inspection, dead-letter queue (DLQ) replay, and MFA/Passkey security settings.

## 5. Driver Mobile Portal (`/driver`)

- Touch-first mobile workspace scoped strictly to each driver's assigned pickup and delivery runs.
- Enforces Cash-on-Delivery (COD) collection checks on unpaid consignments before final handoff.
- Captures electronic proof of delivery (ePoD) signatures in browser and locks delivered consignments against post-delivery mutation.

## 6. Statutory Invoices & Thermal Shipping Labels (`/invoice/[id]`, `/invoice/[id]/label`)

- Generates A4 vector PDF Tax Invoices (`07` Delhi and `14` Manipur GST issuer series) and `0%` Bill of Supply documents with selectable, copyable text (`select-text`) and embedded payment QR/checkout links.
- Produces thermal-ready barcoded shipping labels for hub intake and parcel sorting.

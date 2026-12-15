# Platform Surfaces

**Author & Copyright Holder:** Oliver Oinam

TAC-XPRESS serves shippers, hub dispatchers, warehouse operators, billing administrators, and delivery drivers through six integrated operational surfaces on `https://tacservice.in`.

## 1. Public Brand Site & Freight Inquiry (`/`)
- Scroll-driven 4K hero animation paired with lightweight adaptive media delivery for desktop, ultrawide, and mobile viewports.
- Bidirectional corridor rate and volumetric weight estimator supporting All-India freight origin/destination workflows anchored on New Delhi (`DEL`) and Imphal (`IMF`).
- Verified client testimonials and structured consignment booking / feedback intake desk with spam protection and direct triage routing.

## 2. Live Shipment Tracking (`/track`, `/tracking`)
- Supports instant lookup by Invoice number or Air Waybill (AWB) reference with progressive server-rendered loading and keyboard accessibility.
- Live Server-Sent Events (SSE) transit stream displaying route-aware hub milestones from booking through departure, arrival, and final delivery.
- Strict public projection: redacts internal warehouse notes, staff names, customer contact numbers, and financial totals from anonymous tracking views.

## 3. Online Payment & Digital Receipt Hub (`/pay`)
- Mobile-first checkout experience designed for rapid settlement on smartphones.
- Integrates Razorpay Standard Checkout supporting UPI, cards, and netbanking with full mobile viewport sizing.
- Verifies payment signatures cryptographically server-side (`HMAC-SHA256`) before updating invoice settlement ledgers.
- Provides a direct WhatsApp confirmation share flow and client-rendered PNG digital payment receipt download without obsolete print-slip friction.

## 4. Operations Control Center (`/dashboard`)
- Unified staff workspace for booking consignments, creating consolidated inter-hub air and surface manifests, managing customer accounts, and monitoring fleet positions.
- **Warehouse Intake & Receiving:** Supports rapid HID keyboard-wedge barcode scanners as well as mobile camera barcode scanning, with batch hub receiving and scan deduping.
- **Analytics & SLA Console:** Real-time operational metrics, service-level agreement alerting, dead-letter queue (DLQ) inspection/replay, and customer communication logs.

## 5. Driver Mobile Portal (`/driver`)
- Streamlined mobile web workspace scoping each driver strictly to their assigned pickup and delivery stops.
- Enforces Cash-on-Delivery (COD) collection checks on unpaid consignments before permitting final handoff.
- Captures electronic proof of delivery (ePoD) customer signatures directly in browser and locks delivered consignments against unauthorized post-delivery tampering.

## 6. Statutory GST Invoices & Thermal Shipping Labels (`/invoice/[id]`)
- Generates compliant A4 GST tax invoices across Delhi (`07`) and Manipur (`14`) statutory issuer series as well as `0%` Bill of Supply exemptions.
- Embeds server-signed payment checkout links into generated PDFs for effortless customer self-service settlement.
- Produces thermal-ready `4x3` inch shipping labels with barcodes for immediate hub printouts.

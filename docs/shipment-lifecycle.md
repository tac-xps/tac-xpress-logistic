# Shipment Lifecycle & Custody Model

TAC-XPRESS models freight movement as an explicit sequence of validated operational and commercial transitions rather than disconnected status labels.

## 1. End-to-End Operational Stages

1. **Inquiry & Rate Estimation:** Shippers calculate volumetric/chargeable weight, check Indian PIN codes, and submit booking inquiries.
2. **Invoice-First Registration:** Authorized staff register the consignment, customer records, package dimensions, service mode, and GST billing treatment (`07` Delhi or `14` Manipur) inside a single PostgreSQL transaction with idempotency keys. Invoice WhatsApp sends remain manual to prevent accidental duplicate alerts.
3. **Warehouse Intake & Identification:** Physical parcels receive barcoded `4x3` thermal labels and are scanned via HID hardware scanners or mobile cameras (`html5-qrcode`) with an offline scan queue for brief connectivity drops.
4. **Direct Manifest Dispatch:** Staff link invoices directly from the invoice table action menu into location-scoped pickup, linehaul (air or surface), or delivery manifests (`No` -> `In manifest` -> `Dispatched`).
5. **Warehouse Arrival & Self-Pickup Alerts:** Marking destination arrival statuses (**Singjamei Warehouse, Imphal** or **Kotla Warehouse, New Delhi**) automatically triggers the approved LeminAI/WPBox WhatsApp notification (`tac_xpress_hub_arrived`) for self-pickup customers.
6. **Last-Mile Delivery & ePoD:** Starting a real delivery run triggers the automated Out for Delivery WhatsApp update. Drivers verify applicable COD balances, capture electronic proof-of-delivery signatures, and close the final leg.
7. **Post-Delivery Immutability Lock:** Once delivered, the shipment record rejects further checkpoint mutations while public tracking reflects the final outcome.

## 2. Canonical State Machine

| Entity | Verified States | Transition Rules |
| :--- | :--- | :--- |
| **Shipment** | `pending` -> `in-transit` -> `delivered` | Advances from `pending` to `in-transit` on first leg departure; transitions to `delivered` when all corridor legs complete |
| **Corridor Leg** | `pending` -> `in_transit` -> completed | Sequential leg progression; arrival/completion checks reject checkpoints on a leg that has not departed |
| **Multi-Package Custody** | Per-package tracking (`shipment_packages`) | Aggregated on `/track` as total, arrived, in-transit, delivered, and on-hold counts |
| **Delivered Immutability** | Terminal (`delivered`) | New checkpoint events are rejected once terminal `delivered` status is reached |

## 3. Public vs. Operational Visibility

- **Operational views** display full manifest history, scan logs, billing status, and internal handling notes for authorized hub staff.
- **Public tracking (`/track`)** renders a zero-PII straight-line Cobalt corridor tracker showing only published milestones, upright `IST` timestamps, service mode icon (`Air Cargo` or `Surface Cargo`), and future step labels (`Next` / `Pending`).

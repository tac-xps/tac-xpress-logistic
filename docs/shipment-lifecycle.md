# Shipment Lifecycle & Custody Model

TAC-XPRESS models freight movement as an explicit sequence of validated operational and commercial transitions rather than disconnected status labels.

## 1. End-to-End Operational Stages

1. **Inquiry & Rate Estimation:** Shippers explore air or surface options, look up Indian PIN codes, estimate chargeable weight, and submit booking inquiries.
2. **Invoice-First Registration:** Authorized staff register the consignment, customer accounts, package dimensions, service mode, and GST billing treatment inside a server-side database transaction with idempotency controls.
3. **Warehouse Intake & Identification:** Physical parcels receive barcoded shipping labels and are scanned via HID hardware scanners or mobile cameras (with an offline scan queue for brief connectivity gaps).
4. **Manifest Consolidation:** Compatible consignments are grouped into pickup, inter-hub linehaul (air or surface), or last-mile delivery manifests.
5. **Corridor Transit & Custody Handoffs:** Departure, hub arrival, and receiving checkpoints advance each corridor leg and record timestamped custody events.
6. **Last-Mile Delivery & ePoD:** Assigned drivers verify any applicable COD balance, capture an electronic proof-of-delivery signature, and close the final leg.
7. **Post-Delivery Lock & Notification:** Once delivered, the shipment record is locked against further checkpoint mutations while customer-facing tracking and commercial records reflect the final outcome.

## 2. Canonical State Machine

Verified in the core shipment and leg domain services (`lib/shipments/corridor-checkpoints.ts`, `lib/shipments/legs.ts`):

| Entity | Verified States | Transition Rules |
| :--- | :--- | :--- |
| **Shipment** | `pending` → `in-transit` → `delivered` | Advances from `pending` to `in-transit` on first leg departure; transitions to `delivered` when all corridor legs complete |
| **Corridor Leg** | `pending` → `in_transit` → completed | Sequential leg progression; arrival/completion checks reject checkpoints on a leg that has not departed |
| **Delivered Immutability** | Terminal (`delivered`) | New checkpoint events are rejected once a shipment reaches `delivered`, protecting finalized custody and ePoD records |

## 3. Public vs. Operational Visibility

- **Operational views** display full manifest history, scan logs, billing status, and internal handling notes for authorized staff.
- **Public tracking (`/track`)** exposes only sanitized milestone progression and route status, preventing accidental leakage of internal warehouse annotations or customer PII.

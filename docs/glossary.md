# Logistics & Domain Glossary

Canonical terminology shared across TAC-XPRESS customer surfaces, hub operations, billing workflows, and technical documentation.

- **Network & Flagship Hubs:** Nationwide All-India air and surface freight booking network anchored on **New Delhi (`DEL`, state code `07`)** and **Imphal (`IMF`, state code `14`)**.
- **Consignment (Shipment):** A physical cargo booking moving across one or more corridor legs via **Air Cargo** (priority belly/freighter transit) or **Surface Cargo** (scheduled highway linehaul).
- **Invoice Number:** Primary customer-facing tracking and billing reference (e.g., `TAC375`), sequenced atomically per statutory issuer office, financial year, and series (`invoice_issue_counters`).
- **AWB (Air Waybill):** Operational parcel tracking key printed on barcoded `4x3` thermal shipping labels and scanned across warehouse custody checkpoints.
- **Tax Invoice vs. Bill of Supply:** Statutory GST classification; **Tax Invoice** applies GST at the configured slab strictly to base freight, while **Bill of Supply** handles `0%` non-GST or exempt consignments.
- **Volumetric Weight:** Dimensional cargo weight computed by transport mode (`Air: IATA 6000 (legacy 5000)`, `Surface: 5000 (legacy 4500)`) with historical shipments preserved via `resolveStoredVolumetricDivisor()`.
- **Chargeable Weight:** The greater of actual scale weight (`kg`) and computed volumetric weight (`kg`) used to compute linehaul tariff.
- **Direct Invoice-to-Manifest Push:** Operational workflow linking invoices directly from the invoice table action menu into location-scoped pickup, linehaul, or delivery manifests.
- **Hub Arrival Alert:** Automated LeminAI/WPBox WhatsApp notification (`tac_xpress_hub_arrived`) dispatched to self-pickup customers when cargo arrives at **Singjamei Warehouse (Imphal)** or **Kotla Warehouse (New Delhi)**.
- **DLQ (Dead-Letter Queue):** Durable PostgreSQL table (`dead_letter_queue`) storing failed or uncertain asynchronous jobs (WhatsApp, email, SLA checks) for admin inspection and replay.
- **ePoD (Electronic Proof of Delivery):** Digital receiver signature and applicable COD confirmation captured by the assigned driver at final handoff.
- **Nordic Mineral V3.1:** TAC-XPRESS design system combining sharp `0px` straight-line geometry (`rounded-none`), OKLCH semantic tokens, **Inter** + **Geist Mono**, and Elevated Charcoal Dark Mode.
- **Completion Attestation:** An Ed25519-signed JSON record published by `tac-xpress-ops` after encrypted backup capture and independently verified by `tac-xpress-monitor`.

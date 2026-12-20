# Logistics & Domain Glossary

Canonical terminology shared across TAC-XPRESS customer surfaces, hub operations, billing workflows, and technical documentation.

- **Network & Flagship Hubs:** Nationwide All-India air and surface freight booking network anchored on **New Delhi (`DEL`, state code `07`)** and **Imphal (`IMF`, state code `14`)**.
- **Consignment (Shipment):** A physical cargo booking moving across one or more corridor legs via **Air Cargo** (priority belly/freighter transit) or **Surface Cargo** (scheduled highway linehaul).
- **Invoice Number:** Primary customer-facing tracking and settlement reference (e.g., `TAC134`), sequenced atomically per statutory issuer office, financial year, and series.
- **AWB (Air Waybill):** Operational parcel tracking key printed on barcoded thermal shipping labels and scanned across warehouse custody checkpoints.
- **Tax Invoice vs. Bill of Supply:** Statutory GST classification; **Tax Invoice** applies GST at the configured slab strictly to base freight, while **Bill of Supply** handles `0%` non-GST or exempt consignments.
- **Volumetric Weight:** Dimensional cargo weight computed by transport mode (`Air: L × W × H × pieces / 5000`, `Surface: L × W × H × pieces / 4500`).
- **Chargeable Weight:** The greater of actual scale weight (`kg`) and computed volumetric weight (`kg`) used to compute linehaul tariff.
- **Consolidated Manifest:** A grouped operational load assigning multiple compatible consignments to a shared pickup, inter-hub linehaul, or delivery run.
- **Shipment & Leg States:** Shipments progress through `pending` → `in-transit` → `delivered`; individual corridor legs progress through `pending` → `in_transit` → completed. Delivered shipments are locked against further checkpoint mutations.
- **ePoD (Electronic Proof of Delivery):** Digital receiver signature and applicable COD confirmation captured by the assigned driver at final handoff.
- **Completion Attestation:** An Ed25519-signed JSON record published by `tac-xpress-ops` after encrypted backup capture and independently verified by `tac-xpress-monitor`.

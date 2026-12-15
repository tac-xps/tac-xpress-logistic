# Logistics & Domain Glossary

**Author & Copyright Holder:** Oliver Oinam

Canonical terminology shared across TAC-XPRESS customer surfaces, hub operations, billing workflows, and documentation.

- **Network & Primary Hubs:** TAC-XPRESS supports nationwide All-India air and surface freight bookings anchored around its flagship operational hubs in **New Delhi (`DEL`, state code `07`)** and **Imphal (`IMF`, state code `14`)**.
- **Consignment (Shipment):** A physical cargo booking moving across hub legs via **Air Cargo** (priority belly/freighter transit) or **Surface Cargo** (scheduled highway container linehaul).
- **Invoice Number:** Primary customer-facing tracking and settlement identifier (e.g., `TAC134`), sequenced atomically per statutory issuer office, financial year, and series.
- **AWB (Air Waybill):** Operational shipment tracking key printed on barcoded thermal shipping labels and scanned across warehouse custody checkpoints.
- **Tax Invoice vs Bill of Supply:** Statutory GST classification; **Tax Invoice** applies GST at the selected slab strictly to base freight, while **Bill of Supply** handles `0%` non-GST or exempt consignments.
- **Freight-Only GST:** Statutory tax rule where GST is calculated exclusively on base freight charges while ancillary charges remain non-taxed unless specified by tariff rules.
- **Volumetric Weight:** Dimensional cargo weight computed cleanly by mode (`Air: L * W * H * pieces / 5000`, `Surface: L * W * H * pieces / 4500`).
- **Chargeable Weight:** The greater of actual scale weight (`kg`) and computed volumetric weight (`kg`) used to determine final linehaul tariff.
- **Consolidated Manifest:** A grouped dispatch load assigning multiple compatible consignments to a shared vehicle, flight, or hub-to-hub leg.
- **Tracking Milestone:** Timestamped custody checkpoint recording station location, courier observations, public visibility filtering, and shipment lifecycle state (`pending`, `in-transit`, `delivered`).
- **ePoD (Electronic Proof of Delivery):** Digital receiver signature and COD payment confirmation captured by the driver at final handoff, permanently locking shipment custody.

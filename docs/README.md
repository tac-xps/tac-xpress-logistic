# TAC-XPRESS Engineering Documentation

Public-safe architectural and product documentation for the **TAC-XPRESS** commercial logistics platform (`https://tacservice.in`).

## Guide Index

| Document | Focus |
| :--- | :--- |
| [System Architecture](architecture.md) | Application layers, four-repository separation model, Mermaid system map, and hosting portability |
| [Platform Surfaces](platform-surfaces.md) | Customer site, tracking, online settlement, staff operations control center, driver mobile portal, and documents |
| [Shipment Lifecycle](shipment-lifecycle.md) | Consignment states (`pending`, `in-transit`, `delivered`), multi-leg progression, manifests, and post-delivery lock |
| [Cinematic Scroll Engine](cinematic-engine.md) | Custom scroll-driven hero architecture, monotone cubic interpolation, capability-aware media selection, and fallbacks |
| [Security & Reliability](security-and-reliability.md) | Provisioned identity, current-role checks, MFA, perimeter controls, and Continuous Quality Verification |
| [Business Continuity](business-continuity.md) | Encrypted offsite Restic capture (`tac-xpress-ops`), independent Ed25519 verification (`tac-xpress-monitor`), and restore rehearsals |
| [Design System & Brand Identity](design-system.md) | Nordic Lagom philosophy, OKLCH tokens, `rounded-none` geometry, TX corporate marks, and Teddy mascot guidelines |
| [Project Evolution](project-evolution.md) | Major platform engineering milestones and human-directed, verification-gated delivery methodology |
| [Logistics Glossary](glossary.md) | Canonical definitions for corridors, AWB, volumetric/chargeable weight, GST treatment, manifests, and ePoD |

> All guides describe verified product capabilities and architectural boundaries at a public-safe level. Proprietary source code, database schemas, and operational credentials are excluded from this showcase.

# TAC-XPRESS Engineering Documentation

Public-safe architectural, API, and product documentation for **TAC-XPRESS** (`https://tacservice.in`), structured using **Diataxis** progressive disclosure and **C4** architectural boundaries. Verified against [`tac-xps/tac-xpress`](https://github.com/tac-xps/tac-xpress) `main` @ `17b139c`.

## Architecture & Audit Reference

| Document | Focus |
| :--- | :--- |
| [System Architecture](architecture.md) | Four-repository ecosystem, layered Next.js 16 boundaries, authorization model, and Mumbai (`bom1` / `ap-south-1`) hosting |
| [API Routes, Data Model & STEM Engine](api-and-data-model.md) | Complete audit catalogue of all `24` API routes, `39` PostgreSQL tables across 7 domains, and pure freight STEM modules |
| [Cinematic Scroll Engine](cinematic-engine.md) | Hero V2 demand-driven damping, monotone cubic interpolation, `359/24` seek ceiling, media tiers, and fallbacks |

## Platform & Operational Guides

| Document | Focus |
| :--- | :--- |
| [Platform Surfaces](platform-surfaces.md) | Public site, straight-line `/track` corridor view, staff control center, direct manifest dispatch, WhatsApp alerts, and driver portal |
| [Shipment Lifecycle](shipment-lifecycle.md) | Canonical `pending` -> `in-transit` -> `delivered` state machine, multi-package tracking, hub arrival alerts, and ePoD lock |
| [Project Evolution](project-evolution.md) | Eight engineering stages from core schema modeling through Tailwind CSS v4 hardening and Elevated Charcoal Dark Mode |

## Security, Continuity & Standards

| Document | Focus |
| :--- | :--- |
| [Security & Reliability](security-and-reliability.md) | Provisioned identity, hub-scoped RBAC, Passkeys/TOTP MFA, Arcjet perimeter defense, and verified CI quality gates |
| [Business Continuity](business-continuity.md) | Encrypted Restic backup capture (`tac-xpress-ops`), independent Ed25519 verification (`tac-xpress-monitor`), and restore rehearsals |
| [Design System & Brand Identity](design-system.md) | Nordic Mineral V3.1, Elevated Charcoal Dark Mode, `rounded-none` geometry, Inter + Geist Mono, and approved brand vectors |
| [Logistics Glossary](glossary.md) | Canonical terms for hubs, AWB, volumetric weight, GST billing, direct manifests, DLQ, and completion attestations |

> Commercial source code, live schemas, and operational credentials remain strictly private inside [`tac-xps`](https://github.com/tac-xps).

# TAC-XPRESS Engineering Documentation

Public-safe architectural and product documentation for the **TAC-XPRESS** commercial logistics platform (`https://tacservice.in`), structured using **Diátaxis** progressive disclosure and **C4** architectural boundaries.

## Platform & Operational Guides

| Document | Focus |
| :--- | :--- |
| [Platform Surfaces](platform-surfaces.md) | Public site, live SSE tracking, online settlement, staff operations control center, driver mobile portal, and documents |
| [Shipment Lifecycle](shipment-lifecycle.md) | Canonical `pending` -> `in-transit` -> `delivered` state machine, multi-leg progression, manifests, and post-delivery lock |

## Architecture & Engineering Explanations

| Document | Focus |
| :--- | :--- |
| [System Architecture](architecture.md) | C4-aligned system/container boundaries, four-repository separation model, server-first execution, and hosting portability |
| [Cinematic Scroll Engine](cinematic-engine.md) | Hero V2 demand-driven damping, monotone cubic interpolation, `359/24` seek ceiling, capability-aware media selection, and fallbacks |
| [Project Evolution](project-evolution.md) | Major engineering milestones and human-directed, verification-gated delivery methodology |

## Security, Reliability & Continuity

| Document | Focus |
| :--- | :--- |
| [Security & Reliability](security-and-reliability.md) | Provisioned identity, current-role database checks, Passkeys/TOTP MFA, perimeter defense, and Continuous Quality Verification |
| [Business Continuity](business-continuity.md) | Encrypted Restic backup capture (`tac-xpress-ops`), independent Ed25519 verification (`tac-xpress-monitor`), and offline restore rehearsals |

## Reference & Brand Standards

| Document | Focus |
| :--- | :--- |
| [Design System & Brand Identity](design-system.md) | Nordic Lagom philosophy, OKLCH tokens, `rounded-none` geometry, theme-aware TX vectors, Teddy mascot guidelines, and editorial illustrations |
| [Logistics Glossary](glossary.md) | Canonical definitions for hubs, AWB, volumetric/chargeable weight, GST treatment, consolidated manifests, and ePoD |

> All guides reflect verified implementation as of December 2026 at a public-safe level. Proprietary source code, schemas, and credentials remain outside this showcase.

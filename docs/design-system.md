# Design System & Brand Identity

TAC-XPRESS combines **Nordic Lagom restraint**, **Nordic Mineral semantic OKLCH color tokens**, **strict straight-line industrial geometry**, and **Japanese industrial technical illustration**.

## 1. Interface Architecture

- **Zero-Radius Geometry (`rounded-none`):** Every button, card, badge, input, modal, table container, and status indicator uses sharp 90-degree corners with crisp hairline borders. Pill badges and rounded containers are excluded across the application.
- **Single-Surface Hierarchy:** Dense operational tables and dashboards use flat, single-surface containment rather than nested cards inside cards.
- **Semantic OKLCH Color System:** Light and dark modes share perceptually calibrated OKLCH tokens enforced by `pnpm audit:tokens` (`0` drift violations). Brand marks pair deep corporate cobalt (`#00399D` light / `#0666F5` dark) with express orange (`#FF7900`).
- **Typography:** **Inter** for headings, navigation, and prose; **IBM Plex Mono** (`tabular-nums`) for AWBs, invoice numbers, route codes (`DEL`/`IMF`), weights, timestamps, and currency figures; Meitei Mayek (`ꯇꯦꯛ ꯑꯦꯛ꯭ꯁꯄ꯭ꯔꯦꯁ`) sub-wordmark sized proportionally within the `TAC / XPRESS` lockup.

## 2. Approved Brand Identity System

| Asset | Role | Approved Format & Usage |
| :--- | :--- | :--- |
| **TX Monogram (Light)** | Primary corporate identity on light surfaces | `assets/tx_logo.svg` (`385 B`, 3-path vector, `#00399D` + `#FF7900`) |
| **TX Monogram (Dark)** | Primary corporate identity on dark surfaces | `assets/tx_logo_dark.svg` (`385 B`, 3-path vector, `#0666F5` + `#FF7900`) |
| **Teddy Head Emblem** | Compact secondary emblem (invoices, auth, chat header, footer) | `assets/tac-mascot-head.svg` (`5.4 KB`, genuine Bezier vector) |
| **Uniformed Teddy (Full)** | Expressive brand companion (chat launcher, welcome card, dashboard dock) | `assets/tac-mascot-full-256h.webp` (`18.3 KB`) / `512h` (`48.8 KB`) |

### Interactive Teddy Companion

In the commercial application (`hooks/use-draggable-mascot.ts`, `components/operations/tac-mascot-companion.tsx`), Teddy provides a pointer-based draggable companion with viewport clamping, `localStorage` position and docked/hidden state persistence, keyboard-accessible reset/hide controls, and `prefers-reduced-motion` compliance.

> **Brand QA Note:** The illustrated TX emblem on Teddy's cap and uniform is a stylized character illustration; exact corporate geometry is defined exclusively by the 3-path vector `tx_logo.svg` / `tx_logo_dark.svg`.

## 3. Editorial Illustration System

All operational illustrations use a unified Japanese industrial technical aesthetic: deep cobalt skies, sculpted cumulus clouds, warm-ivory architecture, petrol-teal structural accents, safety-amber highlights, and crisp charcoal ink linework. Illustrations communicate operational context and brand identity; they are not screenshots of physical company-owned facilities.

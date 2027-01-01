# Design System & Brand Identity

TAC-XPRESS implements **Nordic Mineral V3.1** with an **Elevated Charcoal Dark Mode**, **strict straight-line industrial geometry (`rounded-none`)**, and **Japanese industrial technical illustration**.

## 1. Interface Architecture

- **Zero-Radius Geometry (`rounded-none`):** Every button, card, badge, input, modal, table container, and status indicator uses sharp 90-degree corners with crisp hairline borders. Pill badges and curved containers are excluded.
- **Single-Surface Hierarchy:** Operational registers and KPI summaries use flat single-surface containment rather than nested cards inside cards.
- **Elevated Charcoal Dark Mode:** Calibrated OKLCH dark surfaces lift navigation chrome above the canvas for comfortable long-shift readability:
  - Canvas: `oklch(0.205 0.003 260)` (`#161719`)
  - Sidebar & Header Chrome: `oklch(0.242-0.248 0.004 260)` (`#1F2022` / `#212224`)
  - Elevated Cards: `oklch(0.268 0.004 260)` (`#252628`)
  - Popovers & Opaque Hover: `oklch(0.308 0.005 260)` (`#2E3032`)
- **Semantic OKLCH Tokens & Enforcement:** Light and dark modes share Tailwind CSS v4 + `tw-animate-css@1.5.0` semantic tokens enforced automatically by `pnpm audit:tokens`, `pnpm audit:ui`, and `pnpm lint:shadcn`. Brand marks pair deep corporate cobalt (`#00399D` light / `#0666F5` dark) with express signal orange (`#FF7900`).
- **Typography:**
  - **Inter** for headings, navigation, forms, and UI prose.
  - **Geist Mono** (`tabular-nums`) for AWBs, invoice numbers, route codes (`DEL`/`IMF`), weights, timestamps, and currency figures.
  - **Noto Sans Meetei Mayek** for the proportional sub-wordmark inside the `TAC / XPRESS` lockup.

## 2. Approved Brand Identity System

| Asset | Role | Format & Usage |
| :--- | :--- | :--- |
| **TX Monogram (Light)** | Primary corporate mark on light surfaces | `assets/tx_logo.svg` (`385 B`, 3-path vector, `#00399D` + `#FF7900`) |
| **TX Monogram (Dark)** | Primary corporate mark on dark surfaces | `assets/tx_logo_dark.svg` (`385 B`, 3-path vector, `#0666F5` + `#FF7900`) |

## 3. Editorial Illustration System

Operational illustrations follow a cohesive Japanese industrial technical aesthetic: deep cobalt skies, sculpted cumulus clouds, warm-ivory architecture, petrol-teal structural accents, safety-amber highlights, and crisp charcoal ink linework. Illustrations communicate operational context and brand identity; they are not photographs of company-owned physical facilities.

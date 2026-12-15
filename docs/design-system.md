# Design System & Brand Identity

**Author & Copyright Holder:** Oliver Oinam

TAC-XPRESS implements a precision industrial aesthetic pairing **Nordic Lagom** clarity with **Japanese Technical Illustration** and strict straight-line geometry.

## 1. Universal Straight-Line Geometry
- **Strict Zero-Radius Rule (`rounded-none`):** Every button, card, badge, input field, modal, table container, and status tile enforces sharp 90-degree corners with crisp hairline borders. Pill shapes and rounded corners are prohibited across all interfaces.
- **Single-Surface Containment:** Operational data tables and dashboards enforce clear single-surface hierarchy without nested cards inside cards.

## 2. Color Architecture (OKLCH Semantic System)
- **Light & Dark Theme Parity:** Surface elevation, text contrast, and interactive states are derived consistently in perceptual **OKLCH** color space across both light and dark modes.
- **Semantic Role Separation:** Neutral slate/mineral surfaces frame dense tables while petrol-teal and cobalt accents denote active controls; operational status badges (`success`, `warning`, `destructive`, `info`) never conflict with action buttons.

## 3. Typography & Hierarchy
- **Primary UI Font:** **Inter** for headings, navigation, forms, and editorial prose.
- **Operational Mono Font:** **IBM Plex Mono** with tabular numerals (`tabular-nums`) strictly for AWBs, invoice numbers, route codes (`DEL` / `IMF`), timestamps, weights, and financial figures.
- **Restraint:** Plain sentence-case headings without decorative uppercase tracking or visual noise.

## 4. Accessibility & Motion Discipline
- **WCAG 2.1 AA Verified:** Tested continuously with `@axe-core/playwright` across mobile (`320px`), tablet (`768px`), desktop (`1440px`), and dark theme modes with zero horizontal overflow.
- **Keyboard & Screen Reader Ergonomics:** Complete focus trapping and focus restoration on dialogs and drawers, descriptive `aria-label` coverage on controls, and progressive no-JS fallback on critical tracking flows.
- **Reduced Motion Support:** Hero 4K scroll animations and mascot micro-interactions honor `prefers-reduced-motion` cleanly.

# Ledger Pro — Financial Intelligence Dashboard

A premium, production-grade finance dashboard with glassmorphism UI, animated backgrounds, and rich interactions.

## Quick Start

Open `index.html` directly in any modern browser — zero dependencies, no build step.

## What's New (v2)

### Visual Upgrades
- **Glassmorphism** — frosted-glass sidebar, cards, and modals with `backdrop-filter: blur`
- **Animated gradient orbs** — living, drifting background atmosphere
- **Perspective grid** — subtle depth grid with radial mask
- **Premium typography** — Syne (display) + JetBrains Mono (data) + Outfit (body)
- **Gradient accent bar** — rainbow top-border on the modal
- **Staggered card entrance** — cards fly in with cascading animation delay

### Interaction & UX
- **Live clock** in topbar — real-time digital clock
- **Animated rows** — each table row slides in sequentially
- **Spring-physics modal** — cubic-bezier bounce on open
- **Smooth bar chart** — animated category progress bars
- **Hover glow** — stat cards glow their accent color on hover
- **Active nav gradient** — nav items use full gradient fill when active
- **Toast with close button** — dismissible, auto-expires at 3s

### Features
- Full CRUD for Admin role, read-only for Viewer
- 6-month trend (dual-line: income + expense)
- Spending donut chart with right-side legend
- Monthly income vs expenses bar chart
- Category breakdown with animated progress bars
- Month-over-month comparison table with % change
- Search + filter + sort + pagination
- Dark / Light mode (full CSS variable swap)
- Export CSV / JSON
- localStorage persistence
- Fully responsive + mobile hamburger menu

## Tech

- Vanilla HTML / CSS / JS — no framework
- Chart.js 4.4
- Google Fonts: Syne, JetBrains Mono, Outfit
- CSS custom properties for complete theming

## Design Language

**Aesthetic**: Deep-space fintech — dark glassmorphism with indigo/violet accents, emerald for positive, rose for negative. Inspired by Linear, Vercel, and Bloomberg Terminal.

## State

```js
S = {
  tx,       // transaction array → localStorage
  role,     // 'admin' | 'viewer' → localStorage
  theme,    // 'dark' | 'light' → localStorage
  page,     // current pagination page
  filters,  // { q, type, cat }
  sort,     // { col, dir }
}
```

All mutations call `persist()` to sync localStorage, then re-render relevant sections only.

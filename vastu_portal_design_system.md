---
name: "Vastu Portal Design System"
description: "Dark enterprise SaaS design system for Vastu Portal, an internal real estate intelligence, developer onboarding, and lead management platform."
---

## Overview

Vastu Portal is an internal real estate intelligence and CRM platform built for high-density operational workflows across Mumbai (MMR), Pune (PMR), Ratnagiri, Sindhudurg, and Goa. The interface embodies the precision of modern financial intelligence terminals and enterprise CRMs: disciplined dark surfaces, crisp data tables, restrained muted gold accents for primary actions and high-value metrics, and teal secondary highlights for analytical clarity. Visual clutter, excessive gradients, and decorative animations are deliberately excluded so internal employees can scan dense tables, compare configurations, and act on leads with speed and confidence.

## Colors

The palette is engineered exclusively for a low-glare, high-legibility dark enterprise environment. Deep navy anchors the persistent navigation rail, slightly lighter charcoal frames the main workspace, and dark slate cards with subtle borders separate data modules. Muted gold signals primary actions and key portfolio metrics, teal supports analytical charts and secondary badges, and semantic green, amber, and red communicate status strictly by meaning.

- **Primary (Muted Gold):** Primary CTAs, active navigation indicators, and high-value financial metrics.
- **Secondary (Teal):** Analytical series, project matching indicators, and secondary interactive states.
- **Surfaces:** Step outward from `surface-container-lowest` (sidebar rail) through `surface-container-low` (main canvas) to `surface-container` (cards) and `surface-container-high` (elevated tables/popovers).
- **Status:** `success` (green), `warning` (amber), and `error` (red) are reserved strictly for verification, lead pipeline, and system states.

```yaml
colors:
  primary: "#E6C364"
  on-primary: "#3D2E00"
  primary-container: "#C9A84C"
  on-primary-container: "#241A00"
  secondary: "#44E2CD"
  on-secondary: "#003731"
  secondary-container: "#03C6B2"
  on-secondary-container: "#00201C"
  tertiary: "#B9C4FF"
  on-tertiary: "#1E2B66"
  tertiary-container: "#9BA8EB"
  on-tertiary-container: "#041451"
  success: "#34D399"
  on-success: "#022C22"
  success-container: "#064E3B"
  on-success-container: "#A7F3D0"
  warning: "#FBBF24"
  on-warning: "#451A03"
  warning-container: "#78350F"
  on-warning-container: "#FDE68A"
  error: "#F87171"
  on-error: "#450A0A"
  error-container: "#7F1D1D"
  on-error-container: "#FECACA"
  background: "#0C1322"
  on-background: "#DCE2F7"
  surface: "#0C1322"
  surface-dim: "#070E1D"
  surface-bright: "#323949"
  surface-container-lowest: "#070E1D"
  surface-container-low: "#141B2B"
  surface-container: "#191F2F"
  surface-container-high: "#232A3A"
  surface-container-highest: "#2E3545"
  on-surface: "#DCE2F7"
  on-surface-variant: "#A4ABBF"
  outline: "#575E70"
  outline-variant: "#293040"
  inverse-surface: "#DCE2F7"
  inverse-on-surface: "#141B2B"
  shadow: "#000000"
  scrim: "#000000"
```

## Typography

A three-font technical pairing balances executive authority with tabular precision: **Schibsted Grotesk** for sharp headings and KPI figures, **Commissioner** for high-legibility UI labels and dense table cells, and **Spline Sans Mono** for RERA numbers, Lead IDs, and INR currency alignment. All numerical metrics, prices, and timestamps use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Schibsted Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Schibsted Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Vastu Portal is desktop-first, optimized for `1440px` viewports with a persistent `256px` left navigation sidebar, a `64px` top utility bar, and a fluid main content workspace with a 12-column CSS Grid. On narrower viewports (`<1024px`), the sidebar collapses behind a drawer toggle and multi-column KPI and chart grids stack cleanly to single-column or 2-column tracks. A strict `4px` / `8px` spacing rhythm governs all padding and gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping paired with crisp 1px low-contrast borders (`outline-variant`) rather than heavy drop shadows. The sidebar sits at `surface-container-lowest`, the main workspace at `surface-container-low`, cards and data tables at `surface-container`, and interactive hover states or modals at `surface-container-high` / `surface-container-highest`. Backdrop blur and glassmorphism are avoided to preserve crisp data legibility.

## Shapes

Structured, enterprise-grade corners keep cards and tables crisp without feeling harsh. Buttons and inputs use `8px`, cards and table containers use `12px`, modals use `16px`, and status pills or avatars use `9999px`.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained, fast, and strictly functional. Interactive controls (buttons, table row hovers, sidebar items, toggle switches) respond within `100ms` using `ease-out`. Drawers and confirmation modals enter over `200ms` and exit over `150ms`. No continuous looping animations or decorative transitions are permitted, and `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Authoritative, concise, and operational. Interface copy states facts, statuses, and actions directly—no marketing fluff or conversational filler.
- **Capitalisation:** Sentence case for table headers, form labels, and descriptions; Title Case for navigation items, page titles, and entity names.
- **Terminology:** Use "Developer" (not Builder/Vendor), "Project" (not Property/Listing), "Lead" (not Prospect), "Follow-up" (hyphenated), and "RERA Number" (uppercase RERA).
- **Button and action labels:** Action-oriented verb phrases (`Add Developer`, `Assign Lead`, `Approve Profile`, `Export CSV`).
- **Empty, loading, and error states:** Clear operational messages with a single recovery action (`No matching projects found. Clear filters to view all 20 active projects.`).
- **Numbers, dates, and units:** Indian numbering system for INR (`₹1.45 Cr`, `₹85.0 L`), area in `sq. ft.` (carpet area), and dates in `DD MMM YYYY` (`27 Dec 2026`). Clearly mark prototype records with a subtle `Demo Data` indicator where appropriate.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

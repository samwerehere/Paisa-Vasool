---
name: "Paisa Vasool"
description: "An editorial-sharp, berry-and-teal financial ledger design system built for college students managing daily budgets and shared bills."
---

## Overview
Paisa Vasool is a calm, high-contrast personal ledger and bill-splitting system designed for college students. It trades generic fintech gradients and dense dashboards for an editorial notebook clarity: warm cream and lilac-tinted surfaces in light mode, deep plum-midnight surfaces in dark mode, crisp 1px divider rules, serif display headings, and tabular monospace figures that make daily spending, weekly trends, and group settlements effortless to scan.

## Colors

The **Lavender & Tangerine** palette pairs a deep **Plum** primary (`#2F1D4F` / `#463366`) with **Tangerine** secondary (`#97480F` / `#FF9A5C`) and **Forest** tertiary (`#002E1C`) for on-track budget states. Soft lilac-cream surfaces (`#FEF7FF` / `#FAF0FF`) and pure white card containers (`#FFFFFF`) keep numbers legible in light mode, while deep plum-midnight surfaces (`#16111C` / `#110C17`) with soft lilac (`#D4BCF9`) and warm tangerine (`#FFB68D`) accents power dark mode.

- **Primary:** Deep plum in light mode and soft lilac in dark mode for primary actions, active calendar days, and key brand moments.
- **Secondary:** Warm tangerine for secondary highlights, category pills, and settlement accents.
- **Tertiary & Error:** Reserved strictly for semantic budget status—on-track vs. excess spending trend alerts.

```yaml
colors:
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#2F1D4F"
    on-primary: "#FFFFFF"
    primary-container: "#463366"
    on-primary-container: "#B49DD8"
    secondary: "#97480F"
    on-secondary: "#FFFFFF"
    secondary-container: "#FF9A5C"
    on-secondary-container: "#733200"
    tertiary: "#002E1C"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#00462D"
    on-tertiary-container: "#76B492"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD5"
    on-error-container: "#930009"
    background: "#FEF7FF"
    on-background: "#1E1925"
    surface: "#FEF7FF"
    surface-dim: "#E0D7E7"
    surface-bright: "#FEF7FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FAF0FF"
    surface-container: "#F4EAFB"
    surface-container-high: "#EFE5F5"
    surface-container-highest: "#E9DFEF"
    on-surface: "#1E1925"
    surface-variant: "#E8E0EC"
    on-surface-variant: "#49454E"
    outline: "#7B757F"
    outline-variant: "#CBC4CF"
    inverse-surface: "#342E3A"
    inverse-on-surface: "#F7EDFE"
    inverse-primary: "#D4BCF9"
  dark:
    primary: "#D4BCF9"
    on-primary: "#392659"
    primary-container: "#463366"
    on-primary-container: "#B49DD8"
    secondary: "#FFB68D"
    on-secondary: "#532200"
    secondary-container: "#843B00"
    on-secondary-container: "#FFB183"
    tertiary: "#95D4B1"
    on-tertiary: "#003823"
    tertiary-container: "#00462D"
    on-tertiary-container: "#76B492"
    error: "#FFB4AB"
    on-error: "#690004"
    error-container: "#930009"
    on-error-container: "#FFDAD5"
    background: "#16111C"
    on-background: "#E9DFEF"
    surface: "#16111C"
    surface-dim: "#16111C"
    surface-bright: "#3C3743"
    surface-container-lowest: "#110C17"
    surface-container-low: "#1E1925"
    surface-container: "#221D29"
    surface-container-high: "#2D2834"
    surface-container-highest: "#38323F"
    on-surface: "#E9DFEF"
    surface-variant: "#49454E"
    on-surface-variant: "#CBC4CF"
    outline: "#958E99"
    outline-variant: "#49454E"
    inverse-surface: "#E9DFEF"
    inverse-on-surface: "#342E3A"
    inverse-primary: "#69558A"
```

## Typography

Paisa Vasool pairs **Fraunces** for expressive editorial display and section titles with **Source Sans 3** for clean, legible interface copy and **JetBrains Mono** for currency amounts, calendar dates, and tabular ledger figures.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Source Sans 3"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Source Sans 3"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Source Sans 3"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Source Sans 3"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-lg:
    fontFamily: "JetBrains Mono"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop layout uses a centered **Fixed-Max-Width Grid** (`1200px` max width) with `24px` page margins and `24px` column gutters, collapsing cleanly to a single column on mobile (`390px`) with `16px` margins. A strict `4px` base unit governs all internal padding and vertical rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Paisa Vasool uses a flat, **low-contrast outline** and **tonal layer** strategy rather than drop shadows. Primary workspaces sit on `surface` (`#FFF8F7`), elevated cards use `surface-container-lowest` (`#FFFFFF`) framed by a crisp `1px` `outline-variant` border, and recessed panels or summary strips use `surface-container-low` (`#FFF0F2`).

## Shapes

Sharp, editorial corners (`4px`) give cards, inputs, and buttons a crisp, notebook-like precision, while `9999px` pills are reserved exclusively for category tags and status badges.

```yaml
rounded:
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and immediate. Interactive state transitions resolve in `100ms` so logging an expense or adding a person feels effortless. Panel updates enter cleanly without decorative loops.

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
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, practical, and encouraging—never preachy or filled with corporate finance jargon.
- **Capitalisation:** Sentence case for headings, labels, and buttons.
- **Button and action labels:** Verb-led outcomes such as `Add Expense`, `Set Weekly Target`, `Calculate Split`, and `Add Person`.
- **Numbers & currency:** Always display currency with two decimal places (`$14.50`) using `tabular-nums` and `font-mono` for instant vertical alignment.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`

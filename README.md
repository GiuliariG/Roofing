---
name: "ApexShield Roofing & Exteriors"
description: "Architectural, high-trust industrial design system for residential and commercial roofing lead generation."
---

## Overview

ApexShield Roofing & Exteriors embodies **modern architectural precision** and **industrial reliability**. Designed for homeowners and commercial property managers facing high-stakes roof replacements or storm emergencies, the visual language avoids generic construction clichés in favor of crisp structural grids, high-contrast slate surfaces, and deliberate terracotta-orange calls to action.

Every element is built to establish immediate credibility—pairing certified engineering authority with frictionless lead capture.

## Colors

The palette anchors on deep slate navy (`#0F172A`) for authority and structural contrast, steel gray (`#334155`) for secondary copy, and high-visibility terracotta orange (`#EA580C`, hover `#C2410C`) reserved strictly for primary conversion actions and key directional icons. General backgrounds rest on cool architectural off-white (`#F8FAFC`) with crisp white cards (`#FFFFFF`) framed by subtle `#E2E8F0` borders.

```yaml
colors:
  primary: "#0F172A"
  on-primary: "#FFFFFF"
  secondary: "#334155"
  on-secondary: "#FFFFFF"
  accent: "#EA580C"
  accent-hover: "#C2410C"
  accent-tint: "#FFEDE7"
  on-accent-tint: "#7F2B00"
  surface: "#F8FAFC"
  on-surface: "#0F172A"
  surface-card: "#FFFFFF"
  on-surface-card: "#0F172A"
  surface-muted: "#EFF1F3"
  on-surface-muted: "#334155"
  border-subtle: "#E2E8F0"
  border-strong: "#CBD5E1"
  text-muted: "#475569"
  success: "#15803D"
  success-tint: "#DCFCE7"
  on-success-tint: "#14532D"
  warning: "#B45309"
  error: "#BA1A1A"
```

## Typography

Headings use **Plus Jakarta Sans** (weights 700 and 800) with tight tracking to convey architectural strength and modern clarity. All body copy, form labels, navigation links, and data badges use **Inter** (weights 400, 500, 600) for effortless scannability across desktop and mobile viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: -0.96px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.64px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 44px
    letterSpacing: -0.72px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 26px
    fontWeight: 800
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.3px
  headline-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

Mobile-first responsive architecture scaling to a centered `1280px` max-width container on desktop. Vertical section rhythm uses generous breathing room (`64px`–`80px` on desktop, `48px` on mobile) while internal card padding stays compact (`24px`–`32px`). Multi-column grids collapse cleanly to single-column stacks below `768px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
```

## Elevation & Depth

Cards and interactive containers rely on crisp `1px` borders (`border-subtle`, `#E2E8F0`) paired with soft, diffused ambient shadows (`shadow-sm` at rest, `shadow-md` on hover) on `#FFFFFF` surfaces. Elevated hero lead-capture forms use a deeper architectural shadow (`shadow-xl`) to anchor the primary conversion point above the fold without heavy drop-shadow clutter.

## Shapes

Clean, engineered corner radii: buttons and form inputs use `8px` (`DEFAULT`) for tactile precision; cards and comparison panels use `12px` (`md`) or `16px` (`lg`); status badges and trust pills use `9999px` (`full`).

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

Micro-interactions are crisp and immediate. Hovering service cards or buttons produces a subtle `150ms`–`200ms` color and `translateY(-2px)` lift. Accordion panels and material comparator tabs transition cleanly without layout jitter.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  card-lift:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, transparent, engineering-led, and reassuring—written in natural Spanish for property owners.
- **Capitalization:** Sentence case for headings and body copy; concise, action-oriented verb phrases on CTAs (*"Solicitar Inspección Gratuita"*, *"Agendar Evaluación sin Costo"*).
- **Precision:** Always pair claims with concrete metrics (*"4.9★ · +320 proyectos"*, *"Instalación en 24–48h"*, *"Garantía 25 Años"*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`

---
name: "PoshanSetu — Community Health & Nutrition"
description: "A warm, accessible, community-first health and nutrition awareness design system in forest green, soft sage, warm cream, and amber highlights."
---

## Overview

PoshanSetu is a community-based health and nutrition awareness platform designed for school students, youth, parents, families, Anganwadi mothers, and older adults. The interface prioritizes clarity, warmth, and effortless readability for users with basic digital literacy across mobile, tablet, and desktop devices, supporting seamless switching between English and Kannada.

The visual style blends **Modern Organic** warmth with **Clear Civic Utility**: generous cream-toned breathing room, rounded tactile cards, unmistakable primary actions in deep leaf green, and warm amber-orange highlights for progress, tips, and key calls to action.

## Colors

The palette is rooted in natural nourishment: a deep forest green primary for trust and action, soft sage and light-green containers for calm grouping, warm cream surfaces to reduce glare, and warm amber-orange accents for highlights and milestones.

- **Primary:** Deep forest green (`#00552E`) for primary buttons, active navigation, and key metrics.
- **Primary Container:** Leaf green (`#1F6E43`) for hero banners, progress fills, and featured callouts.
- **Accent & Highlights:** Warm amber (`#D97707`) and soft apricot (`#FFEDE3`) for nutrition tips, streak badges, and important highlights.
- **Surfaces:** Warm cream (`#FBF9F3`) page ground with crisp white (`#FFFFFF`) elevated cards and light sage (`#E7F4EB`) learning highlights.

```yaml
colors:
  accent: "#D97707"
  accent-soft: "#FFEDE3"
  on-accent-soft: "#4D2600"
  success: "#1C6C41"
  success-container: "#E7F4EB"
  on-success-container: "#00391D"
  warning: "#B56100"
  warning-container: "#FFDCC3"
  on-warning-container: "#4D2600"
  light:
    primary: "#00552E"
    on-primary: "#FFFFFF"
    primary-container: "#1F6E43"
    on-primary-container: "#FFFFFF"
    secondary: "#3E4943"
    on-secondary: "#FFFFFF"
    secondary-container: "#E7F4EB"
    on-secondary-container: "#131E19"
    tertiary: "#904D00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDCC3"
    on-tertiary-container: "#2F1500"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#FBF9F3"
    on-background: "#1B1C19"
    surface: "#FBF9F3"
    surface-dim: "#DCDAD4"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3EE"
    surface-container: "#F0EEE8"
    surface-container-high: "#EAE8E2"
    surface-container-highest: "#E4E2DD"
    on-surface: "#1B1C19"
    surface-variant: "#DBE5DA"
    on-surface-variant: "#404941"
    outline: "#707A70"
    outline-variant: "#BFC9BF"
    inverse-surface: "#30312D"
    inverse-on-surface: "#F2F1EB"
    inverse-primary: "#8AD7A3"
  dark:
    primary: "#8AD7A3"
    on-primary: "#00391D"
    primary-container: "#1F6E43"
    on-primary-container: "#C2FFD2"
    secondary: "#BDCAC1"
    on-secondary: "#27332D"
    secondary-container: "#404C45"
    on-secondary-container: "#E7F4EB"
    tertiary: "#FFB77D"
    on-tertiary: "#4D2600"
    tertiary-container: "#6E3900"
    on-tertiary-container: "#FFDCC3"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131410"
    on-background: "#E4E2DD"
    surface: "#131410"
    surface-dim: "#131410"
    surface-bright: "#393936"
    surface-container-lowest: "#0E0F0B"
    surface-container-low: "#1B1C19"
    surface-container: "#1F201C"
    surface-container-high: "#2A2A27"
    surface-container-highest: "#353531"
    on-surface: "#E4E2DD"
    surface-variant: "#404941"
    on-surface-variant: "#BFC9BF"
    outline: "#89938A"
    outline-variant: "#404941"
    inverse-surface: "#E4E2DD"
    inverse-on-surface: "#30312D"
    inverse-primary: "#1C6C41"
```

## Typography

PoshanSetu pairs **Alata** for friendly, approachable headlines with **Instrument Sans** for crisp, highly legible body copy, survey questions, and form labels, and **Spline Sans Mono** for Participant IDs, scores, and tabular data. Every screen also loads **Noto Sans Kannada** so Kannada translations render with balanced proportions and clear legibility.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a **12-column responsive max-width grid** (`max-w-7xl`, 1280px) on desktop with `24px` page margins, collapsing cleanly to single-column or 2-column stacks on tablet and mobile (`16px` page margins). An `8px` spacing scale (with `4px` micro-steps) keeps cards, survey options, and dashboard widgets aligned and uncluttered.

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

Hierarchy is established primarily through **tonal surface layering** (`surface` cream ground → `surface-container-lowest` crisp white cards → `surface-container-low` inset panels) paired with subtle `1px` `outline-variant` borders and soft, low-opacity green-tinted shadows on interactive cards.

## Shapes

Generous, friendly rounded corners reinforce the approachable community health identity: `12px` (`md`) for buttons and inputs, `16px` (`lg`) for content and survey cards, `24px` (`xl`) for hero banners and feature spotlights, and `9999px` (`full`) for language toggles, status pills, and progress bars.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, responsive, and understated. Interactive controls respond within `120ms` on hover or selection, and survey step transitions settle smoothly within `220ms`. Nothing loops or bounces distractingly, and `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Encouraging, plain-spoken, and respectful—written so a school student, parent, or older adult can understand every instruction without medical jargon.
- **Bilingual parity:** Every navigation item, button, survey question, option, and learning card has both English and Kannada (`ಕನ್ನಡ`) text available via a single-tap language toggle.
- **Action labels:** Clear verb-first labels (`Start Baseline Survey`, `View My Progress`, `Export CSV`, `Check Answer`).
- **Demo data transparency:** Whenever the Google Apps Script backend is not yet connected, any sample analytics or lookup records are clearly badged as **Demo Data** so real Google Sheets data is never confused with placeholders.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

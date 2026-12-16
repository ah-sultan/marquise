---
name: "Frugness Fragrance Studio"
description: "Architectural luxury perfume eCommerce design system pairing deep dark chocolate, warm cocoa-bronze accents, and ivory-alabaster surfaces with sharp 0px geometry and Host Grotesk Regular & Medium typography."
---

## Overview

Frugness is a modern Parisian-inspired fragrance studio blending unexpected gourmand and mineral notes for everyday rituals. The interface feels like a quiet, architectural apothecary gallery: sharp `0px` corners, crisp hairline borders, generous warm ivory whitespace, and restrained Regular (`400`) & Medium (`500`) Host Grotesk typography with tabular pricing. The system anchors on deep dark chocolate (`#220E06` / `#3A2218`) paired with warm mocha-taupe (`#6B5B55` / `#F1DBD3`) and soft ivory tonal surfaces.

## Colors

The palette is streamlined to eleven core tokens anchored on deep dark chocolate (`primary`) and warm mocha (`secondary`) over ivory-alabaster (`background` / `base`) surfaces.

```yaml
colors:
  primary: "#220E06"
  secondary: "#6B5B55"
  tertiary: "#001716"
  background: "#FFFCFB"
  base: "#FAF2EF"
  neutral: "#F4ECEA"
  success: "#2E5A3C"
  warning: "#8C5A1E"
  error: "#BA1A1A"
  text: "#1E1B1A"
  border: "#D4C3BD"
```

## Typography

Clean architectural geometry uses **Host Grotesk** restricted to **Regular (`400`)** for body copy and **Medium (`500`)** for all display headlines, section titles, navigation, labels, and tabular numerals (`tabular-nums`) for prices, bottle volumes, and countdowns.

```yaml
typography:
  display-lg:
    fontFamily: "Host Grotesk"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Host Grotesk"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Host Grotesk"
    fontSize: 44px
    fontWeight: 500
    lineHeight: 50px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Host Grotesk"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Host Grotesk"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 42px
    letterSpacing: -0.2px
  headline-lg-mobile:
    fontFamily: "Host Grotesk"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Host Grotesk"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Host Grotesk"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Host Grotesk"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Host Grotesk"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Host Grotesk"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Host Grotesk"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.4px
  label-md:
    fontFamily: "Host Grotesk"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Host Grotesk"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
  mono-lg:
    fontFamily: "Host Grotesk"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Host Grotesk"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width Grid** (`1280px` max container with `24px` page margins and `24px` column gutters) and generous vertical section breathing room (`64px`–`96px` between sections). Mobile collapses multi-column grids to single or 2-column product stacks on a `16px` margin. All spacing values are multiples of an `8px` base unit (`4px` half-step for micro-padding).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  section-lg: 96px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layers** (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` hairline `outline-variant` borders. Interactive product cards and floating discovery pills may use an ultra-soft ambient shadow on hover only, keeping the resting state crisp and gallery-flat.

## Shapes

Frugness uses a strictly **sharp, zero-radius (`0px`) architectural geometry** across all CTAs, badges, scent-note chips, product cards, images, and form inputs—pairing flat edges with crisp `1px` hairline borders.

```yaml
rounded:
  sm: 0px
  DEFAULT: 0px
  md: 0px
  lg: 0px
  xl: 0px
  full: 0px
```

## Motion & Micro-interaction

Motion is unhurried and tactile. Button hovers and swatch switches respond in `150ms` (`ease-out`), while product card image zooms and lookbook drawer reveals decelerate smoothly over `300ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color properties.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, sensory, and grounded — evocative without pretension ("Warm fig leaf over damp limestone," never "Elevate your olfactory journey").
- **Capitalisation:** Sentence case for body copy, product descriptions, and navigation links; Title Case for fragrance names and collection titles; uppercase tracked labels (`label-sm`) reserved for scent families and announcement bars.
- **Action labels:** Verb-led and specific ("Add to bag — $145", "Explore the collection", "Shop Eau de Parfum").
- **Numbers:** Tabular numerals (`tabular-nums`) for all prices, bottle volumes (`50 ml`, `100 ml`), ratings, and countdown timers.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

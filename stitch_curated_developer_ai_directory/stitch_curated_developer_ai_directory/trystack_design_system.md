---
name: "TryStack"
description: "A Glacier Blue macOS Liquid Glass design system for TryStack—translucent frosted ice surfaces (#DDF4FF), deep glacier navy (#071B3A, #0A2F5C), and cool sapphire-cyan accents (#145DA0, #2E8BC0, #7BC7E8)."
---

## Overview

TryStack is a discovery and quick-try workbench for learners, developers, and creators exploring AI assistants, agentic coding IDEs, creative labs, coding practice platforms, and tech communities. The visual language adopts a **Glacier Blue macOS Liquid Glass** aesthetic: luminous frosted-ice panels (`backdrop-blur-xl` with specular highlights) floating over a cool glacier-mist gradient (`#DDF4FF` to `#F2FAFF`), paired with **Glacier Sapphire** (`#145DA0`) primary actions, **Deep Glacier** (`#0A2F5C`) accents, and **Ice Cyan** (`#7BC7E8` / `#2E8BC0`) highlights.

The interface feels like a fresh, modern macOS desktop utility—cool, translucent, tactile, and effortless to scan, with traffic-light window chrome, segmented pill toolbars, and crisp glass bento cards.

## Colors

The palette is built around the 6-stop Glacier Blue spectrum: `#071B3A`, `#0A2F5C`, `#145DA0`, `#2E8BC0`, `#7BC7E8`, and `#DDF4FF`, balancing cool clarity with high-contrast legibility on frosted glass.

- **Primary (`#145DA0` light / `#7BC7E8` dark):** Used for primary actions, active navigation pills, and key brand moments.
- **Secondary (`#0A2F5C` light / `#7BC7E8` dark):** Used for "Quick Try" highlights, trending tags, and featured learning track accents.
- **Tertiary (`#0E5A7A` light / `#7BC7E8` dark):** Used for practice milestones, verified badges, and complementary cool highlights.
- **Surfaces:** Frosted glacier-ice neutrals (`#F2FAFF` → `#DDF4FF` → `#CBEBFF` → `#FFFFFF`) with `#071B3A` deep glacier ink designed for translucent layering and `1px` specular borders.

```yaml
colors:
  light:
    primary: "#145DA0"
    on-primary: "#FFFFFF"
    primary-container: "#0A2F5C"
    on-primary-container: "#DDF4FF"
    secondary: "#0A2F5C"
    on-secondary: "#FFFFFF"
    secondary-container: "#2E8BC0"
    on-secondary-container: "#071B3A"
    tertiary: "#0E5A7A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#2E8BC0"
    on-tertiary-container: "#DDF4FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F2FAFF"
    on-background: "#071B3A"
    surface: "#F2FAFF"
    surface-dim: "#B8E3FA"
    surface-bright: "#F5FBFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#DDF4FF"
    surface-container: "#CBEBFF"
    surface-container-high: "#B8E3FA"
    surface-container-highest: "#A3DAF5"
    on-surface: "#071B3A"
    surface-variant: "#CBEBFF"
    on-surface-variant: "#234166"
    outline: "#4D7096"
    outline-variant: "#9AC9E3"
    inverse-surface: "#071B3A"
    inverse-on-surface: "#DDF4FF"
    inverse-primary: "#7BC7E8"
  dark:
    primary: "#7BC7E8"
    on-primary: "#071B3A"
    primary-container: "#145DA0"
    on-primary-container: "#DDF4FF"
    secondary: "#7BC7E8"
    on-secondary: "#071B3A"
    secondary-container: "#2E8BC0"
    on-secondary-container: "#DDF4FF"
    tertiary: "#7BC7E8"
    on-tertiary: "#071B3A"
    tertiary-container: "#145DA0"
    on-tertiary-container: "#DDF4FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#071B3A"
    on-background: "#DDF4FF"
    surface: "#071B3A"
    surface-dim: "#05142C"
    surface-bright: "#145DA0"
    surface-container-lowest: "#05142C"
    surface-container-low: "#0A2F5C"
    surface-container: "#0E3A70"
    surface-container-high: "#145DA0"
    surface-container-highest: "#2E8BC0"
    on-surface: "#DDF4FF"
    surface-variant: "#0A2F5C"
    on-surface-variant: "#7BC7E8"
    outline: "#2E8BC0"
    outline-variant: "#145DA0"
    inverse-surface: "#DDF4FF"
    inverse-on-surface: "#071B3A"
    inverse-primary: "#145DA0"
```

## Typography

**Outfit** leads headlines and section titles with crisp, contemporary geometric warmth. **Hanken Grotesk** handles UI copy, descriptions, and navigation with high legibility at small sizes. **Reddit Mono** is reserved for prompt snippets, keyboard shortcuts, and category counts.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Outfit"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Outfit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Reddit Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Reddit Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

TryStack uses a **Split Workbench + Directory** layout on desktop (`max-w-7xl`, `1280px+`) with a fixed-width category & learning-track rail on the left (`260px`) and a fluid multi-column bento grid on the right. On mobile, the rail collapses into a horizontal scrollable filter strip above the directory. All spacing follows a strict `4px` base grid.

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

Surfaces rely on **Tonal Layers** and **Low-contrast Outlines** (`outline-variant` at `1px`) instead of heavy drop shadows. Cards sit on `surface-container-lowest` (`#FFFFFF`) over the `surface` (`#F4F6FF`) canvas, with `surface-container-low` (`#EAF1FF`) for sidebars and prompt sandboxes. Interactive hover states step the border from `outline-variant` to `primary` or `outline` without floating shadows.

## Shapes

The **Pill & Bento** shape language pairs generous `16px` (`lg`) card corners with full `9999px` (`full`) pill buttons, filter chips, and status badges. Nested elements inside padded cards step down to `12px` (`md`) or `8px` (`DEFAULT`) so concentric radii stay balanced.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and functional. Filter pills, card borders, and quick-try tabs respond within `120ms` (`state-change`), while comparison drawers and modal sheets enter smoothly over `220ms` (`surface-enter`). No decorative looping animations are used, and all transitions respect `prefers-reduced-motion`.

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

- **Tone of voice:** Helpful, direct, and practical—like a senior peer sharing their favorite bookmarks. Avoid hype words ("revolutionary", "supercharge", "seamlessly").
- **Capitalisation:** Sentence case for all headings, filter chips, and button labels; Title Case only for proper product names (Google Antigravity, NVIDIA Nemotron, LeetCode).
- **Button and action labels:** Action-oriented verb phrases naming the next step: `"Try now"`, `"Compare models"`, `"Open track"`, `"Copy prompt"`.
- **Numbers & counts:** Always use `tabular-nums` for tool counts, pricing tiers, and track durations.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`

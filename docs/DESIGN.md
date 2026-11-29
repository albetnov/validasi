---
name: Validasi
description: Documentation and a schema-led introduction to type-safe Dart and Flutter validation
colors:
  docs-light-background: "#f2f9ff"
  docs-light-alt: "#d8efff"
  docs-light-elevated: "#ffffff"
  docs-light-soft: "#e2f3ff"
  docs-light-muted: "#cce7fb"
  docs-light-text: "#123471"
  docs-light-secondary: "#34537e"
  docs-light-brand: "#1453bd"
  docs-light-brand-hover: "#103f91"
  docs-light-brand-soft: "rgba(20, 83, 189, 0.1)"
  docs-light-divider: "#b8d5eb"
  docs-dark-background: "#0b214b"
  docs-dark-alt: "#0a1b3e"
  docs-dark-soft: "#173768"
  docs-dark-muted: "#244979"
  docs-dark-text: "#edf7ff"
  docs-dark-secondary: "#c5ddf4"
  docs-dark-brand: "#a9d8ff"
  docs-dark-brand-hover: "#d1eaff"
  docs-dark-brand-fill: "#3576d6"
  docs-dark-brand-soft: "rgba(130, 202, 255, 0.14)"
  docs-dark-divider: "#345580"
  docs-focus: "#ce8c16"
  atlas-ink: "#123471"
  atlas-blue: "#1453bd"
  atlas-blue-hover: "#103f91"
  atlas-pale: "#d8efff"
  atlas-accent: "#a9e2ff"
  atlas-deep: "#0d367e"
  atlas-light: "#b8e1f9"
  atlas-line: "#719be0"
  atlas-selected: "#286aca"
  atlas-focus: "#ffce6c"
typography:
  docs-body:
    fontFamily: "Manrope, sans-serif"
    fontSize: "16px"
    lineHeight: "28px"
  docs-code:
    fontFamily: "Roboto Mono, monospace"
  atlas-display:
    fontFamily: "Manrope, sans-serif"
    fontSize: "clamp(3.6rem, 7.1vw, 6rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.035em"
  atlas-body:
    fontFamily: "Manrope, sans-serif"
    fontSize: "16px"
    lineHeight: 1.5
  atlas-code:
    fontFamily: "Roboto Mono, monospace"
    fontSize: "clamp(13px, 1.28vw, 17px)"
    lineHeight: 2
rounded:
  inline-code: "4px"
  navigation-item: "6px"
  code-block: "12px"
  docs-panel: "12px"
  docs-button: "20px"
  atlas-card: "16px"
  atlas-panel: "20px"
  atlas-pill: "100px"
spacing:
  small: "0.5rem"
  medium: "1rem"
  large: "1.5rem"
  section: "2rem"
components:
  docs-button-primary:
    backgroundColor: "{colors.docs-light-brand}"
    textColor: "{colors.docs-light-elevated}"
    rounded: "{rounded.docs-button}"
    padding: "0 20px"
  inline-code:
    backgroundColor: "{colors.docs-light-brand-soft}"
    textColor: "{colors.docs-light-brand}"
    rounded: "{rounded.inline-code}"
    padding: "3px 6px"
  atlas-button-primary:
    backgroundColor: "{colors.atlas-blue}"
    textColor: "{colors.docs-light-elevated}"
    rounded: "{rounded.atlas-pill}"
    padding: "17px 23px"
  atlas-button-primary-hover:
    backgroundColor: "{colors.atlas-blue-hover}"
  atlas-panel:
    backgroundColor: "{colors.atlas-blue}"
    textColor: "{colors.docs-light-elevated}"
    rounded: "{rounded.atlas-panel}"
    padding: "32px 40px 24px"
---

# Design System: Validasi

## Overview

**Creative North Star: "Schema Atlas"**

Validasi carries Schema Atlas across a familiar VitePress workspace and an expressive landing page. The documentation uses blue-tinted surfaces, crisp dividers, and light and dark themes. The landing introduces the product on a pale blue ground, using a saturated blue field to connect a real schema to its outcome.

Both surfaces put practical code and clear navigation first. The landing page uses generous spacing and crisp diagram-like dividers; the guides retain the established reading and reference layout.

**Key Characteristics:**

- Shared blue identity across light and dark documentation and the landing page.
- Readable code and practical examples at the center.
- Rounded controls, clear interactive states, and responsive layouts.

## Colors

### Primary

- **Documentation blue:** Light and dark brand tokens identify links, selected navigation, and actions. Their soft variants mark inline code and active navigation. Dark mode uses a lighter blue for readable links.
- **Atlas blue:** `atlas-blue` anchors the landing diagram and primary action; `atlas-blue-hover` marks its hover state. `atlas-deep`, `atlas-light`, and `atlas-accent` add variety to capability panels and diagrams.

### Neutral

- **Documentation surfaces:** The light and dark background, soft, and muted tokens support theme-specific surfaces, with corresponding text colors.
- **Atlas ground and ink:** `atlas-pale` and `atlas-ink` carry the landing page. White text and pale blue dividers provide contrast in blue fields. `atlas-selected` highlights related code; `atlas-focus` marks keyboard focus.

## Typography

Documentation and landing load Manrope and Roboto Mono from Google Fonts, with sans-serif and monospace fallbacks respectively. Guide body text is 16px with a 28px line height and follows the VitePress heading hierarchy. Documentation headings use tight tracking and a heavy title.

Manrope's heavy, tightly tracked landing display headings and clear body text pair with Roboto Mono for schema examples and technical details. The hero display uses `atlas-display`; section headings scale from 38px to 64px. Small uppercase labels use generous tracking.

## Layout

VitePress provides a centered documentation layout capped at 1440px, with a 272px sidebar, article, and outline on wider screens. Its own breakpoints manage navigation and reading layout.

The landing page uses a centered container capped at 1380px with 48px side margins. Its large hero leads into a two-column schema field, followed by spacious introduction, capability, ecosystem, and closing sections. At 800px and below, margins become 20px, the diagram and content grids stack, and the API navigation link is hidden. At 420px and below, the footer becomes a single column and secondary hero-tail text is hidden. Code can scroll horizontally on narrow screens.

## Elevation & Depth

Both surfaces are mostly flat, using tonal blue fields, borders, and spacing to establish hierarchy. Documentation navigation is opaque, and its sidebar, outline, code blocks, and tables do not use shadows. Landing buttons lift slightly on hover. Reduced-motion preferences suppress landing transitions and shorten documentation transitions and animations.

## Shapes

Documentation uses rounded rectangles for code, panels, and cards, tighter corners for inline code and navigation highlights, and pill-like buttons. Landing controls use 100px pill radii; capability cards use 16px and larger blue panels use 20px. Thin rules and circular numbered markers give the schema field its diagram character.

## Components

### Buttons

Documentation brand buttons use a 20px radius and theme-aware blue; hover changes the background without a lift or gradient animation. The landing primary action uses white on `atlas-blue`, a pill shape, and 17px by 23px padding; it darkens and lifts on hover. Its closing action reverses to pale blue with dark ink. Landing keyboard focus uses a 3px gold outline with a 4px offset; documentation links and buttons use a darker gold outline with a 3px offset.

### Cards and code

Documentation code blocks and custom callouts have 12px corners; inline code uses theme-aware soft blue. Code blocks and tables have no shadow. Tips and the tabbed code showcase share the documentation's blue accents.

Landing capability cards use deep blue, pale blue, and outlined variants, with generous padding and small rule or result demonstrations. The blue schema field pairs a readable Dart example with numbered annotation buttons. Selecting an annotation highlights the corresponding code and sets the button's pressed state.

### Navigation

Documentation uses VitePress navigation, sidebar, and outline with opaque theme-aware surfaces, crisp dividers, and blue active indicators. The landing has a compact wordmark and horizontal links; links underline on hover. Its footer repeats key destinations.

## Do's and Don'ts

### Do:

- **Do** preserve documentation light and dark surface treatments.
- **Do** keep examples readable and distinct from surrounding prose.
- **Do** preserve visible focus and reduced-motion behavior across both surfaces.
- **Do** use the shared Manrope and Roboto Mono pairing.

### Don't:

- **Don't** replace familiar documentation navigation without a specific reason.
- **Don't** make the schema annotations decorative: keep selection connected to the example.

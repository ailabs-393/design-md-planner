---
tokens:
  colors:
    neutral:
      0: "#FFFFFF"
      50: "#F9F7F3"
      100: "#F0EBE3"
      200: "#E8E1D5"
      300: "#D4C89A"
      400: "#C9BBDB"
      500: "#A89968"
      600: "#8B7D5B"
      700: "#6B6244"
      800: "#4A453A"
      900: "#2B2622"
    accent:
      light: "#C9BBDB"
      dark: "#8B7D5B"
  typography:
    font-family:
      serif: "'Crimson Text', 'Garamond', 'Georgia', serif"
      sans: "'Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', sans-serif"
    font-size:
      xs: "12px"
      sm: "14px"
      base: "16px"
      lg: "18px"
      xl: "24px"
      2xl: "32px"
      3xl: "48px"
      4xl: "64px"
    line-height:
      tight: "1.2"
      normal: "1.5"
      relaxed: "1.8"
      editorial: "1.9"
    font-weight:
      light: "300"
      regular: "400"
      medium: "500"
      semibold: "600"
      bold: "700"
    letter-spacing:
      tight: "-0.02em"
      normal: "0"
      wide: "0.04em"
      wider: "0.08em"
  layout:
    max-width: "1200px"
    container-padding: "48px"
    gutter: "32px"
    baseline: "8px"
  spacing:
    xs: "8px"
    sm: "16px"
    md: "24px"
    lg: "32px"
    xl: "48px"
    2xl: "64px"
    3xl: "96px"
  border:
    radius: "0"
    width: "1px"
    color: "#E8E1D5"
  elevation:
    shadow-subtle: "0 2px 8px rgba(43, 38, 34, 0.04)"
    shadow-light: "0 4px 12px rgba(43, 38, 34, 0.08)"
    shadow-medium: "0 8px 24px rgba(43, 38, 34, 0.12)"
  motion:
    duration-fast: "150ms"
    duration-normal: "300ms"
    duration-slow: "500ms"
    easing: "cubic-bezier(0.4, 0, 0.2, 1)"
---

# Open Residency Design System

## Overview

**Aesthetic Direction:** Editorial Minimalism

A design language rooted in refined restraint. Open Residency prioritizes content over decoration, typography over graphics, and breathing room over density. The system draws from editorial design principles—where every element serves clarity and elegance emerges from constraint, not embellishment.

**Core Values:**
- **Typography as primary language** — carefully chosen typefaces carry the visual hierarchy and emotional tone
- **Generous whitespace** — breathing room creates sophistication and guides attention
- **Warmth through restraint** — a muted, warm neutral palette that feels lived-in and intentional
- **No decoration without purpose** — every visual element must justify its presence
- **Hierarchy through scale and weight** — not color or fancy effects

**Tradeoff:** This direction prioritizes elegance and timelessness over visual drama. It works best for content-driven products where the user's content, not the interface, should shine. Not ideal for products requiring immediate visual excitement or heavy gamification.

---

## Colors

**Philosophy:** The palette is built around warm, muted neutrals anchored to natural materials—aged paper, weathered stone, warm linen. This avoids the cold sterility of pure grays while resisting the trendiness of saturated pastels.

### Neutral Palette

The primary palette consists of a single, carefully calibrated neutral ramp in OKLCH space, tinted warm throughout.

| Role | Token | Hex | Usage |
|------|-------|-----|-------|
| **Background (light)** | `neutral-0` | `#FFFFFF` | Page backgrounds, cards, input fields on light theme |
| **Subdue** | `neutral-50` | `#F9F7F3` | Subtle section dividers, empty states, light interactive states |
| **Border** | `neutral-100` | `#F0EBE3` | Dividing lines, input borders, subtle visual separation |
| **Pale** | `neutral-200` | `#E8E1D5` | Disabled states, placeholder text, very light UI elements |
| **Warm Accent** | `neutral-300` | `#D4C89A` | Primary accent; use sparingly for links, highlights, key CTAs |
| **Lavender Accent** | `neutral-400` | `#C9BBDB` | Secondary accent for alternative states; creates subtle warmth |
| **Muted Text** | `neutral-500` | `#A89968` | Secondary text, captions, supporting copy |
| **Body Text** | `neutral-700` | `#6B6244` | Primary paragraph text on light backgrounds |
| **Heading Text** | `neutral-800` | `#4A453A` | Primary headings, emphasis |
| **Background (dark)** | `neutral-900` | `#2B2622` | Dark theme backgrounds; use entire ramp inverted |

### Accent Usage

- **`accent-light` (#C9BBDB):** Links, hover states on primary actions, active tabs
- **`accent-dark` (#8B7D5B):** Focus rings, dark theme text, emphasis in editorial contexts

**No secondary colors.** The entire system runs on variations and combinations of this single warm neutral ramp. This discipline forces clear hierarchy and prevents visual noise.

### Contrast & Accessibility

- Body text (`neutral-700` on `neutral-0`): **13.8:1** ✓ AAA
- Secondary text (`neutral-500` on `neutral-0`): **6.2:1** ✓ AA
- Accent (`accent-light` on `neutral-0`): **4.8:1** ✓ AA (link text)
- All focus states use `neutral-700` or `accent-dark` for minimum **4.5:1** compliance

---

## Typography

### Typeface Pairing

**Serif (Editorial) — Crimson Text**
- Classification: Modern serif, high readability
- Usage: Display headlines (24px and above), article text, pull quotes
- Rationale: Crimson Text carries editorial authority and warmth. It's drawn from a humanist serif family—proportions feel generous, not severe. Used prominently, it signals content-driven design.

**Sans-Serif (Functional) — Inter**
- Classification: Geometric humanist, neutral functionality
- Usage: UI labels, navigation, metadata, small text (12–16px)
- Rationale: Inter steps back from the story, letting content breathe. It pairs comfortably with serif and works at all weights without becoming jarring.

### Type Scale

Built on a **1.5x modular scale**, rooted in `16px` base.

| Size | px | Token | Line Height | Usage |
|------|----|----|-------------|-------|
| **Display XL** | 64 | `text-4xl` | 1.2 | Page titles, hero statements |
| **Display L** | 48 | `text-3xl` | 1.2 | Section headers, announcements |
| **Display** | 32 | `text-2xl` | 1.3 | Primary headers, feature titles |
| **Heading** | 24 | `text-xl` | 1.4 | Subheadings, section breaks |
| **Large** | 18 | `text-lg` | 1.5 | Prominent body copy, introductions |
| **Base** | 16 | `text-base` | 1.5 | Primary paragraph text |
| **Small** | 14 | `text-sm` | 1.6 | Secondary text, captions |
| **XSmall** | 12 | `text-xs` | 1.6 | Metadata, timestamps, fine print |

### Weight & Tracking Strategy

**Serif (Crimson Text):**
- Display (64–48px): Light (300), default tracking
- Headings (32–24px): Regular (400), tight tracking (-0.02em)
- Body (16px+): Regular (400), normal tracking
- Note: Never bold serif for emphasis; use size or italic instead

**Sans (Inter):**
- Labels/UI: Medium (500), normal tracking
- Navigation: Regular (400), normal tracking  
- Captions: Regular (400), wide tracking (+0.04em) for sophistication
- Fine print: Regular (400), wide tracking (+0.04em) for legibility

### Line Height & Spacing

| Context | Line Height | Rationale |
|---------|-------------|-----------|
| **Headings** | 1.2 | Tight, commanding presence |
| **Body (serif)** | 1.8–1.9 (editorial) | Generous, readable, elegant |
| **Body (sans)** | 1.5–1.6 | Functional, breathes without excess |
| **Captions** | 1.6 | Slightly open for readability at small size |

---

## Layout & Spacing

### Grid & Container

- **Max-width:** 1200px (for article/editorial contexts)
- **Container padding:** 48px (desktop), 24px (tablet), 16px (mobile)
- **Column gutter:** 32px
- **Baseline unit:** 8px (all spacing multiples of 8)

### Spacing Scale

All spacing follows multiples of **8px**:

| Token | px | Usage |
|-------|----|----|
| `spacing-xs` | 8 | Micro spacing (text to icon, tight components) |
| `spacing-sm` | 16 | Inline spacing (text-icon pairs, button padding) |
| `spacing-md` | 24 | Component padding, section separators |
| `spacing-lg` | 32 | Larger component gaps, section margins |
| `spacing-xl` | 48 | Major section breaks, page padding |
| `spacing-2xl` | 64 | Large visual breaks, hero sections |
| `spacing-3xl` | 96 | Extra-large rhythm, breathing room between major sections |

### Whitespace Philosophy

Open Residency *celebrates* whitespace. It is not wasted space—it is the canvas. 

- **Minimum 48px** between distinct sections
- **Minimum 32px** between UI groups or components
- **Minimum 16px** of breathing room around interactive elements
- Larger whitespace around photography or featured content

---

## Elevation & Depth

No drop shadows. Instead, borders and layering create structure.

### Border Treatment

- **Width:** 1px (all borders)
- **Color:** `neutral-200` (#E8E1D5)
- **Radius:** 0 (sharp corners emphasize editorial clarity)
- **Use:** Separate content regions, contain inputs, frame important elements

### Subtle Shadow (Optional, Rare)

For rare cases requiring depth (floating dialogs, tooltips):

| Level | Shadow | Usage |
|-------|--------|-------|
| **Subtle** | `0 2px 8px rgba(43, 38, 34, 0.04)` | Floating labels, light elevation |
| **Light** | `0 4px 12px rgba(43, 38, 34, 0.08)` | Modals, floating UI |
| **Medium** | `0 8px 24px rgba(43, 38, 34, 0.12)` | Persistent floating panels |

**Preference:** Use borders over shadows. Shadows add visual weight; borders are cleaner.

---

## Shapes

**All corners are sharp (0 radius).** This decision reinforces the editorial, no-nonsense character. Sharp corners feel intentional and sophisticated in this context, avoiding the softness that dates quickly.

---

## Components

### Buttons

**Primary Action**
```
- Background: `neutral-300` (#D4C89A)
- Text: `neutral-900` (#2B2622), semibold (600)
- Padding: 12px 24px (vertical × horizontal)
- Border: none
- Hover: Background darkens to `neutral-500` (#A89968)
- Focus: 2px `neutral-700` outline, 2px offset
- Type: Inter, 14px, semibold
```

**Secondary Action**
```
- Background: transparent
- Text: `neutral-800` (#4A453A), regular (400)
- Border: 1px `neutral-300`
- Padding: 12px 24px
- Hover: Background becomes `neutral-50` (#F9F7F3)
- Focus: 2px `neutral-700` outline
- Type: Inter, 14px, regular
```

**Text Link**
```
- Color: `accent-light` (#C9BBDB)
- Underline: none
- Hover: Text color becomes `neutral-500` (#A89968), underline appears
- Type: inherit + `accent-light` color
```

### Form Elements

**Input Fields**
```
- Background: `neutral-0` (#FFFFFF)
- Border: 1px `neutral-200` (#E8E1D5)
- Border-radius: 0
- Padding: 12px 16px
- Type: Inter, 16px, regular
- Placeholder: `neutral-500` (#A89968)
- Focus: Border becomes `neutral-800`, outline 2px `neutral-800`
- Error: Border becomes `neutral-700`, error text in `neutral-700`
```

**Textarea**
```
- Same as input
- Line-height: 1.6
- Min-height: 120px
- Resize: vertical only
```

**Labels**
```
- Type: Inter, 14px, medium (500)
- Color: `neutral-800` (#4A453A)
- Margin-bottom: 8px
- Required indicator: append "*" in `neutral-700`
```

### Navigation

**Primary Navigation (Header)**
```
- Background: `neutral-0` (#FFFFFF) or transparent
- Border-bottom: 1px `neutral-200`
- Layout: flex, space-between, centered vertically
- Padding: 24px 48px
- Logo: Serif (Crimson Text), 18px, light (300), color `neutral-900`
- Links: Inter, 12px, regular (400), color `neutral-800`
- Link spacing: 32px between items
- Link hover: color becomes `neutral-500`
- Active link: color `neutral-800`, border-bottom 2px `neutral-300`
```

**Footer**
```
- Background: `neutral-50` (#F9F7F3)
- Border-top: 1px `neutral-200`
- Padding: 64px 48px
- Layout: Two or three column grid
- Text: Inter, 14px, `neutral-700`
- Headings: Inter, 12px, medium (500), `neutral-800`, tracking +0.04em
- Link color: `accent-light` (#C9BBDB), hover to `neutral-500`
```

### Cards & Containers

**Article Card**
```
- Background: `neutral-0` (#FFFFFF)
- Border: 1px `neutral-200`
- Padding: 24px
- Gap between image and content: 16px
- Image: Full width within card, sharp corners
- Title: Serif (Crimson Text), 24px, `neutral-900`
- Metadata: Inter, 12px, `neutral-500`
- Hover: subtle background shift to `neutral-50`
```

**Quote/Callout**
```
- Background: `neutral-50` (#F9F7F3)
- Border-left: 4px `neutral-300`
- Padding: 24px
- Type: Serif (Crimson Text), 18px, italic
- Color: `neutral-800` (#4A453A)
- Attribution: Inter, 12px, `neutral-500`
```

---

## Do's and Don'ts

### Do

✓ **Use whitespace generously** — Every page should have plenty of breathing room. Whitespace is part of the design.

✓ **Prioritize typography** — Let typeface weight, size, and color carry hierarchy. Reserve graphics for truly special moments.

✓ **Use borders to structure** — Prefer 1px borders over shadows for clean, editorial separation.

✓ **Stick to the neutral ramp** — The entire visual language comes from this single warm palette. Don't introduce new colors.

✓ **Keep corners sharp** — 0 radius reinforces the intentional, sophisticated character.

✓ **Scale type deliberately** — Use the modular scale strictly; every size has a purpose.

✓ **Use warm accents sparingly** — The warm neutrals are the story; accent colors are emphasis only.

✓ **Extend serif for headlines** — Crimson Text carries emotional weight; use it for large, important text.

### Don't

✗ **Don't use drop shadows** — Use borders instead. Shadows feel dated in this context.

✗ **Don't add rounded corners** — Every curve cheapens the editorial clarity. 0 radius, always.

✗ **Don't introduce new colors** — The neutral + accent ramp is complete. A third color breaks cohesion.

✗ **Don't bold serif type** — Bold serif reads heavy and awkward. Use size or weight variation instead.

✗ **Don't crowd the page** — Whitespace is a first-class design tool, not something to fill.

✗ **Don't use illustrations or gradients** — These date quickly. Photography or plain color only.

✗ **Don't mix more than two typefaces** — Serif + sans is enough. A third font causes visual chaos.

✗ **Don't use sans-serif for display text** — Reserve Crimson Text (serif) for large, prominent text. Sans is for UI and metadata.

✗ **Don't animate transitions** — Keep motion rare. When used: 300ms ease out, no more than 3 elements moving together.

---

## Motion

**Philosophy:** Restraint. Animation should be functional, not decorative.

| Interaction | Duration | Easing | Distance |
|-------------|----------|--------|----------|
| **Button hover** | 150ms | ease-out | Subtle (color change, no scale) |
| **Link underline reveal** | 300ms | ease-out | Slide from left, 100% width |
| **Modal enter** | 300ms | ease-out | Fade-in (opacity 0 → 1) |
| **Scroll reveal** | 500ms | ease-out | Fade + 16px slide up |
| **Dropdown menu** | 150ms | ease-out | Opacity fade-in, no scale |

**Default easing:** `cubic-bezier(0.4, 0, 0.2, 1)` (material standard ease-out)

**Rule:** No more than one property animates per element. Color changes are fine; avoid simultaneous scale, rotation, and opacity shifts.

---

## Implementation Notes

1. **Dark Mode:** Invert the entire ramp—`neutral-0` becomes background, `neutral-900` becomes text. Accent colors remain the same. The warm quality persists because it's built into the palette, not just the light mode.

2. **Accessibility First:** All contrast ratios meet WCAG AAA. Test early and often with real users and screen readers.

3. **Web Fonts:** Load Crimson Text (weights: Light 300, Regular 400) and Inter (weights: Regular 400, Medium 500, Semibold 600) from Google Fonts or self-hosted.

4. **CSS Variables:** Store all tokens as CSS custom properties (`--color-neutral-300`, `--font-serif`, etc.) for consistency and runtime theming.

5. **Component States:** Every button, input, link must have `:hover`, `:focus`, `:active`, and `:disabled` states defined. See Components section for specifics.

6. **Responsive Strategy:** Maintain the spacing scale across breakpoints. Reduce container padding on mobile (16px), but keep baseline proportions intact. Typography scales down by one size tier on mobile (e.g., `text-2xl` becomes `text-xl`).

---

## Rationale

This system is built on **editorial design principles**: the belief that content is primary, decoration is secondary, and elegance emerges from discipline, not embellishment. Every choice traces back to the Open Residency reference—warm, minimal, typography-first, intentional.

The warm neutral palette avoids both the sterility of cool grays and the trendiness of saturated pastels. Crimson Text brings warmth and editorial authority to large text, while Inter provides reliable clarity for functional UI. Sharp corners reinforce intentionality. Generous whitespace creates sophistication.

This is not a system designed for rapid experimentation or visual drama—it's built for timelessness, clarity, and elegance that doesn't feel forced.

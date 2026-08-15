---
tokens:
  colors:
    ground:
      page: "#181B1B"
      recessed: "#141616"
      raised: "#1D2121"
    line:
      hairline: "#3E4040"
    ink:
      primary: "#FFFFFF"
      muted: "#848482"
    signal:
      base: "#D32D26"
  typography:
    font-family:
      grotesque: "'Neue Haas Grotesk', 'Helvetica Now', 'Archivo', -apple-system, sans-serif"
      mono: "'IBM Plex Mono', 'JetBrains Mono', ui-monospace, monospace"
    font-size:
      label: "11px"
      sm: "14px"
      base: "16px"
      lg: "18px"
      xl: "24px"
      2xl: "32px"
      3xl: "48px"
      4xl: "64px"
    line-height:
      tight: "1.1"
      snug: "1.25"
      normal: "1.5"
      relaxed: "1.7"
    font-weight:
      regular: "400"
      bold: "700"
      mono-medium: "500"
    letter-spacing:
      tight: "-0.02em"
      normal: "0"
      label: "0.14em"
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
    color: "#3E4040"
  motion:
    duration-fast: "150ms"
    duration-normal: "300ms"
    easing: "cubic-bezier(0.4, 0, 0.2, 1)"
---

# Open Residency Design System

> **Provenance.** Colours in this file were sampled directly from screen captures of
> openresidency.com (2026-08-14), not transcribed from a spec. Where a value is
> inferred rather than measured it is marked **[unverified]**. An earlier revision of
> this document described a warm cream, serif-led, light-mode system with three shadow
> levels; none of that appears on the live site and all of it has been removed.

## Overview

**Aesthetic Direction:** Swiss discipline in a dark register

Open Residency is near-black, typographically severe, and almost entirely undecorated. Hierarchy comes from scale, position, and rule-work — never from colour, and never from effects. A single signal red carries every moment of value in the interface, and nothing else competes with it.

**Core Values:**
- **Restraint as the whole point** — the interface recedes so that guests, episodes, and offers carry the page
- **One signal, one job** — the red means *this is the thing worth acting on*, and appears nowhere else
- **Rules, not shadows** — every separation in the system is a 1px hairline
- **Apparatus in monospace** — navigation, section numbers, and metadata are uppercase mono; prose is grotesque
- **Zero radius, everywhere** — sharp corners are a fixed property, not a preference

**Tradeoff:** This direction gives up warmth, approachability, and any capacity for delight. It reads as authoritative and slightly severe — correct for a show about operators talking shop, wrong for anything that needs to feel welcoming on first contact. It also demands absolute alignment discipline: a dark Swiss layout with sloppy margins looks broken in a way a soft, rounded one does not.

---

## Colors

**Philosophy:** A near-black ground carrying a faint *cool* cast, with exactly one saturated colour in the entire system.

The grounds sit at hue **197°** in OKLCH with chroma around `0.003–0.005` — barely tinted, but decisively not neutral grey, and importantly **not navy**. Blue-tinted darks (`slate-900`, `#0F172A` and relatives) are the most common failure mode in dark interfaces; this system avoids it by tinting toward cyan instead.

The signal red sits at hue **28°**, almost exactly opposite the grounds on the hue wheel. That near-complementary relationship is why `#D32D26` reads as hot as it does here — the same red on a warm ground would be far quieter.

### Palette

| Role | Token | Hex | Usage |
|------|-------|-----|-------|
| **Page ground** | `ground-page` | `#181B1B` | The default page background |
| **Recessed** | `ground-recessed` | `#141616` | Card and panel interiors — *darker* than the page, not lighter |
| **Raised** | `ground-raised` | `#1D2121` | Rare lifted regions; the only surface above page level |
| **Hairline** | `line-hairline` | `#3E4040` | Every border and rule in the system **[unverified — sampled from an antialiased edge, confirm against CSS]** |
| **Ink** | `ink-primary` | `#FFFFFF` | Headings and body copy |
| **Muted ink** | `ink-muted` | `#848482` | Metadata, secondary lines, disabled states |
| **Signal** | `signal-base` | `#D32D26` | Offer values, the menu tick, section rules — nothing else |

### Signal Discipline

`#D32D26` was measured identically at three unrelated locations: the menu tick mark, the rule beneath a section title, and every partner's offer value (`30% off`, `1 month of Pro free`). One exact value, three uses, one meaning — **this is the thing of value**.

It covers well under 5% of any page. That scarcity is the reason it works, and it is the single easiest property of this system to destroy: the moment the red appears on a heading, a hover state, and a chart series, it stops meaning anything.

**No secondary accent exists.** Emphasis is carried by weight, scale, and space.

### Contrast & Accessibility

Computed from the sampled values, not asserted:

| Pair | Ratio | Verdict |
|------|-------|---------|
| `ink-primary` on `ground-page` | **17.33:1** | ✓ AAA |
| `ink-muted` on `ground-page` | **4.63:1** | ✓ AA normal · ✗ AAA |
| `signal-base` on `ground-page` | **3.44:1** | ✗ **fails AA for normal text** · passes AA Large |
| `signal-base` on `ground-recessed` | **3.61:1** | ✗ **fails AA for normal text** · passes AA Large |
| `signal-base` on `ground-raised` | **3.23:1** | ✗ **fails AA for normal text** · passes AA Large |

Three consequences worth writing down:

- **The signal fails AA at body sizes on every ground in this system.** At 3.2–3.6:1 it clears only the AA Large threshold (3:1), which applies to text at 24px or at 18.66px bold. The partner offer values on the live site — `30% off`, `1 month of Pro free` — are set well below that and therefore do not meet AA today. This is a real accessibility defect in the shipped site, not a documentation nit.

  **Resolution: the signal is restricted to large text.** `#D32D26` is kept at its exact sampled value, and anything wearing it is set at **24px, or 18.66px bold** — the AA Large threshold it does clear. Any text below that size uses `ink-primary` or `ink-muted` and earns its emphasis through weight, position, or an adjacent rule.

  The alternative was considered and rejected: a lightened tint of the same hue, `#D75A4D` — `oklch(0.624 0.160 28.3)` — measures 4.51:1 on the page ground and 4.72:1 on recessed, and would have preserved the existing layout untouched. It was rejected because it introduces a second red. The one-signal discipline is the strongest property this system has; a second red erodes it permanently and invites a third, whereas the layout cost falls on a single page. **Do not reintroduce `#D75A4D` or any other tint of the signal hue.**

- **`ink-muted` has no margin either.** At 4.63:1 it passes AA for normal text by 0.13. Any future darkening of the muted grey, or any use of it on `ground-raised`, drops it below the line.

- **`ink-primary` is pure `#FFFFFF`.** This is what the site actually ships, and it is recorded here as measured. It is also the one value in this palette worth reconsidering: pure white on near-black produces halation at body sizes, and dropping to roughly `#F2F4F4` would reduce eye strain across long reading passages at no perceptible loss of contrast. Flagged, not changed.

---

## Typography

### Typeface Pairing

**Grotesque (voice) — a neutral grotesque with real character [unverified]**
- Classification: Neo-grotesque sans
- Usage: Display headlines, body copy, everything that talks
- Rationale: The site's display face is a tightly-set neo-grotesque with a high x-height and near-vertical terminals — the Neue Haas Grotesk / Helvetica Now family, or a close relative. **The exact face has not been confirmed from the site's CSS; it was identified visually from screen captures.** `Archivo` is the closest open-licensed substitute and is listed as the fallback.

**Monospace (apparatus) — mono, uppercase, widely tracked**
- Classification: Monospace
- Usage: Navigation, section numbers, metadata labels, codes
- Rationale: This is the system's most recognisable move. `PODCASTS`, `AI ONBOARD`, `01 · THE MISSION`, `PREV.`, `USE CODE OPENRESIDENCY` are all set in uppercase mono at roughly 11px with heavy tracking. It separates apparatus from voice by *classification* rather than by size alone, which is why the hierarchy survives at small sizes.

There is **no serif anywhere in this system.** An earlier revision of this document specified Crimson Text for display and body; that is not what the site uses.

### Type Scale

**[unverified]** — sizes below are estimated from screen captures at known viewport width and have not been read from the site's CSS. Treat as approximate until confirmed.

| Size | px | Line Height | Tracking | Usage |
|------|----|-------------|----------|-------|
| **Display XL** | 64 | 1.1 | −0.02em | Page titles (`About`, `Partners`) |
| **Display L** | 48 | 1.1 | −0.02em | Section openers |
| **Display** | 32 | 1.25 | −0.02em | Statement copy, partner names |
| **Heading** | 24 | 1.25 | −0.02em | Subheadings |
| **Large** | 18 | 1.5 | 0 | Lead paragraphs |
| **Base** | 16 | 1.5 | 0 | Body copy |
| **Small** | 14 | 1.7 | 0 | Secondary copy, descriptions |
| **Label** | 11 | 1.3 | **+0.14em** | Uppercase mono apparatus |

### Weight Strategy

Three weights total: **grotesque 400 and 700, mono 500.**

The gap between 400 and 700 is wide enough to read as a decision. The previous revision of this file declared five weights (300/400/500/600/700), which is the signature of a scale nobody pruned — intermediate weights get chosen by accident and the hierarchy blurs.

Tracking varies with size: negative above 24px, zero at body sizes, strongly positive on uppercase labels. Uppercase at 11px is unreadable without `+0.14em`.

---

## Layout & Spacing

### Grid & Container

- **Max-width:** 1200px
- **Container padding:** 48px (desktop), 24px (tablet), 16px (mobile)
- **Column gutter:** 32px
- **Baseline unit:** 8px

### Asymmetric Rail

The signature layout is a narrow left rail carrying apparatus — the menu, section numbers, category labels — against a wide right column carrying content. It is visible on the About page (`01 · THE MISSION` / `02 · THE HOST`) and the Partners page (nav rail / partner cards).

This is asymmetric placement within a symmetric grid, which is the Swiss move proper. It also does real work: a reader can scan the rail alone to navigate.

### Spacing Scale

All spacing follows multiples of **8px**:

| Token | px | Usage |
|-------|----|----|
| `spacing-xs` | 8 | Micro spacing |
| `spacing-sm` | 16 | Inline spacing, button padding |
| `spacing-md` | 24 | Component padding |
| `spacing-lg` | 32 | Component gaps |
| `spacing-xl` | 48 | Section breaks, page padding |
| `spacing-2xl` | 64 | Large visual breaks |
| `spacing-3xl` | 96 | Rhythm between major sections |

### Whitespace Philosophy

Whitespace here is *negative space in a dark field*, which behaves differently from whitespace on paper: dark grounds make gaps read as larger than they measure. The site exploits this — the About page runs a single column of text against roughly half a screen of empty ground.

- **Minimum 48px** between distinct sections
- **Minimum 32px** between UI groups
- **Minimum 16px** around interactive elements

---

## Elevation & Depth

**There are no shadows in this system.** Not on cards, not on modals, not on hover.

Depth is conveyed by two devices only:

1. **The 1px hairline** (`#3E4040`) — every card, every section rule, every separation
2. **A tonal step** — `ground-recessed` (`#141616`) sits *beneath* the page ground rather than above it, so panels read as inset rather than floating

The inversion is worth noting explicitly, because it is counter to the usual convention: on this site a card is **darker** than the page it sits on. Lifting a panel with a lighter fill would break the register.

A previous revision of this document specified three shadow levels (`0 2px 8px`, `0 4px 12px`, `0 8px 24px` at `rgba(43, 38, 34, …)`). None of them appear on the live site and they have been removed. If a genuinely floating layer is ever needed, use `ground-raised` with a hairline, not a shadow.

---

## Shapes

**All corners are sharp (0 radius), without exception.**

Borders are 1px solid `line-hairline` in every case. Cards are plain bordered rectangles; buttons are bordered rectangles; inputs are bordered rectangles. The `REACH OUT` control on the About page is a full-width bordered rectangle with a trailing arrow and no fill at all.

---

## Components

### Buttons

**Primary Action** *(as observed on the About page)*
```
- Background: transparent
- Border:     1px solid `line-hairline` (#3E4040)
- Text:       `ink-primary` (#FFFFFF), mono, uppercase, +0.14em
- Padding:    24px 32px
- Affordance: trailing → arrow, right-aligned
- Radius:     0
```

The primary action is **outlined, not filled.** No filled button appears anywhere on the site.

**Signal Link** *(offer values on the Partners page)*
```
- Text:  `signal-base` (#D32D26), grotesque, 400
- Size:  24px, or 18.66px bold — below that the signal fails AA on every ground
- Never underlined; the colour is the affordance
```

As shipped, the Partners page sets these well below that threshold and does not meet AA. Bringing it into compliance means promoting the offer value to 24px — which makes it the largest element in the card, ahead of the partner name. That is the correct hierarchy anyway: the offer is what the reader is there for, and the current layout under-weights it. The supporting line (`Applied automatically`) stays at `ink-muted`, and the partner name drops to a mono label, so the card reads value-first.

### Cards

```
- Background: `ground-recessed` (#141616) — darker than the page
- Border:     1px solid `line-hairline`
- Padding:    32px
- Radius:     0
- Shadow:     none, at any state
```

Partner cards stack flush with a shared 1px edge rather than sitting in a gapped grid, so the group reads as a single ruled table.

### Section Label

```
- Text:     `ink-muted` (#848482), mono, uppercase, 11px, +0.14em
- Pattern:  numbered — `01 · THE MISSION`
- Rule:     3px `signal-base` tick, or a full-width hairline beneath
```

---

## Do's and Don'ts

- **Do** keep `signal-base` under 5% of any page, doing one job: marking the thing of value.
- **Don't** set the signal below 24px (or 18.66px bold) on any ground — it measures 3.2–3.6:1 and clears only AA Large.
- **Do** make panels *darker* than their ground. Recessed, not floating.
- **Don't** add a shadow to separate anything. Use the hairline.
- **Do** set all apparatus in uppercase mono at `+0.14em`. It is the system's most identifiable property.
- **Don't** introduce a serif. There isn't one on the site, and adding one changes the register entirely.
- **Don't** add a second accent, a hover state in a new hue, or a lightened tint of the signal to get around the contrast floor. The size rule is the remedy, not a second red.
- **Do** confirm the display typeface and the type scale against the site's CSS before treating either as settled — both are marked unverified above.

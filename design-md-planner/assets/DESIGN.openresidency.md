---
tokens:
  colors:
    ground:
      page: "#060B0E"
    ink:
      primary: "#F7F3F0"
      muted: "#867D76"
    signal:
      base: "#E60012"
    alpha:
      recessed: "rgba(0, 0, 0, 0.40)"
      raised: "rgba(255, 255, 255, 0.20)"
      hairline: "rgba(255, 255, 255, 0.18)"
      hairline-strong: "rgba(255, 255, 255, 0.30)"
  typography:
    font-family:
      grotesque: "'Suisse BP Intl', 'Geist Sans', system-ui, sans-serif"
      mono: "'CoFo Sans Mono', 'Geist Mono', ui-monospace, monospace"
    font-size:
      label: "12px"
      sm: "14px"
      base: "16px"
      lg: "18px"
      display-sm: "38.4px"
      display: "64px"
      display-lg: "83.2px"
    line-height:
      display: "1.1"
      snug: "1.56"
      normal: "1.5"
      relaxed: "1.63"
    font-weight:
      light: "300"
      regular: "400"
      medium: "500"
    letter-spacing:
      display: "-0.025em"
      normal: "0"
      label: "0.08em"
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
    color: "rgba(255, 255, 255, 0.18)"
  motion:
    duration-fast: "150ms"
    duration-normal: "300ms"
    duration-slow: "500ms"
    duration-reveal: "800ms"
    easing: "cubic-bezier(0.4, 0, 0.2, 1)"
    easing-expo-out: "cubic-bezier(0.16, 1, 0.3, 1)"
---

# Open Residency Design System

> **Provenance.** Every value in this file was read from openresidency.com's own
> stylesheet and computed styles (2026-08-16), not transcribed from a spec and not
> sampled from screenshots. An earlier revision described a warm cream, serif-led,
> light-mode system with three shadow levels; none of that exists on the site. A
> subsequent revision corrected the direction but carried screenshot-sampled colours,
> which are post-colour-transform and were wrong by a measurable margin — the signal
> read as `#D32D26` on screen where the stylesheet declares `#E60012`. Those are
> now corrected at source.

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

**Philosophy:** A near-black ground carrying a faint *blue* cast, a *warm* ink set against it, and exactly one saturated colour in the entire system.

The temperature opposition is the system's most interesting property and the easiest to lose. The ground `#060B0E` sits at hue **232°** — blue, not the cyan an earlier revision of this file claimed. Its chroma is `0.011`, roughly a quarter of `slate-900`'s, so it is nowhere near the navy-slop failure mode; but the direction of the tint is blue and this file previously had it wrong.

Against that, the ink `#F7F3F0` is *warm*, at hue **60°**. Warm type on a cool ground is what makes the interface read as engineered rather than merely dark.

The signal sits at hue **28°**, roughly opposite the ground. That near-complementary relationship is why `#E60012` reads as hot as it does here — the same red on a warm ground would be far quieter.

### Surfaces are alpha, not hexes

The system has exactly **one** solid ground colour. Every other surface is an alpha composite over it, which is why no ramp of grey tokens exists:

| Role | Declared | Resolves to | Usage |
|------|----------|-------------|-------|
| **Page ground** | `#060B0E` | — | The only solid ground in the system |
| **Recessed** | `rgba(0,0,0,0.40)` | `#040708` | Card and panel interiors — *darker* than the page |
| **Raised** | `rgba(255,255,255,0.20)` | `#383C3E` | The rare surface above page level |
| **Hairline** | `rgba(255,255,255,0.18)` | `#333739` | Every border and rule, at 1px, radius 0 |
| **Hairline strong** | `rgba(255,255,255,0.30)` | `#515456` | Emphasis rules |
| **Ink** | `#F7F3F0` | — | Headings and body copy |
| **Muted ink** | `#867D76` | — | Metadata, secondary lines — 20 occurrences. Solid, not alpha — see below |
| **Signal** | `#E60012` | — | Offer values, the menu tick, section rules — nothing else |

Two consequences of the alpha model worth knowing:

- **Surfaces stay correct over imagery.** Several pages run photography behind content; an alpha card composites over whatever is beneath it, where a hardcoded hex would band.
- **Muted ink is the one deliberate exception to the alpha model.** The site ships it as `rgba(247,243,240,0.50)`, which composites to `#7E7F7F` — chroma `0.001`, a dead-neutral grey. The warm ink and the cool ground cancel almost exactly, so the single value carrying every piece of secondary text on the site is the one place where the temperature opposition collapses. That is a side effect of the overlay, not a decision.

  **This system declares it solid: `#867D76`.** The value is derived, not picked — same OKLCH lightness as the composite it replaces (`0.596`, so nothing shifts in weight or apparent emphasis), at the ink's own hue of **60°**, with chroma `0.015`. The chroma is higher than `ink-primary`'s `0.006` because chroma has to taper at the light end of a ramp; a mid-lightness value in the same family carries more of it, and the ramp now peaks in the middle the way a hand-built one does.

  Going solid costs the one property the alpha model was buying: over photography, muted text now sits at a fixed value instead of compositing with what is beneath it. That is acceptable here because secondary text never runs over imagery on this site — the photographic pages carry headings and captions only. **If that changes, this token is the first thing to re-examine.**

### Signal Discipline

`#E60012` appears at three unrelated locations: the menu tick mark, the rule beneath a section title, and every partner's offer value (`30% off`, `1 month of Pro free`). One declared value, three uses, one meaning — **this is the thing of value**.

It covers well under 5% of any page. That scarcity is the reason it works, and it is the single easiest property of this system to destroy: the moment the red appears on a heading, a hover state, and a chart series, it stops meaning anything.

**No secondary accent exists.** Emphasis is carried by weight, scale, and space.

### Contrast & Accessibility

Computed from the declared values and their resolved composites:

| Pair | Ratio | Verdict |
|------|-------|---------|
| `ink-primary` on `ground-page` | **17.92:1** | ✓ AAA |
| `ink-muted` on `ground-page` | **4.90:1** | ✓ AA normal · ✗ AAA |
| `ink-muted` on `raised` | **2.76:1** | ✗ **fails AA at any size** |
| `signal-base` on `ground-page` | **4.12:1** | ✗ **fails AA for normal text** · passes AA Large |
| `signal-base` on `recessed` | **4.21:1** | ✗ **fails AA for normal text** · passes AA Large |
| `ink-primary` on `signal-base` *(as a fill)* | **4.35:1** | ✗ **fails AA for normal text** · passes AA Large |

Three consequences worth writing down:

- **The signal fails AA at body sizes, in both directions.** At 4.1–4.2:1 as text it clears only AA Large (3:1) — text at 24px, or 18.66px bold. The partner offer values on the live site (`30% off`, `1 month of Pro free`) are set well below that and do not meet AA today. The same is true in reverse: the signal is also used as a *fill* in two places, and ink on that fill measures 4.35:1, which fails for normal text too. This is a real accessibility defect in the shipped site, not a documentation nit.

  **Resolution: the signal is restricted to large text, in both roles.** `#E60012` is kept at its exact declared value, and anything wearing it — as text *or* on it as a fill — is set at **24px, or 18.66px bold**. Any text below that size uses `ink-primary` or `ink-muted` and earns its emphasis through weight, position, or an adjacent rule.

  The alternative was considered and rejected: a lightened tint of the same hue would have cleared AA at body sizes and preserved the existing layout untouched. It was rejected because it introduces a second red. The one-signal discipline is the strongest property this system has; a second red erodes it permanently and invites a third, whereas the layout cost falls on a single page. **Do not add a tint of the signal hue to work around the size rule.**

- **`ink-muted` clears AA on the page ground and nowhere else.** At **4.90:1** on `ground-page` it passes for normal text, with 0.4 to spare. Going solid removes one of the two ways it used to fail — the value no longer moves when the ground beneath it darkens. The other remains: on `raised` (`#383C3E`) it measures **2.76:1** and fails at every size. **Muted ink belongs on the page ground and on `recessed` only.** Secondary text on a raised surface uses `ink-primary` at a lighter weight; there is no third ink, and lightening the muted value to cover both surfaces would flatten the distinction between primary and secondary text on the ground, where nearly all of it lives.

- **`ink-primary` is `#F7F3F0`, a warm off-white — not pure `#FFFFFF`.** A previous revision of this file recorded it as `#FFFFFF` and flagged it as the one value worth reconsidering. That was a screenshot-sampling artefact and the flag was wrong: the site already avoids the harsh endpoint, and the warm cast is load-bearing for the temperature opposition described above. No change needed.

---

## Typography

### Typeface Pairing

**Grotesque (voice) — Suisse Int'l**, loaded as `Suisse BP Intl`
- Foundry: Swiss Typefaces · commercial
- Classification: Swiss neo-grotesque
- Usage: Display headlines, body copy, everything that talks
- Weights loaded: 100–600 with italics. Weights *used*: **300, 400, 500** — six loaded, three used, which is worth pruning at the font-loading layer.
- Open substitute: **Geist Sans** (OFL), drawn in the same neo-grotesque lineage. Listed as the fallback for any context where the commercial licence does not reach — notably PDF, which needs embedding rights rather than a web licence.

**Monospace (apparatus) — CoFo Sans Mono**, loaded as `cofo-sans-mono-variable`
- Foundry: Contrast Foundry · commercial · variable, 400–900
- Usage: Navigation, section numbers, metadata labels, codes
- Rationale: This is the system's most recognisable move, and the numbers prove it — uppercase mono at 12px with `+0.08em` tracking is the single most-used style on the site, appearing in **2,450** places, an order of magnitude beyond anything else. `PODCASTS`, `AI ONBOARD`, `01 · THE MISSION`, `PREV.`, `USE CODE OPENRESIDENCY` are all this one style. It separates apparatus from voice by *classification* rather than by size, which is why the hierarchy survives at 12px.
- Open substitute: **Geist Mono** (OFL), the purpose-built sibling to Geist Sans, so the pairing stays harmonious if both are swapped together.

There is **no serif anywhere in this system.** An earlier revision of this document specified Crimson Text for display and body; that is not what the site uses.

### Type Scale

Read from computed styles at desktop width. Display sizes are fluid, so the values below are the resolved desktop end of the range.

| Size | px | Weight | Line Height | Tracking | Usage |
|------|----|--------|-------------|----------|-------|
| **Display XL** | 83.2 | 500 | 1.1 | −0.025em | Hero statements |
| **Display L** | 64 | 500 | 1.1 | −0.025em | Page titles (`About`, `Partners`) |
| **Display** | 38.4 | 500 / 300 | 1.0 | −0.025em | Section openers, search |
| **Heading** | 18 | 500 | 1.56 | −0.025em | Subheadings |
| **Base** | 16 | 400 | 1.5 | 0 | Body copy |
| **Small** | 14 | 400 | normal | 0 | Secondary copy (mono, non-caps) |
| **Label** | 12 | 400 | 1.63 | **+0.08em** | Uppercase mono apparatus |

The tracking is the notable finding: **−0.025em at every display size**, not tuned per step. That consistency is a deliberate rule, and it is the single easiest thing to get wrong when rebuilding this system by eye.

### Weight Strategy

Three weights in use: **Suisse 300, 400, 500.** No bold — 500 is the heaviest weight the site sets, which is why the display copy reads as authoritative rather than loud.

The previous revision of this file declared five weights (300/400/500/600/700) including a 700 the site never uses. Six faces are loaded and three are used; trimming the load would be a straightforward performance win.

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

1. **The 1px hairline** (`rgba(255,255,255,0.18)`, resolving to `#333739`) — every card, every section rule, every separation
2. **A tonal step** — `recessed` (black at 40%, resolving to `#040708`) sits *beneath* the page ground rather than above it, so panels read as inset rather than floating

The inversion is worth noting explicitly, because it is counter to the usual convention: on this site a card is **darker** than the page it sits on. Lifting a panel with a lighter fill would break the register.

A previous revision of this document specified three shadow levels (`0 2px 8px`, `0 4px 12px`, `0 8px 24px` at `rgba(43, 38, 34, …)`). None of them appear on the live site and they have been removed. If a genuinely floating layer is ever needed, use `ground-raised` with a hairline, not a shadow.

---

## Shapes

**All corners are sharp (0 radius), without exception.** Confirmed rather than assumed: a sweep of every element on the page returns **zero** with a non-zero border-radius.

Motion is present but restrained: `150ms` dominates (36 uses) on `cubic-bezier(0.4, 0, 0.2, 1)`, with `300ms` for larger state changes and `500–800ms` reveals on an expo-out curve, `cubic-bezier(0.16, 1, 0.3, 1)`. Nothing decorative animates — no scroll-triggered fades, no parallax. Speed is the aesthetic.

Borders are 1px solid `line-hairline` in every case. Cards are plain bordered rectangles; buttons are bordered rectangles; inputs are bordered rectangles. The `REACH OUT` control on the About page is a full-width bordered rectangle with a trailing arrow and no fill at all.

---

## Components

### Buttons

**Primary Action** *(as observed on the About page)*
```
- Background: transparent
- Border:     1px solid `hairline` rgba(255,255,255,0.18)
- Text:       `ink-primary` (#F7F3F0), mono, uppercase, +0.08em
- Padding:    24px 32px
- Affordance: trailing → arrow, right-aligned
- Radius:     0
```

The primary action is **outlined, not filled.** No filled button appears anywhere on the site.

**Signal Link** *(offer values on the Partners page)*
```
- Text:  `signal-base` (#E60012), grotesque, 400
- Size:  24px, or 18.66px bold — below that the signal fails AA on every ground
- Never underlined; the colour is the affordance
```

As shipped, the Partners page sets these well below that threshold and does not meet AA. Bringing it into compliance means promoting the offer value to 24px — which makes it the largest element in the card, ahead of the partner name. That is the correct hierarchy anyway: the offer is what the reader is there for, and the current layout under-weights it. The supporting line (`Applied automatically`) stays at `ink-muted`, and the partner name drops to a mono label, so the card reads value-first.

### Cards

```
- Background: `recessed` rgba(0,0,0,0.40) → #040708 — darker than the page
- Border:     1px solid `line-hairline`
- Padding:    32px
- Radius:     0
- Shadow:     none, at any state
```

Partner cards stack flush with a shared 1px edge rather than sitting in a gapped grid, so the group reads as a single ruled table.

### Section Label

```
- Text:     `ink-muted` #867D76, mono, uppercase, 12px, +0.08em
- Pattern:  numbered — `01 · THE MISSION`
- Rule:     3px `signal-base` (#E60012) tick, or a full-width hairline beneath
```

---

## Do's and Don'ts

- **Do** keep `signal-base` under 5% of any page, doing one job: marking the thing of value.
- **Don't** set the signal below 24px (or 18.66px bold) on any ground — it measures 4.1–4.4:1 and clears only AA Large.
- **Don't** put `ink-muted` on `raised`; it measures 2.76:1 there. It is a page-ground and `recessed` value only.
- **Do** make panels *darker* than their ground. Recessed, not floating.
- **Don't** add a shadow to separate anything. Use the hairline.
- **Do** set all apparatus in uppercase mono at `+0.14em`. It is the system's most identifiable property.
- **Don't** introduce a serif. There isn't one on the site, and adding one changes the register entirely.
- **Don't** add a second accent, a hover state in a new hue, or a lightened tint of the signal to get around the contrast floor. The size rule is the remedy, not a second red.
- **Do** re-read the stylesheet before trusting any colour in this file. Every value here came from computed styles on 2026-08-16; screenshot sampling was tried first and was wrong by a measurable margin on all three of signal, ink, and ground.

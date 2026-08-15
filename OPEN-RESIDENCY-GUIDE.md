# Open Residency Design System Guide

A complete, production-ready design system inspired by **openresidency.com**—minimalist, typography-focused, and elegantly restrained.

## Files Included

### 1. **DESIGN.openresidency.md** (`design-md-planner/assets/`)
The complete DESIGN.md file ready to use or adapt. Includes:
- Full token definitions (colors, typography, spacing, elevation, motion)
- Component specifications (buttons, forms, navigation, cards)
- Do's and Don'ts checklist
- Dark mode strategy
- Implementation notes
- Rationale for every decision

**Status:** Lints clean with `npx @google/design.md lint`

### 2. **style-direction-editorial-minimalism.md** (`design-md-planner/references/`)
A style direction reference explaining:
- The aesthetic philosophy and principles
- Why Open Residency is the reference
- Visual characteristics (color, type, spacing, decoration rules)
- When to choose this direction (best/worst use cases)
- Implementation checklist
- Common mistakes to avoid

---

## The Aesthetic at a Glance

### Color Palette
**Warm, muted neutrals.** A single ramp anchored to natural materials (aged paper, weathered stone, linen).

```
Background:   #FFFFFF
Warm Accent:  #D4C89A  ← Primary emphasis
Body Text:    #6B6244
Heading Text: #4A453A
```

### Typography
**Serif + Sans, nothing more.**
- **Crimson Text** (serif) → Display & headings. Carries emotional weight.
- **Inter** (sans) → UI, navigation, metadata. Provides clarity.

### Layout & Spacing
- **Sharp corners** (0 radius) everywhere
- **No shadows** — borders instead
- **Generous whitespace** (48px+ between sections)
- **Baseline:** 8px rhythm
- **Max-width:** 1200px

### Core Rule: No Decoration
✓ Content, photography, typography carry the design
✗ Zero gradients, illustrations, ornamental effects

---

## Design Decisions Traced

Every value in this system traces back to a principle or reference. Examples:

| Decision | Rationale |
|----------|-----------|
| **Warm neutrals** | Open Residency's palette evokes natural materials—aged paper, stone. Avoids cold grays and trendy pastels. |
| **Crimson Text for display** | Serif carries editorial authority. Crimson's humanist proportions feel generous, not severe. |
| **0 radius corners** | Sharp edges reinforce intentionality. Every curve cheapens editorial clarity. |
| **Borders over shadows** | Cleaner, more editorial. Shadows feel dated in this context. |
| **Single-ramp palette** | Forces discipline. Prevents decorative color chaos. Creates visual cohesion. |
| **Generous line heights (1.8–1.9)** | Editorial breathing room. Makes long-form text feel sophisticated, not cramped. |

---

## When to Use This Direction

### ✓ Ideal For
- Editorial sites, blogs, publications
- Portfolio platforms (Behance, Dribbble aesthetic)
- Premium/luxury brands signaling through restraint
- Content-first products (newsletters, courses, substacks)
- Design systems requiring timelessness
- Products for designers, creatives, professionals

### ✗ Not Ideal For
- Needs immediate visual impact or energy
- Heavily gamified experiences
- Requires color to communicate state
- Audiences expecting "modern" = trendy/busy
- Low-contrast environments

---

## Implementation Path

1. **Copy `DESIGN.openresidency.md`** as your project's `DESIGN.md`
2. **Update the "Overview" section** with your product context (not just Open Residency)
3. **Adapt component specs** to your actual product (you may need more/different components)
4. **Test contrast** against your specific background colors
5. **Run `npx @google/design.md lint`** until clean
6. **Implement CSS variables** for all tokens (see Implementation Notes)
7. **Build out components** with the states defined (hover, focus, active, disabled)
8. **Dark mode:** Invert the palette (backgrounds ↔ text, keep accents)

---

## Key Principles

### 1. Typography is the Primary Language
Size, weight, and color carry hierarchy. No decorative effects needed.

### 2. Whitespace is a First-Class Design Tool
Not wasted space—it's the canvas. Minimum 48px between sections.

### 3. Every Element Must Justify Its Presence
If decoration doesn't serve content, remove it.

### 4. Constraint Creates Sophistication
A single neutral ramp, two typefaces, sharp corners—discipline forces clarity.

### 5. Elegance Doesn't Feel Forced
This system is built on proven editorial principles, not trends. It won't date.

---

## Common Mistakes to Avoid

✗ **Three typefaces** — Serif + sans only
✗ **Rounded corners** — 0 radius everywhere  
✗ **New colors introduced** — Single warm ramp is complete
✗ **Sans serif for display text** — Serif for large, important text
✗ **Drop shadows** — Use borders
✗ **Crowded pages** — Whitespace is essential
✗ **Illustrations or gradients** — None (photography or plain color only)
✗ **Color for hierarchy** — Use typography instead

---

## File Structure

```
design-md-planner/
├── design-md-planner/
│   ├── assets/
│   │   ├── DESIGN.openresidency.md      ← Complete design system (production-ready)
│   │   ├── DESIGN.template.md           (existing)
│   │   └── DESIGN.example.md            (existing)
│   └── references/
│       ├── style-direction-editorial-minimalism.md   ← Aesthetic guide & philosophy
│       ├── color-craft.md               (existing)
│       ├── typography.md                (existing)
│       └── ... (other existing references)
└── OPEN-RESIDENCY-GUIDE.md              ← This file
```

---

## Quick Color Reference

| Role | Hex | Token | 
|------|-----|-------|
| White Background | `#FFFFFF` | `neutral-0` |
| Light Border | `#E8E1D5` | `neutral-200` |
| **Warm Accent** | `#D4C89A` | `neutral-300` |
| Body Text | `#6B6244` | `neutral-700` |
| Heading Text | `#4A453A` | `neutral-800` |
| Dark Background | `#2B2622` | `neutral-900` |

---

## Quick Type Reference

| Size | px | Use |
|------|----|----|
| Display XL | 64 | Page titles |
| Display L | 48 | Section headers |
| Display | 32 | Primary headers |
| Heading | 24 | Subheadings |
| Large | 18 | Prominent body |
| Base | 16 | Paragraph text |
| Small | 14 | Secondary text |
| XSmall | 12 | Metadata |

**Font:** Serif (Crimson Text) for 24px+, Sans (Inter) for everything else.

---

## Next Steps

1. Review `DESIGN.openresidency.md` for your specific product context
2. Read `style-direction-editorial-minimalism.md` to understand the philosophy
3. Adapt components to match your actual UI needs
4. Test accessibility (all contrast ratios included)
5. Build dark mode by inverting the palette
6. Validate with `npx @google/design.md lint`

---

## Questions This Answers

**"How do I build a timeless design system?"**
Anchor to proven editorial principles. Make decisions traceable to references, not adjectives. Constraint creates sophistication.

**"Why warm neutrals instead of cool grays?"**
Warm avoids sterile coldness. Cool grays are harder to pair with serif type. Natural materials (paper, stone) inspire warmth.

**"Why no rounded corners?"**
Sharp corners feel intentional and sophisticated in editorial contexts. Every curve softens the clarity.

**"Why Crimson Text + Inter?"**
Serif carries editorial authority and warmth. Sans provides functional clarity. Together they cover all design needs without visual chaos.

**"Can I add a third color?"**
No. The single warm ramp is complete. Adding a third color breaks cohesion and forces decoration.

---

## Reference

**Design source:** openresidency.com  
**Aesthetic:** Editorial Minimalism  
**Philosophy:** Content first, typography as primary language, elegance through restraint  
**Scope:** Complete design system with tokens, components, and philosophy

# Design

## Theme

Dark cinematic editorial. Primary surface is **deep ink** (a slightly warm near-black tinted with the brand's amber hue, never `#000`). Hero, footer, and the awards band live in ink. The rest of the site sits on **warm paper cream** — the color of flour-dusted parchment, not white. A single ember-red accent appears once per viewport, reserved for the highest-stakes CTA (call/reserve).

Scene sentence: *a couple on holiday in Praia a Mare, sitting on a balcony at 9pm, dim café lighting, deciding where to eat dinner — opening the site on a phone.* That scene forces dark hero (matches the time of day, matches the brand's own black-background photography) but also forces a generous breathable cream body (because they need to read pizza descriptions, not squint at a dashboard).

## Color

OKLCH, tinted neutrals (no `#000`, no `#fff`). Color strategy = **Committed**: ink dominates ~40% of total surface, paper carries the rest, sage/oak appear as warm secondary surfaces, ember is used once-per-fold.

```
--ink:        oklch(0.16 0.012 60)     /* deep warm near-black */
--ink-2:      oklch(0.22 0.010 60)     /* card surface over ink */
--paper:      oklch(0.96 0.018 78)     /* warm flour cream */
--paper-2:    oklch(0.93 0.022 78)     /* secondary cream */
--sage:       oklch(0.50 0.045 175)    /* interior wallpaper teal-green */
--sage-2:     oklch(0.36 0.040 175)    /* deep sage */
--oak:        oklch(0.74 0.085 75)     /* wood-slat warm tan */
--crust:      oklch(0.78 0.115 70)     /* pizza-crust amber */
--ember:      oklch(0.55 0.180 32)     /* Calabrian-pepper red, single CTA */
--ink-text:   oklch(0.94 0.010 78)     /* paper-on-ink body */
--paper-text: oklch(0.22 0.012 60)     /* ink-on-paper body */
--ash:        oklch(0.48 0.008 60)     /* muted secondary text */
--hairline:   oklch(0.30 0.008 60 / 0.22)
```

Usage rules:
- Sage and oak never appear together on the same fold; pick one per section.
- Ember CTA gets a soft outer glow at 8% opacity, same hue, 24px blur — that's the only decorative shadow allowed.
- Background gradients banned. Color blocks are flat.

## Typography

Two families, both Google Fonts.

- **Display:** `"Cormorant Garamond"` — used in italic at 400 and 600 weights for the script-feel headings, especially the *Charlot* wordmark stand-in and pull-quotes. The italic must carry; non-italic Cormorant looks too generic.
- **UI / subheads:** `"Inter Tight"` UPPERCASE, weight 600, letter-spacing 0.18em, optical size for small caps. Used for section labels, eyebrows, nav, CTAs.
- **Body:** `"Inter"` 400/500 at 16-18px, line-height 1.65, max measure 64ch.

Type scale (modular, 1.333 ratio):

```
--t-eyebrow:  0.78rem   (uppercase Inter Tight)
--t-body:     1.05rem
--t-lead:     1.30rem
--t-h3:       1.75rem
--t-h2:       2.50rem
--t-h1:       4.25rem   (italic Cormorant)
--t-hero:     clamp(4rem, 12vw, 9.5rem)   (italic Cormorant)
```

Numerals are tabular (`font-variant-numeric: tabular-nums`) for hours/phone/address blocks.

Banned: Poppins, Nunito, default Inter for the *Charlot* wordmark, any rounded geometric sans.

## Layout

- 12-column grid on ≥960px, fluid stack on phone. Max content width 1240px.
- Section vertical rhythm varies: 88px / 120px / 160px on desktop — *never the same gap twice in a row*. Use the visual weight of adjacent sections to choose.
- Hero is full-viewport (100svh, min 700px). All other sections are content-driven, not viewport-driven.
- Bento grid for signature pizzas: irregular 4-5-3 column pattern with one *RE CHARLOT* hero tile spanning 2×2 — that's the visual anchor.
- No container wrappers around full-bleed photography sections; cream bands carry their own padding.

## Elevation

Flat by default. The only allowed shadows:

- Ember CTA glow (described above)
- Hero photo: subtle inner vignette via `box-shadow: inset 0 -120px 80px -40px var(--ink) / 0.55` to anchor text over imagery

No card shadows. No layered "z" depth. No glassmorphism.

## Motion

Easings:
- `--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1)`
- `--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1)`

Patterns:
- **Hero entrance:** logo letterforms fade-up with 60ms stagger, 900ms duration, ease-out-expo. Tagline fades in 300ms later.
- **Section reveal on scroll:** IntersectionObserver triggers a `data-reveal` state. Children fade-up 24px → 0 with 80ms stagger, 700ms ease-out-quart.
- **Bento tile hover:** photo `scale(1.04)` over 600ms ease-out-expo; name underline draws left-to-right via `transform: scaleX()` over 350ms.
- **Awards counter:** numbers tick up on first viewport entry, 1.4s ease-out.
- **Reduced motion:** all of the above collapse to instant opacity transitions; no transforms.

No bounce, no elastic, no spring. No animated layout properties — transforms and opacity only.

## Components

- **Eyebrow label**: uppercase Inter Tight 0.78rem letter-spaced 0.22em with a 12px ember dot prefix on dark surfaces, sage dot on cream.
- **Primary CTA**: ember background, paper text, no radius (square edges), 18px vertical / 32px horizontal, optional ember glow. Single-use per fold.
- **Ghost CTA**: 1px paper-text outline, transparent fill, hover fills to paper-text + flips text to ink.
- **Pizza tile**: full-bleed photo, name overlaid bottom-left in italic Cormorant 1.75rem, description in Inter 0.95rem with 0.75 opacity, ember underline animates on hover.
- **Stat block**: italic Cormorant number at 5rem, label below in uppercase Inter Tight 0.85rem.
- **Quote block**: italic Cormorant 3rem with ember opening-quotation glyph, oversized.

No card components with borders. No icon-text combos in repeating grids.

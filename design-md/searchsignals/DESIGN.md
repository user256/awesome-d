# Design System Inspiration of SearchSignals

## 1. Visual Theme & Atmosphere

SearchSignals presents as a specialist B2B agency for white-label link building. The atmosphere is confident and operational: deep teal anchoring the brand, mint-to-aqua gradients on primary actions, and a mint-washed page background that reads as clean infrastructure rather than playful consumer SaaS. The product is trust and durability in competitive SERPs, so the UI favors clarity, proof, and restrained ornament.

A distinctive aspect is the rhythm of full-bleed dark teal bands (hero, services, standards, contact) against light editorial sections. Typography is Inter throughout—no display serif—so the voice stays agency-practical and SEO-industry native. Cards on light surfaces use a very soft neutral shadow and teal-tinted borders; on dark bands, cards become frosted glass-like panels with reduced shadow.

**Key Characteristics:**

- Teal and deep forest header (`#003D3F`) with white navigation copy
- Mint page wash (`#f8fcfb`) and subtle hero glow in accent teal
- Pill-shaped CTAs with gradient primary fills and glass-outline secondaries on dark
- 16px base radius on cards, fields, and panels; pills at full radius
- Strong contrast between “campaign” dark sections and “process / pricing” light sections
- Trust line patterns: ratings, team counts, and anti-PBN positioning in small type
- Service labels as compact pills (Digital PR, Editorial tiers)

## 2. Color Palette & Roles

### Primary & Brand

- **Brand Teal** (`#0e6b64`): Primary links, theme color, and brand recognition on light backgrounds.
- **Header Deep Teal** (`#003D3F`): Sticky header background and full-bleed section wash anchor.
- **Accent Mint** (`#1bb7a6`): Gradient start for primary buttons, check accents, focus rings.
- **Mint Highlight** (`#6fffd2`): Gradient end for primary CTA shine (pairs with accent).

### Surface & Background

- **Page Mint Wash** (`#f8fcfb`): Default body background with optional radial hero glow.
- **Panel Mint** (`#f4faf9`): Secondary panel tone for subtle separation.
- **White** (`#ffffff`): Cards, form surfaces, and CTA panels on dark bands.

### Text & Neutral Roles

- **Primary Text** (`#0d2927`): Headings and high-contrast body on light surfaces.
- **Muted Body** (`#4a6b69`): Supporting paragraphs and list copy on light.
- **Muted Secondary** (`#6a8a88`): Tertiary labels and de-emphasized UI chrome.
- **Button Label Dark** (`#063330`): Text on gradient primary buttons for legibility.

### Structural

- **Border (teal tint)** (`1px solid rgba(14, 107, 100, 0.10)`): Default card and field borders on light.
- **Focus Ring** (`rgba(27, 183, 166, 0.18)`): Soft glow under primary actions and check marks.

### Dark-Band Surfaces

- **Section Overlay** (`rgba(0, 61, 63, 0.75)`): Full-bleed bands behind hero and selected sections; white type on top.
- **Dark Card Panel** (`rgba(255, 255, 255, 0.08)` with `border-color: rgba(255, 255, 255, 0.12)`): Cards inside dark bands.

## 3. Typography Rules

### Font Family

- **UI / Marketing**: `Inter`, with system fallbacks `system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif`.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero H1 | Inter | clamp(36px, 6vw, 64px) | 900 (effective) | 1.08 | -0.02em | White on dark hero band |
| Section H2 | Inter | clamp(28px, 4vw, 40px) | 800 | 1.08 | -0.02em | Light or dark depending on band |
| Card H3 | Inter | 20px | 800 | 1.08 | -0.02em | Product and module titles |
| Body / Lists | Inter | 16px | 400–500 | 1.6 | normal | Muted green-gray on light |
| Trust Line | Inter | 14px | 500 | 1.5 | normal | Ratings, scale, guarantees |
| Pill Label | Inter | 12px | 700 | — | normal | Service and tier tags |

### Principles

- **One family, many weights**: Inter carries the whole story; hierarchy is size and weight, not a second display face.
- **Muted default for paragraphs**: `color: var(--muted)` keeps long copy from competing with headings.
- **White / 80% white on dark bands**: Hero and dark sections invert the palette for readability.

## 4. Component Stylings

### Buttons

**Primary CTA**

- Background: `linear-gradient(135deg, #1bb7a6, #6fffd2)`
- Text: `#063330`
- Radius: pill (`999px`+)
- Padding: ~`13px 20px`; font weight 800; subtle letter-spacing
- Shadow: `0 10px 30px` with accent-tinted ring color for lift

**Secondary / Outline (on dark)**

- Background: `rgba(255, 255, 255, 0.10)`–`0.12`
- Border: `1px solid rgba(255, 255, 255, 0.18)`
- Text: `#ffffff`
- Hover: brighten border toward `rgba(255, 255, 255, 0.4)`

**Outline (on light)**

- Use teal-tinted border token; text `var(--brand)` or `var(--text)` depending on emphasis.

### Cards

- Light: white panel, teal-tinted border, `0 12px 40px rgba(0,0,0,0.06)` shadow, `16px` radius, generous padding (~`26px`).
- Dark band: translucent white fill, lighter border, shadow removed or minimized.

### Pills / Tags

- Light sections: pill with `var(--border)`, muted text, panel background.
- Dark sections: higher white alpha in background and border for legibility.

### Inputs

- Full width, `12px`–`14px` vertical padding, ~`12px` corner radius (can align to 16px system), `var(--border)`, inherits text color.

### Navigation

- Sticky header, deep teal background, white/low-opacity white links.
- Brand lockup: wordmark with bold second half (“Search**Signals**”) plus tiny subline “white-label link building”.
- Mobile: link row hides under breakpoint; CTA may collapse.

## 5. Layout Principles

### Spacing System

- Section vertical rhythm: large blocks (~`84px` padding top/bottom per section in reference page).
- Grid gaps around `18px`; multi-column grids at `900px+`.

### Grid & Container

- Max content width ~`1180px` with `20px` horizontal gutter (`wrap`).

### Whitespace Philosophy

- **Campaign vs catalog**: Dark bands carry persuasion and service framing; light sections carry process, pricing grids, and dense reassurance.
- **Agency-first density**: Enough air for scanning, but not sparse enterprise emptiness.

### Border Radius Scale

- **Cards / panels / fields**: `16px` as the primary token (`--radius`).
- **Pills / buttons**: full pill radius.

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | Background only or translucent panel on dark | Section structure |
| Surface | Light shadow + border on white | Default cards on mint wash |
| Lifted CTA | Stronger shadow under gradient button | Primary conversion |

**Shadow Philosophy**: Shadows stay neutral and soft; primary “energy” comes from the mint gradient and teal glow in the page background, not heavy drop shadows.

## 7. Do's and Don'ts

### Do

- Use deep teal header and dark bands for brand-consistent marketing moments.
- Keep Inter hierarchy crisp and rely on muted body color for supporting copy.
- Use gradient primary buttons for the main CTA in hero and forms.
- Surface white-label, niche (iGaming, crypto), and quality standards in trust lines and bullets.

### Don't

- Don’t replace the teal system with generic blue-gray “default SaaS” neutrals.
- Don’t use decorative serif display for this brand slice—it fights the operational tone.
- Don’t stack heavy shadows; the palette already carries enough contrast.
- Don’t bury CTAs: header and hero should always expose a clear “Get started” path.

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <900px | Primary nav links hidden; rely on CTA and condensed layout |
| Desktop | 900px+ | Full horizontal nav, multi-column grids |

### Collapsing Strategy

- Hero and headings use fluid `clamp()` sizing.
- Grids stack to single column on small viewports.

## 9. Agent Prompt Guide

### Quick Color Reference

- Brand Teal: `#0e6b64`
- Header / deep band anchor: `#003D3F`
- Accent / gradient start: `#1bb7a6`
- Page wash: `#f8fcfb`
- Primary text: `#0d2927`
- Muted text: `#4a6b69`

### Example Component Prompts

- “Build a sticky marketing header in deep teal `#003D3F` with white nav links, a SearchSignals-style wordmark, and a glass-outline pill CTA.”
- “Create a full-bleed hero band with rgba(0,61,63,0.75) atmosphere, white H1, muted white body, gradient mint primary button, and secondary glass outline button.”
- “Design a three-column pricing row on mint wash with white cards, teal borders, pill tier labels, and strong price numerals in `#0d2927`.”

### Iteration Guide

1. Set mint wash background and radial accent glow.
2. Lock header to deep teal with white type.
3. Alternate dark persuasion bands with light operational sections.
4. Apply pill CTAs and 16px rounded cards consistently.
5. Close with a white CTA card on a dark contact band for high conversion contrast.

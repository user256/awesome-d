# Design System Inspiration of Signal Edge

## 1. Visual Theme & Atmosphere

Signal Edge is a dark, product-led landing page for algorithmic options alerts delivered to Discord. The atmosphere reads as fintech-terminal meets modern SaaS: near-black canvas, indigo brand energy, and a single high-contrast green conversion path. Copy emphasizes automation, verification, and discipline—no hype, no hand-wavy “guru” analysis.

The page is almost entirely dark-mode native (`#07070a` base). Depth comes from layered glows (indigo and green halos), glassy white overlays at low opacity, and subtle `border-white/10` dividers—not from light gray cards on white. Typography is Inter sans throughout; hierarchy is size, weight, and occasional gradient-filled headline spans.

**Key Characteristics:**

- Near-black page shell (`#07070a`) with elevated panel `#0f0f14`
- Indigo gradient brand mark and headline accents (`indigo-400` → `indigo-600`)
- Green hero CTA (`green-500`) with glow on hover; indigo for nav and closing CTAs
- Amber “live” status pill with pulse dot for trial urgency
- Fixed blurred nav on `bg-[#07070a]/70` with `backdrop-blur-xl`
- Muted gray body copy (`gray-400` / `gray-500`) on white headings
- Glow shadows keyed to indigo `rgba(99,102,241,*)` and green `rgba(34,197,94,*)`

## 2. Color Palette & Roles

### Primary & Brand

- **Void Black** (`#07070a`): Page background, footer, and nav scrim base.
- **Panel Dark** (`#0f0f14`): Hero media frame, elevated surfaces, screenshot shells.
- **Indigo 500** (`#6366f1`): Primary brand fill, closing CTA, logo gradient start.
- **Indigo 600** (`#4f46e5`): Nav CTA default, gradient headline end, logo gradient end.
- **Indigo 400** (`#818cf8`): Gradient headline start, hover accents, section labels in catalog.

### Conversion & Status

- **Green 500** (`#22c55e`): Hero “Start Free Trial” fill; black label text for contrast.
- **Green 400** (`#4ade80`): Primary CTA hover state.
- **Amber 400** (`#fbbf24`): Live badge text and pulse dot.
- **Amber 500 / 30%** (`rgba(245, 158, 11, 0.3)`): Badge border tint.
- **Amber 500 / 10%** (`rgba(245, 158, 11, 0.1)`): Badge background wash.

### Text & Neutral Roles

- **White** (`#ffffff`): Headlines, nav brand, table row labels, strong inline emphasis.
- **Gray 400** (`#9ca3af`): Hero and section body copy.
- **Gray 500** (`#6b7280`): Disclaimers, secondary lines, table headers.
- **Gray 300** (`#d1d5db`): Mobile menu icon default (hover to white).

### Structural & Glass

- **Border White / 10%** (`rgba(255, 255, 255, 0.10)`): Nav rule, cards, inputs, section dividers.
- **Border White / 5%** (`rgba(255, 255, 255, 0.05)`): Table row dividers, subtle section breaks.
- **Surface Glass** (`rgba(255, 255, 255, 0.05)`–`0.10`): Secondary buttons, mobile toggles.
- **Selection** (`rgba(99, 102, 241, 0.30)`): Text selection highlight (`selection:bg-indigo-500/30`).

### Glow & Atmosphere

- **Indigo Halo** (`rgba(99, 102, 241, 0.2)`–`0.4`): Hero blob, logo shadow, media frame.
- **Green Halo** (`rgba(34, 197, 94, 0.3)`): Hero primary button hover shadow.

## 3. Typography Rules

### Font Family

- **UI / Marketing**: `Inter`, with Tailwind/system fallbacks `ui-sans-serif, system-ui, sans-serif`.
- **Data / mono** (when needed): `font-mono` for numeric or terminal-like snippets.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero H1 | Inter | 48px → 72px (`text-5xl` / `lg:text-7xl`) | 800 extrabold | 1.1 | tight (`tracking-tight`) | Second line often indigo gradient clip |
| Section H2 | Inter | 30px → 48px (`text-3xl` / `lg:text-5xl`–`6xl`) | 700–800 | tight | tight | Centered in journey / closing blocks |
| Pull Quote | Inter | 24px → 30px (`text-2xl` / `lg:text-3xl`) | 700 bold | snug | normal | “You already know the type…” |
| Body Large | Inter | 18px → 20px (`text-lg` / `lg:text-xl`) | 400 | relaxed | normal | `text-gray-400` |
| Body | Inter | 16px (`text-base` / `text-lg`) | 400 | relaxed | normal | Supporting copy |
| Nav / UI | Inter | 14px (`text-sm`) | 600 semibold | — | normal | Links and header CTA |
| Eyebrow | Inter | 12px (`text-xs`) | 700 bold | — | `0.08em+` widened | Uppercase live badge |

### Principles

- **White for conviction, gray for explanation**: Headlines and proof lines stay bright; disclaimers and nuance sink to gray-500.
- **Gradient as emphasis, not decoration**: Reserve indigo gradient for one hero phrase or brand moments.
- **Tight tracking on display sizes**: `tracking-tight` on large headings preserves terminal-modern density.

## 4. Component Stylings

### Buttons

**Hero primary (trial)**

- Background: `#22c55e` (`green-500`)
- Text: `#000000`
- Radius: `12px` (`rounded-xl`)
- Padding: `16px 32px` (`px-8 py-4`); `text-lg` bold
- Hover: `#4ade80`, `scale(1.05)`, shadow `0 0 30px rgba(34,197,94,0.3)`

**Secondary (sample / outline)**

- Background: `rgba(255,255,255,0.05)`
- Border: `1px solid rgba(255,255,255,0.10)`
- Text: white; hover background `rgba(255,255,255,0.10)`
- Radius: `rounded-xl`

**Nav / closing CTA (indigo)**

- Background: `#4f46e5` (`indigo-600`) or `#6366f1` (`indigo-500` for large closing)
- Text: white; `rounded-lg` (nav) or `rounded-xl` (footer CTA)
- Shadow: `0 0 15px`–`40px` indigo glow; hover lighten + optional scale

### Cards & Media Frame

- Background: `#0f0f14`
- Border: `1px solid rgba(255,255,255,0.10)`
- Radius: `12px` (`rounded-xl`)
- Shadow: `0 0 50px rgba(99,102,241,0.2)` for featured media

### Pills / Badges

- Live badge: pill, amber border/background tints, uppercase xs, pulsing amber dot.
- Logo tile: `36px` square, `rounded-xl`, gradient `indigo-500` → `indigo-700`, activity icon white.

### Inputs (inferred / catalog)

- Dark field on `#0f0f14`, `border-white/10`, white text, indigo focus ring.
- Labels `gray-400`; placeholders muted.

### Navigation

- Fixed top, `z-50`, `py-4`, blurred scrim on void black.
- Wordmark: “Signal” white extrabold + “EDGE” indigo-400 extrabold.
- Links: `text-sm text-gray-400` → white on hover.
- Right CTA: compact indigo-600 pill.

### Tables (journey section)

- Full width; header row `border-white/10`, labels `text-xs uppercase tracking-wider text-gray-500`.
- Body rows `divide-white/5`; persona column white semibold sm.

## 5. Layout Principles

### Spacing System

- Tailwind scale: `4`, `6`, `8`, `10`, `12`, `16`, `24`, `32` (px multiples).
- Section padding: `py-24` (~96px) and `py-32` (~128px) for major blocks.
- Hero: `pt-40 pb-20`, min-height ~90vh, centered column on mobile.

### Grid & Container

- `container mx-auto px-6` with max widths `max-w-3xl`, `max-w-4xl`, `max-w-lg` per section.
- Hero: two-column `lg:flex-row` with `gap-16` when media present.

### Whitespace Philosophy

- **Dark void as premium**: Generous vertical sectioning; glow carries interest instead of white space alone.
- **Centered persuasion blocks**: Manifesto and “You are early” sections use narrow centered measure.
- **Scannable comparison table**: Journey section uses table for persona → benefit mapping.

### Border Radius Scale

- **Logo / compact controls**: `rounded-lg` (8px) or `rounded-xl` (12px).
- **Primary actions / media**: `rounded-xl` (12px).
- **Pills / badges**: `rounded-full`.

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | `#07070a` only | Page shell, footer base |
| Glass | `white/5`–`10` + blur | Nav scrim, secondary buttons |
| Surface | `#0f0f14` + `border-white/10` | Media frame, cards |
| Glow | Colored outer shadow (indigo/green) | Logo, hero CTA, featured panel |

**Shadow Philosophy**: Elevation is chromatic glow on black, not neutral gray drop shadows. Keep blur radius large and opacity low for a “signal on a screen” feel.

## 7. Do's and Don'ts

### Do

- Keep the canvas near-black; use indigo for brand and green for the main money action.
- Use gray-400 body copy and reserve white for headlines and proof.
- Add indigo or green glow on interactive hover for premium fintech energy.
- Include compliance/disclaimer copy in smaller gray-500 type near hero CTAs.
- Use amber sparingly for “live” or urgency—not as a second primary brand color.

### Don't

- Don’t switch to a light marketing theme; the product identity is dark-native.
- Don’t use red/green stock-ticker clichés beyond the intentional green CTA.
- Don’t stack multiple competing gradients in one viewport.
- Don’t bury the Whop/trial path—hero and closing both need a clear CTA.
- Don’t use serif display; Inter maintains the algorithmic, modern tone.

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <768px (`md`) | Nav links hidden; hamburger; hero centered |
| Desktop | 1024px+ (`lg`) | Hero left-aligned text; larger display sizes |

### Collapsing Strategy

- Hero H1 scales `text-5xl` → `text-7xl`.
- CTA row stacks `flex-col` → `sm:flex-row`.
- Journey table scrolls horizontally (`overflow-x-auto`) on narrow screens.

## 9. Agent Prompt Guide

### Quick Color Reference

- Void black: `#07070a`
- Panel: `#0f0f14`
- Indigo brand: `#6366f1` / `#4f46e5`
- Trial green: `#22c55e`
- Body muted: `#9ca3af`
- Glass border: `rgba(255,255,255,0.10)`

### Example Component Prompts

- “Build a fixed dark nav on `#07070a` at 70% opacity with backdrop blur, indigo gradient logo tile, gray-400 links, and a compact `indigo-600` Get Started button with soft indigo glow.”
- “Create a hero on void black with an amber ‘Now Live · 7-Day Free Trial’ pill, white H1 with indigo gradient on the second line, gray-400 body, green-500 primary CTA (black text), and glass outline secondary.”
- “Design a persona comparison table on dark with `border-white/10` header, `divide-white/5` rows, and white semibold persona labels.”

### Iteration Guide

1. Set `#07070a` background and optional indigo radial glow in hero.
2. Lock nav + logo gradient + indigo nav CTA.
3. Place green trial CTA in hero; indigo CTA in closing section.
4. Use `#0f0f14` panels with white/10 borders for media and cards.
5. Keep disclaimers and secondary copy in gray-500 at smaller sizes.

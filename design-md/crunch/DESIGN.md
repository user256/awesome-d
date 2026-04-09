# Design System Inspiration of Crunch

## 1. Visual Theme & Atmosphere

Crunch presents itself like a modern online accountancy brand that wants to lower anxiety rather than amplify it. The visual system is conversion-focused and reassuring: large light surfaces, soft neutrals, confident magenta calls to action, and rounded shapes that remove any sense of institutional stiffness. It feels closer to a friendly fintech product than to a legacy finance firm.

The brand voice is "clarity with support." Hero messaging promises control over tax and accounting complexity, while the interface reinforces that promise through calm spacing, obvious hierarchy, and surfaces that feel approachable instead of severe. Accent color is used with discipline, usually reserved for primary actions, emphasis, and brand moments, which gives every bright magenta appearance real weight.

Typography also reflects this split. Headings lean toward a more expressive display face, while body and interface copy rely on a neutral grotesk for readability. This creates a practical UK business-marketing tone: polished, modern, trustworthy, and direct.

**Key Characteristics:**
- Bright magenta brand accent used sparingly against pale neutral surfaces
- Clean fintech/accountancy marketing aesthetic with strong trust cues
- Rounded geometry on buttons, cards, pills, and badges
- Generous whitespace with centered hero messaging
- Light gray backgrounds instead of pure white everywhere
- Dark charcoal text for readability without harshness
- Display-led headings paired with pragmatic sans-serif UI text
- Testimonial, recognition, and proof sections as core brand patterns

## 2. Color Palette & Roles

### Primary
- **Crunch Magenta** (`#eb0052`): Core brand accent for primary CTAs, highlighted links, and emphasis.
- **Hot Pink** (`#ff0059`): Brighter accent variant for hover energy, highlights, and selection.
- **Deep Berry** (`#c20044`): Pressed/active state for primary actions.
- **Wine** (`#700027`): Dark accent edge for strong contrast states and accent text on pale pinks.

### Surface & Background
- **Paper White** (`#ffffff`): Primary card and content surfaces.
- **Mist** (`#f4f4f6`): Main page background and subtle panels.
- **Soft Border** (`#e9eaed`): Dividers, subtle outlines, chips, and low-contrast UI edges.
- **Cool Line** (`#dcdce6`): Slightly firmer border for cards, inputs, and structured sections.

### Text & Neutral Roles
- **Ink** (`#121416`): Primary text and the darkest UI text.
- **Charcoal** (`#2e3138`): Secondary dark text and headings on softer surfaces.
- **Storm Gray** (`#848b9a`): Muted labels, metadata, and helper copy.
- **Slate** (`#b0b5bf`): Placeholder text, secondary borders, disabled or inactive states.

### Supporting Semantic Colors
- **Success Green** (`#37b79f`): Positive status, approval, supportive progress markers.
- **Trust Green** (`#00b67a`): Review or trust badge color references.
- **Lavender Tech** (`#5f46f8`): Occasional product/widget accent, not the core website brand.

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `Neue Haas Unica`, with fallbacks: `Inter, Helvetica Neue, Arial, sans-serif`
- **Display / Editorial**: `GT Eesti Display`, with fallbacks: `Neue Haas Unica, Inter, sans-serif`
- **Support / Utility**: `Open Sans`, with fallbacks: `Arial, sans-serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | GT Eesti Display | 50px | 400 | 1.00 | -1.2px | Big promise-led marketing heading |
| Section Heading | GT Eesti Display | 44px | 400 | 1.05 | -0.9px | High-impact section titles |
| Large Heading | GT Eesti Display | 36px | 400 | 1.10 | -0.6px | Secondary hero or intro sections |
| Card Title | Neue Haas Unica | 24px | 500 | 1.20 | -0.2px | Feature and proof-card headings |
| Body Large | Neue Haas Unica | 18px | 400 | 1.50 | -0.1px | Introductory marketing copy |
| Body | Neue Haas Unica | 16px | 400 | 1.55 | normal | Standard paragraph and UI text |
| Small Body | Neue Haas Unica | 14px | 400 | 1.50 | normal | Metadata, smaller labels |
| Eyebrow / Label | Neue Haas Unica | 12px | 600 | 1.30 | 0.08em | Small uppercase category labels |

### Principles
- **Friendly authority**: Use a display face for the promise, then a plain sans for trust and clarity.
- **Readable first**: Body copy should not feel compressed or overly editorial.
- **Contrast through scale**: Hierarchy comes mainly from size and space rather than extreme weight jumps.
- **Commercial clarity**: CTA and benefit text should be instantly legible and not overly stylized.

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#eb0052`
- Text: `#ffffff`
- Radius: 56px to 80px pill shape
- Padding: approximately 12px to 22px horizontal rhythm
- Hover: brighten toward `#ff0059`
- Active: deepen to `#c20044`

**Secondary CTA**
- Background: transparent or white
- Text: `#121416` or `#eb0052`
- Border: `1px solid #dcdce6`
- Hover: subtle `#f4f4f6` wash

### Cards
- Background: `#ffffff`
- Border: `1px solid #e9eaed` or `#dcdce6`
- Radius: 16px typical, sometimes larger for hero or feature modules
- Shadow: soft and low-contrast, never dramatic
- Use: testimonials, awards, features, plan summaries, content hubs

### Inputs
- Background: `#ffffff`
- Border: `1px solid #dcdce6`
- Radius: 10px to 16px
- Focus: stronger border or ring using brand pink or cool neutral
- Placeholder: `#b0b5bf`

### Navigation
- Light sticky or fixed-feeling header
- Compact logo and utility links
- CTA button visible in nav
- Dropdowns and grouped navigation for products and resources

### Trust / Proof Components
- Review cards, star ratings, recognition badges, and testimonial panels are core components
- Use soft borders and pale surfaces, not loud framing
- Statistics and trust markers should feel factual, not flashy

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 80px

### Grid & Container
- Marketing container width: approximately 1120px to 1280px
- Hero often uses a centered two-column or stacked layout
- Content sections move between centered copy blocks, card grids, and proof-led bands
- Footer is dense, link-rich, and structured into columns

### Whitespace Philosophy
- **Calm over density**: give financial messaging room to breathe
- **Proof pacing**: alternate promise sections with recognition, testimonials, and resources
- **Soft segmentation**: use background shifts and cards rather than harsh separators

### Border Radius Scale
- Small: 8px to 10px for inputs and compact UI
- Standard: 16px for cards
- Large: 24px to 32px for feature modules
- Pill: 56px to 80px for CTAs and badges

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, neutral background shift | Main page sections |
| Surface (Level 1) | Thin border + very soft shadow | Cards, forms, testimonials |
| Lifted (Level 2) | Slight stronger shadow on hover | Interactive cards and CTAs |

**Shadow Philosophy**: Depth is subtle and service-oriented. Components should feel tactile and polished, but never luxurious or glossy. Borders do most of the structural work; shadows only add a light lift.

## 7. Do's and Don'ts

### Do
- Use magenta strategically so CTAs feel important
- Pair expressive display headings with restrained sans-serif body text
- Keep surfaces light, soft, and welcoming
- Use rounded geometry generously across cards and actions
- Emphasize trust with reviews, recognitions, and factual support patterns
- Preserve a calm accounting/fintech tone even in marketing moments

### Don't
- Don't turn the interface into a neon or high-saturation brand field
- Don't use stark black-on-white everywhere; Crunch relies on softened neutrals
- Don't make shadows heavy or dramatic
- Don't use sharp corners for major components
- Don't make typography feel overly luxury, editorial, or fashion-oriented
- Don't let accent purple overtake the core pink/magenta identity

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Stacked hero, compact buttons, single-column cards |
| Mobile | 480–767px | Footer collapses, card grids stack, nav simplifies |
| Tablet | 768–991px | Two-column feature layouts, reduced headline size |
| Desktop | 992–1279px | Full navigation and multi-column layouts |
| Large Desktop | 1280px+ | Expanded spacing, wider proof and resource sections |

### Collapsing Strategy
- Hero heading reduces from around 50px to 36px to 28px
- Button groups wrap early
- Proof/testimonial cards become single column on smaller screens
- Footer link matrix stacks into fewer columns

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary CTA: `#eb0052`
- CTA Hover: `#ff0059`
- CTA Active: `#c20044`
- Page Background: `#f4f4f6`
- Card Background: `#ffffff`
- Primary Text: `#121416`
- Secondary Text: `#2e3138`
- Muted Text: `#848b9a`
- Borders: `#e9eaed`, `#dcdce6`

### Example Component Prompts
- "Create a fintech/accountancy hero with a pale gray background, a 50px GT Eesti Display headline, reassuring supporting copy, and a bright magenta pill CTA."
- "Design a testimonial card on white with a 16px radius, subtle border, soft shadow, dark charcoal text, and small trust metadata in muted gray."
- "Build a pricing or feature card system with light surfaces, magenta emphasis for primary actions, and calm spacing that feels approachable rather than enterprise-heavy."
- "Create a sticky navigation with simple dark text links and one prominent magenta CTA button."

### Iteration Guide
1. Start from light neutral surfaces, not pure stark white everywhere
2. Use magenta as the main brand energy source
3. Keep corners soft and rounded
4. Let display typography carry the marketing voice, then hand off to clean sans-serif UI text
5. Reinforce trust with proof blocks, awards, and testimonial patterns

# Design System Inspiration of Aviva

## 1. Visual Theme & Atmosphere

Aviva’s design language is a large-scale financial services brand system built around certainty, simplicity, and reassurance. It feels corporate, but not cold. The strongest visual signals are the deep Aviva blue, bright yellow highlights, and structured white/light-gray surfaces that make insurance and finance content feel orderly and dependable.

Unlike more playful consumer brands, Aviva leans into clarity and guidance. The interface repeatedly uses cards, utility navigation, feature blocks, and short action-led copy to help users move through complex topics like insurance, pensions, investments, and health. The tone is practical and supportive rather than aspirational or luxurious.

The typography reinforces that approach. Headings use AvivaCurve for a branded but straightforward identity, while Source Sans Pro handles body and UI with high legibility. The overall impression is institutional confidence with modern digital polish.

**Key Characteristics:**
- Deep navy/royal blue brand identity with bold yellow highlight accents
- White and light-gray content surfaces for clarity and structure
- Financial-services UI that emphasizes guidance, reassurance, and action
- Strong button system with clear primary/secondary contrast
- Structured card grids and multi-column information sections
- Custom branded heading type paired with practical body typography
- Frequent use of icon cards and knowledge-center style content blocks
- Accessible focus treatments as a visible part of the interface language

## 2. Color Palette & Roles

### Primary
- **Aviva Blue** (`#1034bf`): Core brand action color for primary CTA, links, and interactive emphasis.
- **Deep Navy** (`#191d64`): Primary dark brand color for headings, focus states, and structural hierarchy.
- **Royal Blue** (`#004fb6`): Supporting action and hover/link tone.
- **Dark Ocean** (`#05142d`): Deepest supporting background tone for dark sections.

### Surface & Background
- **White** (`#ffffff`): Primary page and card surface.
- **Soft Gray** (`#f9f9f9`): Section backgrounds, form fill, and neutral panels.
- **Cool Gray** (`#eeefee`): Secondary section surface and subtle support background.
- **Pale Blue Surface** (`#f2f6fb`): Calm tinted support panel for form or tool areas.

### Text & Neutral Roles
- **Near Black** (`#191919`): Primary body text and high-contrast content.
- **Dark Gray** (`#535353`): Secondary text, body copy, and supporting paragraph tone.
- **Muted Gray** (`#737373`): Labels, less prominent content, and quiet navigation.
- **Border Gray** (`#c6c6c6`): Neutral border and separator color.

### Accent and Semantic Colors
- **Aviva Yellow** (`#ffd900`): Key highlight, focus ring support, important callout, and brand punctuation.
- **Soft Yellow** (`#fff3c6`): Warm supportive background for highlighted content.
- **Green** (`#3e812c`): Positive or checkbox/success state.
- **Dark Green** (`#28631b`): Hover/pressed state for green semantic elements.
- **Teal** (`#00596b`): Supporting accent for informational or alternate themed content.

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `source-sans-pro-vf`, with fallbacks: `fallback-system-fonts, sans-serif`
- **Display / Heading**: `AvivaCurve`, with fallbacks: `fallback-system-fonts, sans-serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | AvivaCurve | 60px | 600 | 1.00 | -1.1px | Bold branded homepage statement |
| Section Heading | AvivaCurve | 42px | 600 | 1.05 | -0.7px | Knowledge-center or feature section heading |
| Card Heading | AvivaCurve | 28px | 600 | 1.10 | -0.3px | Icon card and service tile heading |
| Card Title | source-sans-pro-vf | 22px | 700 | 1.25 | normal | Practical card and content title |
| Body Large | source-sans-pro-vf | 18px | 400 | 1.55 | normal | Intro and explanatory copy |
| Body | source-sans-pro-vf | 16px | 400 | 1.60 | normal | Standard interface copy |
| Small Body | source-sans-pro-vf | 14px | 400 | 1.50 | normal | Metadata and support labels |
| Eyebrow / Tag | source-sans-pro-vf | 12px | 700 | 1.20 | 0.08em | Utility labels and category indicators |

### Principles
- **Branded clarity**: AvivaCurve gives identity, but never sacrifices readability.
- **Functional readability**: Source Sans must remain highly legible across service-heavy layouts.
- **Guidance over flourish**: hierarchy supports decision-making, not editorial drama.
- **Confidence through order**: text should feel structured, direct, and reassuring.

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#1034bf`
- Text: `#ffffff`
- Radius: soft rounded rectangle, around 10px
- Weight: bold
- Hover: deeper blue or darker interaction state

**Secondary CTA**
- Background: `#ffffff`
- Text: `#1034bf` or `#191d64`
- Border or outlined treatment
- Hover: subtle gray fill or stronger border emphasis

### Cards
- Background: `#ffffff`
- Border: subtle gray or none, depending on elevation
- Radius: 10px to 16px
- Shadow: restrained, light utility shadow
- Use: icon cards, article cards, support pathways, product summaries

### Hero
- Large split layout with strong message and supporting imagery
- Supporting CTA cluster is common
- Branded and practical, not overly cinematic

### Forms and Inputs
- Clean, obvious fields on light surfaces
- Strong focus states using navy/yellow accessibility treatment
- Rounded but not pill-shaped

### Navigation
- Multi-layer navigation for broad product coverage
- Brand blue links and strong header identity
- Utility actions like search, login, contact are visible

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px

### Grid & Container
- Wide desktop container with structured multi-column sections
- Card grids and two/three-column content groupings are common
- Large footer and service navigation footprint
- Hero and product-navigation regions are clearly segmented

### Whitespace Philosophy
- **Order over minimalism**: enough space to guide, but not excessive emptiness
- **Structured service presentation**: cards and rows create clear routes through many topics
- **Utility rhythm**: spacing supports reading and action-taking in equal measure

### Border Radius Scale
- Small: 3px to 6px for minor UI elements
- Standard: 10px for buttons and cards
- Comfortable: 16px for larger panels
- Minimal pill use: Aviva tends toward rounded rectangles over soft capsules

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | White/light-gray section only | Main page bands |
| Surface (Level 1) | Light shadow or border | Cards, support modules, navigation surfaces |
| Lifted (Level 2) | Slight stronger utility shadow | Hero message cards, active/important modules |

**Shadow Philosophy**: Aviva’s shadows are functional. They separate modules without trying to feel premium-luxury. Focus outlines and border contrast are often more important than shadow for interaction clarity.

## 7. Do's and Don'ts

### Do
- Use blue as the primary brand and action anchor
- Apply yellow as a strong highlight and accessibility accent
- Keep content structured and guidance-oriented
- Use rounded rectangles for controls and cards
- Pair branded headings with highly readable sans-serif body text
- Preserve a reassuring financial-services tone
- Make navigation and CTA paths obvious

### Don't
- Don't turn Aviva into a playful startup palette
- Don't overuse gradients or decorative color noise
- Don't replace the yellow highlight with generic gray focus states
- Don't make cards overly soft, bubbly, or pill-shaped
- Don't make typography overly editorial or fashion-like
- Don't reduce the layout so much that service clarity is lost

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Hero stacks, card grids collapse, nav condenses |
| Mobile | 480–767px | Single-column content and simplified pathways |
| Tablet | 768–1023px | Two-column section layouts and moderated headline sizes |
| Desktop | 1024–1439px | Full service navigation and multi-column modules |
| Large Desktop | 1440px+ | Expanded layout and wider content containers |

### Collapsing Strategy
- Hero display reduces from ~60px to ~44px to ~32px
- Product/service cards stack vertically
- Navigation progressively collapses into simpler patterns
- CTA rows wrap but retain strong visual prominence

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary Blue: `#1034bf`
- Deep Navy: `#191d64`
- Highlight Yellow: `#ffd900`
- White Surface: `#ffffff`
- Soft Gray: `#f9f9f9`
- Primary Text: `#191919`
- Secondary Text: `#535353`
- Border: `#c6c6c6`
- Success Green: `#3e812c`

### Example Component Prompts
- "Create a financial-services homepage with strong Aviva blue CTAs, yellow highlight accents, white card surfaces, and structured multi-column content."
- "Design an icon-card grid for insurance, investments, retirement, and health using 10px radius cards, blue headings, and practical body copy."
- "Build a hero with a branded heading typeface, short supportive messaging, and obvious CTA grouping."
- "Create a form or tool surface with strong accessible focus states using navy and yellow."

### Iteration Guide
1. Start from blue, yellow, white, and soft gray
2. Keep the layout structured and guidance-led
3. Use AvivaCurve for high-level branded headings only
4. Let Source Sans handle dense UI and body text
5. Favor reassurance, utility, and accessibility over visual experimentation

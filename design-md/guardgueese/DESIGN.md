# Design System Inspiration of Guardgueese

## 1. Visual Theme & Atmosphere

Guardgueese adapts Proton's structured, product-forward system into a calmer and more grounded visual tone. Instead of violet-led contrast, this variant relies on desaturated sky and stone tones: a billboard sky blue accent, earthy near-black text, and soft icy surfaces. The result feels mature, practical, and steady.

The overall atmosphere is restrained rather than flashy. It supports information-dense interfaces without becoming clinical. Serif display moments provide a subtle editorial voice, while the main interface remains anchored in Inter for clarity and consistency.

Like Proton, the design language is ecosystem-friendly. The layout supports multiple modules, cards, and states while preserving strong visual unity through tight token discipline and recurring rounded geometry.

**Key Characteristics:**
- Cool, muted palette led by sky blue and grounded neutrals
- Calm premium tone with low visual noise
- Serif display accents combined with highly legible sans-serif UI
- Rounded cards, pills, and controls for a soft but structured feel
- Pale icy surfaces with subtle border contrast
- Near-black brown text for readability without harsh pure black
- Modular system designed for repeated product blocks and sections
- Conservative depth treatment focused on clarity over drama

## 2. Color Palette & Roles

### Primary
- **Billboard Sky Blue** (`#71AFC6`): Primary accent, CTA fill, focus accent, and highlighted interface actions.
- **Dark Brown / Near Black** (`#3D2E31`): Main text, strong anchors, and high-contrast structural color.

### Secondary & Support
- **Muted Olive Gray** (`#657769`): Secondary accent and subdued supportive emphasis.
- **Dusty Blue Gray** (`#758B94`): Secondary state color and gradient support.
- **Charcoal Gray** (`#4C484C`): Body text alternative, secondary headings, and dense paragraph tone.

### Surface & Neutral Roles
- **Pale Icy Blue-White** (`#E3EEF4`): Main page background and broad section atmosphere.
- **Soft Light Gray** (`#C7D0CD`): Borders, dividers, and subtle component outlines.
- **Faded Steel Gray** (`#A4B2B3`): Metadata, helper labels, and low-priority text.
- **White** (`#FFFFFF`): Primary card and input surfaces.

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `Inter`, with fallbacks: `ui-sans-serif, system-ui, sans-serif`
- **Display Serif**: `Instrument Serif`, with fallbacks: `Georgia, ui-serif, serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | Instrument Serif | 74px | 400 | 0.93 | -0.05em | Signature visual statement |
| Section Heading | Instrument Serif | 52px | 400 | 0.96 | -0.04em | Major section framing |
| Card Title | Inter | 24px | 800 | 1.10 | -0.04em | Module heading and feature title |
| Body Large | Inter | 20px | 400 | 1.50 | normal | Hero support and key description |
| Body | Inter | 16px | 400 | 1.55 | normal | Default paragraph and UI text |
| Label / Small Body | Inter | 14px | 700 | 1.40 | normal | Field labels and compact navigation |
| Micro Label / Meta | Inter | 12px | 700 | 1.20 | 0.08em optional | Eyebrows, tags, and metadata |

### Principles
- **Display for tone, sans for work**: Use serif for key narrative moments only.
- **Readable first**: Primary copy should remain high-contrast and calm.
- **Limited visual volatility**: Preserve consistent size steps across modules.
- **Muted confidence**: Tone should feel deliberate and stable, not loud.

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#71AFC6`
- Text: `#3D2E31`
- Radius: 9999px pill
- Weight: 700
- Shadow: soft accent lift

**Secondary CTA**
- Background: transparent
- Text: `#3D2E31`
- Treatment: subtle inset outline using sky blue tint
- Radius: pill

### Cards
- Background: `#FFFFFF` with slight transparency acceptable
- Border: `#C7D0CD`
- Radius: 20px to 24px
- Shadow: soft neutral/dark-brown-tinted lift
- Structure: tag, title, short body, metadata/action

### Tags and Pills
- Rounded capsule geometry (pill)
- Light neutral backgrounds with muted text
- Accent pill variants can use sky blue tint background

### Inputs
- Rounded fields (around 16px radius)
- Border-led default state with `#C7D0CD`
- Focus ring in sky blue tint
- Strong validation state can use near-black-brown ring treatment

### Navigation
- Sticky top bar with translucent pale icy backdrop
- Compact link sizing (14px), restrained contrast
- One clearly visible primary header CTA

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Recommended scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 80px

### Grid & Container
- Main container width around 1200px
- Hero uses two columns on desktop and stacked layout on smaller screens
- Sections follow repeatable vertical rhythm (around 56-64px top/bottom)

### Whitespace Philosophy
- **Composed density**: Keep generous spacing between major sections.
- **Scannable modules**: Dense content stays digestible through consistent card rhythm.
- **Repeatable cadence**: Preserve predictable section and divider patterns.

### Border Radius Scale
- Small: 8px to 12px
- Standard: 16px
- Feature cards: 20px to 24px
- Pill controls: 9999px

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | Background only | Large page bands and base surfaces |
| Surface (Level 1) | Border + soft shadow | Default cards, forms, panel containers |
| Lifted (Level 2) | Stronger soft shadow | Hover states, featured cards, priority modules |

**Shadow Philosophy**: Elevation should remain soft and controlled. Use depth to separate layers and improve scanning, not to create glossy or high-contrast theatrics.

## 7. Do's and Don'ts

### Do
- Use the 8 provided color tokens consistently across components
- Keep dark brown near-black as the primary readability anchor
- Use sky blue for meaningful interactions and focus
- Maintain rounded geometry for a cohesive, calm feel
- Keep supporting text in muted neutrals to reduce visual noise
- Preserve clear hierarchy with stable typography scaling
- Favor restrained shadows and subtle borders

### Don't
- Don't introduce saturated new accent colors outside this palette
- Don't overuse serif typography in dense interface regions
- Don't rely on pure black where near-black brown is intended
- Don't create harsh high-contrast outlines that break tone
- Don't use heavy blur/glow effects for prominence
- Don't mix inconsistent radius values across similar components

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Hero and cards fully stacked, tight spacing |
| Mobile | 480-767px | Navigation condenses, typography scales down |
| Tablet | 768-1023px | Two-column zones collapse selectively |
| Desktop | 1024-1439px | Full hero split and complete navigation |
| Large Desktop | 1440px+ | More breathing room, stable component sizes |

### Collapsing Strategy
- Hero display scales down from ~74px to ~56px, then lower on small screens
- Card grids collapse to single-column progressively
- CTA pills remain touch-friendly with preserved rounded shape
- Spacing contracts, but section order and hierarchy remain unchanged

## 9. Agent Prompt Guide

### Quick Color Reference
- Billboard Sky Blue: `#71AFC6`
- Dark Brown / Near Black: `#3D2E31`
- Muted Olive Gray: `#657769`
- Dusty Blue Gray: `#758B94`
- Charcoal Gray: `#4C484C`
- Pale Icy Blue-White: `#E3EEF4`
- Soft Light Gray: `#C7D0CD`
- Faded Steel Gray: `#A4B2B3`

### Example Component Prompts
- "Create a product landing hero with a pale icy blue-white background, an Instrument Serif display headline, Inter body copy, and a pill-shaped sky-blue CTA."
- "Design a modular card grid with white surfaces, soft gray borders, muted metadata text, and subtle dark-brown-tinted shadows."
- "Build a sticky navigation with restrained neutral links, one sky-blue primary action, and a translucent pale backdrop."
- "Generate form controls with 16px rounded corners, soft light-gray borders, sky-blue focus rings, and muted helper text."

### Iteration Guide
1. Start with pale icy surfaces and near-black brown text contrast
2. Apply sky blue only to primary interactions and emphasis
3. Keep typography hierarchy strict and consistent
4. Reuse rounded geometry and spacing cadence across modules
5. Validate that the final UI feels calm, grounded, and coherent

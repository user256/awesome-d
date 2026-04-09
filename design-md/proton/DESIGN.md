# Design System Inspiration of Proton

## 1. Visual Theme & Atmosphere

Proton’s design language feels like privacy infrastructure translated into approachable consumer software. It is technical, but not cold. The overall atmosphere combines deep purple authority, clean white and lavender surfaces, and messaging that frames privacy as calm empowerment instead of paranoia. The result is premium but accessible.

A distinctive aspect of Proton’s visual voice is the combination of editorial serif moments with highly practical sans-serif UI. Product and trust messaging often use an elegant serif display to make privacy feel human and civilizational, while controls, cards, and dense product grids remain firmly modern and utilitarian. This creates a "scientific but humane" tone.

The layout is content-rich but disciplined. Proton uses generous container widths, clear product segmentation, rounded pills and badges, and strong emphasis on system coherence across many services. The brand needs to represent an ecosystem, so consistency matters as much as visual flair.

**Key Characteristics:**
- Deep violet-to-lavender brand palette with pale purple backgrounds
- Premium privacy aesthetic: secure, serious, but not austere
- Serif display accents paired with crisp sans-serif interface typography
- Rounded pill buttons and soft card geometry
- Light surfaces with purple text hierarchy rather than black-first UI
- Product ecosystem presentation with modular cards and rails
- Trust built through copy, scale, openness, and scientific credibility
- Premium gradients and soft glows used sparingly, not aggressively

## 2. Color Palette & Roles

### Primary
- **Proton Violet** (`#6d4aff`): Primary brand accent, CTA, links, and key interaction color.
- **Royal Purple** (`#372580`): Strong heading color, text accent, and brand depth anchor.
- **Deep Ink Purple** (`#1B1340`): High-contrast dark text, dark surfaces, and footer atmosphere.
- **Night Purple** (`#08031F`): Deepest background tone for dark mode or cinematic emphasis.

### Surface & Background
- **White** (`#ffffff`): Primary content surface and default cards.
- **Soft Lavender** (`#F7F5FF`): Main branded page background and section fill.
- **Lavender Tint** (`#E2DBFF`): Secondary panel tone, soft highlight band, subtle graphic fill.
- **Cool Gray Surface** (`#f6f7f9`): Neutral support surface in mixed sections.

### Text & Neutral Roles
- **Purple 800** (`#1B143F`): Main heading and navigation text on light backgrounds.
- **Muted Gray** (`#9ca3af`): Secondary labels, metadata, and less important body text.
- **Border Gray** (`#e5e7eb`): Subtle structural dividers and form borders.
- **Gray 300** (`#d1d5db`): More visible border/ring support.

### Supporting Accent Colors
- **Mint Accent** (`#27DDB1`): Product highlight and freshness accent.
- **Cyan Accent** (`#51E9FE`): Secondary gradient support and technical energy.
- **Lime Tint** (`#DBFFBE`): Optimistic supportive highlight.
- **Warm Gold** (`#ca8a04`): Tag, recommendation, or emphasis accent in certain modules.

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `Inter`, with fallbacks: `InterFallback, ui-sans-serif, system-ui, sans-serif`
- **Display Serif**: `Arizona`, with fallbacks: `ArizonaFallback, Georgia, ui-serif, serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | Arizona | 64px | 400 | 1.00 | -1.4px | Large, idealistic privacy headline |
| Section Heading | Arizona | 48px | 400 | 1.05 | -1.0px | Premium editorial product/ecosystem heading |
| Product Heading | Inter | 32px | 700 | 1.10 | -0.5px | Product or feature category heading |
| Card Title | Inter | 24px | 700 | 1.20 | -0.25px | Product card and feature module title |
| Body Large | Inter | 20px | 400 | 1.50 | -0.1px | Hero support and feature explanation |
| Body | Inter | 16px | 400 | 1.55 | normal | Default UI and paragraph copy |
| Small Body | Inter | 14px | 400 | 1.50 | normal | Metadata and supporting labels |
| Eyebrow / Badge | Inter | 12px | 700 | 1.20 | 0.08em | Uppercase micro-labels and tags |

### Principles
- **Serif for mission, sans for product**: Use Arizona for philosophical and brand-signature moments; use Inter everywhere dense or interactive.
- **High legibility**: Even premium display moments remain readable and not overly decorative.
- **Ecosystem hierarchy**: Text must support many product areas without feeling fragmented.
- **Purple-led readability**: Primary text often uses dark purple rather than true black.

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#6d4aff`
- Text: `#ffffff`
- Radius: 9999px pill
- Weight: bold / semibold
- Hover: deeper or brighter violet with subtle shadow lift

**Secondary CTA**
- Background: transparent or white
- Text: `#6d4aff` or `#1B143F`
- Treatment: inset border or ring-based outline
- Radius: pill

### Cards
- Background: `#ffffff`
- Border: subtle gray or lavender border
- Radius: 12px to 24px
- Shadow: very soft purple-tinted or neutral lift
- Layout: modular, often with icon/media + strong title + short body + CTA

### Tags and Badges
- Recommendation and ecosystem labels use small rounded capsules
- Gold/yellow is sometimes used for recommendation tags
- Purple tints and pale background fills reinforce product grouping

### Inputs
- Rounded corners with visible focus rings
- Border-led styling, often with neutral gray ring treatment
- Clear, conventional form anatomy rather than novelty

### Navigation
- Large ecosystem nav with grouped product and company links
- Purple text links on light background
- CTA visible in header
- Rounded trigger buttons and clear focus states

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 96px

### Grid & Container
- Wide marketing container, often 1280px+
- Large editorial hero with support illustration/product art
- Repeated product showcase rails and feature groupings
- Footer is extensive, ecosystem-wide, and content-dense

### Whitespace Philosophy
- **Premium breathing room**: large top-level sections feel spacious and intentional
- **Dense without claustrophobia**: many products are surfaced, but spacing prevents overload
- **Mission then modules**: broader privacy narrative sections alternate with product and proof grids

### Border Radius Scale
- Small: 6px to 8px for tiny tags or inner elements
- Standard: 12px for compact cards and fields
- Comfortable: 16px to 24px for major cards
- Pill: 9999px for buttons, tags, nav controls

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | Background color only | Main page sections and large bands |
| Surface (Level 1) | Border + soft shadow | Default cards, modules, navigation surfaces |
| Lifted (Level 2) | Slight stronger shadow or glow | Primary CTA, featured cards, hover states |

**Shadow Philosophy**: Proton uses elevation conservatively. Depth should support premium clarity, not spectacle. Soft glows or shadows can lean slightly purple, but should remain clean and controlled.

## 7. Do's and Don'ts

### Do
- Use deep purple as the main structural and emotional anchor
- Reserve serif typography for major brand and mission statements
- Keep cards and controls rounded and refined
- Use light lavender backgrounds to maintain brand atmosphere
- Present multiple products with disciplined consistency
- Make privacy feel empowering and calm, not alarmist
- Use subtle premium gradients where they add clarity or focus

### Don't
- Don't flatten Proton into generic SaaS blue-on-white UI
- Don't overuse serif typography in dense product areas
- Don't switch to black-first text everywhere; dark purple is part of the identity
- Don't make shadows heavy, fuzzy, or startup-glossy
- Don't use sharp-cornered buttons or harsh enterprise table styling
- Don't let supporting accent colors overpower the violet brand core

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Hero stacks, cards single-column, nav condenses |
| Mobile | 480–767px | Product rails stack, footer collapses heavily |
| Tablet | 768–1023px | Two-column product blocks, reduced display sizes |
| Desktop | 1024–1439px | Full nav and ecosystem layout |
| Large Desktop | 1440px+ | Expanded containers and more generous spacing |

### Collapsing Strategy
- Hero display reduces from around 64px to 48px to 34px
- Product cards move from rails/grid to stacked layout
- Dense footer nav becomes accordion-like on smaller screens
- Pills and CTA controls remain touch-friendly and fully rounded

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary Violet: `#6d4aff`
- Deep Purple Text: `#1B143F`
- Dark Background Purple: `#08031F`
- Soft Lavender Background: `#F7F5FF`
- Lavender Panel: `#E2DBFF`
- White Surface: `#ffffff`
- Gray Border: `#e5e7eb`
- Muted Text: `#9ca3af`

### Example Component Prompts
- "Create a privacy-first marketing hero with a pale lavender background, a large Arizona serif headline, Inter body copy, and a pill-shaped violet CTA."
- "Design a product ecosystem card grid with white cards, soft shadows, deep purple headings, and rounded pill buttons."
- "Build a navigation with grouped product links, purple text, a rounded outline secondary action, and one strong filled violet CTA."
- "Create a premium feature section with a serif heading, large whitespace, and soft purple-tinted supporting surfaces."

### Iteration Guide
1. Start with soft lavender and white surfaces
2. Use deep violet for structure, hierarchy, and CTAs
3. Reserve serif display moments for mission and major brand messaging
4. Keep components rounded and polished
5. Ensure the whole page feels like one secure ecosystem, not disconnected feature tiles

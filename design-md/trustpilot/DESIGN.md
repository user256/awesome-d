# Design System Inspiration of Trustpilot

## 1. Visual Theme & Atmosphere

Trustpilot’s design language is trust infrastructure presented with warmth instead of corporate stiffness. It sits somewhere between a consumer marketplace, an editorial discovery experience, and a verification platform. The page feels open, social, and evidence-driven, but it avoids sterile enterprise styling by using creamy neutrals, rounded cards, and playful color-blocked sections.

The site’s strongest visual quality is how it makes structured information feel approachable. Ratings, categories, company tiles, avatars, and recent reviews all appear in repeatable card systems, but the surrounding palette is more expressive than a typical review platform. Green still carries the trust meaning, yet it is supported by coral, mauve, peach, and muted olive tones that make the experience feel human and lived-in.

Typography follows the same pattern. A custom display face gives headings personality and memorability, while Trustpilot Sans carries the dense interface load. The result is clear hierarchy with a mild editorial character: credible, friendly, and consumer-facing.

**Key Characteristics:**
- Trust green as the core semantic accent, supported by warm expressive section colors
- Cream/off-white surfaces instead of stark white-only UI
- Rounded cards, pills, search fields, and review modules
- High density of modular review and category content
- Dark olive-black text rather than pure neutral black
- Friendly review marketplace tone with clear structural rhythm
- Custom display + sans pairing for editorial clarity
- Evidence-first layouts: ratings, avatars, brands, domains, and snippets

## 2. Color Palette & Roles

### Primary
- **Trust Green** (`#00a06a`): Primary trust and review accent, positive states, signature platform color.
- **Deep Green** (`#00552c`): Stronger brand-support dark green for hover or dark emphasis.
- **Fresh Green** (`#57b454`): Positive supportive green, badges, or secondary success treatment.

### Surface & Background
- **Soft Cream** (`#f9f8f5`): Main page background and broad section canvas.
- **Paper White** (`#fffffe`): Card surfaces and elevated content containers.
- **Warm Border** (`#e9e4e0`): Main border, divider, and soft structural outline.
- **Muted Border** (`#dcd6d1`): Secondary separator or outline with slightly deeper presence.

### Text & Neutral Roles
- **Ink Olive** (`#121511`): Primary body and heading text.
- **Soft Ink** (`#111011`): Near-black support text for contrast-heavy areas.
- **Warm Gray** (`#605e56`): Secondary body text and metadata.
- **Muted Taupe** (`#938e89`): Low-emphasis labels and supporting text.
- **Stone Gray** (`#c6c0bb`): Disabled, quiet borders, and muted UI structure.

### Supporting Theme Colors
- **Coral** (`#ed8366`): Warm section accent and highlight background.
- **Clay Coral** (`#d47056`): Deeper coral state or hover-support tone.
- **Plum** (`#67345d`): Editorial accent and supporting thematic section color.
- **Mauve** (`#a15494`): Friendly supporting accent in softer blocks.
- **Teal** (`#42b1a5`): Category or support accent.
- **Olive** (`#85934d`): Alternate themed section accent.

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `Trustpilot Sans`, with fallbacks: `Arial, sans-serif`
- **Display**: `Trustpilot Display`, with fallbacks: `Trustpilot Sans, Arial, sans-serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | Trustpilot Display | 60px | 400 | 0.98 | -1.2px | Friendly, large marketplace headline |
| Section Heading | Trustpilot Display | 44px | 400 | 1.00 | -0.8px | Editorial section title |
| Product/Review Heading | Trustpilot Sans | 28px | 700 | 1.10 | -0.35px | Content block heading |
| Card Title | Trustpilot Sans | 22px | 700 | 1.20 | -0.2px | Review, company, or category card title |
| Body Large | Trustpilot Sans | 18px | 400 | 1.50 | normal | Intro text and summaries |
| Body | Trustpilot Sans | 16px | 400 | 1.55 | normal | Default copy and UI text |
| Small Body | Trustpilot Sans | 14px | 400 | 1.50 | normal | Metadata and labels |
| Eyebrow / Tag | Trustpilot Sans | 12px | 700 | 1.20 | 0.08em | Small tags, labels, and badges |

### Principles
- **Display with personality**: headings should feel human and recognizable, not anonymous SaaS.
- **Dense but readable**: the interface supports lots of listings, so body text must stay highly legible.
- **Review-first hierarchy**: names, ratings, brands, and review excerpts need instant scanning.
- **Warm authority**: typography should communicate credibility without clinical formality.

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#00a06a`
- Text: `#ffffff`
- Radius: full pill (`9999px`)
- Weight: bold
- Hover: deeper green or darker brand state

**Secondary CTA**
- Background: `#fffffe`
- Text: `#121511`
- Border: `1px solid #e9e4e0`
- Radius: pill
- Hover: slightly darker cream or stronger shadow

### Search
- Large rounded search bar is a core homepage component
- Surface: white card-like field
- Shadow: soft layered neutral shadow
- Radius: large pill or softened capsule
- Search CTA is integrated and prominent

### Cards
- Background: `#fffffe`
- Border: subtle warm border
- Radius: 20px typical
- Shadow: soft but visible, often layered rather than dramatic
- Use: categories, reviews, company tiles, report cards, content promos

### Ratings
- Trust green star system is central
- Reviews combine star block, consumer identity, business identity, and excerpt
- Rating modules should feel structured and immediately scannable

### Avatars and Brand Tiles
- Circular or rounded consumer avatar treatment
- Business logos and domains consistently framed
- Visual rhythm matters more than ornamental decoration

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 20px, 24px, 32px, 48px, 64px

### Grid & Container
- Wide marketplace-style container
- Large hero with search and category discovery
- Horizontal carousels and card grids appear repeatedly
- Footer is utilitarian and dense, but still brand-consistent

### Whitespace Philosophy
- **Structured openness**: content density is high, but sections breathe through generous margins and rounded containers
- **Cards as rhythm**: repeated modular cards create the page’s scanning logic
- **Theme panels for variety**: supporting colors give sections personality without breaking coherence

### Border Radius Scale
- Small: 8px to 10px for compact controls
- Standard: 20px for cards
- Large: 32px for feature or search modules
- Pill: 9999px for CTAs, search, rating pills, and chips

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | Cream background only | Main page surfaces and section bands |
| Surface (Level 1) | Border + soft shadow | Default cards, category tiles, review modules |
| Lifted (Level 2) | Stronger layered shadow | Search, promoted cards, interactive hover states |

**Shadow Philosophy**: Trustpilot uses soft, consumer-grade shadows to make dense card systems feel approachable. Shadows are visible enough to separate modules, but should never feel luxury-polished or hard-edged.

## 7. Do's and Don'ts

### Do
- Use green as the main trust signal
- Keep the background warm and slightly creamy rather than sterile white
- Use rounded cards and pills generously
- Make ratings, names, companies, and snippets instantly scannable
- Introduce supporting color blocks for section personality
- Maintain a consumer-friendly, evidence-driven tone

### Don't
- Don't turn the design into generic fintech green-on-white minimalism
- Don't use cold, enterprise-gray text everywhere
- Don't flatten the interface so much that card rhythm disappears
- Don't overuse bright accent colors without structure
- Don't use sharp corners on primary interactive elements
- Don't make typography feel luxury-editorial or overly formal

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Search stacks, cards become single column, nav simplifies |
| Mobile | 480–767px | Review cards stack, carousels become scrollable |
| Tablet | 768–1023px | Two-column grids, moderated hero scale |
| Desktop | 1024–1439px | Full card rails and multi-column sections |
| Large Desktop | 1440px+ | Wider grids and broader themed panels |

### Collapsing Strategy
- Hero heading drops from ~60px to ~44px to ~32px
- Search becomes vertical or compact horizontal depending on width
- Review and category cards stack cleanly
- Carousels shift to single-row horizontal scroll on smaller screens

## 9. Agent Prompt Guide

### Quick Color Reference
- Trust Green: `#00a06a`
- Deep Green: `#00552c`
- Main Background: `#f9f8f5`
- Card Surface: `#fffffe`
- Primary Text: `#121511`
- Secondary Text: `#605e56`
- Muted Text: `#938e89`
- Borders: `#e9e4e0`, `#dcd6d1`
- Theme Accents: `#ed8366`, `#67345d`, `#42b1a5`, `#85934d`

### Example Component Prompts
- "Create a trust marketplace hero with a warm cream background, a display headline, and a large rounded search module with a green CTA."
- "Design a recent review card system with rounded white cards, trust-green ratings, consumer avatar, business identity, and a short review snippet."
- "Build colorful category discovery tiles using cream surfaces plus alternating coral, plum, teal, and olive accent treatments."
- "Create a trustworthy but friendly review platform layout with dense modular cards and clear marketplace scanning hierarchy."

### Iteration Guide
1. Start from warm cream and white surfaces
2. Use green as the semantic trust anchor
3. Support the system with warm accent panels, not just one brand color
4. Keep corners rounded and card rhythm strong
5. Prioritize rating visibility, names, company info, and review excerpts

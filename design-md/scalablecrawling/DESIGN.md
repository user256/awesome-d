# Design System Inspiration of Scalable Crawling

## 1. Visual Theme & Atmosphere

Scalable Crawling presents itself as a technical enterprise SEO crawling service that combines deep technical expertise with cost-effective solutions. The visual system is credibility-focused and professional: deep ocean blue surfaces, bright yellow accents for energy and calls-to-action, confident rounded shapes, and technical interfaces that remove any sense of consumer-grade tools. It feels closer to an enterprise infrastructure provider than to a marketing SaaS product.

The brand voice is "technical authority with accessible pricing." Hero messaging promises enterprise-scale crawling capabilities at approachable price points, while the interface reinforces that promise through clear technical specifications, obvious hierarchy, and surfaces that feel professional rather than intimidating. Accent colors are used with purpose—yellow for primary actions and energy, deep blues for technical credibility, and strategic contrast for different user journeys.

Typography reflects this balance. Headings use a bold display typeface for technical authority, while body copy relies on clean sans-serif for readability. This creates a practical enterprise technical tone: professional, credible, capable, and cost-conscious.

**Key Characteristics:**
- Deep ocean blue brand core used consistently across technical elements and brand identity
- Bright yellow accents for energy, CTAs, and positive user feedback
- Professional rounded geometry on buttons, cards, and interface elements
- Technical enterprise aesthetic with strong credibility signals
- Clean white backgrounds with subtle depth for professional presentation
- Professional dark text for readability with technical precision
- Bold display typography that feels authoritative yet accessible
- Technical specifications and enterprise trust signals as core patterns

## 2. Color Palette & Roles

### Primary Brand Colors
- **Deep Ocean** (`#001d3d`): Core brand color for primary text, headings, and technical credibility
- **Midnight** (`#000814`): Darkest elements for maximum contrast and emphasis
- **Ocean Deep** (`#031427`): Secondary text and UI elements with professional depth
- **Crawler Yellow** (`#ffc300`): Primary CTA, brand accent, and energy moments
- **Yellow Light** (`#ffdb66`): Hover states, highlights, and secondary emphasis

### Supporting Technical Colors
- **Neutral Gray** (`#e6e6e6`): Borders, dividers, and subtle UI edges
- **Pure White** (`#ffffff`): Primary card and content surfaces
- **Technical Border** (`#d1d5db`): Slightly firmer border for cards and inputs
- **Surface Shadow** (`#f8f9fa`): Subtle background variations and depth

### Text & Neutral Roles
- **Primary Text** (`#001d3d`): Main readable text and headings
- **Secondary Text** (`#031427`): Supporting copy and technical specifications
- **Muted Text** (`#64748b`): Helper text, placeholders, and secondary information
- **Technical Gray** (`#94a3b8`): Disabled states and inactive elements

### Semantic State Colors
- **Success State**: Use crawler yellow with enhanced brightness
- **Warning State**: Use yellow light with increased saturation
- **Error State**: Use crawler yellow with red undertones
- **Info State**: Use deep ocean with blue enhancement

## 3. Typography Rules

### Font Family
- **Display / Headings**: `Clash Display`, with fallbacks: `Inter, Helvetica Neue, Arial, sans-serif`
- **Body / UI**: `Satoshi`, with fallbacks: `Inter, Helvetica Neue, Arial, sans-serif`
- **Monospace / Code**: `Fira Code`, with fallbacks: `Monaco, Consolas, monospace`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | Clash Display | 64px | 700 | 1.10 | -0.03em | Big technical promise heading |
| Section Heading | Clash Display | 48px | 700 | 1.10 | -0.03em | High-impact section titles |
| Large Heading | Clash Display | 36px | 600 | 1.20 | -0.02em | Feature and benefit headings |
| Card Title | Clash Display | 24px | 600 | 1.20 | -0.02em | Feature and module headings |
| Body Large | Satoshi | 20px | 400 | 1.60 | normal | Introductory technical copy |
| Body | Satoshi | 16px | 400 | 1.60 | normal | Standard paragraph and UI text |
| Small Body | Satoshi | 14px | 400 | 1.50 | normal | Technical specs, smaller labels |
| Eyebrow / Label | Clash Display | 12px | 700 | 1.30 | 0.08em | Small uppercase category labels |

### Principles
- **Technical authority**: Use bold display typography for credibility and expertise
- **Accessible expertise**: Body copy should feel professional but not overly technical
- **Contrast through scale**: Hierarchy comes mainly from size and space rather than extreme weight jumps
- **Enterprise clarity**: Technical specifications and CTAs should be instantly legible

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#ffc300`
- Text: `#001d3d`
- Radius: 8px (rounded, professional)
- Padding: 12px 20px
- Hover: lighten to `#ffdb66`
- Active: deepen to `#e6c200`
- Shadow: subtle yellow glow on focus

**Secondary CTA**
- Background: transparent
- Text: `#001d3d`
- Border: `2px solid #001d3d`
- Radius: 8px
- Hover: background `rgba(0, 29, 61, 0.05)`

**Technical Badge**
- Background: `rgba(255, 195, 0, 0.1)`
- Text: `#001d3d`
- Border: `1px solid rgba(255, 195, 0, 0.3)`
- Used for pricing, specifications, and technical highlights

### Cards
- Background: `#ffffff`
- Border: `1px solid #e6e6e6`
- Radius: 16px standard
- Shadow: soft and purposeful, never dramatic
- Use: service tiers, technical specifications, features, pricing

### Inputs
- Background: `#ffffff`
- Border: `1px solid #e6e6e6`
- Radius: 8px
- Focus: yellow ring `rgba(255, 195, 0, 0.15)`
- Error: yellow ring with increased intensity
- Placeholder: `#94a3b8`

### Navigation
- Light sticky header with subtle backdrop blur
- Clean logo and organized navigation links
- Primary CTA prominently displayed with yellow background
- Technical dropdown menus for services and resources
- Enterprise-focused information architecture

### Technical & Trust Components
- Technical specification cards with clear metrics
- Pricing tiers with server specifications
- Service comparison tables
- Trust indicators and enterprise credentials
- Technical capability highlights

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px

### Grid & Container
- Marketing container width: 1200px maximum
- Hero often uses two-column layout with technical specifications panel
- Content sections alternate between centered copy and technical card grids
- Feature sections use consistent 3-column layouts for service tiers
- Footer is structured with clear technical and business information

### Whitespace Philosophy
- **Technical clarity**: Give technical specifications room to breathe
- **Credibility pacing**: Alternate feature sections with trust signals and specifications
- **Professional segmentation**: Use background shifts and cards rather than harsh separators

### Border Radius Scale
- Small: 4px for compact UI elements and technical details
- Standard: 8px for buttons, inputs, and interactive elements
- Medium: 12px for mini-cards and small components
- Large: 16px for cards and major containers
- Extra Large: 24px for hero panels and feature modules

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, neutral background | Main page sections and backgrounds |
| Surface (Level 1) | Soft shadow + subtle border | Cards, forms, standard components |
| Lifted (Level 2) | Enhanced shadow + subtle glow | Interactive cards, CTAs, featured items |

**Shadow Philosophy**: Depth is purposeful and professional. Components should feel tactile and technical, with subtle blue-tinted shadows that reinforce the technical credibility. Shadows add lift without feeling flashy or consumer-oriented.

## 7. Technical Specifications Integration

### Technical Data Presentation
- Server specifications clearly displayed (memory, cores, storage)
- Pricing information with technical details
- Performance metrics and capabilities
- Service level agreements and contract terms

### Enterprise Trust Signals
- Technical credibility through specifications
- Clear pricing without hidden complexity
- Professional service level indicators
- Enterprise-focused messaging and positioning

## 8. Do's and Don'ts

### Do
- Use deep ocean blue as the primary brand color for technical credibility
- Reserve yellow for energy, CTAs, and positive technical moments
- Keep surfaces clean and professional
- Use rounded geometry for approachable technical interfaces
- Emphasize technical specifications and enterprise capabilities
- Maintain a professional technical tone even in marketing moments
- Provide clear technical information and pricing transparency

### Don't
- Don't overuse yellow or let it compete with blue brand identity
- Don't make the interface feel overly consumer or casual
- Don't use harsh shadows or dramatic depth effects
- Don't use sharp corners for major components
- Don't make typography feel overly marketing or sales-focused
- Don't let accent colors overshadow the technical blue brand identity
- Don't neglect technical specifications and enterprise credibility

## 9. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Stacked hero, compact buttons, single-column cards |
| Mobile | 480–767px | Footer collapses, card grids stack, nav simplifies |
| Tablet | 768–991px | Two-column feature layouts, reduced headline size |
| Desktop | 992–1279px | Full navigation and multi-column layouts |
| Large Desktop | 1280px+ | Expanded spacing, wider technical sections |

### Collapsing Strategy
- Hero heading reduces from 64px to 48px to 36px
- Button groups wrap early and stack on mobile
- Technical specification cards become single column on smaller screens
- Navigation simplifies to hamburger menu on mobile
- Form layouts stack vertically on smaller screens

## 10. Agent Prompt Guide

### Quick Color Reference
- Primary CTA: `#ffc300`
- CTA Hover: `#ffdb66`
- CTA Active: `#e6c200`
- Primary Text: `#001d3d`
- Secondary Text: `#031427`
- Page Background: `#ffffff`
- Card Background: `#ffffff`
- Borders: `#e6e6e6`, `#d1d5db`
- Technical Badge: `rgba(255, 195, 0, 0.1)`

### Example Component Prompts
- "Create an enterprise SEO hero with white background, a 64px Clash Display headline about technical crawling, supporting copy about server specifications, and a bright yellow pill CTA."
- "Design a technical specification card with white background, 16px radius, subtle border, yellow accent for primary actions, and clear server specs."
- "Build a pricing tier system with clean surfaces, yellow emphasis for recommended plans, and technical specifications for each tier."
- "Create a sticky navigation with clean text links, technical service dropdowns, and one prominent yellow CTA button."
- "Design a technical form with rounded inputs, yellow focus states, clear error handling, and professional spacing for enterprise users."

### Iteration Guide
1. Start from clean white surfaces and deep ocean blue brand identity
2. Use yellow as the main energy source for CTAs and highlights
3. Keep corners rounded and professional
4. Let bold display typography carry the technical authority
5. Reinforce credibility with technical specifications and enterprise signals
6. Ensure all interactive states have clear visual feedback
7. Test technical information clarity and accessibility

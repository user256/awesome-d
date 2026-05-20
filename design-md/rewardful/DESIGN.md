# Design System Inspiration of Rewardful

## 1. Visual Theme & Atmosphere

Rewardful presents itself as a modern SaaS affiliate marketing platform that combines technical credibility with approachable growth marketing. The visual system is conversion-focused and trustworthy: clean blue surfaces, fresh green accents for growth, confident rounded shapes, and professional interfaces that remove any sense of technical intimidation. It feels closer to a modern growth tool than to a complex enterprise platform.

The brand voice is "growth with trust." Hero messaging promises easy affiliate program setup and scalable growth, while the interface reinforces that promise through clear spacing, obvious hierarchy, and surfaces that feel professional rather than overwhelming. Accent colors are used with purpose—blue for primary actions and brand identity, green for success and growth states, and strategic colors for different user journeys.

Typography reflects this balance. Headings use a modern rounded sans-serif for approachability, while body copy relies on clean typography for readability. This creates a practical SaaS marketing tone: professional, modern, trustworthy, and growth-focused.

**Key Characteristics:**
- Trustworthy blue brand core used consistently across primary actions and brand moments
- Fresh green accents for growth, success states, and positive user feedback
- Professional rounded geometry on buttons, cards, and interface elements
- Clean SaaS marketing aesthetic with strong technical credibility
- Light backgrounds with subtle gradients for depth without distraction
- Professional dark text for readability with softened contrast
- Modern rounded typography that feels approachable yet professional
- Integration trust signals (Stripe, Paddle) and social proof as core patterns

## 2. Color Palette & Roles

### Primary Brand Colors
- **Rewardful Blue** (`#3898ec`): Core brand accent for primary CTAs, navigation, and brand identity
- **Light Blue** (`#4da9ff`): Enhanced blue variant for dark mode and hover states
- **Navy Dark** (`#041e39`): Dark text, headings, and high-contrast elements
- **Deep Blue** (`#2895f7`): Secondary blue accent for links and interactive elements

### Growth & Success Colors
- **Growth Green** (`#0fbf95`): Success states, growth metrics, and positive feedback
- **Teal Accent** (`#00d7ae`): Fresh highlights, feature calls, and secondary success
- **Success Green** (`#3cba58`): Confirmation states and completed actions
- **Trust Green** (`#2dd4a0`): Dark mode success and enhanced growth indicators

### Strategic Accent Colors
- **Coral Orange** (`#ff4b0f`): Urgent actions, warnings, and attention states
- **Premium Purple** (`#6941c6`): Enterprise features, upgrades, and premium offerings
- **Warning Gold** (`#ffb400`): Caution states and important notices
- **Danger Red** (`#da2424`): Error states and critical alerts

### Surface & Background Colors
- **Paper White** (`#ffffff`): Primary card and content surfaces (light mode)
- **Light Background** (`#f7fafc`): Main page background and subtle panels (light mode)
- **Neutral Border** (`#e9eef1`): Dividers, subtle outlines, and low-contrast UI edges
- **Soft Border** (`#d1d5db`): Slightly firmer border for cards, inputs, and structured sections

### Dark Mode Surfaces
- **Dark Background** (`#0f172a`): Main page background (dark mode)
- **Surface Dark** (`#1e293b`): Cards and interactive elements (dark mode)
- **Card Dark** (`#334155`): Elevated surfaces and inputs (dark mode)
- **Border Dark** (`#475569`): Subtle borders and dividers (dark mode)

### Text & Neutral Roles
- **Primary Text** (`#101828`): Main readable text and headings (light mode)
- **Secondary Text** (`#5d6c7b`): Supporting copy and metadata (light mode)
- **Muted Text** (`#758696`): Helper text, placeholders, and secondary information
- **Light Text** (`#f8fafc`): Primary text in dark mode
- **Medium Text** (`#cbd5e1`): Secondary text in dark mode
- **Disabled Text** (`#94a3b8`): Inactive states and disabled elements

## 3. Typography Rules

### Font Family
- **Primary Sans / UI**: `Rubik`, with fallbacks: `Inter, Helvetica Neue, Arial, sans-serif`
- **Secondary Sans**: `Roboto`, with fallbacks: `Arial, sans-serif`
- **Monospace / Code**: `Fira Code`, with fallbacks: `Monaco, Consolas, monospace`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Hero Display | Rubik | 64px | 700 | 1.10 | -0.03em | Big growth promise heading |
| Section Heading | Rubik | 48px | 700 | 1.10 | -0.03em | High-impact section titles |
| Large Heading | Rubik | 36px | 600 | 1.20 | -0.02em | Feature and benefit headings |
| Card Title | Rubik | 24px | 600 | 1.20 | -0.02em | Feature and module headings |
| Body Large | Rubik | 20px | 400 | 1.60 | normal | Introductory marketing copy |
| Body | Roboto | 16px | 400 | 1.60 | normal | Standard paragraph and UI text |
| Small Body | Roboto | 14px | 400 | 1.50 | normal | Metadata, smaller labels |
| Eyebrow / Label | Rubik | 12px | 700 | 1.30 | 0.08em | Small uppercase category labels |

### Principles
- **Approachable authority**: Use rounded typography for friendliness while maintaining professional credibility
- **Growth-focused clarity**: Body copy should feel encouraging and actionable, not technical or overwhelming
- **Contrast through scale**: Hierarchy comes mainly from size and space rather than extreme weight jumps
- **Commercial clarity**: CTA and benefit text should be instantly legible and conversion-focused

## 4. Component Stylings

### Buttons
**Primary CTA**
- Background: `#3898ec`
- Text: `#ffffff`
- Radius: 8px (rounded, not pill)
- Padding: 12px 20px
- Hover: lighten to `#4da9ff`
- Active: deepen to `#2895f7`
- Shadow: subtle blue glow on focus

**Secondary CTA**
- Background: transparent
- Text: `#3898ec`
- Border: `2px solid #3898ec`
- Radius: 8px
- Hover: background `rgba(56, 152, 236, 0.1)`

**Success/Growth CTA**
- Background: `#0fbf95`
- Text: `#ffffff`
- Used for positive actions and growth features

### Cards
- Background: `#ffffff` (light mode) / `#1e293b` (dark mode)
- Border: `1px solid #e9eef1` (light) / `1px solid #334155` (dark)
- Radius: 16px standard
- Shadow: soft and purposeful, never dramatic
- Use: features, integrations, testimonials, pricing tiers

### Inputs
- Background: `#ffffff` (light) / `#334155` (dark)
- Border: `1px solid #d1d5db` (light) / `1px solid #475569` (dark)
- Radius: 8px
- Focus: blue ring `rgba(56, 152, 236, 0.15)`
- Error: coral ring `rgba(255, 75, 15, 0.15)`
- Placeholder: `#758696` (light) / `#94a3b8` (dark)

### Navigation
- Light sticky header with subtle backdrop blur
- Clean logo and organized navigation links
- Primary CTA prominently displayed
- Dropdown menus for products and resources
- Dark mode toggle option

### Trust & Integration Components
- Integration badges (Stripe, Paddle) with clean presentation
- Review cards and testimonial panels
- Trust metrics and social proof indicators
- Feature comparison tables
- Status indicators and progress markers

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Practical scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px

### Grid & Container
- Marketing container width: 1200px maximum
- Hero often uses two-column layout with visual panel
- Content sections alternate between centered copy and card grids
- Feature sections use consistent 3-column layouts
- Footer is structured with clear information hierarchy

### Whitespace Philosophy
- **Clarity over density**: Give growth messaging room to breathe
- **Trust pacing**: Alternate feature sections with social proof and integration highlights
- **Soft segmentation**: Use background shifts and cards rather than harsh separators

### Border Radius Scale
- Small: 4px for compact UI elements and details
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

**Shadow Philosophy**: Depth is purposeful and professional. Components should feel tactile and modern, with subtle blue-tinted shadows that reinforce the brand color. Shadows add lift without feeling heavy or dramatic.

## 7. Dark Mode Considerations

### Dark Mode Adaptations
- Enhanced color brightness for better contrast on dark backgrounds
- Deeper shadows with subtle glow effects
- Warmer neutrals to reduce eye strain
- Blue primary color brightened to `#4da9ff`
- Green accents enhanced to `#2dd4a0`
- Maintained brand identity while optimizing for dark viewing

### Dark Mode Specific Rules
- Use deeper shadows for more pronounced depth
- Add subtle glow effects to interactive elements
- Maintain consistent spacing and layout structure
- Ensure all interactive states have clear visual feedback
- Test contrast ratios for accessibility compliance

## 8. Do's and Don'ts

### Do
- Use blue consistently as the primary brand color
- Reserve green for growth, success, and positive user feedback
- Keep surfaces clean and professional
- Use rounded geometry generously across components
- Emphasize trust with integration badges and social proof
- Maintain a professional SaaS tone even in marketing moments
- Provide clear visual feedback for all interactive states

### Don't
- Don't overuse green or let it compete with blue brand identity
- Don't make the interface feel overly playful or casual
- Don't use harsh shadows or dramatic depth effects
- Don't use sharp corners for major components
- Don't make typography feel overly technical or enterprise-heavy
- Don't let accent colors overshadow the core blue brand identity
- Don't neglect dark mode optimization

## 9. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Small Mobile | <480px | Stacked hero, compact buttons, single-column cards |
| Mobile | 480–767px | Footer collapses, card grids stack, nav simplifies |
| Tablet | 768–991px | Two-column feature layouts, reduced headline size |
| Desktop | 992–1279px | Full navigation and multi-column layouts |
| Large Desktop | 1280px+ | Expanded spacing, wider feature sections |

### Collapsing Strategy
- Hero heading reduces from 64px to 48px to 36px
- Button groups wrap early and stack on mobile
- Feature cards become single column on smaller screens
- Navigation simplifies to hamburger menu on mobile
- Form layouts stack vertically on smaller screens

## 10. Agent Prompt Guide

### Quick Color Reference
- Primary CTA: `#3898ec`
- CTA Hover: `#4da9ff`
- CTA Active: `#2895f7`
- Success/Growth: `#0fbf95`
- Page Background: `#f7fafc`
- Card Background: `#ffffff`
- Primary Text: `#101828`
- Secondary Text: `#5d6c7b`
- Muted Text: `#758696`
- Borders: `#e9eef1`, `#d1d5db`

### Dark Mode Quick Reference
- Dark Background: `#0f172a`
- Card Dark: `#1e293b`
- Input Dark: `#334155`
- Primary Blue (enhanced): `#4da9ff`
- Success Green (enhanced): `#2dd4a0`

### Example Component Prompts
- "Create a SaaS affiliate hero with a light background, a 64px Rubik headline about growth, supporting copy about easy setup, and a blue primary CTA button."
- "Design a feature card with white background, 16px radius, subtle border, blue accent for primary actions, and integration trust badges."
- "Build a pricing tier system with clean surfaces, blue emphasis for recommended plans, and green success indicators for included features."
- "Create a sticky navigation with clean text links, integration trust signals, and one prominent blue CTA button."
- "Design a form with rounded inputs, blue focus states, clear error handling with coral accents, and professional spacing."

### Iteration Guide
1. Start from light neutral surfaces and clean blue brand identity
2. Use blue as the main brand energy source, green for growth moments
3. Keep corners rounded and approachable
4. Let modern rounded typography carry the growth marketing voice
5. Reinforce trust with integration badges, testimonials, and social proof
6. Ensure dark mode maintains brand identity with enhanced contrast
7. Test all interactive states for clear visual feedback

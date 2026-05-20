# Design System Inspiration of Master of Malt (MoM)

## 1. Visual Theme & Atmosphere

Master of Malt’s public site reads as a premium spirits retailer with a split personality that works: **dark, cinematic marketing bands** (deep navy hero panels) alternate with **light, catalogue-clean content** on warm off-white. The brand leans on **teal–blue depth** for trust and “cellar” atmosphere, **whisky gold** for commerce-critical actions (buy, offers), and **forest green / red** for stock and urgency states inherited from product logic. Typography is unapologetically utilitarian — **Roboto** for body and **Roboto Condensed** for condensed headings — which keeps dense product data scannable while letting photography and bottle labels carry emotion.

Editorial sections (for example blog teasers) use **full-bleed imagery** with a restrained hover lift: a single soft black shadow on hover rather than heavy chrome. Secondary text actions use **outline treatments**: near-black border on a whisper of black fill, animating to a slightly stronger wash on hover — confident but not loud.

**Key Characteristics:**
- **Hero / marketing dark**: solid `#0B0E1D` (near-black navy) behind immersive photography
- **Brand teal** (`hsl(207, 57%, 15%)` ≈ `#10283c`): primary brand anchor, buttons, chrome
- **Link teal** (`hsl(196, 63%, 28%)` ≈ `#1a5c74`): interactive text and emphasis
- **Whisky gold** (`hsl(34, 35%, 49%)` ≈ `#a88251`) and **buy gold** (`hsl(43, 94%, 60%)` ≈ `#f8c239`): warmth, promotions, primary “add to cart” energy
- **Roboto + Roboto Condensed**: functional pair; condensed for display density
- **Warm neutrals**: page greys around `hsl(0, 4%, 95%)` / `hsl(0, 8%, 97%)` for paper-like backgrounds
- **Flat section rules**: hairline dividers at `#e6e6e6` scale, often centered at partial width for editorial rhythm

## 2. Color Palette & Roles

Values below include **hex approximations** derived from the site’s documented HSL design tokens and explicit hex usage in exported markup.

### Brand & Depth
- **Marketing Navy** (`#0B0E1D`): Full-bleed hero and dark editorial bands
- **Brand Teal** (`#10283c`): `hsl(207, 57%, 15%)` — primary surfaces, default button fill context
- **Brand Teal Deep** (`#081b2a`): `hsl(206, 65%, 10%)` — darker brand shade, hover deepening
- **Link / Teal Blue** (`#1a5c74`): `hsl(196, 63%, 28%)` — text links, secondary brand emphasis

### Gold & Commerce
- **Spirit Gold** (`#a88251`): `hsl(34, 35%, 49%)` — accent, whisky association
- **Buy Gold** (`#f8c239`): `hsl(43, 94%, 60%)` — primary purchase CTA fill
- **Buy Gold Hover** (`#eeac20`): `hsl(41, 86%, 53%)`
- **Buy Gold Active** (`#ea9400`): `hsl(38, 100%, 46%)`
- **Display Yellow** (`#efbf48`): `hsl(43, 84%, 61%)` — highlights, badges
- **Light Yellow** (`#f1cb68`): `hsl(43, 84%, 68%)` — soft highlight backgrounds

### Neutrals & Text
- **Ink Black** (`#00080e`): `hsl(204, 88%, 3%)` — near-black for primary type on light
- **Warm Grey BG** (`#f2f1f1`): `hsl(0, 4%, 95%)`
- **Light Grey BG** (`#f7f6f6`): `hsl(0, 8%, 97%)`
- **Divider** (`#e6e6e6`): Hairlines and separators (`rgba(230,230,230,1)` in exports)
- **Border Strong** (`#333333`): Outline buttons, sharp UI frames
- **Body Grey** (`#565656` – `#7d7d7d`): Secondary copy on marketing snippets

### Product & Status (from token names)
- **MoM Green** (`#1e7a1e`): `hsl(120, 60%, 30%)` — in stock / positive availability
- **MoM Green Hover** (`#196619`): `hsl(120, 60%, 25%)`
- **Lighter Green** (`#74e076`): `hsl(121, 64%, 67%)` — soft success accents
- **Warehouse Red** (`#840f00`): `hsl(7, 100%, 26%)` — out of stock / urgency
- **Dark Brown** (`#382a04`): `hsl(44, 84%, 12%)` — deep warm earth for contrast blocks

### Primary Button (documented)
- **Primary hover background**: `#091c2a`
- **Primary text**: `#ffffff`
- **Primary border**: `#10283c`

## 3. Typography Rules

### Font Family
- **Body / UI**: `Roboto`, `Helvetica`, `Arial`, sans-serif
- **Heading (condensed)**: `Roboto Condensed`, `Arial Narrow`, `sans-serif` — use for titles, nav density, promotional headlines
- **Fallback stack in exports**: `Roboto` with metric-adjusted Arial fallbacks for CLS control

### Hierarchy

| Role | Font | Size (typical) | Weight | Line Height | Notes |
|------|------|----------------|--------|-------------|-------|
| Display / Hero | Roboto Condensed | 2.5rem – 3rem | 600 – 700 | tight | Marketing headlines on dark bands |
| Section Title | Roboto Condensed | 1.5rem – 2rem | 600 | 1.2 | Category / blog section headers |
| Card Title | Roboto or Condensed | 1rem – 1.125rem | 600 | 1.3 | Product or article titles |
| Body | Roboto | 1rem (16px) | 400 | 1.5 – 1.6 | Descriptions, policies, long copy |
| UI Label | Roboto | 0.875rem | 500 | 1.25 | Buttons, chips |
| Caption | Roboto | 0.75rem – 0.8125rem | 400 | 1.4 | Legal, metadata |
| Price / SKU | Roboto | 0.875rem – 1rem | 500 – 600 | 1.2 | Consider tabular nums if available |

### Principles
- **Condensed for impact, Roboto for reading**: Do not set long paragraphs in Condensed
- **Weight contrast**: Marketing uses semibold/bold; product grids use regular with selective semibold for titles
- **Retail clarity over flair**: Avoid decorative serifs for core UI; let bottle photography supply character

## 4. Component Stylings

### Buttons

**Primary (teal / brand)**
- Background: brand teal (`#10283c`)
- Text: `#ffffff`
- Border: `#10283c`
- Hover: background `#091c2a`, text on light hover states per token (`#10283c` foreground on special cases — follow product implementation)

**Buy / Gold CTA**
- Background: buy gold (`#f8c239`)
- Hover: `#eeac20`, Active: `#ea9400`
- Text: dark brown or near-black for contrast

**Outline / Ghost (editorial)**
- Background: `rgba(0,0,0,0.01)` (~1% black wash)
- Text: `#000000`
- Border: `2px solid #333333`
- Radius: `2px` (`rounded-sm` in source)
- Padding: ~`0.5rem 0.625rem` vertical, horizontal comfortable for label length
- Hover: background ~`rgba(0,0,0,0.12)`
- Use: “More on our blog”, secondary navigation to editorial

### Cards & Content Tiles
- Image-led cards: fixed aspect hero thumbnails (e.g. 500×300), `object-cover`, full width of cell
- Hover: `box-shadow: 0 1px 7px 0 rgba(0,0,0,0.3)` — subtle lift, no scale gimmick
- Group as grid with consistent gutter; typography uses `font-body` scale

### Dividers
- Height: `2px` band optional; or `1px` hairline
- Color: `#e6e6e6`
- Width: often sub-full (e.g. 90% centered) for editorial separation between blog and footer content

### Navigation (typical e-commerce)
- Sticky header on light background with subtle border
- Condensed or bold Roboto for categories; body weight for account/cart

### Third-party chrome (chat widgets)
- Widgets may inject their own blues (e.g. `#427fe1`) — treat as non-brand unless harmonized

## 5. Layout Principles

### Spacing System
- Tailwind-style spacing visible in export: `8`, `12`, `16`, `24`, `32`, `48` px steps for section margins (e.g. `mt-8`, `mt-12`, `mt-32`, `mt-48`)
- Blog bands: generous vertical padding between grid and CTA (`margin-top: 32px` on CTA block)

### Grid & Container
- Content sections: max-width containers with horizontal padding
- Blog teasers: multi-column grid collapsing to single column on small viewports
- Hero: full-width dark panel with background image under overlay color `#0B0E1D`

### Whitespace Philosophy
- **Catalogue discipline**: Product and editorial grids align to strict columns; whitespace signals quality rather than clutter
- **Alternation**: Dark storytelling vs light reading sections creates rhythm without extra ornament

### Border Radius Scale
- `2px` (`rounded-sm`): outline buttons, crisp retail controls
- `4px` – `6px`: inputs, inner cards where used
- Imagery: usually sharp or minimally rounded depending on component

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | No shadow | Default product rows, text |
| Hover tile | `0 1px 7px rgba(0,0,0,0.3)` | Blog / promo image cards |
| Focus | High-contrast outline or border | Accessibility for keyboard users |

**Shadow Philosophy**: MoM keeps elevation **photographic** — shadows are neutral black, low blur, small vertical offset — so product photography remains the hero. Avoid purple or tinted ecommerce shadows; depth is literal, not brand-glow.

## 7. Do's and Don'ts

### Do
- Use **Roboto Condensed** for marketing headlines and tight UI headers
- Pair **dark navy bands** (`#0B0E1D`) with high-quality spirit photography
- Use **gold CTAs** for revenue-critical actions; **teal** for brand-primary navigation actions
- Keep **hairline dividers** light (`#e6e6e6`) between editorial sections
- Respect **stock state colors** (greens / warehouse red) for trust in inventory UX

### Don't
- Don’t use gold for long body text — contrast and readability suffer
- Don’t replace Roboto with a display serif across the whole store UI; it fights SKU density
- Don’t use heavy multi-layer shadows on product tiles — photography already competes for attention
- Don’t mix unrelated bright blues (widget defaults) into core brand CTAs without intentional design pass

## 8. Responsive Behavior

### Breakpoints (typical stack)
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <640px | Single-column blog grid; stacked CTAs |
| Tablet | 640–1024px | 2-column cards |
| Desktop | >1024px | Full multi-column merchandising |

### Touch Targets
- Buttons: minimum comfortable padding (`py-2.5` class pattern in export)
- Image cards: full-cell tap targets for article links

### Image Behavior
- Lazy-loaded thumbnails with explicit `width` / `height` to reduce CLS
- `object-cover` + `object-center` for consistent crops

## 9. Agent Prompt Guide

### Quick Color Reference
- Marketing dark: `#0B0E1D`
- Brand teal: `#10283c`
- Brand deeper / hover: `#081b2a`, `#091c2a`
- Links: `#1a5c74`
- Buy CTA: `#f8c239` (hover `#eeac20`, active `#ea9400`)
- Spirit gold accent: `#a88251`
- Page background: `#f7f6f6` / `#f2f1f1`
- Divider: `#e6e6e6`
- Outline button border: `#333333`

### Typography Quick Reference
- Body: Roboto 16px regular
- Headlines: Roboto Condensed semibold/bold, tight line-height

### Example Component Prompts
- "Hero: full-width background image with `linear-gradient` overlay using `#0B0E1D`. Headline in Roboto Condensed 2.5rem semibold, white text. Subcopy in Roboto 1rem, rgba white 0.85."
- "Outline button: `border: 2px solid #333333`, `background: rgba(0,0,0,0.01)`, `color: #000`, `border-radius: 2px`, hover `background: rgba(0,0,0,0.12)`."
- "Blog card grid: three columns; each card image `h-[300px] w-full object-cover`; on hover apply `box-shadow: 0 1px 7px rgba(0,0,0,0.3)`; title uses `font-body` 1rem semibold."
- "Primary nav CTA: fill `#10283c`, text white, hover `#091c2a`. Separate ‘Buy’ pill using `#f8c239` with dark text."

### Iteration Guide
1. Start from **teal + gold** — they encode trust and purchase intent for this brand
2. Use **#0B0E1D** only for immersive bands, not entire checkout flows
3. Keep **Roboto** for anything over two lines of text
4. Prefer **neutral shadows** on merchandising; reserve stronger contrast for hover only
5. Align spacing to **8px grid** and Tailwind-like steps seen in production classes

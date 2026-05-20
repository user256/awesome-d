# Design System Inspiration of Indexing Insight API Docs

## 1. Visual Theme & Atmosphere

The Indexing Insight API documentation (`docs.indexinginsight.com`) is a developer-first reference site built on a modern doc platform (Apifox-style UI). The default experience is **dark theme** with a **green accent** (`data-theme=dark`, `data-accent-color=green`). The atmosphere is calm, technical, and trustworthy: charcoal-violet surfaces, soft gray prose, and teal-green interaction color that signals “go / active / success” without neon fintech glare.

Layout follows the standard API-doc pattern: persistent left sidebar for navigation, top bar with product title and search (`Ctrl+K`), centered article column with markdown body, and a right “On this page” anchor rail. Code samples use **GitHub Dark** syntax highlighting; HTTP methods appear as compact green pills (e.g. `GET`).

**Key Characteristics:**

- Dark shell: fills `#191a23`–`#1e1f2a` with body `#1a1922`
- Brand green primary base `#029e74` with deep green scale for hovers and badges
- Inter-forward sans stack for UI and documentation prose
- Sidebar tree with active item highlighted in primary green
- GitHub-dark code blocks (`#c9d1d9` base) in rounded 8px containers
- Three-column doc chrome: nav · content · in-page TOC
- Subtle borders from fill-5 (`#2a2c3a`) rather than harsh lines

## 2. Color Palette & Roles

### Primary & Brand (green accent, dark theme)

- **Primary Base** (`#029e74`): Links, active nav, primary buttons, brand accent.
- **Primary 5** (`#08795d`): Active/pressed primary states.
- **Primary 7** (`#55b28e` / `#35b190`): Hover lightening on primary controls.
- **Primary 1** (`#162a2d`): Deep green tinted backgrounds (selected ranges, subtle fills).
- **Primary 10** (`#b8e4d8`): Lightest green tint for soft highlights.

### HTTP / Semantic Green (method badges)

- **Green 1** (`#192c2c`): `GET` badge background (`bg-green-1`).
- **Green 6** (`#17b26a`): `GET` badge text (`text-green-6`).

### Surface & Background

- **Fill 1** (`#191a23`): Deepest app background / sidebar base.
- **Fill 2** (`#1b1d26`): Popovers, elevated panels.
- **Fill 3** (`#1e1f2a`): Secondary panels.
- **Body Background** (`#1a1922`): Main reading canvas.
- **Fill 5** (`#2a2c3a`): Default borders (`--ui-border-color-base`).
- **Fill 6–9**: Progressively lighter borders and disabled chrome.

### Text & Neutral Roles

- **Text Primary** (`#c2cad1`): Body and UI copy (`--ui-text-color`).
- **Text Secondary** (`#72767a`): Sidebar labels, metadata, table headers.
- **GitHub HLJS Base** (`#c9d1d9`): Default code foreground on dark blocks.
- **White** (`#ffffff`): Headings emphasis, active menu text on green selection.

### Structural

- **Border Base**: `var(--ui-fill-5)` → `#2a2c3a`
- **Item Hover**: `--ui-item-hover-bg` (subtle lift on sidebar rows)
- **Markdown Card Shadow** (dark): `0 2px 10px -2px rgba(0,0,0,.08), 0 4px 16px -1px rgba(0,0,0,.08)`

## 3. Typography Rules

### Font Family

- **UI / Docs**: `Inter`, with system fallbacks: `-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif`.
- **Code**: `ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace`.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Notes |
|------|------|------|--------|-------------|-------|
| Page title | Inter | ~28–32px | 600–700 | tight | Article H1, e.g. “Getting Started” |
| Section H2 | Inter | ~22px (`--ui-font-size-2xl`) | 600 | snug | Major doc sections |
| Sidebar category | Inter | 14–16px | 400 | — | Guides, Clients, References (title case) |
| Sidebar link | Inter | 14px | 400–500 | — | Muted; selected uses primary-base on primary-1 |
| Body | Inter | 14–16px | 400 | 1.6 | `#c2cad1` on dark |
| Code inline | Mono | 13px | 400 | — | In paragraphs |
| Code block | Mono | 13px | 400 | 1.5 | GitHub Dark theme |
| Method pill | Inter | ~8.8px (`0.55rem`) | 700 | 11px | `GET` / HTTP verb chips |

### Principles

- **Readable gray, not pure white walls**: Long-form API copy uses soft gray to reduce eye strain.
- **Monospace only for machine data**: Endpoints, JSON, and `v1` paths stay in mono.
- **Hierarchy via weight and size**, not serif display faces.

## 4. Component Stylings

### Buttons

**Primary**

- Background: `#029e74` (`--ui-primary-base`)
- Text: high-contrast light (`--ui-btn-primary-color` / legacy text on bg)
- Radius: 8px base (`--ui-border-radius-base`)
- Hover: `--ui-primary-7`; Active: `--ui-primary-5`

**Ghost / secondary**

- Transparent or fill-3 background; border `fill-5`; text secondary gray → white on hover.

### Sidebar & Doc Chrome

**Left sidebar (~400px sticky on desktop)**

- Brand: logo + “Indexing Insight API” at top (`p-5`).
- Search input under brand (36px, 10px radius, `Ctrl+K`).
- Tree: Getting Started (leaf) → categories **Guides**, **Clients**, **References** (expand/collapse with chevron).

**Sidebar item states**

- Default link: muted gray, `7px 12px` padding, 10px radius.
- **Selected doc**: `#162a2d` background + `#029e74` text (primary-1 / primary-base), not solid green fill.
- Endpoint links: `GET` pill (`#192c2c` / `#17b26a`) before label.

**Main column**

- Toolbar: Copy Page, Clone, Export, theme toggle (right-aligned).
- Article + **On this page** TOC (`300px` sticky, visible from ~960px+).
- Footer: Modified date + Next doc card; bottom bar “Built with Apifox”.

### Cards & Alerts

- Markdown link cards with soft shadow; stronger shadow on hover.
- Alert variants map to UI tokens: info, success, warning, error (green success aligns with brand).

### Code Blocks

- Container: 8px radius, dark panel, copy icon top-right on hover.
- Theme: `theme-github-dark`, text `#c9d1d9`.
- Padding: 16px; horizontal scroll for long lines.

### Tables (journey / reference)

- Header row uppercase, secondary gray, bottom border fill-5.
- Row dividers at low contrast (`divide-white/5` equivalent).

## 5. Layout Principles

### Spacing System

- Platform uses 4px-based spacing (Tailwind-style `px-6`, `py-4`, section `py-12`–`py-32` in marketing-like blocks; docs use tighter rhythm).
- Sidebar item padding ~8–12px; article `px-6` container.

### Grid & Container

- Centered doc shell `max-w-[1560px]`; split pane: **sidebar 400px** + flexible main.
- Article row: content `flex-1` + TOC `w-[300px]` when container ≥ 960px.
- Collapsed sidebar ~80px (`--ui-menu-collapsed-width`) when collapsed.

### Whitespace Philosophy

- **Docs density**: More compact than marketing landings; prioritize scanability of endpoints and lists.
- **Breathing room in hero articles**: First-screen title + lead paragraph before requirements lists.

### Border Radius Scale

- **SM**: 6px
- **Base**: 8px (inputs, code blocks, buttons)
- **LG**: 10px
- **Pills**: full radius for badges and search chips

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | Fill-1/2 background only | Page shell, sidebar |
| Border | 1px fill-5 | Nav separation, table rules |
| Card | Soft black shadow | Markdown cards, popovers |
| Hover card | Stronger shadow | Linked doc cards |

**Shadow Philosophy**: Shadows stay low-contrast on dark (`rgba(0,0,0,0.08–0.16)`). Depth is primarily surface stepping (fill-1 → fill-3), not heavy drop shadows.

## 7. Do's and Don'ts

### Do

- Default to dark theme with green accent for Indexing Insight API docs.
- Use primary green for links, active sidebar, and primary actions.
- Present endpoints with mono font and method pills (`GET` in green-1/green-6).
- Keep code blocks on GitHub Dark with copy affordance.
- Surface API version (`v1`) and base URL prominently in Getting Started.

### Don't

- Don’t switch to light theme without explicit reason—it breaks the captured brand context.
- Don’t use red/green stock colors for branding; green is brand, red reserved for errors.
- Don’t replace Inter/system stack with serif marketing fonts in the doc chrome.
- Don’t hide sidebar navigation on desktop—docs are wayfinding-first.
- Don’t omit compliance/support copy (subscription requirements, support email).

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <768px | Sidebar collapses / drawer; search remains in header |
| Desktop | 1024px+ | Full three-column doc layout |

### Collapsing Strategy

- Sidebar tree scrolls independently.
- Tables (`overflow-x-auto`) on narrow viewports.
- Top navbar condenses secondary actions.

## 9. Agent Prompt Guide

### Quick Color Reference

- Page background: `#1a1922` / `#191a23`
- Primary green: `#029e74`
- Text: `#c2cad1`
- Muted: `#72767a`
- Border: `#2a2c3a`
- GET badge: bg `#192c2c`, text `#17b26a`

### Example Component Prompts

- “Build a dark API doc layout with left sidebar (fill-1), Inter 14px nav links in #72767a, active item #029e74 background, and a GET pill in green-1/green-6.”
- “Create a Getting Started article on #1a1922 with H1 in white, body #c2cad1, mono base URL, and GitHub-dark code block at 8px radius with copy button.”
- “Design a top doc navbar with product title ‘Indexing Insight API’, search field showing Ctrl+K, and primary green CTA.”

### Iteration Guide

1. Set dark fills and body background.
2. Apply green accent to links, active nav, and primary buttons.
3. Add sidebar + article + TOC structure.
4. Style code blocks and HTTP method chips.
5. Close with footer/support line and “Built with” doc platform attribution.

# GTM Engineering — Lovable Handoff

This is a developer handoff package for the **GTM Engineering** newsletter landing page. The reference design is `Wireframe-standalone.html` in this folder — a fully self-contained HTML file that renders identically offline.

---

## How to use this with Lovable

1. **Upload `Wireframe-standalone.html`** to a public URL (Vercel, Netlify Drop, GitHub Pages — any static host).
2. **Open Lovable** and start a new project.
3. **Paste this prompt** (replace the URL):

> Build a marketing site that exactly matches the design at `[Wireframe-standalone.html](https://github.com/gtmengineer1/gtme-ai-landing-page/Wireframe-standalone.html)`. It's a newsletter landing page for GTM Engineering. Use the design tokens, typography scale, and component inventory in this README. Use Substack's embed for the email capture. Reproduce the inline diagrams as React components — do not screenshot them.

4. **Attach this file** (`README.md`) and/or paste the relevant sections (Tokens, Typography, Components) into the Lovable chat.

---

## Stack recommendation

- **Framework:** Next.js (App Router) or Vite + React
- **Styling:** Tailwind CSS — all tokens map cleanly to Tailwind config
- **Fonts:** Google Fonts (`Space Grotesk`, `Kalam`, `JetBrains Mono`)
- **Email capture:** Substack embed iframe at `https://newsletter.gtmengineering.ai/embed`
- **Animations:** Framer Motion for the architecture diagram and adoption chart reveal

---

## Design Tokens

### Colors

| Token | Hex | Usage |
|---|---|---|
| `ink` | `#1a1a1a` | Primary text, borders, dark surfaces |
| `ink-soft` | `#555555` | Secondary text, captions |
| `ink-light` | `#999999` | Tertiary text, dim labels |
| `paper` | `#fafaf7` | Page background, card surfaces |
| `accent` | `#86efac` | Highlight color (mint green) — used SPARINGLY for one signature moment per section |
| `claude-tint` | `#fef3eb` | Architecture diagram — Claude card background |
| `claude-chip` | `#b8553a` | Architecture diagram — Claude accent (warm rust) |

**Accent rule:** the mint green appears at most once per section as a highlighter swipe behind a single phrase. Do not use it for buttons, links, or chrome.

### Typography

```css
--font-display: "Space Grotesk", system-ui, sans-serif;  /* h1, h2 */
--font-body:    system-ui, -apple-system, sans-serif;     /* body */
--font-script:  "Kalam", cursive;                         /* signature highlight */
--font-mono:    ui-monospace, "JetBrains Mono", Menlo, monospace;
```

### Type scale

| Use | Size | Weight | Line height | Letter-spacing |
|---|---|---|---|---|
| Hero h1 | 52px | 600 | 1.08 | -1.6 |
| Section h2 | 60px | 600 | 1.08 | -2.0 |
| Sub headline | 21px | 400 | 1.5 | 0 |
| Card title | 22px | 700 | 1.15 | -0.3 |
| Body | 16px | 400 | 1.5 | 0 |
| Eyebrow / kicker | 11–12px | 600–700 | 1.4 | 1.0 (uppercase) |
| Code / chip label | 11–12.5px | 600 | 1.4 | 0.4 |

### Spacing

Page uses an 8px base scale. Common values: 8, 12, 16, 22, 28, 36, 48, 56, 72.

- **Page max-width:** 1200px
- **Page horizontal padding:** 48px desktop, 24px tablet, 16px mobile
- **Section vertical padding:** 72px top / 56px bottom on desktop

### Borders & shadows

- Standard card: `1.3px solid #1a1a1a` + `border-radius: 8px`
- Card shadow (signature): `0 4px 0 #1a1a1a` (hard offset, no blur — paper-cut feel)
- Diagram nodes: `2.5px solid #1a1a1a` + `0 6px 0 #1a1a1a`

### Background pattern

A subtle dot grid is used inside cards to suggest engineering blueprint paper:

```css
background-image: radial-gradient(circle, rgba(0,0,0,0.08) 1px, transparent 1px);
background-size: 14px 14px;
```

Use a finer variant (8px spacing, 0.5px dot) for inner regions.

---

## Page Structure

The page is a single-column scroll, in this order:

1. **Header / Nav** — logo left, links right (Job Board, AI Run Club, About, Subscribe)
2. **Hero** — h1 + subhead + Substack embed (left); GTM AI Maturity chart (right)
3. **Read by** — logo wall (Northwind, acme/&, Ridgeline, Olen·, etc — placeholders)
4. **Workflow diagram** — vertical flow: Trigger → 3 categories with sub-items → Issue → Ship
5. **Architecture diagram** — animated 3-layer system (Data → AI → Output) with Clay + Claude
6. **Coming Soon** — 4 cards (Prompt Library, Skill Repo, Tools, Workflows) each with 2 child cards
7. **Archive** — list of past issues
8. **Author** — headshot + bio + company logos (Acquia, Snyk, Chainguard, Clay)
9. **CTA + Footer** — final subscribe block

---

## Component Inventory

### Nav
- Sticky-style header bar, 1px bottom border in `ink`
- Logo: text wordmark `gtm/engineering` (Space Grotesk 600, with mint slash)
- Links: 14px medium ink; `Subscribe` is a black pill button with white text

### Hero
- 2-column grid (1fr 1fr), 48px gap
- Left: h1 (52px Space Grotesk 600) → subhead (21px ink-soft) → Substack iframe (480×150)
- Right: chart card stretched to match left column height (~372px tall)
- One word in h1 gets the mint highlighter swipe (e.g. "GTM Engineering")

### Substack embed
```html
<iframe
  src="https://newsletter.gtmengineering.ai/embed"
  width="480" height="150"
  style="border:none; background: var(--paper); display:block; max-width:100%;"
></iframe>
```

### Adoption chart
A line chart on a dot-grid background. 4 stages plotted on an exponential curve:
1. **DATA** (Clay, 1st party) — t=0.06
2. **AI** (Claude, Code, Skills) — t=0.34
3. **AUTOMATION** (Workflows) — t=0.60
4. **AGENTIC** (Orchestration) — t=0.86

Numbered chips at each point; axes labeled `EFFICIENCY` (Y) and `AI NATIVE →` (X), with `LOW`/`HIGH` and `BASIC`/`ADVANCED` tick labels in mono. Chart title: `GTM AI Maturity`.

### Workflow diagram
Vertical stack on dot-grid background:
- **Trigger** card: "Friday 9am ET / every week, on the dot" (mint accent)
- **3 Topic cards** in a row: GTM Engineering, Workflows, AI Skills, Jobs (4 actually — colored chips)
- **Sub-item chips** hang under Workflows + AI Skills
- L-bracket SVG connectors join parents to children
- Down-cables converge into:
- **Issue** card: "Click for example"
- **Ship** card: "Upgraded Systems / AI Ready" (dark fill)

### Architecture diagram
A 3-layer animated system:
- **Layer 01 — Data** (left band): Clay Tables, Lead Scoring, Account Tier
- **Layer 02 — AI** (center): Prompt 1, Prompt 2 → Claude hero card → outputs. MCP "live" cable connects Claude back to Clay with animated packets.
- **Layer 03 — Output**: Account Brief, Gmail Draft (READY pill)
- All cards are 2.5px black-bordered with hard-offset shadows
- Cables are SVG paths drawn in sequence (timeline below)

Animation timeline (in seconds):
```
0.0  Layer 01 + data cards
2.4  Cables Data → AI
3.6  Layer 02 band
5.6  Layer 03 band
6.0  Prompts slide in
6.8  Claude card drops with glow
7.4  Prompt → Claude cables draw
7.8  MCP LIVE cable lights up (halo + packets)
8.8  Claude → Output cables
9.2  Account Brief appears
9.6  Gmail Draft appears, READY pill last
```

### Coming Soon cards
Four 2-row cards, each:
- Header strip: `01 · PROMPTS` kicker + `SOON` pill
- Body: black square icon (44×44, mint glyph) + centered title (22px, 700)
- Two child cards beneath each, connected by a horizontal cable

### Archive list
List of issues. Each row:
- Issue number (`047`)
- Title (left-aligned, 16-17px)
- Tag chip (workflow / prompt / eval) — colored chip
- Signal text (`↗ 2.4k forks · 7d`) — mono, ink-soft
- Optional `HOT` flag for trending issues
- Hover: full-row underline + arrow

### Logo wall (Read by)
4-column grid on desktop, 2-col on tablet, 1-col on mobile. Each "logo" is a styled wordmark — mix of serif italic, mono, and uppercase sans for visual variety.

### Author block
- Eyebrow: `── WHO WRITES THIS`
- Headline: "Field notes from GTM Engineering at Clay"
- 2-column: headshot (duotone) left, bio + 3 small company logos right
- Bio caption: `GTM Engineering Architect at Clay · Angel Investor · Dad x2`

### Footer
- Final subscribe block (Substack iframe)
- Bottom row: `gtm/engineering` mark · written by `Alex Lindahl` (Kalam) · archive · rss

---

## Responsive

The design uses **container queries** keyed on the page wrapper, with two breakpoints:

- **≤1024px** — 2-col layouts collapse to 1-col; hero text scales 52→44px; logo wall 4→2 col; diagrams scale via `transform: scale(calc(100cqw / N))`
- **≤640px** — single column logos; archive rows stack title/meta; hero h1 → 32px; reduced section padding

For Lovable, Tailwind's standard `md:` (768px) and `lg:` (1024px) breakpoints work fine.

---

## Tweakables (optional)

The reference design has runtime knobs you can ignore for production but keep in mind:
- **Hero variant**: 4 different headlines (claim, claimAlt, claimDeploy, claimGuide)
- **Sub variant**: 5 different subheadlines (default, fieldNotes, promise, proof, antiSlop, audience)
- **Chart variant**: parabola, bars, stepped, radar, stacked
- **Chart detail**: numbered, captioned, axes, full

For v1, ship the canonical defaults: `claimGuide` headline ("Operators' guide to GTM Engineering & AI"), `promise` subhead, `parabola` chart with `full` detail.

---

## Content (canonical copy)

### Hero
- **H1:** Operators' guide to GTM Engineering & AI.
- **Sub:** Learn how the best develop modern systems, hone your AI skills, & stay in stride with AI. 6,000+ learning from Clay's 1st GTM Engineering Architect.

### Read by eyebrow
"── TRUSTED BY OPERATORS AT"

### Workflow trigger
"Friday 9am ET / every week, on the dot"

### Workflow ship
"Upgraded Systems / AI Ready"

### Architecture caption
"Data first. Workflow next. Claude last. The MCP cable lights up when all three are wired — and every rep, every day, just calls up."

### Author
"Field notes from GTM Engineering at Clay" — Alex Lindahl, GTM Engineering Architect at Clay · Angel Investor · Dad x2

### Final CTA
"Good teams run GTM. The best teams engineer it. Subscribe to learn how."

---

## Assets

The reference bundle inlines all assets. For a clean Lovable rebuild, you'll need:

- **Logos:** `gtm-engineering-wordmark.svg`, `gtm-eng-f1c.svg` (favicon)
- **Author:** `headshot-duotone.png` (or color version)
- **Brand logos:** `logo-clay.webp`, `logo-snyk.png`, `logo-acquia.png`, `logo-chainguard.webp`
- **Diagram icons:** `claude-icon.svg`, `clay-rainbow-logo.png`

All present in the original project's `assets/` folder. Strip them out of the standalone HTML if needed (search for `data:image` to find them).

---

## What NOT to do

- ❌ Don't use shadcn/ui defaults — the design has its own visual language (hard shadows, 1.3px borders, dot grids)
- ❌ Don't add gradients, soft shadows, or rounded-2xl cards
- ❌ Don't use Inter or Roboto — Space Grotesk is the display face
- ❌ Don't add emoji icons — use the SVG glyph set (or simple geometric placeholders)
- ❌ Don't smooth-scale the diagrams — they're built on a fixed grid; scale via CSS transform, not by re-laying-out
- ❌ Don't replace the Substack embed with a custom form — the iframe is the source of truth for subscriber count

---

## Questions for Lovable to ask the user

If something isn't clear, prompt the user for:
- Final domain / canonical URL
- Substack publication ID (if different from `newsletter.gtmengineering.ai`)
- Real archive content (current archive items are placeholders)
- Real "Read by" company logos (current ones are placeholders)
- Job board destination URL

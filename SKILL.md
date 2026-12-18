---
name: design-sources
description: Curated web design reference directory and pre-design sourcing workflow for AI agents. Maps project archetypes to high-craft inspiration galleries (A1 Gallery + MCP, Godly, Minimal Gallery, Mobbin, Refero, Cosmos), typography foundries (Generative Fonts, Fontshare, UNCUT, Velvetyne, Fonts In Use), motion libraries (60 FPS, Easings.net, Codrops), imagery and textures (Lummi, Grainient, Unsplash), icon systems (Lucide, Phosphor, SVGL), and color tools while enforcing anti-slop scope boundaries.
---

# Design Sources

A structured pre-design discovery and asset-sourcing skill for web and product interfaces.

Rather than relying on generic LLM defaults or uncurated stock assets, this skill routes each design need to a verified, high-craft source and defines how an agent should extract layout tokens, typography, motion patterns, icons, and imagery before writing code.

---

## Scope Boundary & Guardrails

`design-sources` operates at the **discovery and asset-sourcing** stage. It complements rather than overrides audit skills such as `unslop-ai-design`:

- **SaaS, Dashboards & Functional Product UI:** Prioritize `mobbin.com`, `refero.design`, `a1.gallery`, `60fps.design`, `lucide.dev`, and `fontshare.com`. Do **not** pull decorative mesh gradients (`grainient.supply`), experimental display glyphs (`generativefonts.xyz`), or generic stock imagery (`lummi.ai`) into operational product surfaces.
- **Landing Pages, Portfolios & Editorial/Brand Sites:** Expressive typography (`generativefonts.xyz`, `uncut.wtf`, `velvetyne.fr`), editorial photography (`lummi.ai`, `unsplash.com`), and intentional textured gradients (`grainient.supply`) are valid when restrained to hero or brand focal moments.
- **Single-Family Discipline:** Pick one icon family per project and at most two font families (one display/heading, one UI/body).

---

## Quick Routing Matrix

| Design Need | Project Archetype | Primary Sources | Expected Output |
|---|---|---|---|
| Full-page & section layout | Landing page, marketing, portfolio | `a1.gallery`, `minimal.gallery`, `siteinspire.com` | Reference URLs, section cadence, measured spacing/type tokens |
| High-motion / expressive hero | Launch page, studio, creative brand | `godly.website`, `hoverstat.es`, `tympanus.net/codrops` | Motion direction, scroll/cursor interaction concept |
| Real product flows & UI patterns | SaaS app, dashboard, settings, onboarding | `mobbin.com`, `refero.design` | Screen flow structure, dense layout hierarchy |
| Cross-disciplinary moodboard | Brand kickoff, art direction | `cosmos.so` | Visual moodboard, art-direction anchors |
| UI & commercial-grade typography | SaaS, docs, marketing | `fontshare.com`, `fontsinuse.com`, `typewolf.com` | Verified heading + body font pairing |
| Experimental / display typography | Creative hero, poster, campaign | `generativefonts.xyz`, `uncut.wtf`, `velvetyne.fr`, `collletttivo.it` | Distinctive display typeface or glyph treatment |
| Micro-interactions & easing | Interactive components, state feedback | `60fps.design`, `easings.net` | Tactile transition timing and cubic-bezier curves |
| Photography & editorial visuals | Marketing sections, case studies, blogs | `lummi.ai`, `unsplash.com` | Cohesive, royalty-free photography |
| Textured gradients & atmosphere | Brand heroes, dark-mode focal canvases | `grainient.supply` | High-craft subtle grain/gradient surface |
| UI icons & tech brand logos | All web apps | `lucide.dev`, `phosphoricons.com`, `svgl.app` | Unified stroke icon set + clean brand SVGs |
| Color palettes & contrast check | All web apps | Local Sanzō Wada dictionary, `realtimecolors.com`, `color.adobe.com` | Accessible palette tokens verified on live surfaces |

---

## Curated Source Catalog

### 1. Layout & Web Design Inspiration

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **A1 Gallery** | `https://www.a1.gallery` | Full-length desktop/mobile captures, inner pages (pricing, about, FAQ), and isolated sections | Exposes an official MCP server (`https://www.a1.gallery/api/mcp`) for extracting measured type scales, spacing, and palettes directly into coding agents |
| **Godly** | `https://godly.website` | Cutting-edge, high-motion, WebGL, and avant-garde marketing websites | Use for creative launches and studio sites; avoid copying heavy scroll-jacking into utility apps |
| **Minimal Gallery** | `https://minimal.gallery` | Restrained, whitespace-driven, editorial and minimalist sites | Strong match for typography-first and anti-slop layouts |
| **SiteInspire** | `https://www.siteinspire.com` | Long-running curated archive of structured, type-forward web design | Filter by style, subject, and type to ground layout proportions |
| **Mobbin** | `https://mobbin.com` | Real-world web and mobile product screens, onboarding flows, settings, and dashboards | Default reference for SaaS UX patterns and multi-step user journeys |
| **Refero** | `https://refero.design` | Searchable real-world product UI screens and specific interaction patterns | Useful when designing a specific component (pricing table, command palette, empty state) |
| **Cosmos** | `https://www.cosmos.so` | Curated visual bookmarking and moodboarding across web, print, type, and photography | Use at project kickoff to align aesthetic direction before layout wireframing |

---

### 2. Typography & Independent Foundries

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **Generative Fonts** | `https://generativefonts.xyz` | Experimental and generative typography (such as NaN Glyph Filters) | Reserve for hero statements, brand marks, or creative editorial headers |
| **Fontshare** | `https://www.fontshare.com` | Free commercial-grade type families from Indian Type Foundry (Satoshi, Cabinet Grotesk, General Sans) | Strong drop-in upgrade over overused generic sans defaults |
| **UNCUT.wtf** | `https://uncut.wtf` | Contemporary open-source typefaces curated for digital brands | Free for commercial use; strong display and neo-grotesque options |
| **Velvetyne Type Foundry** | `https://velvetyne.fr` | Libre/open-source expressive display and variable fonts | Best for bold branding and editorial contrast |
| **Collletttivo** | `https://www.collletttivo.it` | Open-source editorial and display typefaces from a Milan type collective | Refined European editorial character |
| **Fonts In Use** | `https://fontsinuse.com` | Archive of real-world typography applications across web and print | Use to validate how a typeface behaves at real sizes and weights |
| **Typewolf** | `https://www.typewolf.com` | Web typography trends, lookbooks, and font pairing guides | Reliable reference for pairing display serifs with UI sans-serifs |

---

### 3. Interactions, Motion & Easing

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **60 FPS** | `https://60fps.design` | Real-world UI micro-interactions and motion details from production apps | Study state transitions, gesture feedback, and tactile micro-animations |
| **Easings.net** | `https://easings.net` | Exact CSS and JavaScript easing curve definitions | Replace linear or generic `ease` transitions with intentional curves (such as `cubic-bezier(0.22, 1, 0.36, 1)`) |
| **Codrops** | `https://tympanus.net/codrops` | Interactive frontend demos, SVG animations, and creative WebGL/CSS experiments | Use for bespoke marketing interactions and code-level inspiration |
| **Hover States** | `https://www.hoverstat.es` | Interaction-led web design focusing on navigation, cursor, and motion behavior | Useful for experimental portfolios and creative sites |

---

### 4. Photography, Imagery & Atmospheric Surfaces

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **Lummi** | `https://www.lummi.ai` | Free curated and AI-generated royalty-free photography with cohesive art direction | Great for editorial landing pages and hero imagery where consistent color grading matters |
| **Grainient** | `https://grainient.supply` | High-craft textured gradients for hero canvases and expressive surfaces | Use intentionally as a single focal backdrop on marketing sites; never stack behind dense dashboard cards |
| **Unsplash** | `https://unsplash.com` | Authentic editorial, architectural, and documentary photography | Prefer real photography over synthetic visuals when credibility matters |

---

### 5. Icons & Brand SVGs

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **Lucide** | `https://lucide.dev` | Clean, consistent 24px stroke icon library with React/Vue/Svelte packages | Default UI icon set; standardize on one stroke width (`1.75px` or `2px`) |
| **Phosphor Icons** | `https://phosphoricons.com` | 1,500+ icons natively drawn across 6 weights (Thin, Light, Regular, Bold, Fill, Duotone) | Ideal when you need active/inactive weight shifts (Regular vs Fill) within a single icon family |
| **SVGL** | `https://svgl.app` | Clean, optimized official vector logos for frameworks, tools, and platforms | Use for integration grids, tech stack badges, and auth provider buttons |

---

### 6. Color Systems & Contrast Verification

| Source | URL | Best Used For | Agent Notes |
|---|---|---|---|
| **Sanzō Wada Dictionary** | `~/.gemini/sanzo_wada_colors.json` | Harmonious 2-, 3-, and 4-color palettes with named hex combinations | Primary local palette reference before reaching for external generators |
| **Realtime Colors** | `https://www.realtimecolors.com` | Previewing text, background, primary, and accent tokens on a live simulated layout | Verify visual hierarchy and contrast in context rather than isolated swatches |
| **Adobe Color** | `https://color.adobe.com` | Harmonic color wheel calculations and WCAG accessibility contrast checks | Validate AA (>= 4.5:1) and AAA (>= 7:1) contrast ratios |

---

## Agent Workflows

### Workflow A: Live Reference Extraction via A1 Gallery MCP

When A1 Gallery MCP is configured in the client (`https://www.a1.gallery/api/mcp`), query it before scaffolding layouts:

1. Search by archetype and aesthetic (for example: minimal dark SaaS landing page, serif editorial portfolio, developer tool hero).
2. Extract measured tokens from the returned references: container max-width, headline-to-body ratio, section vertical rhythm, and surface palette.
3. Translate those proportions into CSS custom properties or Tailwind tokens before writing components.

### Workflow B: Pre-Design Discovery (Without MCP)

When starting a new website or redesign without a live MCP connection:

1. **Classify the project** into one of two buckets:
   - *Functional Product / SaaS* -> anchor on `mobbin.com`, `refero.design`, `a1.gallery`, `60fps.design`.
   - *Marketing / Editorial / Brand* -> anchor on `a1.gallery`, `minimal.gallery`, `godly.website`, `cosmos.so`.
2. **Select a minimal kit** before coding:
   - 1 layout reference direction
   - 1 font pairing (`fontshare.com` / `typewolf.com` / `uncut.wtf`)
   - 1 icon family (`lucide.dev` or `phosphoricons.com`, plus `svgl.app` for third-party logos)
   - 1 color palette (from `~/.gemini/sanzo_wada_colors.json`, verified for WCAG AA contrast)
   - Optional motion curve (`easings.net` + `60fps.design`) and imagery (`lummi.ai` / `unsplash.com`) only if the project needs them.
3. **Present or fetch references** using web search or browser tooling when visual inspection is needed.

### Workflow C: Skill Composition Pipeline

Use `design-sources` at the start of the design lifecycle, not as a replacement for engineering or QA skills:

```text
[ design-sources ]  ->  Discover layout, typography, icons, motion & imagery
        │
        ▼
[ opendesign / impeccable / ui-ux-pro-max ]  ->  Design & implement interface
        │
        ▼
[ unslop-ai-design ]  ->  Audit, strip decorative clutter & harden states
```

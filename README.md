# design-sources

`design-sources` is a standalone AI agent skill that provides a curated web design reference directory and pre-design sourcing workflow for layouts, typography, micro-interactions, photography, textured surfaces, icons, and color systems.

Rather than relying on generic model defaults or dumping uncontextualized bookmarks into a prompt, `design-sources` routes each design need by project archetype, integrates with the A1 Gallery MCP server for measured token extraction, and enforces strict scope boundaries so creative assets never pollute functional product interfaces.

---

## Core Features

- **Archetype-Based Routing:** Maps functional SaaS/dashboard work and expressive marketing/editorial sites to distinct, appropriate reference sources.
- **Curated Multi-Domain Directory:** Covers layout galleries, open-source typography foundries, motion and easing libraries, royalty-free imagery, textured gradients, icon systems, and color contrast tools.
- **A1 Gallery MCP Workflow:** Documents how to connect and query the A1 Gallery Streamable HTTP MCP endpoint to pull measured type scales, spacing quartiles, and color palettes directly into coding agents.
- **Anti-Slop Guardrails:** Keeps decorative assets (such as textured gradients and experimental display glyphs) strictly scoped to landing pages and brand surfaces, preserving clean composition with `unslop-ai-design`.

---

## Workflow Architecture

`design-sources` sits at the front of the frontend design pipeline, feeding verified references and tokens into implementation and audit skills:

```text
[ Project Brief ]
        │
        ▼
┌──────────────────────────────┐
│        design-sources        │  <- Classify archetype, route sources, extract tokens
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  opendesign / impeccable /   │  <- Build interface with verified typography,
│       ui-ux-pro-max          │     icons, palette, and motion curves
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       unslop-ai-design       │  <- Strip decorative clutter and harden UI states
└──────────────┬───────────────┘
               │
               ▼
[ Production-Ready Interface ]
```

1. **Archetype Isolation:** Functional product interfaces pull from product pattern archives (Mobbin, Refero, 60 FPS) rather than decorative showcases.
2. **Single-Family Discipline:** Every project commits to one icon family, at most two font families, and one verified color palette before component authoring begins.
3. **Composable Pipeline:** Keeping discovery separate from refactoring prevents decorative inspiration sources from diluting strict anti-slop rules.

---

## Source Matrix

The skill organizes verified design resources into six operational domains:

| Domain | Included Sources | Primary Role |
| :--- | :--- | :--- |
| **Layout & Inspiration** | A1 Gallery (with MCP), Godly, Minimal Gallery, SiteInspire, Mobbin, Refero, Cosmos | Full-page structure, product flows, section cadence, and moodboarding |
| **Typography & Foundries** | Generative Fonts, Fontshare, UNCUT.wtf, Velvetyne, Collletttivo, Fonts In Use, Typewolf | Commercial-grade UI fonts, expressive display glyphs, and real-world pairings |
| **Motion & Easing** | 60 FPS, Easings.net, Codrops, Hover States | Production micro-interactions, cubic-bezier curves, and interactive demos |
| **Photography & Surfaces** | Lummi, Grainient, Unsplash | Curated photography and intentional textured gradient canvases |
| **Icons & Brand SVGs** | Lucide, Phosphor Icons, SVGL | Unified stroke/weight UI icon families and optimized tech brand vectors |
| **Color & Contrast** | Sanzō Wada Dictionary, Realtime Colors, Adobe Color | Harmonious palettes verified for WCAG AA/AAA contrast in context |

---

## Repository Structure

The repository is organized into the following layout:

```text
design-sources/
├── SKILL.md            # Core agent skill instructions, routing matrix, and workflows
├── README.md           # Repository overview, architecture, and installation guide
├── LICENSE             # MIT License
└── .gitignore          # Standard OS and editor ignore rules
```

---

## Installation

### Prerequisites

- Git
- An AI coding agent supporting `SKILL.md` directories (Antigravity, Claude Code, or compatible clients)

### Global Antigravity & Multi-Model Setup

Clone the repository and symlink it into your shared skills directory:

```bash
git clone https://github.com/ind4x/design-sources.git ~/Projects/agents/design-repos/design-sources
ln -s ../design-repos/design-sources ~/Projects/agents/skills/design-sources
```

If your model skill folders (`~/.gemini/config/skills`, `~/.agents/skills`, `~/.claude/skills`) point to `~/Projects/agents/skills`, the skill becomes available across all models automatically.

### Workspace-Only Setup

To install the skill only for a single repository:

```bash
git clone https://github.com/ind4x/design-sources.git .agents/skills/design-sources
```

---

## Skill Workflow

Use `design-sources` before scaffolding a new web project or redesign:

### 1. Trigger Discovery

Ask your agent to plan the visual direction using `design-sources` for your target archetype (for example, a minimal developer landing page or a data-dense SaaS dashboard).

### 2. Extract References and Tokens

If the A1 Gallery MCP server (`https://www.a1.gallery/api/mcp`) is configured, the agent queries measured layout tokens directly. Otherwise, it selects a minimal kit covering layout direction, font pairing, icon family, color palette, and motion curves.

### 3. Hand Off to Implementation and Audit

Build the UI using the chosen tokens, then run `unslop-ai-design` to verify hierarchy, contrast, spacing, and interactive states.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))

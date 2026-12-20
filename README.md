# design-sources

A skill that tells an AI coding agent where to look before it designs a web interface. It maps a project type to a short list of vetted galleries, font foundries, motion libraries, image sources, icon sets, and color tools, so the agent stops falling back on generic defaults.

It covers discovery only. Cleaning up the result is left to `unslop-ai-design`.

---

## When to use it

Ask your agent to use `design-sources` at the start of a new site, landing page, or redesign, before any component code exists. The skill first classifies the project:

- **Functional product UI** (SaaS, dashboards): it points at product-pattern sources such as Mobbin, Refero, A1 Gallery, 60 FPS, Lucide, and Fontshare. It keeps decorative sources (Grainient gradients, Generative Fonts display glyphs, Lummi stock imagery) out of operational screens.
- **Expressive sites** (landing pages, portfolios, editorial): it also allows expressive typography, editorial photography, and textured gradients, limited to hero or brand moments.

Across both, it asks you to commit to one icon family and at most two font families.

---

## What is inside

Everything lives in [SKILL.md](SKILL.md): a routing matrix, a catalog of sources in six groups, and three workflows.

| Group | Sources |
| :--- | :--- |
| Layout and inspiration | A1 Gallery (with MCP), Godly, Minimal Gallery, SiteInspire, Mobbin, Refero, Cosmos |
| Typography | Generative Fonts, Fontshare, UNCUT.wtf, Velvetyne, Collletttivo, Fonts In Use, Typewolf |
| Motion and easing | 60 FPS, Easings.net, Codrops, Hover States |
| Photography and surfaces | Lummi, Grainient, Unsplash |
| Icons and brand SVGs | Lucide, Phosphor Icons, SVGL |
| Color and contrast | Sanzo Wada Dictionary, Realtime Colors, Adobe Color |

The three workflows in `SKILL.md`:

- **Workflow A:** live reference extraction through the A1 Gallery MCP endpoint (`https://www.a1.gallery/api/mcp`) to pull measured layout tokens.
- **Workflow B:** pre-design discovery without MCP, picking a minimal kit of layout direction, font pairing, icon family, palette, and motion curves.
- **Workflow C:** composing this skill with build and audit skills.

```text
project brief
    -> design-sources        (classify, route sources, extract tokens)
    -> opendesign / impeccable / ui-ux-pro-max   (build)
    -> unslop-ai-design      (audit and harden)
```

---

## Install

Requires Git and an agent that reads `SKILL.md` skill directories.

Global, for Antigravity, using a shared skills folder (adjust paths to your setup):

```bash
git clone https://github.com/ind4x/design-sources.git ~/Projects/agents/design-repos/design-sources
ln -s ../design-repos/design-sources ~/Projects/agents/skills/design-sources
```

This works for every model whose skill folder (`~/.gemini/config/skills`, `~/.agents/skills`, `~/.claude/skills`) points at `~/Projects/agents/skills`.

For a single project:

```bash
git clone https://github.com/ind4x/design-sources.git .agents/skills/design-sources
```

---

## Repository layout

```text
design-sources/
├── SKILL.md     # routing matrix, source catalog, workflows
├── README.md
├── LICENSE      # MIT
└── .gitignore
```

---

## License

MIT. See [LICENSE](LICENSE).

---

## Author

Youssef Fellah (ind4x_): https://github.com/ind4x

---

## Collaborators

There are no external collaborators yet. Issues and pull requests are welcome.

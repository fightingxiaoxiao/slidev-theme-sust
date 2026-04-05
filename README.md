# slidev-theme-sust

Custom [Slidev](https://sli.dev/) theme for SUST (Suzhou University of Science and Technology).

## Features

- PT Serif + JetBrains Mono typography (self-hosted, no CDN)
- Comprehensive design system: cards, callouts, tags, tables
- Specialized visualization components: bit grids, memory cells, linked list nodes
- Terminal-style code output blocks
- PDF export optimizations
- SUST logo in default layout

## Install

Reference as a local dependency in your Slidev project:

```bash
# In your project's package.json, add:
# "slidev-theme-sust": "file:../../slidev-theme-sust"
# Then:
pnpm install
```

In `slides.md`:

```yaml
---
theme: sust
---
```

### Peer Dependencies

The theme requires self-hosted fonts. Install them in your project:

```bash
pnpm add -D @fontsource/pt-serif @fontsource/jetbrains-mono
```

## Design System

### Cards

`.s-card` — white background with layered shadows (default blue tint)

Color variants: `.s-card-green`, `.s-card-red`, `.s-card-purple`, `.s-card-amber`

Special: `.s-card-outlined`, `.s-card-plain`, `.s-card-warn`

### Callouts

Left-border accent + subtle background: `.s-callout-blue`, `.s-callout-green`, `.s-callout-red`, `.s-callout-purple`, `.s-callout-amber`, `.s-callout-slate`

### Tags

Capsule-shaped labels: `.s-tag-blue`, `.s-tag-green`, `.s-tag-red`, `.s-tag-purple`, `.s-tag-amber`

### Tables

Wrap markdown tables with `<div class="s-table">`. Sizes: `.s-table-sm`, `.s-table`, `.s-table-lg`

Semantic cell colors: `.s-good` (green), `.s-bad` (red), `.s-mid` (amber)

### Visualization

- **Bit grids**: `.s-bit`, `.s-bit-sm` with color variants (0, red, blue, purple, green, empty)
- **Memory cells**: `.s-mem-cell`, `.s-mem-addr`, `.s-mem-row`
- **Linked list nodes**: `.s-node`, `.s-node-data`, `.s-node-ptr` with color variants
- **Arrows**: `.s-arrow` + `.s-arrow-line` + `.s-arrow-head`

## License

MIT

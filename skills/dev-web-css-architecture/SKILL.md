---
name: dev-web-css-architecture
description: CSS practices - cascade layers, specificity control, layout with Flexbox and Grid, responsive and container queries, fluid units, logical properties, design tokens, theming and dark mode, and choosing a styling approach (BEM, CSS Modules, utility-first, CSS-in-JS). Use when writing or reviewing stylesheets, styling components, fixing layout or z-index bugs, or setting up a design system.
---

# CSS architecture

## Cascade and specificity
- [ ] Keep specificity flat: single classes; no IDs in selectors; no `!important` outside utility/reset layers.
- [ ] Use `@layer reset, base, tokens, components, utilities;` to make order explicit instead of fighting specificity.
- [ ] Use `:where()` for zero-specificity defaults; `:is()` keeps the highest specificity of its list.
- [ ] Styles are scoped (CSS Modules, framework encapsulation, BEM `block__element--modifier`). No global leakage from components.

## Tokens and theming
- [ ] Colours, spacing, radii, typography, shadows, z-index and durations come from tokens (CSS custom properties). No raw hex or magic numbers in components.
- [ ] Two token tiers: primitives (`--blue-600`) and semantic (`--color-action-primary`). Components use semantic tokens only.
- [ ] Dark mode via semantic token overrides under `prefers-color-scheme` and/or a `[data-theme]` attribute; check contrast in both themes.
- [ ] z-index from a small named scale; understand what creates a stacking context (`position`+`z-index`, `opacity<1`, `transform`, `isolation:isolate`).

## Layout
- [ ] Flexbox for one dimension (a row of items), Grid for two (page/card layouts). Use `gap`, not margins between siblings.
- [ ] Mobile-first media queries for page layout; container queries (`container-type: inline-size`) for components that live in different widths.
- [ ] Fluid sizing with `clamp()`, `min()`, `max()`; type in `rem`; avoid fixed heights on text containers.
- [ ] Logical properties (`margin-inline`, `padding-block`, `inset-inline-start`) for RTL readiness.
- [ ] Test at 320 px width and 200% zoom (WCAG reflow); no horizontal scroll on content.

## Motion and performance
- [ ] Animate only `transform` and `opacity`; respect `prefers-reduced-motion`.
- [ ] `content-visibility: auto` with `contain-intrinsic-size` for long off-screen sections.
- [ ] `will-change` only temporarily, on elements about to animate.

## Choosing an approach (record in an ADR)
CSS Modules or framework encapsulation + tokens is the safe default. Utility-first (Tailwind) suits teams wanting speed and consistency with a design system in config. Runtime CSS-in-JS costs performance and SSR complexity; prefer zero-runtime variants if chosen.

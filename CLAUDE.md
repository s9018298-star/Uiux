# UIUX360 Studio

A design-to-acceptance workflow workspace built with token-first CSS architecture.

## Project Structure

- `tokens/` — Design tokens (colors, typography, spacing, motion)
- `foundations/` — Reset and layout primitives
- `animations/` — Transition presets and micro-interaction patterns
- `showcase/` — Interactive demos (gallery, interactions, preview)
- `index.html` — Studio hub entry page

## Design Rules

- **Token-first**: Every color, size, and timing references a CSS custom property
- **Three-block dark mode**: `:root` (light) + `@media prefers-color-scheme: dark` + `[data-theme="dark"]`
- **60fps motion**: Only animate `transform` + `opacity`; durations ≤ 300ms for interactions
- **4px spacing grid**: All spacing uses `--space-*` tokens
- **Anti-slop**: No cream+serif, no gradient heroes, no everything-centered AI look
- **Accessibility**: Always respect `prefers-reduced-motion`; focus-visible on all interactive elements

## Skills

- `/uiux360` — Unified design orchestrator. Routes requests to the right pillar and provides matching tokens, components, and patterns.

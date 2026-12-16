# 0001 — Block theme for presentation, custom plugins for functionality

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

We are building a clinic network website that must be fully editable by non-technical admins, score 95+ on Lighthouse, support multiple languages and stay maintainable for years. Options considered: a classic PHP theme, a page builder (Elementor, Bricks) or a block theme.

## Decision

1. Use a **block theme** (Full Site Editing) with `theme.json` as the single source of design tokens.
2. Keep **all data and business logic in plugins** (`vital-core`, `vital-booking`, `vital-portal`, `vital-hero-slider`, `vital-seo`). The theme only renders.
3. Use **native meta** (`register_post_meta` + Block Bindings API) instead of a custom-fields plugin.

## Consequences

- ✅ Switching or redesigning the theme never loses clinics, professionals, slides or appointments.
- ✅ No page-builder runtime: less CSS/JS shipped, easier to hit performance targets.
- ✅ Design tokens map 1:1 from Figma variables to `theme.json` presets.
- ⚠️ More upfront code than a page builder; admins edit inside the block editor, which needs good patterns and locked templates.

---
name: product-design-system
description: Use Product's registered design system for polished web/product UI, dashboards, forms, navigation-heavy app surfaces, and artifact previews.
user-invocable: true
---

# Product Design System

## What Is Inside

- `DESIGN.md` for token roles, typography, layout, source limits, and component posture.
- `BRAND.md` for practical do/don't rules.
- `brand.json` for the structured registered payload.
- `system/variables.css` and token JSON files for implementation.
- `system/kit.html` and `system/kit.dark.html` for light/dark component examples.
- `system/artifacts/` for applied landing, deck, poster, email, newsletter, and form previews.

## Source Context

The canonical source is `designmd://product`. The preserved uploaded asset is `assets/doll-circle-ui-v8-app.html`, which supports component posture observations such as rounded mobile cards, bottom navigation, badges, sheets, segmented controls, and explicit state modules. It does not provide a verified Product logo or font file.

## When To Use

Use this skill when building Product-branded web UI, app prototypes, dashboards, internal tools, form flows, or generated HTML artifacts that should match the registered Product system.

## How To Use

1. Read `DESIGN.md` first and bind the Product color roles.
2. Load `system/variables.css` before custom artifact CSS.
3. Keep the UI white/surface-led with sparse `#1677ff` emphasis.
4. Match component structure from `system/kit.html` and `system/kit.dark.html`.
5. Check `BRAND.md` before shipping for do/don't rules and evidence caveats.

## Design System Highlights

- Neutral canvas: `#ffffff`, `#f7f8fa`, `#111111`, `#6b7280`, `#d9dee7`.
- Primary action: `#1677ff`.
- Secondary interaction step: `#4096ff`.
- Typography: Inter with system fallbacks.
- Shape: 8px default radius, 1px borders, 8px baseline grid.
- Components: buttons, cards, forms, navigation, tags, alerts, progress, tables, type scale, and token samples.

## Provenance

Formalized by Open Design from candidate f446b434-6d56-4927-940e-3b90a8cf905c.

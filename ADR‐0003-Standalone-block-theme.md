# ADR-0003 Standalone block theme

- Status: Accepted
- Date: 2026-11-23
- Deciders: Shauna Keating
- Related issues: #1, #10, #11

## Context
The site needs a custom WordPress theme built from the Figma design system. Jazmin had already started on a blank theme. A child theme of Twenty Twenty-Five would inherit its templates, patterns and styles, which the design does not use.

## Decision
Build a standalone block theme (no parent theme), starting blank. Design tokens come from the Foundations frame in the Figma file and live in theme.json: colors, type scale, spacing and the hard-shadow presets. Block style variations go in styles/blocks and sample patterns in patterns.

## Options considered
1. Child theme of Twenty Twenty-Five. Rejected: inherits unused patterns and styles, and ties us to its updates.
2. Standalone blank block theme (chosen). Smallest surface, and the tokens map directly from Figma variables.
3. Classic PHP theme. Rejected: the design system maps to theme.json and the site editor.

## Consequences
- First version is v0.1.0: tokens, Card, Scoreboard, Sticker and Tag block styles, hero, scoreboard and bout-row patterns, and basic templates.
- DM Sans is bundled (SIL OFL license). Houndcats PB needs a web font license (#10) before it can be self-hosted (#11). Until then headings fall back to Impact.
- Logo, star and photo assets still need exporting from Figma.
- The design uses CSS uppercase on display text. Revisit against the league's sentence-case guidance.
- Theme work is reconciled with Jazmin's existing blank theme before anything is activated on the live site.

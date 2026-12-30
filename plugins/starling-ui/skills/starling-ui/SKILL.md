---
name: starling-ui
description: Use when designing, refactoring, or auditing web and app UIs—including layout, spacing, visual hierarchy, typography, HSL palettes, contrast, shadows, images, empty states, forms, tables, or CSS systems. Not for standalone print posters or key visuals.
---

# Starling UI

## Core Principle

Constrain choices into small reusable systems and establish clear visual hierarchy *before* adding decoration. Design features before shells, start in grayscale, start generous with white space and trim down, and let every surface, shade, shadow, and border earn its place.

## Scope Boundary

- **Fits:** web apps, SaaS screens, dashboards, forms, tables, marketing sections, UI reviews, and CSS design tokens.
- **Does not fit:** standalone posters, flyers, key visuals, or single-canvas editorial compositions (defer to `punk-poster-layout` when installed).
- **Action boundary:** review/audit requests report observable findings and concrete fixes without editing files unless the user explicitly asks to apply fixes. Design/refactor specs for unnamed targets return standalone HTML/CSS recommendations. Keep unexercised browser states, viewports, zoom levels, and computed contrast marked unverified.

## Reference Routing (Load Only What Applies)

Load every reference file relevant to the task before specifying CSS or diagnosing issues—do not rely on memory for numeric scales or formulas.

| Task / Trigger | Load |
| --- | --- |
| New product sequencing, low-fi/grayscale workflow, MVP scoping, brand personality, tokenizing choices | [references/01-process-and-systems.md](references/01-process-and-systems.md) |
| Cluttered UI, weak focus, grey text on color, labels vs. values, oversized `<h1>`, icon/border balance, button/destructive hierarchy | [references/02-visual-hierarchy.md](references/02-visual-hierarchy.md) |
| Tight/ambiguous spacing, spacing scales, wide-screen layouts, 12-col grids, responsive scaling, button padding | [references/03-layout-and-spacing.md](references/03-layout-and-spacing.md) |
| Type scale, `em`/`rem` units, font selection, line length, baseline alignment, line-height, links, alignment, letter-spacing | [references/04-typography.md](references/04-typography.md) |
| HSL/HSB, color palettes, 100–900 shade ramps, perceived brightness, hue rotation, cool/warm greys, WCAG contrast, colorblindness | [references/05-color-and-accessibility.md](references/05-color-and-accessibility.md) |
| Top-down light cues, raised/recessed controls, 5-level single/two-layer elevation shadows, flat depth, overlapping images | [references/06-depth-and-elevation.md](references/06-depth-and-elevation.md) |
| Photography, text contrast over photos, scaling icons/screenshots/favicons, user uploads, avatar edge bleed | [references/07-images-and-media.md](references/07-images-and-media.md) |
| Bullets, quotes, links, checkboxes/radios, accent borders, background decoration, empty states, reducing borders, dropdowns/tables/radios, leveling up | [references/08-polish-and-components.md](references/08-polish-and-components.md) |
| Full UI audit, pre-ship review, or multi-issue screen refactor | [references/design-review-checklist.md](references/design-review-checklist.md) |
| Bilingual UI discussion, docs, or translating design terms (EN / zh-CN / zh-TW) | [references/glossary.md](references/glossary.md) |

## Workflow

1. **Classify the task:** build new UI, refactor existing UI, design tokens/system, or audit/review. Confirm whether file edits are authorized.
2. **Load matched references** from the table above (all relevant chapters; add `design-review-checklist.md` for audits or multi-area refactors).
3. **Apply system-first decisions:**
   - Solve **structure, hierarchy, and grayscale contrast** first, then color, depth, media, and polish.
   - Cite exact tokens/values from the loaded reference (never invent linear `4px` increments, ad-hoc `lighten()`/`darken()`, or arbitrary mid-scale pixels).
   - Call out **observable domain exceptions** explicitly (e.g., dense dashboards permitting tighter spacing, label-seeking spec sheets darkening the label, confirmation modals promoting destructive red to primary).
4. **Check against every applicable item** in [references/design-review-checklist.md](references/design-review-checklist.md) before delivering.

## Numeric Anchors (Details & CSS in References)

| System | Canonical Constraint | Full Spec |
| --- | --- | --- |
| Spacing & sizing | 16-stop `16px`-base non-linear scale (`4` to `768px`, `≥ ~25%` jumps) | `03-layout-and-spacing.md` |
| Type scale | 11-stop whole-pixel/`rem` scale (`12, 14, 16, 18, 20, 24, 30, 36, 48, 60, 72px`); never `em` | `04-typography.md` |
| Prose & leading | `45–75` chars (`20–35em`); `line-height` `~1.5` narrow → `2.0` wide, down to `1.0` on large headlines | `04-typography.md` |
| Tracking | Tighten wide body-font headlines (`~-0.05em` max); loosen all-caps (`~+0.05em`) | `04-typography.md` |
| Color & WCAG | `8–10` greys, `1–2` primaries + accents × `5–10` shades; hue shift `≤ 20–30°`; AA `4.5:1` normal / `3:1` large (`≥ 24px` or `≥ 18.66px` bold) | `05-color-and-accessibility.md` |
| Elevation | 5 levels; two-layer shadows fade ambient occlusion to **none** at level 5 | `06-depth-and-elevation.md` |
| Background gradients | Two hues `≤ 30°` apart; low-contrast full or single-edge patterns | `08-polish-and-components.md` |

## High-Signal Traps to Check Every Time

| Trap | Required Fix |
| --- | --- |
| Muting labels on technical spec sheets (`Depth: 7.6mm`) | Spec sheets are label-seeking: make the **label** slightly darker than the value (keep value legible). |
| Leaving a competing sidebar boxed or over-highlighting active nav | De-emphasize **inactive** nav items; remove the sidebar's background fill so it recedes onto the canvas. |
| Switching a modal from 6 cols (desktop) to 8 cols (tablet) | Percentage cols make it **wider on tablet than desktop**—use `width: 100%; max-width: ...` instead. |
| Keeping ambient shadow strong at highest elevation (L5) | Ambient occlusion disappears as height increases (`.24 → .12 → .10 → .05 → none`). |
| Checking only overlay/tint/shadow for text over photos | Evaluate all **four**: overlay scrim, **lowered image contrast + brightness compensation**, 3-step `multiply` tint, and zero-offset soft `text-shadow`. |
| Putting `box-shadow: inset` directly on an `<img>` | Inset shadow paints *behind* opaque image bytes—wrap the image and apply `box-shadow: inset` on `::after`. |
| Using `lighten()`/`darken()` or distinct mid-tone hues for colorblind charts | Pre-define fixed HSL ramps with boosted end saturation + hue rotation; differentiate chart lines via **lightness/shade contrast** plus markers/dashes. |
| Rendering tabs/filters/sort on a brand-new user's empty state | Hide dead auxiliary controls in true zero-data empty states; keep them only in filtered-empty states. |
| Wrapping everything in `1px` borders | Replace unnecessary borders with **box shadow**, **two distinct backgrounds**, or **extra spacing** first. |
| Blindly trusting default fonts or single-weight display faces | Use the system stack or filter catalogs to `≥ 10` styles (5+ weights incl. italics); avoid font weights `< 400` in UI. |

## Output Contract

For design specs, refactors, or audits, deliver:
1. **Structural & visual decisions** tied explicitly to the violated principle or task constraint (including any intentional exception such as dense dashboard or spec sheet).
2. **Concrete CSS/HTML tokens and snippets** using constrained scales, valid Color/CSS syntax, and accessible semantics (`<h1>`–`<h6>`, `label`, `:focus-visible`, `aria-*`).
3. **Checklist coverage & unverified note** naming which reference checks passed and stating that rendered browser visuals, focus states, responsive resize behavior, and live color contrast remain unverified until exercised in a browser.

# UI Design Review & Refactor Checklist

Use this checkable audit rubric when reviewing or refactoring any web/app interface. For each failure found, record the **observable symptom**, the **violated rule/file**, and a **concrete CSS/structural fix**.

---

## 1. Process & Personality (`01-process-and-systems.md`)
- [ ] Core features designed before global navigation/shell?
- [ ] Early layouts explored in low fidelity / grayscale before adding hue?
- [ ] Zero un-scoped "nice to have" stubs implying unbuilt functionality?
- [ ] Personality matches audience through consistent **font choice**, **color**, **border radius** (not mixing sharp + heavily rounded), and **copy tone** (without cloning direct competitors)?
- [ ] All repeating values come from constrained token sets (font size/weight, line-height, color, margin, padding, width, height, shadow, radius, border width, opacity)?

## 2. Visual Hierarchy (`02-visual-hierarchy.md`)
- [ ] Clear primary → secondary → tertiary distinction (not everything shouting at once)?
- [ ] Hierarchy uses **weight + color** alongside size (2–3 text colors, 2 weights `400/500` + `600/700`, **zero weights `< 400`** in UI)?
- [ ] **No grey text or chalky translucent white** on colored backgrounds (same-hue adjusted S/L or hue-rotated accessible tint instead)?
- [ ] Competing peers/sidebars **de-emphasized** rather than boosting the hero further?
- [ ] Redundant `Label: Value` prefixes removed (format/context speaks), combined into phrases (`12 left in stock`), or visually muted labels — **except** label-seeking spec pages where the label is slightly darker than the value?
- [ ] Semantic headings (`<h1>`–`<h6>`) styled for *visual* hierarchy, never defaulting to oversized document scales in app UIs?
- [ ] Solid icons softened in color to match adjacent text weight; faint soft borders thickened (e.g., `2px`) instead of darkened harshly?
- [ ] Actions follow the **primary / secondary / tertiary pyramid** (max one solid high-contrast primary per view; non-primary destructive action muted until its confirmation dialog)?

## 3. Layout & Spacing (`03-layout-and-spacing.md`)
- [ ] Generous white space trimmed *down* (or deliberate density justified for scan-heavy dashboards)?
- [ ] Spacing & sizing follow a **non-linear scale** (`≥ ~25%` step jump, e.g., `16px`-base 16-stop scale)?
- [ ] Sections capped to what their content needs (no forced full-bleed stretch; split narrow forms into columns if needed)?
- [ ] Fixed elements (sidebars, avatars) use **fixed widths**, never fluid grid percentages?
- [ ] Centered cards/modals use **`max-width`**, shrinking only when viewport is narrower (no tablet-wider-than-desktop grid jump)?
- [ ] Headlines and component padding scale **independently** across sizes (never blind uniform `em` ratio)?
- [ ] **Outer group spacing > inner group spacing** on forms, headings, lists, and horizontal clusters?

## 4. Typography (`04-typography.md`)
- [ ] Whole-pixel / `rem` **hand-crafted type scale** (`12–72px`, **no `em`** for font-size tokens)?
- [ ] Quality typeface (system stack, or `≥ 10` styles / 5+ weights on Google Fonts; generous x-height for body)?
- [ ] Prose line length capped at **`45–75` chars (`20–35em`)**, even inside wider mixed-content layouts?
- [ ] Mixed font sizes on one horizontal row aligned to **`baseline`**, not `center`?
- [ ] `line-height` scales **up** with line length (narrow `~1.5`, wide up to `2.0`) and **down** with font size (large headlines down to `1.0`)?
- [ ] Link-dense screens use quiet weight/color styling; peripheral links hover-only (preserving `:focus-visible`)?
- [ ] Long text (> 2–3 lines) left-aligned; numeric table columns **right-aligned** (`tabular-nums`); justified copy enables **`hyphens: auto`**?
- [ ] Wide body fonts used as large headlines tightened (`~-0.05em` max); all-caps labels loosened (`~+0.05em`)?

## 5. Color & Accessibility (`05-color-and-accessibility.md`)
- [ ] Palette authored in **HSL** (not mixed up with HSB), with **no ad-hoc `lighten()`/`darken()`** calls?
- [ ] Complete shade ramps upfront: **8–10 greys** (no pure `#000`), **1–2 primaries × 5–10 shades**, **semantic/categorical accents × 5–10 shades**?
- [ ] Saturation boosted toward light/dark ends; hue rotated (≤ `20°–30°`) toward `60°/180°/300°` (brighter) or `0°/120°/240°` (darker) — especially yellow → orange?
- [ ] Consistent cool (blue) or warm (yellow/orange) grey temperature across all lightness stops?
- [ ] WCAG 2.1 contrast met: **`≥ 4.5:1`** normal (`< 24px` regular / `< 18.66px` bold), **`≥ 3:1`** large (`≥ 24px` regular / `≥ 18.66px` bold); loud pills flipped to **light tint + dark saturated text**; colored secondary text on dark panels hue-rotated toward a brighter peak?
- [ ] Meaning never relies on color alone (icons/signs on deltas, shade/lightness contrast + markers/dashes on charts)?

## 6. Depth & Elevation (`06-depth-and-elevation.md`)
- [ ] Subtle top-down lighting cues (raised = opaque lighter top edge + tight bottom shadow; recessed = dark top inset shadow + lit bottom lip)?
- [ ] Fixed **5-level elevation system** matched to z-axis role (button small, dropdown medium, modal large) and interactive states (drag lifts, press flattens)?
- [ ] Two-layer shadows fade the tight **ambient-occlusion layer down to zero** by highest elevation?
- [ ] Flat designs use same-hue lightness steps or short **zero-blur vertical solid shadows**?
- [ ] Overlapping images/avatars carry a **background-matching cutout gap** (`box-shadow: 0 0 0 Npx var(--bg)`)?

## 7. Images & Media (`07-images-and-media.md`)
- [ ] Quality photography (no phone-snapshot placeholders)?
- [ ] Text over photos stabilized via **overlay scrim**, **lowered contrast + brightness compensation**, **3-step brand tint** (lower contrast → desaturate → solid fill + `multiply`), and/or **wide zero-offset `text-shadow` halo**?
- [ ] `16–24px` icons **never scaled up 3×–4×** (wrapped inside a colored shape instead)?
- [ ] App screenshots **never shrunk ~70%** into illegible smudges (smaller viewport capture, crop, or simplified mini-UI)?
- [ ] Detailed large logos **redrawn simplified** for `16px` favicons?
- [ ] User uploads framed in fixed aspect containers (`cover`), protected from edge bleed via **wrapper `::after` inset shadow or `1px` translucent ring**?

## 8. Polish, Components & Empty States (`08-polish-and-components.md`)
- [ ] Default bullets, quotes, links, and checkboxes/radios thoughtfully upgraded where fitting?
- [ ] Subtle accent borders used selectively for personality/emphasis?
- [ ] Plain backgrounds enriched gently (`≤ 30°` gradient, low-contrast full or single-edge pattern, subtle geometric/map spot shape)?
- [ ] True **empty state** designed with illustration + prominent CTA, **hiding** dead tabs/filters/sort controls?
- [ ] Unnecessary 4-sided borders replaced with **box shadow**, **two distinct backgrounds**, or **extra spacing**?
- [ ] High-value dropdowns, non-sortable paired table columns, and important radio groups reconsidered beyond sterile defaults?

---

*(Note: Chapter 9 — Leveling Up — describes ongoing design-eye practice rather than per-screen review items; see [08-polish-and-components.md](08-polish-and-components.md) Part B.)*

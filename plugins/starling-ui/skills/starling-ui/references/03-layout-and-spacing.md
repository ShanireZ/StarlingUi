# 03 — Layout and Spacing

Covers Chapter 3 (*Layout and Spacing* / 布局与间距): **6 core principles, 11 sub-techniques**.

---

## 3.1 Start with Too Much White Space

One of the fastest ways to make an interface look clean and intentional is giving elements room to breathe.

### White Space Should Be Removed, Not Added

Most web UIs accumulate spacing *bottom-up*: components start cramped, and you add just enough margin or padding until they stop looking obviously broken. That yields the *bare minimum* tolerance—never great design.

- **Invert the habit:** start with **far more white space** than feels comfortable, then trim it back incrementally until it feels tight enough.
- Spacing that looks *slightly too generous* on an isolated component almost always looks *just right* inside the full surrounding UI.

### Dense UIs Have Their Place

Generous spacing is cleaner, yet some interfaces genuinely earn high density—such as **monitoring dashboards** where operators must inspect dozens of metrics on one screen without scrolling.

- Make density a **deliberate, justified choice**, never an accidental default. Signals that an interface needs *less* space are usually much more obvious than signals that it needs *more*.

---

## 3.2 Establish a Spacing and Sizing System

Never agonize over `120px` vs. `125px` or test arbitrary pixel values one by one. Constrain spacing and sizing to a predefined scale.

### A Linear Scale Won't Work

"Use multiples of `4px`" sounds tidy, but fails as a decision tool at larger sizes because it ignores **relative jumps**:

- **Small end (icons, button padding):** `12px → 16px` is a **`+33%`** jump—clearly noticeable.
- **Large end (card widths, hero vertical padding):** `500px → 520px` is only a **`+4%`** jump—**8× less noticeable** than `12px → 16px`, leaving you stuck deciding between indistinguishable numbers.

**Rule:** keep adjacent values on your spacing/sizing scale separated by **at least ~25%** so every step looks meaningfully different.

### Defining the System

Pick a clean **base unit** and build with its factors and multiples—**`16px`** is ideal because it divides cleanly and matches default browser body font size. Cluster steps tightly at the small end and widen intervals upward.

Exact **16-stop `16px`-base scale**:

| Value | Relation to `16px` | `rem` (@16px) | Step jump from prior | Typical usage |
| --- | --- | --- | --- | --- |
| `4px` | `16 × 0.25` | `0.25rem` | — | Micro gaps, label-to-input |
| `8px` | `16 × 0.5` | `0.5rem` | +100% | Tight inline pairs, compact vertical pad |
| `12px` | `16 × 0.75` | `0.75rem` | +50% | Control horizontal pad, tight icon gap |
| `16px` | `16 × 1` | `1rem` | +33% | Standard element padding & compact stack |
| `24px` | `16 × 1.5` | `1.5rem` | +50% | Form field group gap, card padding |
| `32px` | `16 × 2` | `2rem` | +33% | Section gaps, spacious card padding |
| `48px` | `16 × 3` | `3rem` | +50% | Major page section separation |
| `64px` | `16 × 4` | `4rem` | +33% | Hero/empty-state cushion |
| `96px` | `16 × 6` | `6rem` | +50% | Large vertical marketing rhythm |
| `128px` | `16 × 8` | `8rem` | +33% | Compact sidebar/feature media |
| `192px` | `16 × 12` | `12rem` | +50% | Narrow columns, thumbnail blocks |
| `256px` | `16 × 16` | `16rem` | +33% | Standard sidebars, cards |
| `384px` | `16 × 24` | `24rem` | +50% | Modals, narrow panels |
| `512px` | `16 × 32` | `32rem` | +33% | Wide modals, focused forms |
| `640px` | `16 × 40` | `40rem` | +25% | Reading/settings containers |
| `768px` | `16 × 48` | `48rem` | +20%* | Broad workspace / content max-widths |

*(All steps from `4px` through `640px` stay at `≥ 25%` relative increase; `640 → 768` is `20%` as an upper container step.)*

### Using the System

Try a step from the scale. Too tight? Step to the next value—it will usually land right on target. Working directly in code/browser makes adhering to a scale easier than dragging boxes by eye, and delivers subtle cross-page consistency almost for free.

---

## 3.3 You Don't Have to Fill the Whole Screen

Modern monitors encourage opening `1200px–1400px` canvases (far beyond legacy `960px` desktop widths), but **available pixels do not obligate you to fill them**.

- If a feature works best at **`600px`**, cap it at `600px`. Stretching content unnecessarily harms comprehension; clean outer breathing room never hurts.
- **Per-section independence:** just because the top navbar is full-bleed does **not** mean forms, articles, or cards underneath must stretch full-bleed too. Size every block to what it actually needs.

### Shrink the Canvas

If designing a compact UI on a huge desktop canvas feels awkward, **shrink the artboard/viewport**:

- Start responsive web apps on a **`~400px` mobile canvas**. Real space constraints force cleaner priorities.
- Once mobile works, expand to desktop and refine only the elements that feel cramped or compromised at small sizes—usually far fewer changes than expected.

### Thinking in Columns

When an intrinsically narrow element (like a settings form) looks lopsided inside a wide desktop workspace, **split into columns instead of widening the form**:

- Keep form inputs at their comfortable narrow width in one column.
- Place explanatory headings and helper prose in a separate adjacent column.

```css
.settings-section {
  display: grid;
  grid-template-columns: minmax(16rem, 1fr) minmax(0, 2fr);
  gap: 32px;
  align-items: start;
}
```

### Don't Force It

The flip side also holds: if content *genuinely* benefits from expansive width (e.g., wide data workspace, kanban board, map), give it that space. Neither force full-bleed fill nor cram genuinely wide workflows into a cramped box.

---

## 3.4 Grids Are Overrated

12-column grids (`8.33%` per column, gutters included) offer useful order, yet outsourcing *every* sizing choice to percentage columns creates predictable layout bugs.

### Not All Elements Should Be Fluid

A rigid `3 cols (25%) sidebar + 9 cols (75%) main` layout breaks on resize:

- **Wide viewports:** the sidebar balloons uselessly, stealing room the main workspace could use.
- **Narrow viewports:** the sidebar shrinks below a usable minimum width, wrapping or truncating labels awkwardly.

**Fix:** assign the sidebar a **fixed content-optimized width**, let the main area flex to fill the remaining space, and place any **internal grid** strictly inside the main area. Apply the same principle inside components—never size sub-elements in percentages unless you genuinely want them to stretch with viewport width.

```css
.app-layout {
  display: grid;
  grid-template-columns: 256px minmax(0, 1fr); /* fixed sidebar, fluid workspace */
  min-height: 100vh;
}
```

### Don't Shrink an Element Until You Need To

Consider a login card placed at `6 cols (50%)` on desktop (3-col offsets on each side), then switched to `8 cols (66.7%)` on tablet so it stops feeling cramped. Because column widths are percentages, **there exists a viewport band where the card renders *wider on a tablet than on a desktop*** (e.g., at `900px` tablet = `600px` wide vs. at `1024px` desktop = `512px` wide).

**Fix:** stop sizing standalone cards/modals via grid columns. Pick the optimal width (e.g., `max-width: 512px` or `500px`), center it, and shrink **only** when the viewport drops below that width.

```css
.login-card {
  width: 100%;
  max-width: 500px; /* never smaller than optimal while space exists */
  margin-inline: auto;
}
```

---

## 3.5 Relative Sizing Doesn't Scale

Locking elements to fixed proportional ratios breaks across breakpoints. Example: an article uses `18px` body text and a `45px` heading on desktop (`2.5em`). Shrinking body text to `14px` on mobile keeps `2.5em` at **`35px`**—far too huge on a phone, where **`20px–24px`** (`1.5–1.7×` body size) actually fits.

**General law:** elements that are *very large* on desktop must **shrink faster** than small elements on mobile, compressing the gap between display and body sizes.

### Relationships Within Elements

Independent scaling applies *inside* single components too. Locking button padding to `em` scales a button uniformly like a zoomed screenshot. Instead, **tune padding disproportionately** so large buttons genuinely feel expansive and small buttons feel crisp and tight:

| Button font-size | Padding (`vertical horizontal`) | Ratio feel |
| --- | --- | --- |
| `20px` | `15px 30px` | Generous (`0.75em` × `1.5em`) |
| `16px` | `12px 16px` | Standard (`0.75em` × `1.0em`) |
| `14px` | `8px 10px` | Compact (`~0.57em` × `~0.71em`) |
| `12px` | `6px 8px` | Tight (`0.5em` × `~0.67em`) |

```css
.btn-xl { font-size: 20px; padding: 15px 30px; }
.btn-md { font-size: 16px; padding: 12px 16px; }
.btn-sm { font-size: 14px; padding: 8px 10px; }
.btn-xs { font-size: 12px; padding: 6px 8px; }
```

Drop the dogma that everything must scale at one locked ratio.

---

## 3.6 Avoid Ambiguous Spacing

Borders and background shifts make grouping unmistakable. When relying purely on **white space (proximity)** without visible dividers, ambiguous equal gaps confuse users—and confusing UIs always look ugly.

**Invariant:** whenever spacing signals group membership, **outer space *between* groups must exceed inner space *within* each group**.

Common failure points to audit:

| Component | Ambiguous mistake | Fix |
| --- | --- | --- |
| **Stacked form fields** | `label` bottom margin == `input` bottom margin (e.g., `12px` / `12px`) | Tight `label → input` (`4px–8px`), wider `input → next label` (`24px`) |
| **Article section headings** | Space above `h2` ≤ space below `h2` | Larger `margin-top` (`32px–48px`) than `margin-bottom` (`8px–16px`) |
| **Bulleted lists** | Gap between list items == line-height inside wrapped items | Increase item-to-item gap noticeably above wrapped line gap |
| **Horizontal component rows** | Gap between distinct button/field groups == gap between items inside each group | Widen inter-group gap relative to intra-group gap |

```css
.field { display: grid; gap: 4px; }              /* intra-group */
.field + .field { margin-top: 24px; }            /* inter-group (6× intra) */
.article h2 { margin-top: 48px; margin-bottom: 12px; }
.prose ul > li + li { margin-top: 12px; }
```

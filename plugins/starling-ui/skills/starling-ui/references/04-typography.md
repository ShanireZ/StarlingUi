# 04 — Typography

Covers Chapter 4 (*Designing Text* / 文字设计): **8 core principles, 16 sub-techniques**.

---

## 4.1 Establish a Type Scale

Unconstrained UIs routinely accumulate every integer size from `10px` to `24px`, causing subtle inconsistency and slowing every styling decision.

### Choosing a Scale

Just like spacing, linear steps fail at the large end—debating `46px` vs. `48px` on a hero headline wastes time while tight increments stay valuable near body size.

**Modular scales (math ratios)**

Start from a base (typically `16px`) and multiply repeatedly by a ratio such as `4:5` (Major Third), `2:3` (Perfect Fifth), or `1:1.618` (Golden Ratio). Example Golden Ratio sequence from `16px`:

- `0.618em` (`9.88875px`)
- `1em` (`16px`)
- `1.618em` (`25.888px`)
- `2.618em` (`41.8868px`)
- `4.236em` (`67.7728px`)
- `6.854em` (`109.656px`)

Two practical flaws appear in UI work:
1. **Sub-pixel decimals:** a `4:5` scale from `16px` yields `31.25px`, `39.063px`, `48.828px`, etc. Browsers round sub-pixels inconsistently—round manually when defining the scale to avoid 1px drift.
2. **Missing practical stops:** a rounded `3:4` scale (`12px, 16px, 21px, 28px`) fits long-form articles nicely, but UI work quickly misses stops between `12px–16px` and `16px–21px`. Shrinking the ratio to `8:9` just back-solves a curated list.

**Hand-crafted scale (recommended for apps/UI)**

Pick whole-pixel stops deliberately—zero sub-pixel rounding risk and full coverage without losing constraint. Exact **11-stop scale** pairing cleanly with the `16px`-base spacing scale:

`12px`, `14px`, `16px`, `18px`, `20px`, `24px`, `30px`, `36px`, `48px`, `60px`, `72px`

| `px` | `rem` (@16px) | Role example |
| --- | --- | --- |
| `12px` | `0.75rem` | Captions, badges, tiny metadata |
| `14px` | `0.875rem` | Dense UI, table cells, secondary text |
| `16px` | `1rem` | Default UI & body copy |
| `18px` | `1.125rem` | Lead copy, comfortable reading |
| `20px` | `1.25rem` | Card titles, compact page headings |
| `24px` | `1.5rem` | App page titles, section headers |
| `30px` | `1.875rem` | Sub-page headings |
| `36px` | `2.25rem` | Marketing sub-heroes |
| `48px` | `3rem` | Hero headlines |
| `60px` | `3.75rem` | Display headlines |
| `72px` | `4.5rem` | Splash display copy |

### Avoid `em` Units

Defining a type scale in `em` breaks scale discipline because **`em` compounds relative to parent font size**.

Example broken `em` scale: `.75em`, `.875em`, `1em`, `1.25em`, `1.5em`.
- Setting `1.25em` on a container computes to `20px` (at `16px` root).
- Nesting a child set to `.875em` inside it computes `0.875 × 20px = 17.5px`—**not on the scale at all**.

Use **`px` or `rem`** exclusively for font-size tokens so computed values always match the system.

---

## 4.2 Use Good Fonts

Developing deep typographic taste takes years; use six fast heuristics to pick high-quality fonts right away.

### Play It Safe

A neutral sans-serif (Helvetica-like) is the safest UI choice. When unsure, start with the native system font stack—users already trust its readability:

```css
font-family: -apple-system, Segoe UI, Roboto, Noto Sans, Ubuntu, Cantarell, Helvetica Neue;
```
*(In production CSS, append a generic fallback such as `, sans-serif`.)*

### Ignore Typefaces with Less Than Five Weights

Not absolute, yet richly weighted families generally receive far more craft and hinting care.

- On Google Fonts (and similar catalogs), filter by **Number of styles ≥ 10** (counting italic variants for 5+ weights).
- On Google Fonts, this single filter eliminates **~85%** of options, narrowing sans-serif choices to **under 50** vetted families.

### Optimize for Legibility

Typefaces are designed for specific jobs:
- **Display/headline fonts:** tighter spacing, shorter lowercase letters (smaller **x-height**).
- **Small/UI/body fonts:** wider spacing, taller lowercase letters (generous **x-height**).

Never use low x-height, condensed display faces for UI body copy.

### Trust the Wisdom of the Crowd

Popular fonts are usually popular for good reason. Sort font catalogs by **popularity** to narrow options quickly—especially valuable when selecting an expressive serif rather than a neutral UI sans.

### Steal from People Who Care

Inspect typefaces used on favorite well-crafted sites built by opinionated design teams. That uncovers standout choices conservative filtering hides.

### Developing Your Intuition

Actively paying attention to typography on great websites builds fast instinct for separating refined type from clumsy type; rely on the five rules above while training your eye.

---

## 4.3 Keep Your Line Length in Check

Never stretch body paragraphs just to match a wide layout container. Long lines exhaust the eye during line-to-line return sweeps.

- **Target measure:** **`45–75` characters per line**.
- **CSS shortcut:** **`max-width: 20em` to `35em`** (relative to the paragraph's own `font-size`) keeps text inside the sweet spot; `> 75` characters enters the readability risk zone.

*(Note: when using `ch` units instead of `em`, check rendered character count with your chosen typeface, since `ch` measures the width of glyph `0`.)*

### Dealing with Wider Content

When prose shares a content region with wide screenshots, tables, or components, **still cap the paragraph's own width** while allowing media/components to run wider. Mixing widths inside one section looks counterintuitively more polished than stretching text edge to edge.

```css
.article-body { max-width: 64rem; }
.article-body p { max-width: 34em; } /* ~60–70 chars depending on font */
.article-body img,
.article-body pre { width: 100%; }
```

---

## 4.4 Baseline, Not Center

When one horizontal row mixes multiple font sizes (e.g., a large card title paired with smaller metadata/actions), vertical centering looks balanced only when elements sit far apart—up close, staggered baselines look clumsy.

**Fix:** align mixed-size text along the **baseline** (the invisible line letters sit on), locking onto a natural visual reference the eye already tracks.

```css
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline; /* NOT center */
}
```

---

## 4.5 Line-Height Is Proportional

`1.5` is only a starting point—never blindly inherit one constant `line-height` across every line length and font size. Line spacing exists to help the eye return to the *next* line without double-reading or skipping lines.

### Accounting for Line Length

Longer lines force a longer horizontal eye jump back to the left edge, making line-skipping more likely:
- **Narrow columns:** tighter ratios around **`1.5`** work well.
- **Wide columns:** increase proportionally—up to **`2.0`** if lines run long.

### Accounting for Font Size

Line-height is **inversely proportional** to font size:
- **Small body/UI copy:** needs extra vertical leading (`1.5+`) so the eye tracks lines reliably.
- **Large headlines:** the eye barely needs help finding the next line—tight leading down to **`1.0`** looks crisp and cohesive.

```css
.hero-title { font-size: 48px; line-height: 1; }
.body-narrow { font-size: 16px; max-width: 24em; line-height: 1.5; }
.body-wide   { font-size: 16px; max-width: 48em; line-height: 1.85; /* up to 2 */ }
```

---

## 4.6 Not Every Link Needs a Color

High-contrast blue/underlined links help links stand out *inside long non-link prose*. In link-dense interfaces (sidebars, directories, card lists, settings menus), applying loud prose-link colors everywhere feels overwhelming.

- **Link-heavy UI:** use subtler differentiation—slightly **heavier font weight** or **darker neutral color**.
- **Peripheral, low-priority links:** skip default emphasis entirely; reveal **underline or color change strictly on `:hover`** (always preserve keyboard `:focus-visible` outlines for accessibility) so curious users discover them without stealing focus from primary actions.

```css
.dense-list a       { color: hsl(215, 25%, 24%); font-weight: 500; text-decoration: none; }
.dense-list a:hover { text-decoration: underline; }
.subtle-link        { color: inherit; text-decoration: none; }
.subtle-link:hover  { color: hsl(218, 78%, 45%); text-decoration: underline; }
```

---

## 4.7 Align with Readability in Mind

Default text alignment should match the language's reading direction (**left-aligned** for English and other LTR scripts).

### Don't Center Long Form Text

Center alignment works for **headlines and short standalone blocks (≤ 2–3 lines)**. Beyond that, left alignment almost always reads better. If one block inside a centered group runs too long, **rewrite and shorten the copy** rather than abandoning layout consistency.

### Right-Align Numbers

In data tables, **right-align numeric columns** (and their headers) so decimal points and place values line up vertically for instant scanning. Pair with `font-variant-numeric: tabular-nums;` when available.

```css
th.num, td.num { text-align: right; font-variant-numeric: tabular-nums; }
```

### Hyphenate Justified Text

Justified text can lend a formal print/magazine aesthetic, but without hyphenation it creates distracting **word-spacing rivers**. Always enable `hyphens: auto` (with a valid `lang` attribute on `<html>`) whenever using `text-align: justify`—otherwise stay left-aligned.

```css
.magazine-copy { text-align: justify; hyphens: auto; }
```

---

## 4.8 Use Letter-Spacing Effectively

By default, **trust the typeface designer** and leave tracking untouched. Adjust `letter-spacing` primarily in two proven scenarios.

### Tightening Headlines

Body-optimized sans-serifs (e.g., *Open Sans*) build wide tracking so small copy stays legible. When repurposed as **large headlines**, tighten tracking (e.g., **`letter-spacing: -0.05em`** as a strong starting illustration—adjust to taste per font) to mimic the crispness of dedicated headline faces like *Oswald*.

**One-way rule:** never do the reverse. Dedicated condensed/display fonts rarely read well at small body sizes even after loosening letter-spacing.

### Improving All-Caps Legibility

Normal sentence case gives the eye rich shape clues: letters sitting at x-height (`n, v, e`), **descenders** dropping below the baseline (`y, g, p`), and **ascenders** rising upward (`b, f, t`). All-caps text flattens every letter to identical height, making words harder to distinguish at default tracking.

**Fix:** loosen uppercase tracking—e.g., **`letter-spacing: 0.05em`** (or slightly wider at tiny sizes).

```css
.heading-from-body-font { font-size: 48px; letter-spacing: -0.05em; } /* tune per typeface */
.label-uppercase        { text-transform: uppercase; letter-spacing: 0.05em; }
```

---

## CJK / Non-Latin Adaptation Note

These principles originate from Latin-script UIs. When styling Chinese, Japanese, or Korean copy:
- **Line length:** full-width CJK glyphs pack roughly twice the visual density of Latin letters—aim for roughly **`25–40` CJK characters** per line rather than `45–75` Latin characters.
- **Script differences:** CJK has no uppercase, ascenders/descenders, x-height contrast, or English word-break hyphenation; skip uppercase tracking and `hyphens: auto` on pure CJK paragraphs.
- **Weight floor:** dense CJK strokes break down faster at thin weights than Latin—keep the `≥ 400` weight floor even more strictly.

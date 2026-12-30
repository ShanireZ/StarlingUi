# 05 — Color and Accessibility

Covers Chapter 5 (*Working with Color* / 色彩的运用): **7 core principles, 12 sub-techniques**.

---

## 5.1 Ditch Hex for HSL

Hex and RGB obscure visual similarity—two nearly identical blues look completely unrelated in hex code. Switch mental models and CSS authoring to **HSL** (`hue`, `saturation`, `lightness`):

- **Hue (`0–360°`):** angle on the color wheel (`0°` red, `120°` green, `240°` blue). Colors with the same hue read as the same color family.
- **Saturation (`0–100%`):** intensity/vividness. `0%` is pure grey (hue has **zero visible effect** when `S = 0%`); `100%` is maximally vivid.
- **Lightness (`0–100%`):** distance from black/white. `0%` is pure black, `100%` is pure white, and `50%` is the purest version of that hue.

### HSL vs. HSB

Design tools (Sketch/Figma/Photoshop) frequently expose **HSB** (Brightness), while browsers natively support **HSL** (Lightness). Do not swap their numbers:

- In **HSB**, `B = 0%` is always black, yet `B = 100%` is white **only when `S = 0%`**.
- When `S = 100%`, **`HSB(H, 100%, 100%)` equals `HSL(H, 100%, 50%)`**.

For web UI work, think and author in **HSL**.

---

## 5.2 You Need More Colors Than You Think

Five-color palette generators are useless for real apps—five hex codes cannot paint text, borders, surfaces, hover states, alerts, and charts.

### What You Actually Need

Build three color categories:

1. **Greys (8–10 shades):** text, backgrounds, panels, dividers, and form controls dominate every UI. Avoid pure `#000000` (looks unnatural); start from a deep charcoal grey and step smoothly to white. Three or four shades quickly leave you wishing for mid-tones, while 50 shades recreate decision fatigue.
2. **Primary color(s) (1–2 hues × 5–10 shades):** defines the product's recognizable look (actions, active nav, brand anchors). Light tints serve alert backgrounds; deep shades serve dark text on tints.
3. **Accent colors (multiple hues × 5–10 shades each):**
   - Eyecatching feature highlights (yellow, pink, teal).
   - Semantic states: destructive **red**, warning **yellow/amber**, positive trend **green**.
   - Categorical differentiation: chart series, calendar events, project tags.

Complex interfaces routinely need **up to ~10 distinct hues**, each with **5–10 shades**.

---

## 5.3 Define Your Shades Up Front

Never compute lighter/darker variants on the fly using CSS preprocessor `lighten()` / `darken()` functions—that creates 35 slightly different, inconsistent blues. Define fixed shade ramps upfront and pick strictly from them.

### Choose the Base Color First

Select the middle **base shade (`500`)** first. For primary and accent ramps, pick a tone that looks great as a **button background**. There is no universal "start at `L = 50%`" rule—every hue behaves differently, so judge by eye.

### Finding the Edges

Choose the **darkest shade (`900`)** and **lightest shade (`100`)** in real context:
- Darkest shade typically serves **text**.
- Lightest shade typically serves **tinted backgrounds**.

**Practical shortcut:** mock up a simple **alert component** (dark colored text over a light tinted background of the same hue) to lock both endpoints simultaneously. Start with the base hue and tune S and L by eye.

### Filling in the Gaps

Aim for **at least 5 shades**, ideally **9** (easy to bisect symmetrically):

1. Name endpoints and anchor: **`900`** (darkest), **`500`** (base), **`100`** (lightest).
2. Pick **`700`** (balanced midpoint between `900` and `500`) and **`300`** (balanced midpoint between `500` and `100`).
3. Bisect the four remaining gaps: **`800`**, **`600`**, **`400`**, **`200`**.

### What About Greys?

The exact base shade matters less for neutrals; start from both ends and fill evenly:
- Darkest grey: suitable for the **darkest body/heading text**.
- Lightest grey: suitable for **subtle off-white surface tints**.

### It's Not a Science

Treat the systematic ramp as a **starting point**, not rigid math. Once applied to real UI screens, expect to nudge saturation or lightness on individual shades by eye—just resist adding *extra* shade stops casually, or the constraint collapses.

---

## 5.4 Don't Let Lightness Kill Your Saturation

In HSL, moving lightness toward `0%` or `100%` **weakens perceived saturation**—the same `S%` looks far more vibrant at `L = 50%` than at `L = 90%`.

- **Compensation:** increase **saturation** as lightness moves further away from `50%` so light tints and deep shades avoid looking washed-out or muddy.
- When the base color is *already* at `S = 100%`, saturation cannot rise further—use perceived brightness and hue rotation instead.

### Use Perceived Brightness

Pure yellow `hsl(60, 100%, 50%)` looks dramatically brighter than pure blue `hsl(240, 100%, 50%)` despite identical HSL lightness (`50%`). Human vision weights RGB channels unevenly, measured by the **perceived brightness (HSP) formula**:

$$P = \frac{\sqrt{0.299\,r^2 + 0.587\,g^2 + 0.114\,b^2}}{255}$$

At `S = 100%`, `L = 50%`, perceived luminosity across `0°–360°` has **three peaks** and **three local minima**:
- **Brightest peaks:** `60°` (yellow, highest), `180°` (cyan), `300°` (magenta).
- **Darkest minima:** `0°` (red), `120°` (green), `240°` (blue, lowest).

### Changing Brightness by Rotating Hue

Adjusting *only* HSL lightness trades vividness for chalkiness (toward white) or muddiness (toward black). Rotating the hue alters perceived brightness *without* draining chroma:

- **To brighten a shade:** rotate hue toward the nearest **bright peak** (`60°`, `180°`, or `300°`).
- **To darken a shade:** rotate hue toward the nearest **dark minimum** (`0°`, `120°`, or `240°`).
- **Classic example (yellow ramp):** shifting yellow's hue toward **orange** as lightness drops keeps deep shades warm and rich instead of murky olive/brown.
- **Guardrail:** combine hue rotation with lightness adjustments in small doses, and **never rotate hue more than `20°–30°`** across a single ramp—beyond that, it reads as a completely different color family.

---

## 5.5 Greys Don't Have to Be Grey

Pure grey (`S = 0%`) contains zero color. Most polished UI "greys" actually carry noticeable saturation (`10%–25%+`), creating subtle personality and temperature.

### Color Temperature

Like warm-white vs. cool-white bulbs:
- **Cool greys:** saturate lightly with **blue** (`~207°–210°`).
- **Warm greys:** saturate lightly with **yellow / orange** (`~39°–41°`).

**Consistency rule:** raise saturation slightly on the **lighter and darker ends** so extreme stops hold the same perceived temperature instead of turning flat neutral next to mid-tones.

Reference 5-stop HSL comparison across identical lightness stops (`28%, 43%, 58%, 76%, 88%`):

| Stop | Neutral (`S = 0%`) | Cool grey (blue-tinted) | Warm grey (yellow/orange-tinted) |
| --- | --- | --- | --- |
| Dark (`L 28%`) | `hsl(0, 0%, 28%)` | `hsl(209, 15%, 28%)` | `hsl(41, 15%, 28%)`* |
| Mid-dark (`L 43%`) | `hsl(0, 0%, 43%)` | `hsl(207, 12%, 43%)` | `hsl(40, 12%, 43%)` |
| Mid (`L 58%`) | `hsl(0, 0%, 58%)` | `hsl(208, 12%, 58%)` | `hsl(39, 12%, 58%)` |
| Light (`L 76%`) | `hsl(0, 0%, 76%)` | `hsl(210, 16%, 76%)` | `hsl(39, 16%, 76%)` |
| Very light (`L 88%`) | `hsl(0, 0%, 88%)` | `hsl(208, 21%, 88%)` | `hsl(39, 21%, 88%)` |

*(\*Source-diagram erratum corrected: the original warm-grey diagram printed `H 41%` with a stray percent sign; CSS hue takes degrees/unitless numbers, `41`, not `%`.)*

---

## 5.6 Accessible Doesn't Have to Mean Ugly

Follow **WCAG 2.1 contrast ratio** minimums:
- **Normal text (`< 24px` regular / `< 18.66px` bold; roughly `< ~18px` as a quick rule):** **`≥ 4.5:1`** (AA) / **`≥ 7:1`** (AAA).
- **Large text (`≥ 24px` / `18pt` regular, or `≥ 18.66px` / `14pt` bold):** **`≥ 3:1`** (AA). *(Note: `20px` regular text still counts as normal text and requires `4.5:1`.)*

Benchmark neutral greys on `#ffffff`:

| Text color | Contrast vs. `#fff` | Normal text | Large text |
| --- | --- | --- | --- |
| `hsl(0, 0%, 59%)` | `2.96:1` | Fail | Fail |
| `hsl(0, 0%, 54%)` | `3.45:1` | Fail | AA |
| `hsl(0, 0%, 42%)` | `5.33:1`* | AA | AAA |
| `hsl(0, 0%, 33%)` | `7.57:1` | AAA | AAA |

*(\*Exact WCAG 2.1 sRGB calculation; original diagram printed `5.41:1` due to rounding/older luminance formula.)*

### Flipping the Contrast

Placing white text on colored backgrounds (badges, tags, banners) often forces the background far darker than expected to clear `4.5:1`, causing minor labels to scream for attention and break visual hierarchy.

**Fix:** invert polarity—use a **light tinted background** with **dark saturated text** of the same hue. The hue stays expressive while receding politely into the hierarchy.

```css
/* Loud & distracting (passes AA at 4.67:1, yet pulls too much focus; lighter mid-tones like hsl(160, 65%, 42%) fail at 2.73:1) */
.badge-loud { background: hsl(160, 72%, 30%); color: #fff; }

/* Accessible and hierarchically calm (6.43:1 AA) */
.badge-calm { background: hsl(160, 70%, 92%); color: hsl(160, 78%, 22%); }
```

### Rotating the Hue

Colored *secondary text* on a colored *dark background* is harder: raising lightness in the same hue makes text nearly white, erasing distinction from primary white headings.

**Fix:** rotate hue slightly toward a **brighter peak** (`cyan ~180°`, `magenta ~300°`, or `yellow ~60°`) so WCAG contrast climbs while rich color stays intact. Concrete contrast comparison on deep indigo `hsl(240, 34%, 34%)`:

- Same hue, washed out: `hsl(240, 44%, 89%)` → **`7.39:1` (AAA)** *(original diagram printed `8.37:1`)*, yet reads nearly pale grey-white.
- Rotated toward cyan: **`hsl(188, 100%, 85%)`** → **`8.65:1` (AAA)** *(original diagram printed `8.71:1`)*, clearly vibrant blue-cyan and subordinate to crisp white titles.

*(Note: unlike single-hue shade ramps—capped at `≤ 20°–30°` in §5.4—rotating secondary text on a dark colored panel crosses further across the wheel, here `52°`, intentionally creating a distinct harmonious accent.)*

---

## 5.7 Don't Rely on Color Alone

Color must **reinforce** information your UI already communicates—never carry meaning by itself, or colorblind users (especially red-green CVD) lose critical status signals.

- **Metric deltas / statuses:** pair green/red tints with explicit **directional icons** (`↑`/`↓`, `✓`/`!`) and signs (`+`/`−`).
- **Multi-series line charts:** rather than distinguishing lines purely with unrelated hues, differentiate series by **lightness/shade contrast** (dark vs. medium vs. light—plus distinct dash patterns or markers where helpful), because discriminating light vs. dark is far easier for colorblind viewers than separating two mid-tone hues.

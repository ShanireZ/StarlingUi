# 07 — Images and Media

Covers Chapter 7 (*Working with Images* / 图片的运用): **4 core principles, 10 sub-techniques**.

---

## 7.1 Use Good Photos

Weak photography drags down an otherwise polished interface. If you need photography and are not a strong photographer, only two paths work:

1. **Hire a professional photographer** for domain-specific scenes (lighting, composition, and color craft take years).
2. **Use high-quality stock photography** for general subjects (paid libraries or free high-standard libraries like **Unsplash**).

Never build a design around placeholder frames planning to swap in casual phone snapshots later.

---

## 7.2 Text Needs Consistent Contrast

### The Problem with Background Photos

Photographs span a wide **dynamic range** (bright highlights and deep shadows):
- White text disappears over bright patches.
- Dark text disappears over shadow patches.

**Fix:** compress the image's dynamic range so text contrast stays consistent across every glyph. Use any of these **four distinct techniques** (alone or lightly combined).

### Add an Overlay

Place a semi-transparent **scrim** between image and text:
- **Dark overlay** tames bright highlights so **light text** pops.
- **White overlay** lifts deep shadows so **dark text** reads cleanly.

```css
.hero-overlay {
  position: relative;
  overflow: hidden;
}
.hero-overlay::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 0;
  background: hsla(220, 30%, 10%, 0.60); /* clamps pure #fff glare to 4.69:1 vs #fff (AA normal) */
  pointer-events: none;
}
.hero-overlay .hero-content {
  position: relative;
  z-index: 1;
  color: #fff;
}
```

### Lower the Image Contrast

A uniform overlay darkens or brightens the *entire* photo evenly. Lowering the photo's **own contrast** gives finer control by pulling highlights down and shadows up toward the mid-tone.

- **Side effect:** lowering contrast shifts perceived overall brightness, so **compensate with `brightness()`** afterward.

```css
.hero-img-low-contrast {
  filter: contrast(0.6) brightness(0.55); /* clamps pure #fff to rgb(112,112,112) = 4.95:1 vs #fff */
}
```
*(Keep overlay text in a sibling with `position: relative; z-index: 1;` above the positioned `<img>` so the filter does not darken text. For pure white glare, `brightness(0.75)` leaves `#fff` at only `2.85:1`, failing both `4.5:1` and `3:1`.)*

### Colorize the Image

Tinting a photo with a single brand color both stabilizes text contrast and harmonizes photography with brand identity. **Exact 3-step recipe:**

1. **Lower image contrast** to flatten extreme lights/darks.
2. **Desaturate the image** (`grayscale(100%)` / `saturate(0%)`) to strip clashing colors.
3. **Fill with a solid brand color** blended via **`multiply`**.

```css
.hero-tint-wrap {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  background: hsl(218, 78%, 42%); /* solid brand fill (6.79:1 vs #fff) */
}
.hero-tint-wrap img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: contrast(0.8) grayscale(100%); /* Steps 1 & 2 */
  mix-blend-mode: multiply;              /* Step 3 */
  z-index: 0;
}
.hero-tint-wrap .hero-content {
  position: relative;
  z-index: 1; /* keep white text in a sibling above so it is never multiplied */
  color: #fff;
}
```

### Add a Text Shadow

To preserve maximum natural light/dark variation in the photo, add a **soft, zero-offset glow/halo** behind the text—boost contrast strictly where glyphs sit without drawing a crisp drop shadow. Pair with a lighter contrast reduction when needed.

```css
.hero-headline {
  color: #fff;
  text-shadow: 0 0 50px hsla(0, 0%, 0%, .4);
}
```

---

## 7.3 Everything Has an Intended Size

Everyone knows upscaling raster images makes them blurry; three subtler scaling traps catch developers just as often.

### Don't Scale Up Icons

Even though SVGs stay vector-sharp, icons authored for **`16–24px`** look empty, clumsy, and chunky when blown up **3×–4×** for a marketing feature row.

**Fix:** keep the icon close to its native size and **enclose it inside a larger colored shape** (circle or rounded square) to fill the visual footprint gracefully.

```css
.feature-icon-wrap {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: hsl(214, 90%, 93%);
  color: hsl(218, 78%, 45%);
}
.feature-icon-wrap svg {
  width: 24px; /* near authored size */
  height: 24px;
}
```

### Don't Scale Down Screenshots

Shrinking a full desktop app screenshot by `70%` crushes `16px` UI text into unreadable `4px` smudges, tempting visitors to squint at noise.

**Three fixes:**
1. **Capture at a smaller viewport** (e.g., tablet layout) and give the frame enough width so minimal scaling is needed.
2. **Crop a focused partial region** so key UI details display near `1:1` inside a small card.
3. **Draw a simplified "mini-UI" schematic** when you truly must fit the whole app into a tiny box—strip micro-details and replace small body text with clean horizontal placeholder lines.

### Don't Scale Down Icons, Either

Shrinking a detailed `128px` logo down to a **`16px` favicon** forces the browser to crush every curve into 16 square pixels, yielding mush.

**Fix:** redraw a **minimal simplified mark** specifically for the small target size so *you* control which strokes survive, not the browser rasterizer.

---

## 7.4 Beware User-Uploaded Content

You cannot pre-tune contrast, hue, or composition for images uploaded by users—build defensive framing rules instead.

### Control the Shape and Size

Displaying uploads at their intrinsic aspect ratio shatters grid alignment. Force every upload into a **fixed-aspect centered container** and crop overflow:

- For CSS background images: `background-size: cover; background-position: center;`.
- For `<img>` elements: fixed dimensions / `aspect-ratio` + `object-fit: cover; object-position: center;`.

```css
.user-photo {
  width: 48px;
  height: 48px;
  object-fit: cover;
  object-position: center;
  border-radius: 50%;
}
```

### Prevent Background Bleed

When a user's photo has a background similar to your UI background (e.g., white portrait on a white card), the edge dissolves and the image loses its shape.

Avoid hard solid borders that clash with photo colors; instead use either:
1. A **subtle inner shadow** (`box-shadow: inset 0 2px 4px 0 hsla(0, 0%, 0%, .06);`).
2. A **semi-transparent `1px` inner border** (`box-shadow: inset 0 0 0 1px hsla(0, 0%, 0%, .1);`) if you dislike the slight recessed feel.

**CSS rendering rule:** `box-shadow: inset` directly on an `<img>` paints **behind** opaque image pixels and is invisible. Wrap the image and draw the inset ring on a `::after` overlay:

```css
.avatar-frame {
  position: relative;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
}
.avatar-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.avatar-frame::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  /* Option A: subtle inner border (or swap to inset 0 2px 4px 0 hsla(0, 0%, 0%, .06)) */
  box-shadow: inset 0 0 0 1px hsla(0, 0%, 0%, .1);
  pointer-events: none;
}
```

*(\*Source-diagram erratum corrected: the original inset-shadow example repeated the negative-example caption `border: 2px solid hsl(212, 12%, 72%)` on both sides. The real CSS uses an inset `box-shadow` drawn on a wrapper overlay.)*

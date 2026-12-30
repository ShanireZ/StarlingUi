# 06 — Depth and Elevation

Covers Chapter 6 (*Creating Depth* / 营造层次感): **5 core principles, 9 sub-techniques**.

---

## 6.1 Emulate a Light Source

Making elements look raised above or recessed into the page rests on one physical law.

### Light Comes from Above

- A **raised** panel catches light on its **top edge** (brighter) and hides its **bottom edge** from the sky (darker).
- A **recessed** panel has its **top edge shaded** by the overhanging lip (darker) and its **bottom edge angled upward** toward light (brighter).

Our brains infer 3D profile strictly from those opposing light/dark edges.

### Simulating Light in a UI

First decide the element's physical profile; because viewers typically look slightly downward at a screen, show the **top edge** of raised controls and the **bottom edge** of recessed controls.

**Raised elements (e.g., primary button)**
1. Lighten the top edge with a **hand-picked lighter opaque shade** (top border or `inset` shadow)—avoid translucent white overlays, which desaturate the underlying fill.
2. Add a **small, tight, dark downward shadow** (small vertical offset, tight blur—like real shadows beneath wall outlets or window sills).

```css
.btn-raised {
  background: hsl(224, 72%, 56%);
  color: #fff;
  box-shadow:
    inset 0 1px 0 hsl(224, 84%, 74%), /* hand-picked lit top rim (opaque) */
    0 1px 3px hsla(0, 0%, 0%, .2);    /* tight downward cast shadow */
}
```

**Inset / recessed elements (e.g., upload well, text input, checkbox)**
1. Highlight the **bottom outer lip** slightly (via `border-bottom` or a positive-Y outer `box-shadow`) so it appears angled toward the sky.
2. Add a **small dark inset shadow** at the top edge (positive vertical offset so it never leaks along the bottom).

```css
.well-recessed {
  background: hsl(228, 12%, 27%);
  box-shadow:
    0 2px 0 hsla(0, 0%, 100%, .15),          /* lit bottom outer lip* */
    inset 0 2px 2px hsla(0, 0%, 0%, 0.1);    /* top inner shadow */
}
```

*(\*Source-diagram erratum corrected: the original inset-well diagram printed `box-shadow: 0 -2px 0 hsla(0, 0%, 100%, .15);` while pointing to the **bottom** outer lip. In CSS, negative Y puts an outer shadow above the top edge; use **positive** `0 2px 0` for the bottom outer lip—or `inset 0 -1px 0` if lighting the inside bottom edge. Note that a white outer bottom highlight reads only on a slightly tinted/dark canvas, not pure `#fff`.)*

### Don't Get Carried Away

Borrow subtle cues from physical light to add depth, not photorealism. Over-tweaking bevels, highlights, and deep realistic shading produces cluttered, dated interfaces.

---

## 6.2 Use Shadows to Convey Elevation

Shadows position elements along a virtual **z-axis**, drawing attention proportionally to closeness:

| Elevation | Visual feel | Typical UI components |
| --- | --- | --- |
| Small | Slightly raised; noticed without dominating | Resting buttons, subtle cards |
| Medium | Suspended clearly above the page | Dropdown menus, popovers |
| Large | Closest to the user; demands focus | Modal dialogs, blocking overlays |

### Establishing an Elevation System

Just like color, type, and spacing, freeze a **5-level shadow scale**: pick the smallest and largest shadows first, then interpolate the middle three roughly linearly.

Exact **5-step single-layer shadow scale** *(valid CSS `0%` lightness added where original diagram omitted it)*:

```css
:root {
  --shadow-1: 0 1px 3px hsla(0, 0%, 0%, .2);
  --shadow-2: 0 4px 6px hsla(0, 0%, 0%, .2);
  --shadow-3: 0 5px 15px hsla(0, 0%, 0%, .2);
  --shadow-4: 0 10px 24px hsla(0, 0%, 0%, .2);
  --shadow-5: 0 15px 35px hsla(0, 0%, 0%, .2);
}
```

### Combining Shadows with Interaction

Use elevation dynamically to give immediate tactile feedback:
- **Drag-and-drop reorder:** elevate the grabbed item to a larger shadow so it visibly lifts out of the list.
- **Active button press:** shrink or remove the shadow on `:active` so the button feels pushed *into* the page.

Always ask *"Where on the z-axis should this live?"*—then pick the matching token.

---

## 6.3 Shadows Can Have Two Parts

Refined elevation shadows layer **two distinct shadows**, each doing a different physical job:

1. **Direct-light cast shadow:** larger, softer, larger vertical offset and blur radius.
2. **Ambient-occlusion shadow:** tighter, darker, smaller vertical offset and blur radius directly underneath the object where ambient light cannot reach.

Splitting them lets the wide shadow stay soft and natural while keeping the edge close to the element crisp.

### Accounting for Elevation

As a real object lifts farther off a table, the **tight dark ambient-occlusion shadow fades away** (strongest at level 1, vanishing completely by level 5).

Exact **5-step two-layer elevation scale**:

```css
:root {
  --elev-1:
    0 1px 3px hsla(0, 0%, 0%, .12),
    0 1px 2px hsla(0, 0%, 0%, .24);
  --elev-2:
    0 3px 6px hsla(0, 0%, 0%, .15),
    0 2px 4px hsla(0, 0%, 0%, .12);
  --elev-3:
    0 10px 20px hsla(0, 0%, 0%, .15),
    0 3px 6px hsla(0, 0%, 0%, .10);
  --elev-4:
    0 15px 25px hsla(0, 0%, 0%, .15),
    0 5px 10px hsla(0, 0%, 0%, .05); /* erratum fixed: source printed .5 instead of .05 */
  --elev-5:
    0 20px 40px hsla(0, 0%, 0%, .2); /* ambient layer disappears at max elevation */
}
```

*(\*Source-diagram erratum corrected: the original two-layer diagram omitted `0%` lightness and printed `.5` on level 4's ambient layer inside the decreasing sequence `.24 → .12 → .10 → [.05] → none`. Using `.05` preserves the physical fade.)*

---

## 6.4 Even Flat Designs Can Have Depth

Flat designs omit blurred shadows and gradients—yet can still communicate clear layers.

### Using Color to Convey Depth

Especially across shades of the same hue, **lighter surfaces appear closer** (raised) and **darker surfaces appear further away** (recessed). This complements shadowed designs too—color is simply another z-axis cue.

### Using Solid Shadows

Create crisp flat elevation with a **short, zero-blur, vertically offset solid shadow**:

```css
.card-flat-depth {
  background: #fff;
  box-shadow: 0 3px 0 hsl(220, 7%, 83%);
}
```

---

## 6.5 Overlap Elements to Create Layers

Break flat stacking by letting elements **bridge boundaries**:
- Offset a card across the seam between **two different background colors**.
- Make a featured element **taller than its parent container** so it overlaps both top and bottom edges.
- Float small component controls (e.g., carousel arrows) partway across the edge of the media frame.

### Overlapping Images

Layered photos or avatars visually clash where textures touch. Give each foreground image an **"invisible border"** matching the surrounding background color to guarantee a crisp separating gap while preserving layered depth.

```css
.avatar-stack {
  --page-bg: #fff; /* match exact surrounding background */
  display: inline-flex;
}
.avatar-stack img {
  border-radius: 50%;
  box-shadow: 0 0 0 3px var(--page-bg); /* avoids shifting intrinsic image size */
}
.avatar-stack img + img {
  margin-left: -10px;
}
```

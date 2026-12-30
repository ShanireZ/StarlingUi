# 02 — Visual Hierarchy

Covers Chapter 2 (*Hierarchy is Everything* / 层级就是一切): **8 core principles, 7 sub-techniques**.

---

## 2.1 Not All Elements Are Equal

Good visual design is not surface decoration—**visual hierarchy** (how important each element *appears* relative to its neighbors) is the single highest-leverage factor that makes an interface look intentionally designed.

- When every element competes at full volume, the screen reads as noisy clutter even with decent fonts and colors.
- Deliberately **de-emphasizing secondary and tertiary information** while accentuating primary information transforms the exact same palette, typeface, and layout into a calm, legible interface.

---

## 2.2 Size Isn't Everything

Relying solely on font size produces oversized headlines and unreadably tiny metadata. Share the hierarchy workload across **size, font weight, and color**.

- Bolding a primary element lets you keep a reasonable font size while still signaling priority.
- Softening supporting copy's color communicates secondary status without shrinking text below readable limits.

### Recommended Minimums for Most Interfaces

**Text colors (2–3 tiers):**
1. **Dark neutral** — primary content (article titles, main values, key headings).
2. **Medium grey** — secondary content (publication dates, metadata, supporting text).
3. **Lighter grey** — tertiary content (footer copyrights, minor disclaimers).

**Font weights (2 tiers):**
1. **Normal** (`400` or `500`, depending on typeface) — most body and UI copy.
2. **Heavier** (`600` or `700`) — emphasized labels, titles, primary figures.

**Hard readability floor:** avoid font weights **below `400`** (such as `200`/`300`) for UI and small text—they may work on giant display headlines, but collapse at small sizes. De-emphasize with lighter color or smaller size instead.

```css
.title     { font-size: 16px; font-weight: 600; color: hsl(215, 28%, 17%); } /* 14.68:1 vs #fff */
.meta      { font-size: 14px; font-weight: 400; color: hsl(215, 18%, 35%); } /* 7.37:1 vs #fff */
.copyright { font-size: 12px; font-weight: 400; color: hsl(215, 16%, 47%); } /* 4.70:1 vs #fff (AA) */
```

---

## 2.3 Don't Use Grey Text on Colored Backgrounds

Light grey text lowers contrast on a **white** background only because grey moves closer to white. On a **colored** background, neutral grey clashes and looks dirty—it moves *away* from the background hue instead of toward it.

- **Core mechanism:** hierarchy comes from **reduced contrast toward the background color**, not from greyness.
- **Why translucent white fails:** `rgba(255, 255, 255, 0.65)` *does* reduce contrast, but tends to look chalky, washed out, or *disabled*—and when placed over photos or patterns, the background visibly bleeds through the glyphs.
- **Correct technique:** hand-pick a solid color using the **same hue as the background**, then adjust **saturation and lightness** until contrast feels subordinate yet vibrant.

```css
/* Avoid on saturated blue */
.banner-bad  { background: hsl(216, 78%, 45%); color: #b8c2cc; }                /* muddy grey */
.banner-wash { background: hsl(216, 78%, 45%); color: rgba(255, 255, 255, .6); } /* washed out */

/* Preferred: same hue, adjusted S & L (hsl(216, 90%, 92%) passes WCAG AA 4.63:1 vs. hsl(216, 78%, 45%)) */
.banner-good { background: hsl(216, 78%, 45%); color: hsl(216, 90%, 92%); }
```

---

## 2.4 Emphasize by De-emphasizing

When a primary element does not stand out and adding more weight, size, or color feels cluttered, **stop boosting the hero—mute everything competing with it**.

- **Active navigation item:** instead of making the active tab louder and louder, soften the **inactive** links with a quieter color so the active item pops naturally.
- **Competing sidebar:** if a shaded sidebar distracts from the main workspace, **remove the sidebar's background color altogether** and let the navigation sit directly on the main page canvas.

```css
/* De-emphasize inactive peers instead of over-styling active state */
.nav-item           { color: hsl(215, 16%, 45%); font-weight: 500; } /* 5.06:1 vs #fff (AA) */
.nav-item.is-active { color: hsl(215, 28%, 17%); font-weight: 600; } /* 14.68:1 vs #fff */

/* Let sidebar recede onto the page canvas */
.sidebar { background: transparent; }
```

---

## 2.5 Labels Are a Last Resort

*(Note: this rule governs **displaying read-only data**, not accessible `<label>` elements on form inputs.)*

Rendering database fields blindly as `Label: Value` flattens every field to identical visual weight and kills hierarchy.

### You Might Not Need a Label at All

- **Format communicates type:** `janedoe@example.com` is obviously an email, `(555) 765-4321` is a phone number, and `$19.99` is a price.
- **Context fills the gap:** `"Customer Support"` displayed beneath an employee's name needs no `"Department:"` prefix.

Dropping redundant labels frees you to style identifying/important facts cleanly.

### Combine Labels and Values

When a bare value would be ambiguous, fold the label naturally into the value phrase so you can style the whole unit expressively:

| Before (`Label: Value`) | After (combined phrase) |
| --- | --- |
| `In stock: 12` | `12 left in stock` |
| `Bedrooms: 3` | `3 bedrooms` |

### Labels Are Secondary

When labels *are* needed—such as dashboards displaying multiple comparable items for rapid scanning—treat the **value** as primary and de-emphasize the **label** using smaller size, lower contrast, lighter weight, or all three.

```css
.metric-label { font-size: 12px; font-weight: 400; color: hsl(215, 16%, 47%); }
.metric-value { font-size: 24px; font-weight: 600; color: hsl(215, 28%, 17%); }
```

### When to Emphasize a Label

Exception for **label-seeking interfaces**, such as dense product **technical specification sheets**: a shopper scanning for a phone's thickness searches for the word **`Depth`**, not `"7.6mm"`.

- In these screens, make the **label** slightly darker/more prominent than the value.
- Do **not** over-mute the value—it remains critical data. A darker neutral label with a slightly softer neutral value is usually sufficient.

```css
/* Spec-sheet exception: user scans for the label name */
.spec-row dt { font-size: 14px; font-weight: 600; color: hsl(215, 28%, 17%); }
.spec-row dd { font-size: 14px; font-weight: 400; color: hsl(215, 16%, 38%); }
```

---

## 2.6 Separate Visual Hierarchy from Document Hierarchy

Semantic HTML matters for accessibility and structure (`<h1>`–`<h6>`), but **browser default heading sizes are built for documents (articles/books), not application UIs**.

- Labeling *"Manage Account"* as `<h1>` is semantically correct, yet defaulting `<h1>` to `36px–48px` lets an administrative title overpower the actual form controls users came to edit.
- Many app section headings function more like **labels** than headlines: the *section content* is the star, so headings should often be small and understated.
- At the extreme, keep section headings in the DOM for screen readers while hiding them visually (`.sr-only`) when surrounding content is completely self-explanatory.

**Rule:** choose HTML tags purely for **semantics**; style font size, weight, and color purely for **visual hierarchy**.

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

---

## 2.7 Balance Weight and Contrast

Bold text feels louder than regular text because **more surface area is covered by ink pixels**. The same area-versus-prominence law applies to icons, borders, and dividers.

### Using Contrast to Compensate for Weight

Icons—especially **solid filled icons**—pack heavy pixel mass. Placed beside normal text at the exact same color, an icon visually overpowers the text. Since you cannot always change an icon's "weight," **soften its color (lower contrast)** as a counterweight so icon and text read as balanced.

```css
.nav-item      { color: hsl(215, 25%, 24%); }
.nav-item svg  { color: hsl(215, 16%, 55%); } /* 3.56:1 vs #fff (>= 3:1 non-text); softens heavy icon fill */
```

### Using Weight to Compensate for Contrast

The inverse holds too: when a `1px` soft border feels too faint to separate elements, yet darkening the color makes the UI feel harsh and noisy, **increase the border's weight (thickness)** while keeping the color soft.

```css
/* Soft, clearly legible divider without harsh dark lines */
.feed-item + .feed-item {
  border-top: 2px solid hsl(210, 23%, 95%);
}
```

---

## 2.8 Semantics Are Secondary

Do not style every button purely by semantic meaning (blue for save, green for export, yellow for archive, red for delete). Every action on a screen sits on an **importance pyramid**:

| Tier | Role | Frequency | Recommended styling |
| --- | --- | --- | --- |
| **Primary** | Usually **one** main action per view | Core task | Solid, high-contrast background fill |
| **Secondary** | Supporting actions | Moderate | Outlined style or lower-contrast neutral fill |
| **Tertiary** | Rare, auxiliary actions | Low | Discoverable, unobtrusive link-like styling |

Hierarchy-first buttons reduce noise and clarify the user's primary path immediately.

### Destructive Actions

Severe consequences do **not** automatically justify a huge, solid red button on the main screen:

1. On the main page where the destructive action is *not* the primary task, style it as a **secondary or tertiary** control.
2. Put a **confirmation step** (dialog/modal) in front of execution—inside that dialog, the destructive action *is* the primary action, so give it the big, bold, high-contrast red treatment there.

```css
.btn-primary            { background: hsl(218, 78%, 50%); color: #fff; }
.btn-secondary          { background: transparent; color: hsl(215, 25%, 27%); border: 1px solid hsl(215, 16%, 78%); }
.btn-tertiary           { background: transparent; color: hsl(215, 16%, 42%); text-decoration: none; }
.btn-danger-confirm     { background: hsl(0, 74%, 44%); color: #fff; } /* confirmation step only */
```

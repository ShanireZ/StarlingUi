# 01 — Process, Personality, and Systems

Covers Chapter 1 (*Starting from Scratch* / 从零开始): **5 core principles, 12 sub-techniques**.

---

## 1.1 Start with a Feature, Not a Layout

Designing a new product fails fastest when you start with the application **shell** (top navbar vs. sidebar, left vs. right nav links, boxed container vs. full-bleed canvas, logo placement). You cannot make informed navigation decisions before real features exist—an application is a collection of features, not a frame waiting for content.

**Practice:**
1. Pick one concrete, high-value feature first (for a flight-booking app, start with *search flights*).
2. List only the controls that feature genuinely needs:
   - origin city input
   - destination city input
   - departure date input
   - return date input
   - search button
3. Design and build that feature standalone. Many products discover they need far less surrounding chrome than assumed (a minimal search-first landing screen often replaces an entire nav shell).

---

## 1.2 Detail Comes Later

In early exploration, ignore typefaces, shadows, icons, and pixel tweaks. Those details matter later, but optimizing them prematurely slows layout exploration and locks you into weak structures.

If working in a browser or high-fidelity design tool tempts you into premature polish, sketch multiple layout options on paper with a **thick felt marker (e.g., a Sharpie)**—the broad tip makes fine fiddling physically impossible.

### Hold the Color

Even when moving into higher fidelity (HTML/CSS or vector mockups), **start strictly in grayscale**. Without hue, you are forced to solve hierarchy using **spacing, contrast, and size** alone. Adding color later onto a strong grayscale structure is straightforward; painting color over weak hierarchy never fixes it.

### Don't Over-Invest

Low-fidelity artifacts exist purely to help you decide fast so you can build the real product. Sketches and wireframes are **disposable**—users never interact with static mockups. Explore ideas, make the layout decision, discard the artifact, and move to code.

---

## 1.3 Don't Design Too Much

Do **not** design every screen and edge case before writing code. Imagining how features interact in the abstract hides real complexity:

- What does the UI do when a user has **2,000 contacts** instead of 5?
- Where do validation errors render inside a crowded form?
- How does a calendar display **two overlapping meetings**?

### Work in Cycles

Replace big-design-up-front with short build-and-iterate loops:

1. Design a simple version of the **next feature** you are building.
2. **Build it in real code** as soon as the basic layout feels sound.
3. Encounter real-world edge cases inside the live, interactive UI—fixing them there is vastly easier than predicting them in a static tool.
4. Polish that working version until no obvious issues remain, then switch back to design mode for the next feature.

### Be a Pessimist

Do **not** imply functionality you are not ready to ship. If you design a comment composer with an un-scoped file-attachment zone on day one, hitting unexpected backend complexity (storage, uploads, permissions, cleanup) stalls the *entire* comment feature. A text-only comment box beats zero shipped comments.

- **Default assumption:** every new feature will be harder to build than expected.
- **Scope rule:** design the smallest shippable version first.
- **Deferral rule:** if a detail is "nice to have," leave it out of v1 and design it later when you build it.

---

## 1.4 Choose a Personality

Every interface communicates a personality—a banking app signals *security and professionalism*, while a modern consumer startup feels *playful and energetic*. Personality is not vague magic; four concrete levers control it.

### Font Choice

| Personality target | Typeface direction |
| --- | --- |
| Elegant, classic, editorial | Serif typeface |
| Playful, approachable, energetic | Rounded sans-serif typeface |
| Neutral, plain, or letting color/imagery lead | Neutral sans-serif typeface |

### Color

Color psychology should **explain** why a palette feels right—never blindly replace visual judgment with rigid theory:

- **Blue:** safe, familiar, dependable (rarely rejected by stakeholders or users).
- **Gold / amber:** expensive, refined, prestigious.
- **Pink:** playful, lighthearted, less serious.

Always verify with your own eyes whether the hue harmonizes with the product domain.

### Border Radius

Small details shift tone dramatically:

| Radius setting | Signal |
| --- | --- |
| Small (e.g., `2px–4px`) | Neutral; adds almost no personality of its own |
| Large (e.g., `8px–16px` / pills) | Playful, friendly, softer |
| Zero (`0px` sharp corners) | Serious, formal, structured |

**Consistency rule:** pick one corner character and stick with it. Mixing sharp square elements and heavily rounded elements in the same UI almost always looks worse than committing to either one.

### Language

UI copy shapes personality as strongly as—often more strongly than—fonts or colors.

- Formal, restrained phrasing reads official and corporate.
- Conversational, warm wording immediately makes the product feel friendly.

### Deciding What You Actually Want

When your gut direction is unclear:
1. Survey other websites and apps your **target audience** already uses and trusts.
2. Match the broader cultural register (serious business vs. light humor) when appropriate.
3. Avoid borrowing heavily from **direct competitors**—you will look like a second-rate clone.

---

## 1.5 Limit Your Choices

Millions of hex colors and thousands of fonts create **decision paralysis**. Micro-decisions consume disproportionate time when multiple options look "okay":

- `12px` vs. `13px` text?
- `10%` vs. `15%` shadow opacity?
- `24px` vs. `25px` avatar height?
- `medium` (`500`) vs. `semibold` (`600`) button label?
- `18px` vs. `20px` heading bottom margin?

### Define Systems in Advance

Never open an unbounded color picker or nudge pixels one at a time for every element. Pay the selection cost **once**:

- Pick from **8–10 pre-defined shades** per color instead of inventing a new blue mid-screen.
- Pick from a **constrained type scale** instead of tuning font sizes pixel by pixel.

### Designing by Process of Elimination

Constrained options make choices obvious via bracketing:

1. Start with a sensible guess from your scale (e.g., icon size scale `12px, 16px, 24px, 32px`; guess `16px`).
2. Compare your guess side by side against its **immediate neighbors** (`12px` and `24px`).
3. Two options usually look clearly wrong immediately:
   - If **both neighbors** look wrong, the middle guess wins.
   - If **one neighbor** looks clearly better, treat that neighbor as the new center and compare against *its* neighbors until the middle option wins.

Because scale values are perceptibly distinct, the right answer surfaces quickly with zero guesswork.

### Systematize Everything

Every repeating low-level decision is a candidate for a finite token set:

1. Font size
2. Font weight
3. Line height
4. Color
5. Margin
6. Padding
7. Width
8. Height
9. Box shadows
10. Border radius
11. Border width
12. Opacity

You do not need every scale finished on day one—just stay **system-minded**. Whenever a micro-decision feels slow, extract a small reusable scale so you never solve the same question twice.

```css
/* Example starter token mindset (values refined in Ch. 03–06) */
:root {
  --radius-none: 0px;
  --radius-sm: 4px;   /* neutral default */
  --radius-md: 8px;
  --radius-lg: 16px;  /* playful alternative — pick one character */
  --border-w-1: 1px;
  --border-w-2: 2px;
  --border-w-4: 4px;
  --weight-normal: 400;
  --weight-strong: 600;
}
```

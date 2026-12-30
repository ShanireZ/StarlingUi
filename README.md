# Starling UI

**Languages:** English | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

Starling UI (`starling-ui`) is a portable Agent Skill that turns developer-focused UI design principles into concrete, auditable rules for web and app interfaces—covering process, visual hierarchy, layout and spacing, typography, color and accessibility, depth and elevation, media handling, component polish, and a complete EN / zh-CN / zh-TW terminology glossary.

It is packaged as a multi-host plugin repository compatible with Codex, Claude Code, and Antigravity.

## Repository Layout

- `plugins/starling-ui/` — Plugin wrapper (`plugin.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `README.md`, `LICENSE`, `NOTICE`)
- `plugins/starling-ui/skills/starling-ui/` — Canonical skill source:
  - `SKILL.md` — Core workflow, routing table, quick-reference scales, and failure modes
  - `agents/openai.yaml` — Implicit invocation policy (`allow_implicit_invocation: true`)
  - `references/` — Ten progressive-disclosure guides covering all 9 UI design chapters, an end-to-end review checklist, and the EN / zh-CN / zh-TW glossary
  - `LICENSE.txt`, `NOTICE.txt` — Standalone skill license and provenance notices
- `.agents/plugins/marketplace.json` — Codex marketplace catalog
- `.claude-plugin/marketplace.json` — Claude Code marketplace catalog
- `docs/superpowers/specs/2026-12-30-starling-ui-design.md` — Approved design specification

## Reference Guides

1. [01-process-and-systems.md](plugins/starling-ui/skills/starling-ui/references/01-process-and-systems.md) — Feature-first workflow, low-fidelity iteration, personality levers, constrained systems
2. [02-visual-hierarchy.md](plugins/starling-ui/skills/starling-ui/references/02-visual-hierarchy.md) — Emphasis via weight/color, grey-on-color ban, labels, document vs. visual hierarchy, action pyramids
3. [03-layout-and-spacing.md](plugins/starling-ui/skills/starling-ui/references/03-layout-and-spacing.md) — White space, non-linear 16px-base scale, canvas sizing, grid limits, independent scaling, proximity
4. [04-typography.md](plugins/starling-ui/skills/starling-ui/references/04-typography.md) — Hand-crafted type scale, `em` trap, font selection, line length, baseline alignment, line-height, links, alignment, tracking
5. [05-color-and-accessibility.md](plugins/starling-ui/skills/starling-ui/references/05-color-and-accessibility.md) — HSL vs. HSB, 100–900 shade ramps, perceived brightness, hue rotation, cool/warm greys, WCAG contrast, colorblind redundancy
6. [06-depth-and-elevation.md](plugins/starling-ui/skills/starling-ui/references/06-depth-and-elevation.md) — Top-down light emulation, 5-level single/two-layer elevation shadows, flat depth, overlap with invisible borders
7. [07-images-and-media.md](plugins/starling-ui/skills/starling-ui/references/07-images-and-media.md) — Photo selection, text contrast over photos (scrim, contrast, 3-step tint, halo), scaling rules, user-upload framing and bleed prevention
8. [08-polish-and-components.md](plugins/starling-ui/skills/starling-ui/references/08-polish-and-components.md) — Supercharging defaults, accent borders, background decoration, empty states, fewer borders, breaking component conventions, continuous improvement
9. [design-review-checklist.md](plugins/starling-ui/skills/starling-ui/references/design-review-checklist.md) — Actionable audit and refactor checklist spanning every chapter
10. [glossary.md](plugins/starling-ui/skills/starling-ui/references/glossary.md) — Complete EN / zh-CN / zh-TW terminology table (103 terms) and 9 chapter titles

## License and Provenance

Original skill text, checklists, CSS/HTML examples, and packaging are licensed under **GPL-3.0-only** ([LICENSE](LICENSE), [NOTICE](NOTICE)).

Starling UI is a clean-room English synthesis of UI design concepts inspired by *Refactoring UI* (Adam Wathan & Steve Schoger), consulted via `ShanireZ/refactoring-ui-zh` (`ec3aa7342c4b8fe9455f8d78246972397753b288`). Its `tools/` pipeline and `assets/` images are intentionally excluded, and this repository grants no license to the underlying book, translation, or illustrations.

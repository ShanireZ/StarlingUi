---
type: design-spec
title: Starling UI design specification
description: Approved scope, packaging architecture, reference partition, source-diagram errata, and verification plan for the Starling UI skill.
tags: [starling-ui, design-spec, agent-skills]
status: approved
sources:
  - id: refactoring-ui-zh
    resource: https://github.com/ShanireZ/refactoring-ui-zh/tree/ec3aa7342c4b8fe9455f8d78246972397753b288
    title: ShanireZ/refactoring-ui-zh at commit ec3aa7342c4b8fe9455f8d78246972397753b288
---

# Starling UI — Approved Design Specification

Date: 2026-12-30
Status: Approved by owner
Repository: `ShanireZ/StarlingUi` (public)

## 1. Intent and Why

Distill all UI design knowledge from `ShanireZ/refactoring-ui-zh` (commit `ec3aa7342c4b8fe9455f8d78246972397753b288`) — all 9 chapters (**50 H2 sections**, **85 H3 subsections**) plus the core terminology glossary (**103 entries** + 9 fixed chapter titles) — into a portable, rigorous, progressive-disclosure Agent Skill named **Starling UI** (`starling-ui`).

## 2. Goals, Non-Goals, and Anti-Goals

**Goals**
- Zero omissions across all 9 chapters: every principle, sub-technique, exception, numeric scale, formula, font stack, CSS pattern, and Before/After structural contrast is preserved in clean-room original English prose with concrete HTML/CSS examples.
- Complete EN / zh-CN / zh-TW terminology glossary preserving all 103 glossary entries and all 9 chapter titles.
- Multi-host portable plugin repository matching `Plumbline/` conventions (plus `.codex-plugin/plugin.json` for `Aptinery/` compatibility): single skill source at `plugins/starling-ui/skills/starling-ui/`.
- Model-invoked discovery (`allow_implicit_invocation: true`) with a sharp `"Use when..."` description covering trigger conditions only (no workflow summary).
- Clean-room compliance: zero copied copyrighted images from `assets/`, zero verbatim translated prose from the source book, explicit copyright boundary in `NOTICE`.
- Synchronized four-language repository READMEs (`README.md`, `README.zh-CN.md`, `README.zh-TW.md`, `README.ja.md`) with reciprocal links.
- Verified via `writing-skills` TDD (RED baseline subagents → GREEN verification subagents → REFACTOR), `quick_validate.py`, JSON/YAML parsing, link/anchor checks, 100% H2/H3 coverage matrix, `git diff --check`, and `node Docs/check-context-budget.mjs`.

**Non-Goals**
- Do **not** include the `tools/` PDF-to-Markdown-to-translation pipeline or translation formatting rules from `refactoring-ui-zh`.
- Do **not** copy any of the 284 copyrighted `assets/` images.
- Do **not** modify `Aptinery/` or push to any remote repository.
- Do **not** duplicate `punk-poster-layout` (standalone print/poster canvas composition).

**Anti-Goals**
- Bloating `SKILL.md` so agents lose focus or stop reading references.
- Blindly copying source-diagram typos into CSS examples (known source typos corrected and explicitly documented).
- Putting workflow summaries into frontmatter `description`.

## 3. Approved Decisions

| Topic | Decision |
| --- | --- |
| Directory & packaging | Multi-host plugin repo matching `Plumbline/` + `.codex-plugin/plugin.json` (`plugins/starling-ui/skills/starling-ui/`) |
| Skill body language | English (`SKILL.md` and `references/`), preserving exact UI terms/CSS, plus EN / zh-CN / zh-TW glossary |
| Pipeline exclusion | UI design chapters (Ch 1–9) + terminology glossary only; exclude `tools/` completely |
| Copyright & rewriting | Clean-room original synthesis; zero `assets/` images copied; explicit provenance & non-grant notice |
| License (original text & packaging) | `GPL-3.0-only` (unmodified FSF GPL v3 in `LICENSE`/`LICENSE.txt`, version-3-only grant + third-party non-grant boundary in `NOTICE`/`NOTICE.txt`) |
| Invocation | Model-invoked (`allow_implicit_invocation: true`) |
| Git & workspace index | Git repo on `main`, backed by public GitHub `ShanireZ/StarlingUi`; registered in the workspace `Docs/agents/projects.md` |
| README editions | Synchronized EN (`README.md`), `README.zh-CN.md`, `README.zh-TW.md`, `README.ja.md` |

## 4. Architecture & Reference Partition

- `SKILL.md`: lean core — principle, scope boundary vs. `punk-poster-layout`, workflow (build vs. refactor vs. audit), compact numeric quick-reference table, progressive-disclosure routing table, high-signal failure modes, and audit output contract.
- `references/01-process-and-systems.md` — Ch 1: Starting from Scratch (5 H2 / 12 H3)
- `references/02-visual-hierarchy.md` — Ch 2: Hierarchy is Everything (8 H2 / 7 H3)
- `references/03-layout-and-spacing.md` — Ch 3: Layout and Spacing (6 H2 / 11 H3; includes 16-stop `16px`-base scale)
- `references/04-typography.md` — Ch 4: Designing Text (8 H2 / 16 H3, plus 1 supplemental `CJK / Non-Latin Adaptation Note` H2; includes 11-stop hand-crafted type scale, system font stack, `em` trap, modular scale decimals)
- `references/05-color-and-accessibility.md` — Ch 5: Working with Color (7 H2 / 12 H3; includes HSL/HSB, 100–900 ramp, HSP formula, cool/warm grey HSL stops, WCAG AA/AAA, hue rotation, non-color redundancy)
- `references/06-depth-and-elevation.md` — Ch 6: Creating Depth (5 H2 / 9 H3; includes physical lighting, 5-step single & two-layer shadows, flat depth, overlap + invisible border)
- `references/07-images-and-media.md` — Ch 7: Working with Images (4 H2 / 10 H3; includes scrim/contrast/3-step tint/zero-offset halo, icon/screenshot/favicon scaling, cover crop & bleed prevention)
- `references/08-polish-and-components.md` — Ch 8: Finishing Touches (6 H2 / 6 H3) + Ch 9: Leveling Up (1 H2 / 2 H3)
- `references/design-review-checklist.md` — checkable audit & refactor rubric covering all 9 chapters
- `references/glossary.md` — all 103 glossary entries (EN / zh-CN / zh-TW) + 9 fixed chapter titles

## 5. Known Source-Diagram Errata to Correct Transparently

1. Single-layer and two-layer shadow diagrams omit the lightness `0%` channel in `hsla(0,0%,.2)` → write valid CSS `hsla(0, 0%, 0%, .2)`.
2. Two-layer elevation level 4 ambient shadow prints `.5` in the sequence `.24 → .12 → .10 → [?] → none` → write `.05` (`hsla(0, 0%, 0%, .05)`) and document the correction.
3. Recessed-well lower-lip highlight prints `box-shadow: 0 -2px 0 hsla(0, 0%, 100%, .15)` while illustrating the *bottom* outer lip → use physically accurate `box-shadow: 0 2px 0 hsla(0, 0%, 100%, .15)` (or `inset 0 -1px 0`) and note why.
4. User-uploaded image bleed-prevention inset-shadow diagram repeats the border caption (`border: 2px solid hsl(212, 12%, 72%)`) on the approved side → provide actual inset shadow CSS (`box-shadow: inset 0 2px 4px 0 hsla(0, 0%, 0%, .06)` alongside `inset 0 0 0 1px hsla(0, 0%, 0%, .1)`).
5. Warm-grey diagram prints `H 41%` on the darkest stop → write `41` (`hsl(41, 15%, 28%)`, degree unit not percent).
6. Contrast-ratio diagrams print `5.41:1` (`hsl(0, 0%, 42%)` vs. `#fff`), `8.37:1` (`hsl(240, 44%, 89%)` vs. `hsl(240, 34%, 34%)`), and `8.71:1` (`hsl(188, 100%, 85%)` vs. `hsl(240, 34%, 34%)`) → exact WCAG 2.1 sRGB values are `5.33:1`, `7.39:1`, and `8.65:1`; both recorded transparently in `05-color-and-accessibility.md`.

## 6. Verification Plan

1. RED baseline subagents (3 isolated scenarios, no skill loaded) before writing `SKILL.md` / `references/`.
2. GREEN verification subagents (same 3 scenarios, skill loaded) + REFACTOR for any missed rule or awkward pointer.
3. `skill-creator/scripts/quick_validate.py` on `plugins/starling-ui/skills/starling-ui`.
4. JSON/YAML manifest validation verifying matching `name`, `version` (`0.1.0`), `license` (`GPL-3.0-only`), and entry paths across `.agents/`, `.claude-plugin/`, `plugin.json`, `.codex-plugin/`, and `openai.yaml`.
5. Local Markdown link/anchor verification across the repository.
6. Automated coverage check confirming all **50 H2**, **85 H3**, and **103 glossary entries** map cleanly with zero omissions.
7. `git diff --check` in `StarlingUi/` and `node Docs/check-context-budget.mjs` from the containing workspace root after updating `Docs/agents/projects.md`.

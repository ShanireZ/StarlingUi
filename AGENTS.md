# AGENTS.md — StarlingUi

In a containing workspace, also read its `../AGENTS.md` when present.

## Identity and authority

Starling UI (`starling-ui`) is a portable Agent Skill for designing,
refactoring, and auditing developer-built web and app interfaces. It is a
clean-room English synthesis of UI design concepts inspired by *Refactoring UI*
(consulted via `ShanireZ/refactoring-ui-zh` commit
`ec3aa7342c4b8fe9455f8d78246972397753b288`), excluding that repository's
`tools/` pipeline and `assets/` images.

This is an independent public Git repository on `main`, backed by GitHub
`ShanireZ/StarlingUi`. Product decisions and approved scope live in
[`docs/superpowers/specs/2026-12-30-starling-ui-design.md`](docs/superpowers/specs/2026-12-30-starling-ui-design.md).

Read first:

1. [`docs/superpowers/specs/2026-12-30-starling-ui-design.md`](docs/superpowers/specs/2026-12-30-starling-ui-design.md) — approved design spec.
2. [`plugins/starling-ui/skills/starling-ui/SKILL.md`](plugins/starling-ui/skills/starling-ui/SKILL.md) — canonical distributable skill.
3. [`NOTICE`](NOTICE) — GPL-3.0-only grant and third-party rights boundary.

## Working boundaries

- Keep one skill source under `plugins/starling-ui/skills/starling-ui/` and
  keep plugin names, versions, licenses, and entry paths synchronized across
  `.agents/plugins/marketplace.json`, `.claude-plugin/marketplace.json`,
  `plugins/starling-ui/plugin.json`,
  `plugins/starling-ui/.claude-plugin/plugin.json`,
  `plugins/starling-ui/.codex-plugin/plugin.json`, and
  `plugins/starling-ui/skills/starling-ui/agents/openai.yaml`.
- Keep `SKILL.md` concise and load detailed chapter guides from `references/`
  progressively.
- Keep `LICENSE`/`LICENSE.txt` as the unmodified GNU GPL v3 text and preserve
  the third-party rights boundary in `NOTICE`/`NOTICE.txt`. Never copy
  copyrighted book illustrations or verbatim translated prose into this repo.
- Do not add the `tools/` PDF-to-Markdown-to-translation pipeline here.
- Keep each README edition consistent with its language and synchronize
  `README.md`, `README.zh-CN.md`, `README.zh-TW.md`, and `README.ja.md` with
  reciprocal links.
- This is a documentation/skill package with no runtime build or hosted-service
  gate. Push, remote creation, release, and installation each require explicit
  owner authorization.

## Verification

- Validate packaging metadata with `skill-creator/scripts/quick_validate.py`
  on `plugins/starling-ui/skills/starling-ui` (when available).
- Parse all JSON manifests and YAML metadata and confirm synchronized `name`,
  `version`, `license`, and path references.
- Check all local Markdown links, anchors, and source-topic coverage across
  `references/`.
- Run `git diff --check` before committing.
- From the containing workspace root, run `node Docs/check-context-budget.mjs`
  after changing guides or `Docs/agents/projects.md`.

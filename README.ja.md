# Starling UI

**言語：** [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | 日本語

Starling UI（`starling-ui`）は、開発者向けの UI 設計原則を具体的で検証可能な Web・アプリ UI ルールへと体系化したポータブルな Agent Skill です。設計プロセス、視覚階層、レイアウトと余白、タイポグラフィ、色彩とアクセシビリティ、奥行きとエレベーション、画像・メディア処理、コンポーネントの仕上げ、および英 / 簡 / 繁の用語集を網羅しています。

Codex、Claude Code、Antigravity に対応するマルチホスト plugin リポジトリ構成を採用しています。

## リポジトリ構成

- `plugins/starling-ui/` — Plugin ラッパー（`plugin.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`、`README.md`、`LICENSE`、`NOTICE`）
- `plugins/starling-ui/skills/starling-ui/` — スキル本体の単一ソース：
  - `SKILL.md` — コアワークフロー、参照ルーティング表、数値クイックリファレンス、典型的な失敗パターン
  - `agents/openai.yaml` — 暗黙的呼び出し許可ポリシー（`allow_implicit_invocation: true`）
  - `references/` — 全 9 章・レビューチェックリスト・英/簡/繁用語集を網羅する 10 本の段階的読み込みリファレンス
  - `LICENSE.txt`、`NOTICE.txt` — スタンドアロンスキル用ライセンス・出典表示
- `.agents/plugins/marketplace.json` — Codex marketplace カタログ
- `.claude-plugin/marketplace.json` — Claude Code marketplace カタログ
- `docs/superpowers/specs/2026-12-30-starling-ui-design.md` — 承認済み設計仕様書

## リファレンス一覧

1. [01-process-and-systems.md](plugins/starling-ui/skills/starling-ui/references/01-process-and-systems.md) — 機能起点のワークフロー、低忠実度反復、個性設計、制約付きシステム
2. [02-visual-hierarchy.md](plugins/starling-ui/skills/starling-ui/references/02-visual-hierarchy.md) — 太さと色による階層、色背景上の灰色文字の禁止、ラベル設計、文書階層との分離、アクション階層
3. [03-layout-and-spacing.md](plugins/starling-ui/skills/starling-ui/references/03-layout-and-spacing.md) — 余白の引き算、16px 基準の非線形スケール、キャンバスとグリッドの限界、独立スケーリング、近接性
4. [04-typography.md](plugins/starling-ui/skills/starling-ui/references/04-typography.md) — 手作りタイプスケール、`em` の罠、フォント選定、行長、ベースライン揃え、行高、リンク、整列、字間
5. [05-color-and-accessibility.md](plugins/starling-ui/skills/starling-ui/references/05-color-and-accessibility.md) — HSL と HSB、100–900 階調作成、知覚輝度式、色相回転、寒暖グレー、WCAG コントラスト、色覚多様性対応
6. [06-depth-and-elevation.md](plugins/starling-ui/skills/starling-ui/references/06-depth-and-elevation.md) — 上方光源の再現、5 段階の単層・二層シャドウ、フラットな奥行き、重なりと背景色と同色の不可視ボーダー
7. [07-images-and-media.md](plugins/starling-ui/skills/starling-ui/references/07-images-and-media.md) — 写真選定、画像上テキストのコントラスト確保（オーバーレイ/低コントラスト化/3 段ティント/ハロー）、縮小拡大ルール、投稿画像の切り抜きとにじみ防止
8. [08-polish-and-components.md](plugins/starling-ui/skills/starling-ui/references/08-polish-and-components.md) — デフォルト要素の強化、アクセントボーダー、背景装飾、空状態、ボーダー削減、定番コンポーネントの再考と継続的改善
9. [design-review-checklist.md](plugins/starling-ui/skills/starling-ui/references/design-review-checklist.md) — 全 9 章を横断する検証可能な UI レビュー・リファクタリングチェックリスト
10. [glossary.md](plugins/starling-ui/skills/starling-ui/references/glossary.md) — 英 / 簡 / 繁の用語対照表（103 語）と全 9 章タイトル

## ライセンスと出典境界

本リポジトリ独自のスキル本文、チェックリスト、CSS/HTML 例およびパッケージングは **GPL-3.0-only** で提供されます（[LICENSE](LICENSE)、[NOTICE](NOTICE)）。

Starling UI は *Refactoring UI*（Adam Wathan & Steve Schoger 著）の UI 設計概念を、`ShanireZ/refactoring-ui-zh`（`ec3aa7342c4b8fe9455f8d78246972397753b288`）を参照して英語でクリーンルーム再構成したものです。同リポジトリの `tools/` パイプラインおよび `assets/` 画像は含めず、原著・翻訳・図版に対していかなる権利も主張または許諾しません。

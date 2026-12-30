# Starling UI

**語言：** [English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文（台灣） | [日本語](README.ja.md)

Starling UI（`starling-ui`）是一個可攜式 Agent Skill，將面向開發者的介面設計原則轉化為具體、可檢核的 Web 與應用程式介面規則，涵蓋設計流程、視覺層級、版面與間距、文字排版、色彩與無障礙、層次感與高度、圖片與媒體處理、元件收尾打磨，以及完整的英 / 簡 / 繁術語對照表。

本倉庫採用多宿主 plugin 封裝結構，相容 Codex、Claude Code 與 Antigravity。

## 倉庫結構

- `plugins/starling-ui/` — Plugin 封裝（`plugin.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`、`README.md`、`LICENSE`、`NOTICE`）
- `plugins/starling-ui/skills/starling-ui/` — 唯一 skill 來源：
  - `SKILL.md` — 核心工作流、按需路由表、數值速查表與常見失誤清單
  - `agents/openai.yaml` — 允許隱式觸發策略（`allow_implicit_invocation: true`）
  - `references/` — 10 份漸進式載入參考文件（完整涵蓋全部 9 章、審查清單與英/簡/繁術語表）
  - `LICENSE.txt`、`NOTICE.txt` — 獨立 skill 授權與來源聲明
- `.agents/plugins/marketplace.json` — Codex marketplace 目錄
- `.claude-plugin/marketplace.json` — Claude Code marketplace 目錄
- `docs/superpowers/specs/2026-12-30-starling-ui-design.md` — 已核准的設計規格書

## 參考指南索引

1. [01-process-and-systems.md](plugins/starling-ui/skills/starling-ui/references/01-process-and-systems.md) — 從功能出發、低保真迭代、產品個性與受約束體系
2. [02-visual-hierarchy.md](plugins/starling-ui/skills/starling-ui/references/02-visual-hierarchy.md) — 字重與顏色建立層級、禁止彩底灰字、標籤策略、視覺與文件層級分離、操作金字塔
3. [03-layout-and-spacing.md](plugins/starling-ui/skills/starling-ui/references/03-layout-and-spacing.md) — 留白減法、16px 基準非線性間距階梯、畫布與格線邊界、獨立縮放與鄰近性
4. [04-typography.md](plugins/starling-ui/skills/starling-ui/references/04-typography.md) — 手工字級階梯、`em` 陷阱、字體篩選、行長、基線對齊、行高、連結、對齊與字距
5. [05-color-and-accessibility.md](plugins/starling-ui/skills/starling-ui/references/05-color-and-accessibility.md) — HSL 與 HSB、100–900 色階建構、感知亮度公式、色相旋轉、冷暖灰、WCAG 對比度與色盲冗餘
6. [06-depth-and-elevation.md](plugins/starling-ui/skills/starling-ui/references/06-depth-and-elevation.md) — 頂光模擬、5 檔單層與雙層陰影、扁平層次感、元素重疊與隱形邊框
7. [07-images-and-media.md](plugins/starling-ui/skills/starling-ui/references/07-images-and-media.md) — 照片選取、圖文對比度（遮罩/降對比/三步著色/光暈）、圖示與截圖縮放、使用者上傳裁切與防滲色
8. [08-polish-and-components.md](plugins/starling-ui/skills/starling-ui/references/08-polish-and-components.md) — 強化預設樣式、強調色邊框、背景裝飾、空狀態、少用邊框、打破元件刻板印象與持續精進
9. [design-review-checklist.md](plugins/starling-ui/skills/starling-ui/references/design-review-checklist.md) — 涵蓋全部 9 章的可檢核 UI 審查與重構清單
10. [glossary.md](plugins/starling-ui/skills/starling-ui/references/glossary.md) — 完整英 / 簡 / 繁核心術語表（103 項）與 9 章固定標題

## 授權與來源邊界

本倉庫原創的 skill 正文、檢查清單、CSS/HTML 範例與封裝檔案採用 **GPL-3.0-only** 授權（見 [LICENSE](LICENSE)、[NOTICE](NOTICE)）。

Starling UI 是對《Refactoring UI》（Adam Wathan & Steve Schoger 著）介面設計概念的原創英文重新綜合，參考來源為 `ShanireZ/refactoring-ui-zh`（`ec3aa7342c4b8fe9455f8d78246972397753b288`）。本倉庫刻意不包含該來源倉庫的 `tools/` 工具鏈與 `assets/` 插圖，也不對原書、原譯文或原插圖主張或授予任何許可。

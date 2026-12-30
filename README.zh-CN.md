# Starling UI

**语言：** [English](README.md) | 简体中文 | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

Starling UI（`starling-ui`）是一个可移植的 Agent Skill，将面向开发者的界面设计原则整理为具体、可检查的 Web 与应用界面规则，覆盖设计流程、视觉层级、布局与间距、文字排版、色彩与无障碍、层次感与高度、图片与媒体处理、组件收尾打磨，以及完整的英 / 简 / 繁术语对照表。

本仓库采用多宿主插件封装结构，兼容 Codex、Claude Code 与 Antigravity。

## 仓库结构

- `plugins/starling-ui/` — 插件封装（`plugin.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`、`README.md`、`LICENSE`、`NOTICE`）
- `plugins/starling-ui/skills/starling-ui/` — 唯一技能源文件：
  - `SKILL.md` — 核心工作流、按需路由表、数值速查表与常见失误清单
  - `agents/openai.yaml` — 允许隐式触发策略（`allow_implicit_invocation: true`）
  - `references/` — 10 份渐进式加载参考文档（完整覆盖全部 9 章、审查清单与英/简/繁术语表）
  - `LICENSE.txt`、`NOTICE.txt` — 独立技能授权与来源声明
- `.agents/plugins/marketplace.json` — Codex marketplace 目录
- `.claude-plugin/marketplace.json` — Claude Code marketplace 目录
- `docs/superpowers/specs/2026-12-30-starling-ui-design.md` — 已核准的设计规格书

## 参考指南索引

1. [01-process-and-systems.md](plugins/starling-ui/skills/starling-ui/references/01-process-and-systems.md) — 从功能出发、低保真迭代、产品个性与受约束体系
2. [02-visual-hierarchy.md](plugins/starling-ui/skills/starling-ui/references/02-visual-hierarchy.md) — 字重与颜色建立层级、禁用彩底灰字、标签策略、视觉与文档层级分离、操作金字塔
3. [03-layout-and-spacing.md](plugins/starling-ui/skills/starling-ui/references/03-layout-and-spacing.md) — 留白减法、16px 基准非线性间距阶梯、画布与栅格边界、独立缩放与邻近性
4. [04-typography.md](plugins/starling-ui/skills/starling-ui/references/04-typography.md) — 手工字号阶梯、`em` 陷阱、字体筛选、行长、基线对齐、行高、链接、对齐与字距
5. [05-color-and-accessibility.md](plugins/starling-ui/skills/starling-ui/references/05-color-and-accessibility.md) — HSL 与 HSB、100–900 色阶构建、感知亮度公式、色相旋转、冷暖灰、WCAG 对比度与色盲冗余
6. [06-depth-and-elevation.md](plugins/starling-ui/skills/starling-ui/references/06-depth-and-elevation.md) — 顶光模拟、5 档单层与双层阴影、扁平层次感、元素重叠与隐形边框
7. [07-images-and-media.md](plugins/starling-ui/skills/starling-ui/references/07-images-and-media.md) — 照片选取、图文对比度（蒙版/降对比/三步着色/光晕）、图标与截图缩放、用户上传裁切与防渗色
8. [08-polish-and-components.md](plugins/starling-ui/skills/starling-ui/references/08-polish-and-components.md) — 强化默认样式、强调色边框、背景装饰、空状态、少用边框、打破组件刻板印象与持续进阶
9. [design-review-checklist.md](plugins/starling-ui/skills/starling-ui/references/design-review-checklist.md) — 覆盖全部 9 章的可检核 UI 审查与重构清单
10. [glossary.md](plugins/starling-ui/skills/starling-ui/references/glossary.md) — 完整英 / 简 / 繁核心术语表（103 项）与 9 章固定标题

## 授权与来源边界

本仓库原创的技能正文、检查清单、CSS/HTML 示例与封装文件采用 **GPL-3.0-only** 授权（见 [LICENSE](LICENSE)、[NOTICE](NOTICE)）。

Starling UI 是对《Refactoring UI》（Adam Wathan & Steve Schoger 著）界面设计概念的原创英文重新综合，参考来源为 `ShanireZ/refactoring-ui-zh`（`ec3aa7342c4b8fe9455f8d78246972397753b288`）。本仓库刻意不包含该来源仓库的 `tools/` 工具链与 `assets/` 插图，也不对原书、原译文或原插图主张或授予任何许可。

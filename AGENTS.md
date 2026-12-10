<!-- GSD:project-start source:PROJECT.md -->

## Project

**ricky5932TW — GitHub Profile README 改版**

CYS（`ricky5932TW`）的 GitHub 個人主頁（Profile README）改版專案，以純 GitHub README 結合自製 SVG 視覺資產，打造「現代極簡產品風」的量化金融與金融產品作品集。整體 UI 美學以自家產品 Portfolio Compass（持倉羅盤）為視覺模板（沿用其配色、字體氣質、細線與質感語彙，而非照搬儀表板版面結構），透過具微動畫的動態 SVG 預覽卡，分主次展示代表專案與研究方向。

**Core Value:** 在純 GitHub README 的環境限制下，以一致的 Portfolio Compass 極簡 UI 美學與動態 SVG 預覽卡，讓訪客一眼看懂 CYS 在量化研究、投資組合系統與金融產品工程上的代表作品與專業定位。

### Constraints

- **Platform**：GitHub Profile README 僅支援 Markdown、受限 HTML 標籤與圖片引用 SVG — 不支援外部腳本或內嵌 JS，動畫須以純 SVG CSS `@keyframes`（搭配 `prefers-reduced-motion`）實作並確保經 GitHub Camo 代理正常渲染。
- **Visual Consistency**：Hero 與專案預覽卡須忠實延續 Portfolio Compass 的色票、字體比例、1px 格線與留白節奏 — 建立一致的個人金融產品品牌感。
- **Readability**：SVG 字體須提供系統字型 fallback（含繁體中文 `Noto Sans TC` / `PingFang TC` / `Noto Serif TC`），確保跨作業系統與 GitHub 淺／深色背景下皆清晰可讀。

<!-- GSD:project-end -->

<!-- GSD:stack-start source:STACK.md -->

## Technology Stack

Technology stack not yet documented. Will populate after codebase mapping or first phase.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `$gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `$gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `$gsd-debug` for investigation and bug fixing
- `$gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `$gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->

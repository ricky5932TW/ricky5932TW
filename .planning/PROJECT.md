# ricky5932TW — GitHub Profile README 改版

## What This Is

CYS（`ricky5932TW`）的 GitHub 個人主頁（Profile README）改版專案，以純 GitHub README 結合自製 SVG 視覺資產，打造「現代極簡產品風」的量化金融與金融產品作品集。整體 UI 美學以自家產品 Portfolio Compass（持倉羅盤）為視覺模板（沿用其配色、字體氣質、細線與質感語彙，而非照搬儀表板版面結構），透過具微動畫的動態 SVG 預覽卡，分主次展示代表專案與研究方向。

## Core Value

在純 GitHub README 的環境限制下，以一致的 Portfolio Compass 極簡 UI 美學與動態 SVG 預覽卡，讓訪客一眼看懂 CYS 在量化研究、投資組合系統與金融產品工程上的代表作品與專業定位。

## Requirements

### Validated

- ✓ 建立對齊 Portfolio Compass UI 美學的視覺規範（紙感淺色／墨韻深色色票、1px 細線邊框、淡點陣質感、襯線標題與等寬標籤排版、克制留白與高對比氛圍；僅沿用 UI 美學風格，不照搬其儀表板版面結構）— Phase 1（UI-SPEC tokens 鎖定，frame inset 24px）
- ✓ 重繪現代極簡產品風 Hero SVG，取代現有終端風 `assets/terminal-hero.svg` — Phase 1（就地覆寫同路徑，live profile 驗證通過）
- ✓ 為代表專案製作具微動畫的動態 SVG 預覽卡，在純 README 內呈現互動展示質感 — Phase 2（MT 880×560 加權卡＋PC 880×495 卡，整卡可點，live 驗證通過）
- ✓ 沿用現有專案清單並明確分主次：主力專案（Market Terminal、Portfolio Compass）為主視覺焦點，進行中專案（AI Investing Crew、Game-Theoretic Optimal Loan Pricing）與 Kaggle 個人頁採精簡次要呈現 — Phase 3（次要四卡 Toolbox 區＋Kaggle 併入，live 驗證通過）
- ✓ 重構 `README.md` 整體排版，移除 Contribution Snake 區塊與多餘徽章雜訊，聚焦個人定位、代表專案與聯絡入口 — Phase 3（移除舊表格/徽章/H1 副標/Connect，刪除 snake workflow）

### Active

(none — v1.0 scope complete; deferred items under Out of Scope / v2)

### Out of Scope

- 獨立 GitHub Pages 互動網站 — 本次明確採用「純 README 動態與 SVG」架構，不額外建置與部署前端網站
- Contribution Snake 動畫區塊 — 為維持現代極簡產品風並讓版面聚焦在代表專案，明確移除
- GitHub Actions 定期抓取與自動重繪腳本 — 未選用 Actions 自動更新數據，優先完成高品質 SVG 資產與主頁結構
- JavaScript 互動模擬器或表單工具 — GitHub README 不支援執行 JavaScript

## Context

- **現有專案狀態**：`https://github.com/ricky5932TW/ricky5932TW`，目前包含 `README.md`、`assets/terminal-hero.svg` 與 `.github/`（原有 Snake 工作流）。
- **Portfolio Compass UI 美學參考**（擷取自 `https://ricky5932tw.github.io/portfolio-compass/` 與 `assets/index-JZ_YRsOt.css`，僅採用視覺美學，不照搬儀表板元件結構）：
  - **紙感淺色（Paper）**：`--bg: #ece8df`、`--bg-elev: #e4dfd4`、`--ink: #141413`、`--ink-muted: rgba(20, 20, 19, .56)`、`--line: rgba(20, 20, 19, .14)`、`--accent: #b83218`、`--action-buy: #1e4e8c`、`--action-sell: #9c5a14`
  - **墨韻深色（Sumi）**：`--bg: #0c0d0f`、`--bg-elev: #14161a`、`--ink: #efece6`、`--ink-muted: rgba(239, 236, 230, .54)`、`--line: rgba(239, 236, 230, .14)`、`--accent: #df5b38`、`--action-buy: #68a4f0`、`--action-sell: #e29a42`
  - **字體階層**：標題採襯線體（Georgia / Noto Serif TC，regular 400、緊字距 `-0.02em`）；內文採無襯線體（Inter / Noto Sans TC）；眉標、狀態標籤與數據指標採等寬字體（JetBrains Mono / SFMono-Regular，大寫、`letter-spacing: 0.12em–0.16em`、`tabular-nums`）。
  - **視覺與質感語彙**：直角 1px 細線邊框（無大圓角與厚重陰影）、淡 6px 點陣背景紋理、克制高留白與編輯室報刊式資訊層次。
- **展示內容清單（分主次）**：
  - **主力專案**：[Market Terminal](https://github.com/ricky5932TW/market-terminal)（跨資產市場研究與決策終端）、[Portfolio Compass · 持倉羅盤](https://github.com/ricky5932TW/portfolio-compass)（本機優先多市場投資組合儀表板，含 [線上展示](https://ricky5932tw.github.io/portfolio-compass/)）
  - **進行中專案**：AI Investing Crew、Game-Theoretic Optimal Loan Pricing
  - **研究與競賽**：[Kaggle](https://www.kaggle.com/ricky5932)

## Constraints

- **Platform**：GitHub Profile README 僅支援 Markdown、受限 HTML 標籤與圖片引用 SVG — 不支援外部腳本或內嵌 JS，動畫須以純 SVG CSS `@keyframes`（搭配 `prefers-reduced-motion`）實作並確保經 GitHub Camo 代理正常渲染。
- **Visual Consistency**：Hero 與專案預覽卡須忠實延續 Portfolio Compass 的色票、字體比例、1px 格線與留白節奏 — 建立一致的個人金融產品品牌感。
- **Readability**：SVG 字體須提供系統字型 fallback（含繁體中文 `Noto Sans TC` / `PingFang TC` / `Noto Serif TC`），確保跨作業系統與 GitHub 淺／深色背景下皆清晰可讀。

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| 採用「純 README 動態與 SVG」架構 | 保持 GitHub Profile 零外部維運成本，直接透過動態 SVG 展現互動感 | ✓ Good — Phase 1 Hero live 驗證通過 |
| 以 Portfolio Compass 作為視覺模板 | 延續自家代表產品的編輯室極簡金融美學，建立統一品牌辨識度 | ✓ Good — Phase 1 tokens 鎖定並套用 |
| 重繪極簡 Hero 並移除 Contribution Snake | 轉向現代極簡產品風，避免視覺分散並聚焦於代表專案 | ✓ Good — Hero Phase 1 交付、Snake 區塊與 workflow Phase 3 移除 |
| 沿用現有專案清單並區分主次層級 | 突出已完成的主力產品，同時保留進行中專案與 Kaggle 的完整脈絡 | — Pending |
| Hero 就地覆寫 `assets/terminal-hero.svg`（同路徑不改名） | raw `max-age=300` + ETag 使同路徑更新即可生效，零 `src` 變更與快取破壞 | ✓ Good — Phase 1 live raw hash 驗證一致 |
| 統一整卡可點（HTML `<a>` 包覆 `<img>`） | SVG 內 `<a>` 在 Camo `<img>` 載入下不生效，HTML 包覆是唯一可點路徑 | ✓ Good — Phase 2 live href 矩陣驗證 |
| PC 卡下備援僅 repo 連結、整卡連線上展示 | 同時滿足 repo×2／live×2 矩陣與 D-09（整卡承載 demo 觸達） | ✓ Good — Phase 2 UAT owner ratify |
| Toolbox 兩專案佔位連結先上卡 | 本機專案接近完成但未上傳 GitHub，先佔位錨點上架、回填後補 | — Pending（待上傳後回填 repo 連結） |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `$gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `$gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-10 after Phase 3*

# Requirements: ricky5932TW — GitHub Profile README 改版

**Defined:** 2026-12-10
**Core Value:** 在純 GitHub README 的環境限制下，以一致的 Portfolio Compass 極簡 UI 美學與動態 SVG 預覽卡，讓訪客一眼看懂 CYS 在量化研究、投資組合系統與金融產品工程上的代表作品與專業定位。

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### UI Aesthetic & Design Tokens

- [x] **AEST-01**: 視覺資產統一沿用 Portfolio Compass 的 UI 美學語彙（Paper 淺色 `#ece8df`／`#141413`／`#b83218` 或 Sumi 深色 `#0c0d0f`／`#efece6`／`#df5b38` 色票、直角 1px 細線邊框、淡 6px 點陣質感、克制留白），僅取其美學風格而不照搬儀表板版面結構
- [x] **AEST-02**: 所有自製 SVG 套用一致的字體階層與系統 fallback（襯線標題 `Georgia`/`Noto Serif TC`、無襯線內文 `Inter`/`Noto Sans TC`/`PingFang TC`、等寬大寫眉標與標籤 `JetBrains Mono`/`SFMono-Regular`），確保繁體中文與英文跨平台清晰可讀
- [x] **AEST-03**: 所有動態 SVG 皆以純 CSS `@keyframes` 實作克制微動畫，並包含 `@media (prefers-reduced-motion: reduce)` 降級規則以兼顧可讀性與無障礙體驗

### Hero Section

- [x] **HERO-01**: 訪客進入主頁時能看到全新現代極簡產品風 Hero SVG，完整取代現有終端風 `assets/terminal-hero.svg`
- [x] **HERO-02**: Hero SVG 清晰呈現 CYS 身份識別、核心領域定位（量化研究 × 投資組合系統 × 金融產品工程）與微妙的動態視覺焦點
- [x] **HERO-03**: Hero SVG 在桌面與行動版 GitHub Profile 寬度下維持清晰比例與對比度，無文字裁切或過小難以辨識的問題

### Interactive Project Showcase (Dynamic SVG Cards)

- [x] **CARD-01**: 訪客可在主頁透過具微動畫的動態 SVG 預覽卡瀏覽主力專案 `Market Terminal`，清楚呈現其定位、核心能力與 repo 連結
- [x] **CARD-02**: 訪客可在主頁透過具微動畫的動態 SVG 預覽卡瀏覽主力專案 `Portfolio Compass · 持倉羅盤`，清楚呈現其定位、核心能力、repo 與線上展示連結
- [x] **CARD-03**: 訪客可在次要區塊以精簡一致的極簡視覺樣式瀏覽進行中專案（`AI Investing Crew`、`Game-Theoretic Optimal Loan Pricing`）與 `Kaggle` 個人頁入口，與主力專案形成明確主次層級
- [x] **CARD-04**: 每張專案預覽卡皆可點擊直接導向對應 GitHub repository、線上展示頁或 Kaggle 個人頁，且附有有意義的 `alt` 文字

### README Structure & Cleanup

- [x] **READ-01**: 重構 `README.md` 整體排版為現代極簡產品風，移除 Contribution Snake 區塊與多餘預設徽章雜訊，聚焦個人定位、代表專案與聯絡入口
- [x] **READ-02**: 保留簡潔的研究與產品焦點說明、聯絡連結（GitHub、Kaggle）以及底部的非投資建議免責聲明
- [x] **READ-03**: 所有 SVG 資產與 HTML 標籤皆符合 GitHub Profile README 與 Camo 圖片代理規範，不使用外部腳本、內嵌 JavaScript 或會被 GitHub 過濾的樣式屬性

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Adaptive & Automated Enhancements

- **ADPT-01**: 使用 `<picture>` 與 `prefers-color-scheme` 讓 Hero 與專案預覽卡在 GitHub 淺色（Paper）與深色（Sumi）主題間自動切換
- **INFO-01**: 透過 `<details>` 折疊區塊提供各代表專案的架構說明與技術棧深度介紹
- **AUTO-01**: 透過 GitHub Actions 定期抓取各專案最新狀態並自動重繪 SVG 卡片

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| 獨立 GitHub Pages 互動網站 | 本次明確採用「純 README 動態與 SVG」架構，維持零外部前端站點維運 |
| Contribution Snake 動畫區塊 | 為轉向現代極簡產品風並聚焦代表專案，明確移除 |
| 照搬 Portfolio Compass 儀表板版面結構 | 僅沿用其 UI 美學風格，個人主頁仍以作品集展示為核心結構 |
| JavaScript 互動模擬器或表單 | GitHub Profile README 不支援執行 JavaScript |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AEST-01 | Phase 1 | Complete |
| AEST-02 | Phase 1 | Complete |
| AEST-03 | Phase 1 | Complete |
| HERO-01 | Phase 1 | Complete |
| HERO-02 | Phase 1 | Complete |
| HERO-03 | Phase 1 | Complete |
| CARD-01 | Phase 2 | Complete |
| CARD-02 | Phase 2 | Complete |
| CARD-03 | Phase 3 | Complete |
| CARD-04 | Phase 2 | Complete |
| READ-01 | Phase 3 | Complete |
| READ-02 | Phase 3 | Complete |
| READ-03 | Phase 3 | Complete |

**Coverage:**
- v1 requirements: 13 total
- Mapped to phases: 13
- Unmapped: 0 ✓

---
*Requirements defined: 2026-12-10*
*Last updated: 2026-12-10 after roadmap creation*

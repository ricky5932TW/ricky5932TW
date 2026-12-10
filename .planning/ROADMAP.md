# Roadmap: ricky5932TW — GitHub Profile README 改版

## Overview

以 Vertical MVP 方式分三個階段完成 `ricky5932TW` GitHub 個人主頁的現代極簡產品風改版：先建立沿用 Portfolio Compass UI 美學語彙的視覺基礎並交付全新動態 Hero SVG，接著打造兩大主力專案的動態 SVG 預覽卡，最後整合次要專案與 Kaggle 入口、重構 `README.md` 移除 Contribution Snake 與雜訊，並驗證所有資產在 GitHub Profile 與 Camo 代理下的渲染合規性。

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: UI 美學基礎與極簡動態 Hero** - 建立 Portfolio Compass UI 美學規範並以全新極簡 Hero SVG 取代既有終端風主視覺 (completed 2026-12-10)
- [x] **Phase 2: 主力專案動態 SVG 預覽卡** - 為 Market Terminal 與 Portfolio Compass 打造具微動畫、可點擊的極簡 SVG 預覽卡 (completed 2026-12-10)
- [x] **Phase 3: 次要專案層級、README 重構與 GitHub 渲染驗證** - 補齊進行中專案與 Kaggle 次要呈現、移除 Contribution Snake 並完成全頁排版與 Camo 合規驗證 (completed 2026-12-10)

## Phase Details

### Phase 1: UI 美學基礎與極簡動態 Hero
**Goal**: 建立對齊 Portfolio Compass UI 美學的共用視覺規範（色票、1px 細線、淡點陣質感、字體階層與純 CSS 微動畫降級模式），並交付可實際顯示於主頁的現代極簡產品風 Hero SVG。
**Mode:** mvp
**UI hint**: yes
**Depends on**: Nothing (first phase)
**Requirements**: [AEST-01, AEST-02, AEST-03, HERO-01, HERO-02, HERO-03]
**Success Criteria** (what must be TRUE):
  1. 訪客開啟主頁時看到全新極簡產品風 Hero SVG，取代原有終端風 `assets/terminal-hero.svg`，且視覺語彙與 Portfolio Compass 美學一致但不照搬儀表板結構
  2. Hero SVG 清楚呈現 CYS 身份識別與「量化研究 × 投資組合系統 × 金融產品工程」定位，並包含跨平台中英文字體 fallback
  3. Hero SVG 的微動畫完全以純 CSS `@keyframes` 實作並內建 `prefers-reduced-motion: reduce` 降級規則
  4. Hero SVG 在桌面與行動版 GitHub Profile 寬度下比例清晰、無文字裁切或低對比問題
**Plans**: TBD

### Phase 2: 主力專案動態 SVG 預覽卡
**Goal**: 為兩大主力專案（Market Terminal、Portfolio Compass · 持倉羅盤）製作具克制微動畫的極簡 SVG 預覽卡，並掛載可點擊連結與無障礙 `alt` 文字。
**Mode:** mvp
**UI hint**: yes
**Depends on**: Phase 1
**Requirements**: [CARD-01, CARD-02, CARD-04]
**Success Criteria** (what must be TRUE):
  1. 訪客可在主頁看到 `Market Terminal` 動態 SVG 預覽卡，清楚傳達跨資產市場研究與決策終端定位及核心能力
  2. 訪客可在主頁看到 `Portfolio Compass · 持倉羅盤` 動態 SVG 預覽卡，清楚傳達多市場投資組合與再平衡定位，並可連至 repo 與線上展示頁
  3. 每張預覽卡皆沿用 Phase 1 建立的 Portfolio Compass UI 美學、純 CSS 微動畫與 `prefers-reduced-motion` 規則，且點擊可正確導向對應目標並具明確 `alt` 文字
**Plans**: TBD

### Phase 3: 次要專案層級、README 重構與 GitHub 渲染驗證
**Goal**: 完成進行中專案與 Kaggle 的次要精簡展示，全面重構 `README.md` 移除 Contribution Snake 與多餘徽章雜訊，並驗證所有 SVG 與 HTML 符合 GitHub Profile 與 Camo 代理規範。
**Mode:** mvp
**UI hint**: yes
**Depends on**: Phase 2
**Requirements**: [CARD-03, READ-01, READ-02, READ-03]
**Success Criteria** (what must be TRUE):
  1. 訪客可在次要區塊以精簡一致的極簡樣式瀏覽 `AI Investing Crew`、`Game-Theoretic Optimal Loan Pricing` 與 `Kaggle` 入口，與主力專案形成清楚主次層級
  2. `README.md` 已移除 Contribution Snake 區塊與多餘 shields.io 徽章雜訊，保留精煉的研究與產品焦點、GitHub／Kaggle 聯絡連結與非投資建議免責聲明
  3. 所有 SVG 資產與 README HTML 標籤皆不含外部腳本、內嵌 JavaScript 或被 GitHub 過濾的屬性，可在 GitHub Profile 與 Camo 代理環境正常渲染
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. UI 美學基礎與極簡動態 Hero | 1/1 | Complete    | 2026-12-10 |
| 2. 主力專案動態 SVG 預覽卡 | 1/1 | Complete    | 2026-12-10 |
| 3. 次要專案層級、README 重構與 GitHub 渲染驗證 | 1/1 | Complete    | 2026-12-10 |

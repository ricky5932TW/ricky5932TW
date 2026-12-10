# Phase 2: 主力專案動態 SVG 預覽卡 - Context

**Gathered:** 2026-12-10
**Status:** Ready for planning

<domain>
## Phase Boundary

為兩大主力專案（Market Terminal、Portfolio Compass · 持倉羅盤）製作具克制微動畫的極簡 SVG 預覽卡，置於 GitHub Profile README 的 Selected Work 區塊，透過 HTML 包覆實現整卡可點，並附有意義的 `alt` 文字。涵蓋需求：CARD-01、CARD-02、CARD-04。

**不在本 Phase 範圍**：次要專案（AI Investing Crew、Game-Theoretic Optimal Loan Pricing）與 Kaggle 的次要呈現、Contribution Snake 移除、README 全面重構 — 皆屬 Phase 3。Sumi 深色變體（ADPT-01）、`<details>` 深度介紹（INFO-01）、GitHub Actions 自動重繪（AUTO-01）屬 v2。

**自 Phase 1 沿用的鎖定決策（不得重問）**：Portfolio Compass UI 美學 tokens（Paper `#ece8df`／`#e4dfd4`、ink `#141413`、muted 僅限 Label、hairline `rgba(20,20,19,.14)`、accent `#b83218` 僅用於眉標/端點/CTA 箭頭等列舉用途）、字體階層 48/24/16/11px 與 400/600 雙字重及系統 fallback、spacing 僅 4 的倍數、純 CSS `@keyframes` 動畫且不承載必要資訊、強制 `prefers-reduced-motion` 規則、無外部資源/字體/@import、frame inset 24px 為 Phase 1 既定值（卡片內距由 planner 依此尺度推導）。

</domain>

<decisions>
## Implementation Decisions

### 卡片版面與尺寸

- **D-01:** 兩卡上下堆疊全寬排列（非雙欄並排）— GitHub README 無法以 CSS media query 切換版面，堆疊可保證行動版可讀性
- **D-02:** PC 卡畫布 880×495（16:9）；MT 卡畫布 880×560（較高，由加權決策而生）。較小 viewBox 使 11px Label 在全寬渲染時有效尺寸約 10px 以上
- **D-03:** 卡內左文右圖配置：左側標題/定位/技術標籤文字，右側母題圖像
- **D-04:** MT 卡加權突出 — 以較大畫布面積與較大母題占比實現（非僅排序或標籤）；PC 維持基準尺寸

### 視覺母題

- **D-05:** Market Terminal 母題為走勢線描繪 — 多市場細線走勢＋accent 端點節點，沿用 Hero 線條語彙
- **D-06:** Portfolio Compass 母題為配置甜甜圈環 — 甜甜圈分段＋缺口/指標點，呼應「配置 vs 目標」語義；非真實持倉數據視覺化
- **D-07:** 兩卡母題屬同一語彙家族：1px 細線＋accent 端點節點，僅幾何不同（線 vs 環）；禁止照搬產品儀表板截圖或加入座標軸/KPI 數字等數據面板元素

### 連結方式與範圍

- **D-08:** 統一整卡可點 — 以 HTML `<a>` 包覆整張 `<img>` 預覽卡；SVG 內部 `<a>` 在 GitHub Camo 以圖片載入時不可點，不得依賴 SVG 內連結或 `:hover` 效果
- **D-09:** MT 整卡連結至 https://github.com/ricky5932TW/market-terminal ，卡下保留 repo 文字連結備援；PC 整卡連結至線上展示 https://ricky5932tw.github.io/portfolio-compass/ ，卡下文字連結補 repo https://github.com/ricky5932TW/portfolio-compass
- **D-10:** 每張卡的 `<img>` 必須附有意義的 `alt` 文字（描述專案定位＋核心能力），且卡下文字連結不得僅依賴內嵌 `<span style>`（Phase 1 已驗證 GitHub sanitizer 會剝除 span style，箭頭降級為預設連結色屬可接受行為）

### 動畫類型與節奏

- **D-11:** 動畫採「專屬幾何、共用語彙」：MT 走勢線 draw-once＋端點 pulse；PC 甜甜圈分段依序描繪＋缺口指標 pulse。僅純 CSS `@keyframes`，動畫不承載必要資訊，靜態終態必須完整可讀
- **D-12:** 節奏克制並與 Phase 1 一致：draw 約 1.2s、pulse 約 2.4s（PC 分段依序入場為唯一新增變化，總時長維持克制）；強制內含 Phase 1 的 `prefers-reduced-motion` 收縮規則原文

### the agent's Discretion

- 兩卡母題的精確幾何座標、甜甜圈分段比例（純裝飾比例，不得暗示真實績效/持倉數據）、線條路徑形狀 — 由 researcher/planner 依 Phase 1 tokens 設計
- 卡內文字的精確措辭（限於既有 README 專案描述改寫範圍：專案名、定位句、技術標籤），不得新增未經證實的指標數字（stars/報酬率/使用者數等）
- 新 SVG 檔案命名與存放路徑（`assets/` 下，planner 決定）、卡片與 Selected Work 既有表格的銜接方式（不得觸發 Phase 3 的全面重構）
- 卡內元素 4px 步進的光學微調

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### 上游鎖定契約

- `.planning/phases/01-ui-hero/01-UI-SPEC.md` — Phase 1 核准的 UI 設計契約：tokens、字體階層、spacing 尺度、accent 列舉用途、reduced-motion 規則、Copywriting 契約（Phase 2 所有視覺決策的權威來源）
- `.planning/phases/01-ui-hero/01-RESEARCH.md` — GitHub raw/Camo serving 契約實測（CSP、快取、CSS 動畫存活範圍）與 PowerShell 驗證指令區塊
- `.planning/PROJECT.md` — 專案核心價值、限制與 Phase 1 已驗證決策（含 Hero 就地覆寫策略）

### Phase 2 範圍與需求

- `.planning/ROADMAP.md` § Phase 2 — Phase 目標、success criteria、CARD-01/CARD-02/CARD-04 對應
- `.planning/REQUIREMENTS.md` — CARD-01（MT 預覽卡）、CARD-02（PC 預覽卡含 repo＋線上展示連結）、CARD-04（可點擊＋alt 文字）的完整需求文字

### 既有資產（模式來源）

- `assets/terminal-hero.svg` — Phase 1 Hero SVG：inline `<style>` keyframes、`dots6` pattern、presentation-attribute 字型堆疊、reduced-motion 規則的已上線模式
- `README.md` § Selected Work — 兩專案既有描述文字與連結（卡片文案改寫的來源與邊界）

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets

- `assets/terminal-hero.svg` 的 SVG 模式（defs pattern、inline style 兩動畫、系統字型堆疊寫法、24px frame）可直接延伸為卡片 SVG 的技術骨架
- Phase 1 RESEARCH 的 PowerShell 驗證區塊（XML parse、禁制/必備 token grep、尺寸檢查、Edge 時間幀冒煙）可重用為本 Phase 驗證方式

### Established Patterns

- GitHub README 圖片經 raw/Camo 代理：CSS `@keyframes` 可運作，外部資源/字體/`@import` 全被 CSP 阻擋，SVG 內 `<a>` 與 `:hover` 在 `<img>` 載入下不生效 — 連結一律用 HTML 包覆（Phase 1 已實證）
- GitHub sanitizer 會剝除 README 中 `<span style>` — 任何依賴 inline style 的呈現都必須能接受降級（Phase 1 CTA 箭頭已驗證）

### Integration Points

- 新卡片 SVG 置於 `assets/`，以 HTML `<a><img alt="…"></a>` 形式接入 `README.md` 的 Selected Work 區塊；既有 `<table>` 的去留與全面重構屬 Phase 3，Phase 2 僅做卡片接入所需的最小整合

</code_context>

<specifics>
## Specific Ideas

- MT 卡以較大畫布（880×560）加權為兩卡並置時的視覺主角；PC 卡（880×495）以「整卡→線上展示」補強可直接體驗的轉換路徑，形成 MT 重視覺、PC 重觸達的分工
- 兩卡母題共享 Hero 的「細線＋accent 端點」語彙，使用者由 Hero 往下捲動時能辨認同一套視覺系統
- Phase 1 的 UI-SPEC 僅涵蓋 Hero；本 Phase 若需卡片專屬 tokens（卡內距、母題尺寸），建議 planner 以 Phase 1 尺度推導並記錄，或先以 `$gsd-ui-phase 2` 產出卡片 UI-SPEC

No specific requirements — open to standard approaches（其餘細節依上方 discretion）。

</specifics>

<deferred>
## Deferred Ideas

- Sumi 深色變體與 `<picture>` 淺深自動切換 — v2 ADPT-01
- `<details>` 折疊深度介紹 — v2 INFO-01
- GitHub Actions 自動抓取狀態重繪卡片 — v2 AUTO-01
- 次要專案卡片（AI Investing Crew、Game-Theoretic Optimal Loan Pricing）與 Kaggle 次要呈現 — Phase 3 範圍，非延後想法

</deferred>

---

*Phase: 2-主力專案動態 SVG 預覽卡*
*Context gathered: 2026-12-10*

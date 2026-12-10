# Phase 3: 次要專案層級、README 重構與 GitHub 渲染驗證 - Context

**Gathered:** 2026-12-10
**Status:** Ready for planning

<domain>
## Phase Boundary

完成次要專案層級展示、README 全面重構與全頁 GitHub/Camo 渲染驗證。涵蓋需求：CARD-03、READ-01、READ-02、READ-03。交付物：次要專案卡牌區（含使用者於本次討論擴增的兩個本機 Toolbox 專案）、重構後的 `README.md`（移除舊表格、Contribution Snake 區塊與 shields 徽章、移除 Hero 下方 HTML 標題、移除 Connect 區）、刪除 `.github/workflows/snake.yml`，以及 live 渲染合規證據。

**不在本 Phase 範圍**：Sumi 深色變體（v2 ADPT-01）、`<details>` 深度介紹（v2 INFO-01）、Actions 自動更新（v2 AUTO-01）；Toolbox 兩專案的上傳 GitHub repo 與連結回填（佔位連結先行，上傳後另行補上）。

**自前 phases 沿用的鎖定決策**：Phase 1 UI-SPEC tokens 與字體階層、Phase 2 的堆疊全寬卡牌版式、整卡可點（HTML 包覆）原則、純 CSS 動畫＋reduced-motion 規則、`#selected-work` 錨點必須保留（Phase 1 CTA 依賴）。

</domain>

<decisions>
## Implementation Decisions

### 次要專案呈現

- Toolbox 卡牌區：四個次要專案全數卡牌化 — 既有進行中專案（AI Investing Crew、Game-Theoretic Optimal Loan Pricing）加使用者新增的兩個本機專案（戲說虎婆_陳倩 盤感學習 Skill、股票出借利息計算機 SBL），以小型卡牌呈現（沿用 Phase 1 tokens 的靜態或克制動畫卡，由 planner 決定動畫有無，但不得違反 Phase 1 動畫規則）
- 兩個本機 Toolbox 專案尚未上傳 GitHub：卡片採佔位連結（指向本區錨點），標示籌備中狀態；上傳後再回填 repo 連結，不在本 Phase 執行上傳
- 狀態標示採狀態符號（不依賴 span style 的寫法，如 ● 前綴）：進行中與籌備中以符號區分，GitHub sanitizer 剝除樣式後仍可讀
- Kaggle 併入次要清單一行呈現（名稱＋一句話＋連結），不再獨立成格

### README 重構範圍

- 移除 Selected Work 舊 `<table>`：主力文字格由 Phase 2 卡片取代（PC 線上展示由整卡連結涵蓋）；次要內容改由卡牌區承載
- 移除 Hero 下方三枚 shields.io 徽章（Kaggle/GitHub/Focus 全數移除），入口改由文字連結承載
- 移除 Hero 下方 HTML h1 與副標行：Hero SVG 已含 CYS 標題，版面僅留 SVG＋alt；heading 結構自 Selected Work 起
- 移除文末 Connect 整區（GitHub/Kaggle 文字行）：聯絡資訊由頁面各處卡片/清單連結承載；非投資建議免責聲明維持頁尾
- 移除 Contribution Snake 區塊，連同刪除 `.github/workflows/snake.yml`（見 Decided autonomously）

### the agent's Discretion

- 次要卡牌的精確版式（尺寸、母題幾何、動畫有無）、Toolbox 區塊標題措辭、四卡排序 — planner 依 Phase 1/2 tokens 與上述決策自由裁量
- 佔位連結的確切錨點目標（指向本區 heading 錨點）與卡下說明文字 — planner 決定

### Decided autonomously

- [重構範圍] Q: "Snake workflow 檔案處置" → Selected: "刪除 .github/workflows/snake.yml" — git 歷史可完整還原，刪除僅影響產物輸出分支
- [重構範圍] Q: "#selected-work 錨點" → Selected: "重構後保留 Selected Work heading 錨點" — Phase 1 CTA 依賴此錨點，純文字編輯可逆
- [驗證方式] Q: "GitHub/Camo 驗證手段" → Selected: "push＋raw SHA256＋live HTML 矩陣＋本地 Edge 時間幀" — 沿用 Phase 1/2 已驗證模式，無新依賴
- [次要呈現] Q: "Toolbox 佔位連結確切目標" → Selected: "指向本區 heading 錨點" — 纯 href 文字替換可逆，上傳後直接改目標

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets

- `assets/terminal-hero.svg`、`assets/market-terminal-card.svg`、`assets/portfolio-compass-card.svg`：已驗證的 SVG 模式（inline style keyframes、pattern、presentation-attribute 字型堆疊、reduced-motion 收縮規則）可直接延伸至次要小卡
- Phase 1/2 的 PowerShell 驗證 gate（XML parse、禁制/必備 token grep、尺寸、Edge 時間幀）與 live raw hash＋profile HTML 矩陣驗證法可重用

### Established Patterns

- GitHub sanitizer 剝除 `<span style>`（Phase 1 實證）：所有呈現不得依賴 inline 樣式存活，狀態符號須用純文字寫法
- GitHub README 無響應式 CSS 切換：所有卡牌以全寬堆疊＋較小 viewBox 保證行動版有效字尺寸

### Integration Points

- 重構對象為 `README.md` 全文（Hero 區、Research & Product Focus、Selected Work、次要卡牌區、頁尾免責聲明）與 `.github/workflows/snake.yml` 刪除；`#selected-work` 錨點與 Phase 1 CTA、Phase 2 卡片 `<img>` 路徑不得因重構而變更

</code_context>

<specifics>
## Specific Ideas

- 使用者原文（Q1 自訂回覆）：「開一個 tool box 卡牌，已經差不多了只是還沒傳，可以先坐上去」— 兩個本機專案已接近完成但尚未上傳，Toolbox 卡牌先上架佔位
- 本機來源路徑（planner/researcher 可直接讀取以撰寫卡片文案）：
  - `C:\Users\ricky\OneDrive\文件\戲說虎婆_陳倩\README.md` — @leon888（獅公傳奇 李永年）盤感學習 Skill 專案
  - `C:\Users\ricky\OneDrive\文件\股票出借利息計算機\README.md` — 台股雙向借券最佳掛單利率推論系統（本機優先）
- 卡片文案以各專案 README 的既有定位句改寫為限，不得捏造未證實指標

No specific requirements — 其餘依上方 discretion。

</specifics>

<deferred>
## Deferred Ideas

- Toolbox 兩專案上傳 GitHub repo 並回填卡片連結 — 待使用者上傳後另行處理，非本 Phase 交付
- Sumi 深色變體與 `<picture>` 切換（v2 ADPT-01）、`<details>` 深度介紹（v2 INFO-01）、Actions 自動重繪（v2 AUTO-01）— 既有 v2 項目

</deferred>

---

*Phase: 3-次要專案層級、README 重構與 GitHub 渲染驗證*
*Context gathered: 2026-12-10 (smart discuss)*

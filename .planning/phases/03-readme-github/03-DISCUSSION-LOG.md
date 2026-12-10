# Phase 3: 次要專案層級、README 重構與 GitHub 渲染驗證 - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-10
**Phase:** 3-次要專案層級、README 重構與 GitHub 渲染驗證
**Areas discussed:** 次要專案呈現、README 重構範圍（smart discuss：偏好問題中立呈現，技術可逆項自動定案）

---

## 次要專案呈現

| Option | Description | Selected |
|--------|-------------|----------|
| 精簡文字行清單 | 沿用表格文字改簡單清單行 | |
| 小型靜態 SVG 卡 | Phase 1 tokens 靜態小卡 | |
| 折疊展開區 | `<details>` 收合次要內容 | |
| Toolbox 卡牌（使用者自訂） | 開一個 tool box 卡牌區放兩個尚未上傳的本機專案，先上卡佔位 | ✓ |

**User's choice:** Toolbox 卡牌（free-text）：「開一個 tool box 卡牌，已經差不多了只是還沒傳，可以先坐上去」並給出兩個本機路徑（戲說虎婆_陳倩、股票出借利息計算機）。
**Notes:** 已讀取兩路徑 README 確認內容（盤感學習 Skill、台股雙向借券利率推論系統）。

| Option | Description | Selected |
|--------|-------------|----------|
| 無連結先上卡 | 純文字「籌備中」無 href | |
| 佔位連結 | 可點但先連本區錨點，上傳後改目標 | ✓ |
| 先上傳 repo 再上卡 | 先 push 兩本機 repo（超出 profile repo 範圍） | |

**User's choice:** 佔位連結

| Option | Description | Selected |
|--------|-------------|----------|
| 新卡＋舊清單並存 | Toolbox 小卡與進行中文字清單並存 | |
| 四專案全卡牌化 | AI Investing Crew、Game-Theoretic、戲說虎婆、SBL 全做小卡 | ✓ |
| 僅 Toolbox 上卡 | 進行中清單移位或暫隱 | |

**User's choice:** 四專案全卡牌化

| Option | Description | Selected |
|--------|-------------|----------|
| 文字標籤 | 明標「進行中」 | |
| 狀態符號 | ● 等不依賴 span style 的符號前綴 | ✓ |
| 僅分區標題 | 以分區標題統一說明 | |

**User's choice:** 狀態符號（首輪未答，重問後選定）

| Option | Description | Selected |
|--------|-------------|----------|
| 併入次要清單 | Kaggle 在次要區一行呈現 | ✓ |
| Connect 區文字行 | 留文末 Connect 區 | |
| 保留 badge 行 | shields 徽章入口 | |

**User's choice:** 併入次要清單

---

## README 重構範圍

| Option | Description | Selected |
|--------|-------------|----------|
| 移除舊表格 | Selected Work 僅剩卡片區，消除重複文字格 | ✓ |
| 保留表格並存 | 表格與卡片並存 | |

**User's choice:** 移除舊表格

| Option | Description | Selected |
|--------|-------------|----------|
| 全數移除 | 三枚 shields 徽章全移除 | ✓ |
| 只移除 Focus | 保留 Kaggle/GitHub 入口徽章 | |
| 全部保留 | 接受現況 | |

**User's choice:** 全數移除

| Option | Description | Selected |
|--------|-------------|----------|
| 保留 HTML 標題 | h1＋副標保留供無障礙/搜尋 | |
| 移除 HTML 標題 | 僅留 SVG＋alt，heading 自 Selected Work 起 | ✓ |
| 留 h1 去副標 | 保留 h1 移除副標行 | |

**User's choice:** 移除 HTML 標題

| Option | Description | Selected |
|--------|-------------|----------|
| 保留 GitHub 行 | Connect 留 GitHub 文字行 | |
| 整區移除 | 聯絡資訊由頁面各處承載，免責聲明維持頁尾 | ✓ |
| 保留雙行 | GitHub＋Kaggle 兩行保留 | |

**User's choice:** 整區移除

---

## Decided autonomously

[auto] [重構範圍] — Q: "Snake workflow 檔案處置" → Selected: "刪除 .github/workflows/snake.yml" (reversible technical — decided autonomously: git 歷史可完整還原)
[auto] [重構範圍] — Q: "#selected-work 錨點" → Selected: "重構後保留 Selected Work heading 錨點" (reversible technical — decided autonomously: Phase 1 CTA 依賴，純文字編輯可逆)
[auto] [驗證方式] — Q: "GitHub/Camo 驗證手段" → Selected: "push＋raw SHA256＋live HTML 矩陣＋本地 Edge 時間幀" (reversible technical — decided autonomously: 沿用 Phase 1/2 已驗證模式，無新依賴)
[auto] [次要呈現] — Q: "Toolbox 佔位連結確切目標" → Selected: "指向本區 heading 錨點" (reversible technical — decided autonomously: 純 href 文字替換可逆)

## the agent's Discretion

- 次要卡牌精確版式、母題幾何、動畫有無、Toolbox 區塊標題措辭、四卡排序
- 佔位連結確切錨點與卡下說明文字

## Deferred Ideas

- Toolbox 兩專案上傳 GitHub 並回填連結（使用者後續處理，非本 Phase）
- Sumi 深色變體（v2 ADPT-01）、`<details>` 深度介紹（v2 INFO-01）、Actions 自動重繪（v2 AUTO-01）

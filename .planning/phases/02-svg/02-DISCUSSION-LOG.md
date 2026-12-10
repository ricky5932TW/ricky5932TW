# Phase 2: 主力專案動態 SVG 預覽卡 - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-10
**Phase:** 2-主力專案動態 SVG 預覽卡
**Areas discussed:** 卡片版面與尺寸、視覺母題、連結方式與範圍、動畫類型與節奏

---

## 卡片版面與尺寸

| Option | Description | Selected |
|--------|-------------|----------|
| 上下堆疊全寬 | 每卡佔滿寬度，字體有效尺寸最大，閱讀最舒適 | ✓ |
| 雙欄並排 | 沿用 50/50 表格，行動版每卡僅 ~180px | |
| 並排＋圖文分離 | 並排雙欄，說明文字留在卡片下方 HTML | |

**User's choice:** 上下堆疊全寬
**Notes:** GitHub README 無法以 CSS media query 切換版面（已於討論中說明），此限制為決策依據。

| Option | Description | Selected |
|--------|-------------|----------|
| 16:9 橫幅卡 880×495 | 11px Label 全寬渲染有效尺寸約 10px 以上 | ✓ |
| 4:3 方卡 880×660 | 縱深足夠但堆疊頁面很長 | |
| 沿用 Hero 1200×320 矮幅 | 資訊密度低、行動版字過小 | |

**User's choice:** 16:9 橫幅卡（PC 880×495）

| Option | Description | Selected |
|--------|-------------|----------|
| 左文右圖 | 左側文字、右側母題圖像 | ✓ |
| 置中海報式 | 與 Hero 同語言置中構圖 | |
| 上圖下文 | 母題在上、文字在下 | |

**User's choice:** 左文右圖

| Option | Description | Selected |
|--------|-------------|----------|
| MT 卡面積極大 | MT 880×560 較高畫布＋母題占比更大，PC 維持 880×495 | ✓ |
| 同尺寸＋標籤強調 | 同尺寸，MT 多 FLAGSHIP 標籤 | |
| 僅順序與文案 | 視覺規格完全一致 | |

**User's choice:** MT 卡面積極大（加權方式具體化追問）

---

## 視覺母題

| Option | Description | Selected |
|--------|-------------|----------|
| 走勢線描繪 | 細線走勢＋accent 端點，沿用 Hero 語彙 | ✓ |
| K線抽象矩陣 | 交易感強但易顯成截圖 | |
| 雷達掃描 | 動態感強但與定位較遠 | |

**User's choice:** 走勢線描繪（Market Terminal）

| Option | Description | Selected |
|--------|-------------|----------|
| 配置甜甜圈環 | 分段環＋缺口指標點 | ✓ |
| 羅盤指針 | 品牌字面、配置語義弱 | |
| 多市場配置條 | 資訊感強但像截圖 | |

**User's choice:** 配置甜甜圈環（Portfolio Compass）

| Option | Description | Selected |
|--------|-------------|----------|
| 同語彙家族 | 1px 細線＋accent 端點，僅幾何不同 | ✓ |
| 各自獨立語言 | 最大化各自辨識度 | |

**User's choice:** 同語彙家族

---

## 連結方式與範圍

| Option | Description | Selected |
|--------|-------------|----------|
| 統一整卡可點 | HTML `<a>` 包覆 `<img>`；MT→repo、PC→展示＋文字→repo | ✓（對齊追問後） |
| MT文字、PC整卡 | MT 僅文字連結，PC 例外整卡 | |
| 整卡可點（初選） | HTML 包覆整卡 | ✓（初選，後經對齊統一） |
| 僅文字連結（初選） | 卡片純展示 | ✓（初選，後被對齊題取代） |

**User's choice:** 統一整卡可點（初選僅文字連結與 PC「整卡→展示」衝突，經對齊追問改為統一整卡）
**Notes:** PC 雙連結分配：整卡→線上展示，卡下文字→repo。

---

## 動畫類型與節奏

| Option | Description | Selected |
|--------|-------------|----------|
| 專屬幾何共用語彙 | MT 線描繪＋pulse、PC 分段依序描繪＋缺口 pulse | ✓ |
| 完全沿用 Hero 兩動畫 | 母題本身靜態差異 | |
| 僅入場描繪無循環 | 描繪後完全靜態 | |

**User's choice:** 專屬幾何共用語彙

| Option | Description | Selected |
|--------|-------------|----------|
| 克制同 Phase 1 | draw 1.2s、pulse 2.4s | ✓ |
| 依序入場 | 多元素 stagger，儀式感強 | |
| 活潑循環 | 多段循環持續運動 | |

**User's choice:** 克制同 Phase 1

---

## the agent's Discretion

- 母題精確幾何座標、甜甜圈分段比例（純裝飾）、線條路徑形狀
- 卡內文字措辭（限既有描述改寫範圍，不得新增未證實指標）
- SVG 檔案命名與路徑、與 Selected Work 既有表格的銜接方式、4px 光學微調

## Deferred Ideas

- Sumi 深色變體／`<picture>` 切換（v2 ADPT-01）、`<details>` 深度介紹（v2 INFO-01）、Actions 自動重繪（v2 AUTO-01）皆為既有 v2 項目，本次討論未新增延後想法

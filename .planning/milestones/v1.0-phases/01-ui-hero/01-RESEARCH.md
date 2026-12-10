# Phase 1: UI 美學基礎與極簡動態 Hero - Research

**Researched:** 2026-12-10
**Domain:** GitHub Profile README SVG asset (hand-authored animated SVG served via GitHub raw/Camo pipeline) + minimal README wiring
**Confidence:** HIGH

<user_constraints>
## User Constraints (from UI-SPEC — no CONTEXT.md exists for this phase)

Source: `.planning/phases/01-ui-hero/01-UI-SPEC.md` (status: approved, reviewed 2026-12-10). No `*-CONTEXT.md` exists in `.planning/phases/01-ui-hero/` (verified this session — directory contains only `01-UI-SPEC.md`). The locked decisions below are therefore taken verbatim from the approved UI-SPEC, which is the single source of truth for Phases 2–3 tokens.

### Locked Decisions

- Medium/format (locked): "Pure GitHub Profile README plus hand-authored SVG assets. No JavaScript, no external scripts, no React, no shadcn, no Tailwind. All SVG text declares the system font stacks above; no webfont imports (GitHub/Camo strips external resources)." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:35]`
- UI aesthetic source (locked): "Portfolio Compass UI aesthetics only — colors, typography character, 1px hairlines, subtle dot texture, restraint. Explicitly NOT copying its dashboard layout or components: no KPI strip, no desk-row, no panels in the hero." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:37]`
- Canvas (locked): "the existing `1200x320` viewBox (`viewBox="0 0 1200 320"`, `width="1200"`, `height="320"`), centered minimal poster style, replacing the terminal-style `assets/terminal-hero.svg`." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:110]`
- Theme for v1 (locked): "Paper light only. The dark Sumi variant is v2 (ADPT-01) and is out of scope here." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:83]`
- Flat fills only in the hero: "no gradients, no heavy shadows, no rounded corners." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:104]`
- Motion (locked): "pure CSS `@keyframes` inside the SVG `<style>` element only. No JavaScript, no external scripts, no SMIL animation required." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:130]`
- Permitted micro-animation, restrained: "Slow opacity pulse on the accent endpoint dot" and "Hairline draw: the minimal rule motif draws in once via `stroke-dashoffset`, then remains static." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:134-135]`
- Reduced-motion rule must be included "exactly as in the existing hero": `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; } }` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:143]`
- "No animation may carry essential information; every animated element is fully meaningful in its static end state." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:139]`
- Scope boundary: "This contract covers the shared visual tokens (color, typography, spacing, motion, texture) and the Hero SVG only. Project preview cards are Phase 2. The full `README.md` restructure is Phase 3." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:21]`
- Primary CTA: "The Primary CTA is a README text link placed under the hero image (`探索代表專案 ↓`)" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:174]`
- Display title "must include both `CYS` and `Quantitative Finance` (user-locked English headline)." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:175]`

### the agent's Discretion

None declared in UI-SPEC beyond executor-level optical tuning (exact y-coordinates of poster elements, adjusted after visual check in steps of 4px per the spacing scale) and the CTA `href` target (see Open Questions). Everything else token-level is locked.

### Deferred Ideas (OUT OF SCOPE)

- Dark Sumi variant / `<picture>` + `prefers-color-scheme` switching — v2 ADPT-01 `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:83]`, `[VERIFIED: .planning/REQUIREMENTS.md:41]`
- Project preview cards — Phase 2 `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:21]`
- Full README restructure (Snake removal, badge cleanup) — Phase 3 `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:21]`
- GitHub Actions auto-redraw — v2 AUTO-01 `[VERIFIED: .planning/REQUIREMENTS.md:43]`
- `<details>` deep-dive sections — v2 INFO-01 `[VERIFIED: .planning/REQUIREMENTS.md:42]`

</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| AEST-01 | 視覺資產統一沿用 Portfolio Compass 的 UI 美學語彙（Paper 淺色 `#ece8df`／`#141413`／`#b83218` … 直角 1px 細線邊框、淡 6px 點陣質感、克制留白），僅取其美學風格而不照搬儀表板版面結構 `[VERIFIED: .planning/REQUIREMENTS.md:12]` | § Architecture Patterns skeleton uses exactly these tokens; dot texture via `<pattern>` (technique already proven in current hero); opaque Paper bg rect makes the asset theme-independent |
| AEST-02 | 所有自製 SVG 套用一致的字體階層與系統 fallback（襯線標題 `Georgia`/`Noto Serif TC`、無襯線內文 `Inter`/`Noto Sans TC`/`PingFang TC`、等寬大寫眉標與標籤 `JetBrains Mono`/`SFMono-Regular`）`[VERIFIED: .planning/REQUIREMENTS.md:13]` | § Pitfalls #2: webfonts are impossible under the served CSP (`default-src 'none'`); every `<text>` must carry the full system stack as a presentation attribute |
| AEST-03 | 所有動態 SVG 皆以純 CSS `@keyframes` 實作克制微動畫，並包含 `@media (prefers-reduced-motion: reduce)` 降級規則 `[VERIFIED: .planning/REQUIREMENTS.md:14]` | § Architecture Patterns: reuse the exact `@keyframes` + reduced-motion mechanism already live in `assets/terminal-hero.svg:10-22`; only two animations permitted (dot pulse, rule draw) |
| HERO-01 | 訪客進入主頁時能看到全新現代極簡產品風 Hero SVG，完整取代現有終端風 `assets/terminal-hero.svg` `[VERIFIED: .planning/REQUIREMENTS.md:18]` | § Architecture Patterns "Replacement strategy": **overwrite in place** at `assets/terminal-hero.svg` (same path, README `src` unchanged) — safest for profile continuity and cache |
| HERO-02 | Hero SVG 清晰呈現 CYS 身份識別、核心領域定位（量化研究 × 投資組合系統 × 金融產品工程）與微妙的動態視覺焦點 `[VERIFIED: .planning/REQUIREMENTS.md:19]` | Centered poster composition (§ Code Examples skeleton): title `CYS — Quantitative Finance`, label row `RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS`, accent marker + endpoint dot as the only dynamic focal elements |
| HERO-03 | Hero SVG 在桌面與行動版 GitHub Profile 寬度下維持清晰比例與對比度，無文字裁切或過小難以辨識的問題 `[VERIFIED: .planning/REQUIREMENTS.md:20]` | § Validation commands + manual smoke check at ~360px width; ink/paper contrast already computed in UI-SPEC (15.08:1); label text width budget computed in § Pitfalls #2 |
</phase_requirements>

## Summary

Phase 1 is a single-asset replacement: hand-author a new centered-poster Paper-light Hero SVG (1200×320, locked Portfolio Compass tokens) that overwrites `assets/terminal-hero.svg` in place, plus a two-line README edit (locked `alt` text + CTA link under the image). No code, no dependencies, no build — the entire phase is one XML file and one Markdown diff. Phases 2 (project cards) and 3 (README restructure) are explicitly out of scope.

The technical risk is not authoring the SVG — the existing terminal hero already proves the required rendering pipeline end-to-end (inline `<style>` with `@keyframes`, `<pattern>`/gradient defs, per-element font attributes, `transform-box`, and the reduced-motion collapse rule all live in `assets/terminal-hero.svg:1-59` and render on the public profile today). The real constraints come from how GitHub serves the file: a relative README image is rewritten to `/ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg`, which 302-redirects to `raw.githubusercontent.com` with the response header `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; sandbox` (verified via `curl -I` this session). That single header decides everything: inline `<style>`/`@keyframes` are allowed, every external resource (webfonts, images, scripts) is blocked, and the SVG-as-image context additionally forbids script execution and pointer interaction. The design must therefore be 100% self-contained with system font stacks only — which is exactly what the UI-SPEC already mandates.

**Primary recommendation:** Overwrite `assets/terminal-hero.svg` in place (keep the filename and README `src` untouched), author the poster from the prescriptive skeleton in § Code Examples using only locked UI-SPEC tokens, wire the README with only the locked `alt` text + `探索代表專案 ↓` CTA in Phase 1, and gate completion on the PowerShell verification block (XML parse + forbidden-token grep + required-token grep + browser/GitHub visual smoke check).

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Hero visual content (poster composition, tokens, typography) | Static asset (`assets/terminal-hero.svg`) | — | A single self-contained SVG file is the entire deliverable of HERO-01/02; no server, no generation step exists or is wanted (AUTO-01 deferred to v2) |
| Micro-animation (dot pulse, rule draw, reduced-motion) | Static asset (inline `<style>` CSS) | Browser (SVG-as-image rasterizer) | The viewer's browser runs CSS animations inside the image document; GitHub only serves bytes. CSP `style-src 'unsafe-inline'` is what permits this `[VERIFIED: curl -I raw URL this session]` |
| Font resolution | Browser / Client (viewer's OS font stack) | — | SVG-as-image cannot fetch webfonts (`default-src 'none'` + image-context isolation); resolution falls through the declared system stack on the viewer's machine |
| Profile display + image URL rewriting | GitHub platform (markdown renderer + raw file server) | Camo proxy (external absolute images only) | Relative `assets/...` images are rewritten to same-repo `/raw/main/...` and 302 to `raw.githubusercontent.com` (verified in live profile HTML this session); Camo (`camo.githubusercontent.com`) is only used for absolute external image URLs such as the shields.io badges |
| CTA navigation (`探索代表專案 ↓`) | README HTML (`<a>` in markdown) | — | A plain text anchor is present from first paint and works even if the hero image fails to load (UI-SPEC empty/error states) `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:188-189]` |
| Cache freshness after overwrite | GitHub raw server (`Cache-Control: max-age=300` + `ETag`) | Browser/CDN caches | Verified response headers this session; same-path overwrite revalidates within minutes — no filename change needed |

## Project Constraints (from AGENTS.md)

Extracted from `./AGENTS.md` (project root) — directives the planner/executor must honor:

- **GSD workflow enforcement:** "Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync." Entry points: `$gsd-execute-phase` for planned phase work. (This research file was produced under explicit orchestrator dispatch; execution of Phase 1 should still proceed via the planned GSD flow.) `[VERIFIED: AGENTS.md GSD workflow section, read via project instructions this session]`
- **Platform constraint (from PROJECT.md, embedded in AGENTS.md):** "GitHub Profile README 僅支援 Markdown、受限 HTML 標籤與圖片引用 SVG — 不支援外部腳本或內嵌 JS，動畫須以純 SVG CSS `@keyframes`（搭配 `prefers-reduced-motion`）實作並確保經 GitHub Camo 代理正常渲染。" `[VERIFIED: .planning/PROJECT.md:47]`
- **Visual consistency:** "Hero 與專案預覽卡須忠實延續 Portfolio Compass 的色票、字體比例、1px 格線與留白節奏" `[VERIFIED: .planning/PROJECT.md:48]`
- **Readability:** "SVG 字體須提供系統字型 fallback（含繁體中文 `Noto Sans TC` / `PingFang TC` / `Noto Serif TC`），確保跨作業系統與 GitHub 淺／深色背景下皆清晰可讀。" `[VERIFIED: .planning/PROJECT.md:49]`
- No project-local skills exist (`.planning/` skills section in AGENTS.md: "No project skills found"). The `agent-skills` query for `gsd-phase-researcher` returned only the role definition itself (no additional SVG/frontend skill guidance) — noted, proceeding without.

## Standard Stack

There is **no installable stack** in this phase. The "stack" is the GitHub serving pipeline plus browser SVG-as-image rendering. Do not add packages, generators, or build steps.

### Core

| Component | Version / Value | Purpose | Why Standard |
|-----------|----------------|---------|--------------|
| Hand-authored SVG 1.1-compatible markup | `xmlns="http://www.w3.org/2000/svg"`, `viewBox="0 0 1200 320"` `[VERIFIED: assets/terminal-hero.svg:1]` | The hero asset itself | Only format GitHub profile READMEs can animate; already proven in this repo |
| Inline `<style>` + CSS `@keyframes` | CSS Animations (browser-native) | Dot pulse + hairline draw | Only animation mechanism permitted by CSP `style-src 'unsafe-inline'` and locked by UI-SPEC |
| `<pattern>` def (6px dot texture) | `patternUnits="userSpaceOnUse"` | Paper dot texture ≤4% opacity | Same technique as existing grid pattern `[VERIFIED: assets/terminal-hero.svg:3-5]` |
| System font stacks (no webfonts) | Display `Georgia, "Noto Serif TC", "Songti TC", serif`; Label `"JetBrains Mono", SFMono-Regular, Menlo, monospace` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:72-75]` | Cross-platform text rendering | Webfonts cannot load under `default-src 'none'`; system stacks are the only option |
| GitHub raw serving | `raw.githubusercontent.com/ricky5932TW/ricky5932TW/main/assets/terminal-hero.svg`, CSP `default-src 'none'; style-src 'unsafe-inline'; sandbox`, `Cache-Control: max-age=300` | Delivery to browsers | Verified via `curl -I` this session |

### Supporting

| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| PowerShell 5.1 (`[xml]` cast + `Select-String`) | 5.1.26100.10248 (verified this session) | XML well-formedness + token/forbidden greps | Primary automated verification (no dependencies) |
| Python 3.12.10 (`xml.etree.ElementTree`) | 3.12.10 (verified this session) | Alternate XML parse check | Fallback if PowerShell XML cast behaves unexpectedly with UTF-8 content |
| Browser (Edge/Chrome) | OS-provided | Local render + ~360px smoke check | Visual verification; no screenshot converter is installed (see Environment Availability) |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Overwrite `assets/terminal-hero.svg` in place | New file `assets/hero.svg` + README `src` change | Cleaner filename, but: cold cache (new URL), old file must be deleted in the same commit, and `terminal-hero` references elsewhere (if any) break. Same-path overwrite keeps the profile URL stable and relies on `max-age=300` + ETag. **Decision: overwrite in place** (see § Architecture Patterns) |
| CSS `@keyframes` in inline `<style>` | SMIL `<animate>` | SMIL does run in SVG-as-image in modern browsers, but UI-SPEC locks CSS-only `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:130]`; CSS is also covered by the proven reduced-motion collapse rule |
| System font stacks | `@font-face` / Google Fonts `@import` | **Impossible:** blocked by served CSP `default-src 'none'` and SVG-as-image isolation. Never attempt |
| Opaque `#ece8df` background rect | Transparent background adapting to GitHub theme | Transparent Paper-light text (`#141413`) would be illegible on GitHub dark backgrounds; opaque rect is confirmed pattern `[VERIFIED: assets/terminal-hero.svg:24]` and makes the asset theme-independent. Adaptive dark variant is v2 ADPT-01 |
| `<picture>` + `prefers-color-scheme` | — | v2 ADPT-01, out of scope (also: `prefers-color-scheme` inside SVG-as-image does not reflect the host page theme — do not rely on it later without re-research) `[ASSUMED]` |

**Installation:** None. No packages are installed in this phase.

## Package Legitimacy Audit

Not applicable — this phase installs no external packages (hand-authored SVG + Markdown only). No registry lookups were performed and none are needed. **Packages removed due to [SLOP] verdict:** none. **Packages flagged as suspicious [SUS]:** none.

## Architecture Patterns

### System Architecture Diagram

Data flow from author commit to visitor screen (all steps verified against the live profile this session):

```
Author edits assets/terminal-hero.svg (overwrite in place) + README.md (alt + CTA)
        |
        v
git commit/push to main
        |
        v
GitHub markdown renderer rewrites relative img src
  "assets/terminal-hero.svg"  ->  /ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg
        |   (verified in live profile HTML: <img src="/ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg" ...>)
        v
302 redirect -> raw.githubusercontent.com/.../main/assets/terminal-hero.svg
  Headers: CSP "default-src 'none'; style-src 'unsafe-inline'; sandbox"
           Cache-Control: max-age=300, ETag present, Content-Type: image/svg+xml
        |
        v
Visitor browser loads SVG as <img> (image document, isolated from host page)
  - Inline <style> @keyframes RUN (style-src 'unsafe-inline')
  - <script>, external fonts/images/stylesheets BLOCKED (default-src 'none' + sandbox)
  - Pointer interaction / :hover inert (image context)
  - Fonts resolve locally via declared system stacks
        |
        v
Poster renders: Paper field + 6px dots + 1px frame + accent marker
  + 48px serif title + hairline rule + 11px mono label row
  + draw-in motif rule ending in pulsing accent dot (static end state = fully legible)
```

Component responsibilities: the SVG file owns **all** visuals and motion; GitHub owns transport/caching only; the browser owns font resolution and animation playback; `README.md` owns only the `alt` fallback text and the CTA anchor. Nothing in Phase 1 may move responsibility across these boundaries (no JS, no external assets, no server).

### Recommended Project Structure

No new files. The phase touches exactly two existing files:

```
assets/
└── terminal-hero.svg     # OVERWRITTEN in place (same path, same viewBox 1200x320)
README.md                 # Minimal Phase-1 edit only: img alt text + CTA paragraph under the hero
                           # (full restructure, Snake/badge removal = Phase 3)
.planning/phases/01-ui-hero/
├── 01-UI-SPEC.md         # approved design contract (locked tokens — do not redefine)
└── 01-RESEARCH.md        # this file
```

### Pattern 1: Self-contained poster SVG (locked tokens, inline style, opaque field)

**What:** One `<svg>` root carrying `xmlns`, `width="1200" height="320" viewBox="0 0 1200 320"` `[VERIFIED: assets/terminal-hero.svg:1]`; a `<defs>` block holding the 6px dot `<pattern>` and the inline `<style>`; then painting order: opaque Paper rect → dot rect → 1px hairline frame → accent marker → display title → hairline rule → label row → motif rule + endpoint dot.

**When to use:** This is the only permitted structure for Phase 1 (and the template Phases 2–3 must reuse). It is also the structure of the current live hero, so every mechanism below is already proven through GitHub serving.

**Locked token values (verbatim from UI-SPEC — do not substitute):**

- Dominant #ece8df `— Background, surfaces` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:87]`
- Secondary `#e4dfd4` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:88]` (shared token; hero remains dominant-field-led — may go unused in the hero itself)
- Accent `#b83218` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:89]`, reserved for: "(a) the small square eyebrow marker, (b) the endpoint dot of the minimal chart/rule motif, (c) the arrow glyph in the "探索代表專案" CTA text link in README. Nothing else uses accent." `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:92]`
- Ink `#141413` — "Display title and primary text" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:98]`
- Muted ink `rgba(20, 20, 19, .56)` — "Secondary text only — restricted to Label text and non-essential secondary text, never body-critical small text" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:99]`
- Hairline `rgba(20, 20, 19, .14)` — "1px rules and the square-corner frame" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:100]`
- Display: "48px, `Georgia, "Noto Serif TC", "Songti TC", serif`, weight 400, line-height 1.2, letter-spacing -0.02em" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:72]`
- Label: "11px, `"JetBrains Mono", SFMono-Regular, Menlo, monospace`, weight 600, uppercase, letter-spacing 0.16em, line-height 1.5" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:75]`
- Body (README text only, not inside hero): "16px, `Inter, -apple-system, "Noto Sans TC", "PingFang TC", sans-serif`, weight 400, line-height 1.5" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:74]`
- Spacing scale (all multiples of 4): xs 4px, sm 8px, md 16px, lg 24px, xl 32px, 2xl 48px, 3xl 64px `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:47-53]`
- Copy: Display title `CYS — Quantitative Finance` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:162]`; subtitle/label row `RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:163]`; hero image alt text `CYS — Quantitative Finance: 量化研究、投資組合系統與金融產品工程個人主頁` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:169]`

**Animation mechanics (reuse the proven techniques from the current hero):**

- Inline `<style>` inside `<defs>` with class selectors + `@keyframes` `[VERIFIED: assets/terminal-hero.svg:10-22]`.
- Draw-in via `stroke-dasharray`/`stroke-dashoffset` ending at 0 with `forwards` fill `[VERIFIED: assets/terminal-hero.svg:11,17]`. **Precondition:** `stroke-dasharray` must equal the path's true length (for a straight horizontal line, its pixel width — 152 in the skeleton). If dasharray < length, the line renders pre-drawn dashes; if > length, the draw starts late. The static end state (dashoffset 0) must be fully visible regardless.
- Opacity pulse on the endpoint dot only. Prefer opacity-only animation: it needs no `transform-box`/`transform-origin` reasoning. (If the executor later scales elements, `transform-box: fill-box; transform-origin: center;` is required — proven at `[VERIFIED: assets/terminal-hero.svg:13]`.)
- Reduced-motion collapse rule verbatim (UI-SPEC line 143, identical to current hero line 21). Because it only shrinks duration/iteration-count and does not remove `animation-fill-mode: forwards`, collapsed animations land on their end-state keyframes — the motif appears fully drawn, static `[ASSUMED — standard CSS Animations fill behavior; confirm in reduced-motion browser check]`.
- **No animation on `<text>` elements in Phase 1.** Title/label are static; only the dot (opacity) and motif path (dashoffset) animate. This avoids text-layout animation quirks entirely.

**Example:** Full prescriptive skeleton in § Code Examples.

### Pattern 2: Replacement strategy — overwrite in place + minimal README wiring

**Decision: overwrite `assets/terminal-hero.svg` in place. Do not create `assets/hero.svg`.**

Rationale:

1. **Profile continuity:** The README references the file by relative path `[VERIFIED: README.md:2]` (`<img src="assets/terminal-hero.svg" ... width="100%" />`). Keeping the path means the Phase-1 README diff contains zero `src` churn — only `alt` and the CTA paragraph. Any external hotlink to the raw URL also keeps working.
2. **Cache behavior is safe:** The raw server responds `Cache-Control: max-age=300` with an `ETag` (verified this session), so a same-path overwrite propagates in minutes and revalidates cleanly. A rename would force a cold URL for no benefit; a `?v=` query on a relative src is unreliable through GitHub's rewrite — **do not cache-bust via query string** `[ASSUMED — query handling through the /raw/ rewrite was not tested; avoid]`.
3. **Git history:** A full-content overwrite at the same path shows as a modification; the terminal version remains recoverable from prior commits (`git log -- assets/terminal-hero.svg`). A rename with wholly rewritten content would show as delete+add anyway (similarity too low for rename detection), gaining nothing.
4. **Filename semantics are cosmetic.** `terminal-hero` becomes a misnomer, but renaming is a Phase-3 cleanup option (when README is restructured anyway and full-profile verification runs), not a Phase-1 blocker.

**Minimal README changes that belong in Phase 1 (and only these):**

1. Replace the hero `<img>` `alt` with the locked alt text `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:169]`: `CYS — Quantitative Finance: 量化研究、投資組合系統與金融產品工程個人主頁`. Keep `src="assets/terminal-hero.svg"` and `width="100%"` unchanged `[VERIFIED: README.md:2]`.
2. Add the Primary CTA as a text link under the hero image inside the existing centered `<div>`: `探索代表專案 ↓`, with the arrow glyph as accent use (c) `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:92,174]`. Recommended markup: `<p><a href="#selected-work">探索代表專案 <span style="color:#b83218">↓</span></a></p>` placed immediately after the `<img>` (before or replacing the `<br />` at `[VERIFIED: README.md:3]`).
   - `href="#selected-work"` targets the existing `## Selected Work` heading `[VERIFIED: README.md:19]`; GitHub slugifies headings to lowercase-hyphen anchors, so `#selected-work` is correct today `[CITED: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax — "Section links" rules]`. **Executor note:** if Phase 3 renames that heading, this href must be retargeted then (flagged in Open Questions).
   - The inline `style="color:#b83218"` on the arrow span attempts accent use (c). GitHub's markdown sanitizer may strip `style` attributes in README HTML `[ASSUMED]`; worst case the arrow inherits the link color — acceptable degradation, text remains correct. (The current README already ships a `style` attribute at line 39; do not treat its presence as proof it renders.)

**Explicitly deferred to Phase 3 (do not touch in Phase 1):** removing the Contribution Snake block `[VERIFIED: README.md:49-53]`, removing/consolidating shields.io badges `[VERIFIED: README.md:6-10]`, restructuring the Selected Work table, changing the `<h1>`/intro copy, and any file rename.

### Pattern 3: Verification as executable greps (no test suite exists)

**What:** Three PowerShell checks (XML parse, forbidden-token grep, required-token grep) plus a two-context visual smoke check (local file + live GitHub profile at desktop and ~360px widths, light and dark GitHub themes). Full commands in § Code Examples; every command was executed against the current hero this session and behaves as documented.

**When to use:** Per-task commit (parse + greps, <30s), and phase gate (plus visual checks after push).

### Anti-Patterns to Avoid

- **Webfonts of any kind** (`@import`, `@font-face` with URL, Google Fonts `<link>`): blocked by `default-src 'none'`; text silently falls back anyway, so it only adds dead code and misleading source. Every `<text>` declares the full system stack instead.
- **SMIL (`<animate>`, `<set>`)**: forbidden by UI-SPEC lock and by the Phase-1 verification grep; use CSS `@keyframes` only.
- **Gradients, filters, rounded corners (`rx`/`ry`), shadows**: UI-SPEC mandates flat fills, square corners `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:104]`; the new hero needs no `<linearGradient>` at all (the old hero's gradient `[VERIFIED: assets/terminal-hero.svg:6-9]` is deleted with the terminal design).
- **Transparency instead of the opaque Paper rect:** illegible on GitHub dark theme (see Pitfall 5).
- **Animating `<text>` or making essential content depend on animation state:** forbidden by UI-SPEC `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:139]`.
- **Generic CSS selectors beyond the locked collapse rule** (e.g. bare `text { ... }` element selectors or global `*` rules for styling): SVG-as-image is isolated, so leakage to the host page cannot happen — but generic selectors inside the file caused the old hero's `.point:nth-of-type()` delays to be positionally fragile `[VERIFIED: assets/terminal-hero.svg:14-16]`. Use explicit classes per element role.
- **Hero `<img>` without the locked alt, or "click here"-style CTA labels:** locked copy only `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:169,174]`.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Webfont loading for brand fonts | `@font-face` self-hosting, Google Fonts, base64-embedded fonts | Declared system font stacks per `<text>` (UI-SPEC Typography) | External/data font loads are blocked in SVG-as-image + `default-src 'none'`; base64 fonts would also blow the file-size budget for zero benefit |
| Animation framework / JS timeline | Any script, SMIL timeline, or CSS `:hover` interaction | Two CSS `@keyframes` (pulse, draw) + locked reduced-motion collapse | Scripts and pointer events are inert in image context; CSS is the proven, permitted mechanism `[VERIFIED: assets/terminal-hero.svg:10-22]` |
| Theme adaptation (light/dark GitHub) | `prefers-color-scheme` media queries inside the SVG, transparent backgrounds | Opaque Paper `#ece8df` field rect (whole canvas, painted first) | Media scheme inside SVG-as-image does not track the host page theme `[ASSUMED]`; the opaque rect makes contrast theme-independent — dark variant is v2 ADPT-01 |
| Image generation pipeline (PIL/Cairosvg/Inkscape exports) | Rasterizing text to paths/PNG, generator scripts | Hand-authored SVG text with system stacks | Text-as-text keeps the file ~2–5KB, searchable, and font-stack-compliant; no converter is even installed on this machine |
| Cache-busting hacks | `?v=2` query strings, dated filenames | Same-path overwrite; rely on `max-age=300` + ETag revalidation | Verified response headers this session; query-on-relative-src behavior through GitHub rewrite is untested `[ASSUMED]` — do not gamble the profile on it |

**Key insight:** Every "clever" mechanism (webfonts, SMIL, hover, theme media queries, JS) is either blocked by the served CSP/image context or locked out by UI-SPEC. The boring mechanisms already present in the current hero — inline `<style>`, `<pattern>`, presentation attributes, system stacks — are the entire toolkit, and they are sufficient.

## Runtime State Inventory

This phase replaces a live asset at a stable URL (not a code rename/refactor), so the classic rename inventory mostly reduces to cache state — answered explicitly per category:

| Category | Items Found | Action Required |
|----------|-------------|------------------|
| Stored data | None — no database/state stores the hero filename or content (`README.md` src is the only reference) `[VERIFIED: README.md:2]` | None |
| Live service config | None — GitHub serves `main` branch files directly; no CDN/config file references this asset | None |
| OS-registered state | None — no scheduled tasks, services, or shortcuts embed the filename | None |
| Secrets/env vars | None — asset is public static content | None |
| Build artifacts / installed packages | None — no build step; the served SVG *is* the source file | None |
| **Edge/browser image cache (the one real item)** | `raw.githubusercontent.com` responds `Cache-Control: max-age=300` + `ETag` (verified this session); browsers/CDN edges may show the old terminal hero for up to ~5 min (plus local browser cache) after push | No action needed beyond patience + hard refresh during verification. **Do not** rename the file or add query strings to fight this; if a stale hero is still visible after ~10 min, check you are viewing the pushed `main` commit before investigating further |

## Common Pitfalls

### Pitfall 1: Assuming "Camo" serves this hero — actually GitHub raw + restrictive CSP does

**What goes wrong:** Research/planning based on Camo behavior (e.g. expecting Camo's `content-security-policy` handling or its cache semantics) misleads authoring decisions. In reality the relative `assets/...` image is rewritten by GitHub's renderer to a same-repo `/raw/main/...` URL (verified in live profile HTML this session: `<img src="/ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg" ...>`), which 302s to `raw.githubusercontent.com`. Only *absolute external* image URLs (like the shields.io badges) go through `camo.githubusercontent.com` (also verified in live profile HTML).
**Why it happens:** Camo is the famous GitHub image proxy, so it's the usual assumption; the rewrite path for repo-relative images is less known.
**How to avoid:** Design to the verified raw-serving contract: `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; sandbox`, `Content-Type: image/svg+xml`, `Cache-Control: max-age=300`. Inline `<style>` allowed; everything external blocked. (Note: if a later phase switches the hero to an absolute `raw.githubusercontent.com` URL, Camo may enter the chain — re-verify headers then.)
**Warning signs:** Any plan step mentioning Camo cache purges, Camo CSP, or hotlinking the hero from another origin.

### Pitfall 2: Font fallback failures — webfonts impossible, stack gaps on some platforms

**What goes wrong:** Text renders in an unintended fallback (e.g. generic serif/sans/mono) on machines lacking Georgia/JetBrains Mono, changing widths and breaking the centered composition; or CJK characters fall back to a mismatched family mid-string.
**Why it happens:** SVG-as-image + `default-src 'none'` means **no webfont can ever load** — `@import`/`@font-face` URLs are dead weight. Resolution is purely the viewer's locally installed fonts, in declaration order.
**How to avoid:**
- Declare the **full locked stack on every `<text>`** as a presentation attribute: Display `Georgia, "Noto Serif TC", "Songti TC", serif` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:72]`; Label `"JetBrains Mono", SFMono-Regular, Menlo, monospace` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:75]`; Body (if any text uses it) `Inter, -apple-system, "Noto Sans TC", "PingFang TC", sans-serif` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:74]`. Note the platform coverage: Georgia is near-universal on Windows/macOS; `Noto Serif TC` covers Linux/Android CJK; `Songti TC` covers Apple CJK serif. The display title is Latin-only (`CYS — Quantitative Finance`), so CJK fallback inside the hero is a non-issue for Phase 1 copy — but declare the full stack anyway (UI-SPEC mandate `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:77]`).
- **Width budget:** the label row `RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS` is 50 characters; at 11px mono (~6.6px advance + 0.16em ≈ 1.76px letter-spacing ≈ 8.4px/char) it needs ≈420px — comfortably inside the 1152px frame. The 48px title `CYS — Quantitative Finance` (26 chars, serif, −0.02em) needs roughly 550–650px depending on fallback — fits with margin. **Do not use `textLength`/`lengthAdjust` to force-fit:** it distorts glyphs per-renderer and masks real overflow; instead verify visually at 100% and at ~360px-wide rendering, and reduce letter-spacing (still within token spirit) only if a fallback overflows `[ASSUMED — `textLength` distortion behavior is well documented but was not re-verified this session; avoidance is the safe prescription]`.
- `letter-spacing` as an SVG presentation attribute with `em` units: the current hero uses unitless values (`letter-spacing="2"`, `".7"` `[VERIFIED: assets/terminal-hero.svg:30,37]`). Browsers accept `em` for the CSS `letter-spacing` property on SVG text; if the executor's render check shows the −0.02em/0.16em spacing ignored, fall back to unitless pixel equivalents (−1 at 48px; ≈1.8 at 11px) via the `<style>` class instead `[ASSUMED — verify in smoke check]`.
- `text-anchor="middle"` with `x="600"` centers on the canvas axis regardless of fallback width — always pair them (the old hero already uses `text-anchor="middle"`/`"end"` this way `[VERIFIED: assets/terminal-hero.svg:57-58]`).

**Warning signs:** Title touching the frame at desktop width; label row wrapping approach at 360px width (SVG scales uniformly — it never wraps, it just shrinks; the risk is illegibility, mitigated by the locked alt + README text duplication `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:151]`).

### Pitfall 3: Stale cached hero after overwrite ("my push didn't work")

**What goes wrong:** Executor pushes the new hero, reloads the profile, still sees the terminal hero, and wastes time debugging commits/CSS.
**Why it happens:** `Cache-Control: max-age=300` at the raw server (verified) plus per-browser cache; ETag revalidation only happens after max-age expiry.
**How to avoid:** Wait ≥5 minutes or hard-refresh (Ctrl+F5 / private window) during verification; check `git log` / the raw URL directly (`curl -I` shows ETag/length changes) before suspecting the file. Do **not** rename the file or append `?v=` to the src to "fix" caching (see Don't Hand-Roll).
**Warning signs:** Profile shows old hero but `curl -s https://raw.githubusercontent.com/ricky5932TW/ricky5932TW/main/assets/terminal-hero.svg | head` shows new `#ece8df` content — that's cache, not a failed push.

### Pitfall 4: Animation end-state and reduced-motion traps

**What goes wrong:** (a) Motif rule never fully draws (dasharray ≠ path length); (b) under `prefers-reduced-motion`, elements end invisible or mid-animation; (c) essential info hidden behind animation.
**Why it happens:** `stroke-dashoffset` animation starts at the CSS-declared offset; a mismatched `stroke-dasharray` leaves perpetual dashes or a delayed draw. The collapse rule shrinks duration to `.01ms` with iteration-count 1 — elements with `forwards` fill land on the `to` keyframe (visible), elements relying on `infinite` pulsing just freeze at whatever the single iteration reaches.
**How to avoid:** Set `stroke-dasharray` exactly to the straight-line length (152 for the skeleton motif `M520 228H672`); keep `animation-fill-mode: forwards` on the draw; make the pulse opacity-only (any frozen frame is acceptable for a decorative dot); never animate `<text>`; include the collapse rule **verbatim** `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:143]`. Verify once with OS/browser reduced-motion enabled if possible `[ASSUMED — landing-on-end-state behavior; confirm during smoke check]`.
**Warning signs:** Motif appears dashed/static-partial in screenshots; dot invisible at some point in the cycle (pulse floor opacity .35 keeps it present — do not pulse to 0).

### Pitfall 5: Theme bleed — forgetting the opaque background or using muted ink for critical text

**What goes wrong:** On GitHub dark theme, a transparent hero shows dark-ink text (`#141413`) on the dark page background → illegible. Separately, using muted ink `rgba(20,20,19,.56)` (~4.0:1 on Paper `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:102]`) for small critical text fails AA.
**Why it happens:** Authoring against a local light editor/browser and forgetting the profile renders under both GitHub themes.
**How to avoid:** First painted element = full-canvas `<rect width="1200" height="320" fill="#ece8df"/>` (same pattern as current hero line 24 `[VERIFIED: assets/terminal-hero.svg:24]`). Ink `#141413` (15.08:1 `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:102]`) for the title; muted ink **only** for the Label row per its restricted usage `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:99]`; accent `#b83218` (4.90:1 `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:102]`) only for marker/dot/CTA-arrow, never body text. Smoke-check the live profile in both GitHub light and dark themes.
**Warning signs:** Screenshot on dark theme shows text disappearing at the poster edges (means bg rect missing/partial); label text looking washed out at mobile width (means muted ink misused or size <11px — label is never below 11px in viewBox units `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:151]`).

### Pitfall 6: Scope creep into Phase 2/3 territory; encoding breakage with the em dash and CJK alt

**What goes wrong:** (a) Executor "helpfully" removes the Snake, restyles badges, or renames the file — colliding with Phase 3 plans and invalidating Phase-1 verification. (b) The file is saved in a non-UTF-8 encoding, corrupting `—` (U+2014) in the title or the CJK alt text in README; XML parse may pass while glyphs render as mojibake.
**Why it happens:** Adjacent cleanup looks trivial; the workspace path itself contains CJK (`OneDrive\文件`) and PowerShell 5.1's default encoding is not UTF-8 — `Get-Content`/`Set-Content` without `-Encoding UTF8` will mangle the title's em dash on round-trip.
**How to avoid:** Phase-1 diff = exactly 2 files, exactly the changes in Pattern 2. Save the SVG as UTF-8. In verification, read with `-Encoding UTF8` explicitly (commands in § Code Examples do). The `[xml]` parse + grep for `Quantitative Finance` catches encoding breakage in the SVG; visually confirm the `—` glyph and the README alt (alt CJK lives in README.md, already UTF-8 — edit it with an encoding-preserving editor/tool and re-check).
**Warning signs:** `CYS â€” Quantitative` mojibake in browser; `git diff` touching lines beyond the hero `<img>`/CTA in README.md.

## Code Examples

### Prescriptive hero skeleton (starting coordinates — tune optically in 4px steps after screenshot)

Painting order and tokens are locked; exact y-coordinates below are a balanced starting point for the 1200×320 canvas (frame inset 24px = `lg` spacing token). Source of techniques: current hero `[VERIFIED: assets/terminal-hero.svg:1-59]`; values: UI-SPEC (citations in Pattern 1).

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="320" viewBox="0 0 1200 320" fill="none">
  <defs>
    <pattern id="dots6" width="6" height="6" patternUnits="userSpaceOnUse">
      <circle cx="1" cy="1" r="1" fill="#141413" fill-opacity=".04"/>
    </pattern>
    <style>
      .motif { stroke-dasharray: 152; stroke-dashoffset: 152; animation: draw 1.2s ease-out .2s forwards; }
      .dot { animation: pulse 2.4s ease-in-out infinite; }
      @keyframes draw { to { stroke-dashoffset: 0; } }
      @keyframes pulse { 50% { opacity: .35; } }
      @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; } }
    </style>
  </defs>
  <rect width="1200" height="320" fill="#ece8df"/>
  <rect width="1200" height="320" fill="url(#dots6)"/>
  <rect x="24" y="24" width="1152" height="272" stroke="rgba(20, 20, 19, .14)" stroke-width="1"/>
  <rect x="596" y="68" width="8" height="8" fill="#b83218"/>
  <text x="600" y="148" text-anchor="middle" fill="#141413" font-family="Georgia, 'Noto Serif TC', 'Songti TC', serif" font-size="48" font-weight="400" letter-spacing="-0.02em">CYS — Quantitative Finance</text>
  <path d="M568 172H632" stroke="rgba(20, 20, 19, .14)" stroke-width="1"/>
  <text x="600" y="200" text-anchor="middle" fill="rgba(20, 20, 19, .56)" font-family="'JetBrains Mono', SFMono-Regular, Menlo, monospace" font-size="11" font-weight="600" letter-spacing="0.16em">RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS</text>
  <path class="motif" d="M520 232H672" stroke="rgba(20, 20, 19, .14)" stroke-width="1"/>
  <circle class="dot" cx="672" cy="232" r="4" fill="#b83218"/>
</svg>
```

Executor notes on the skeleton:

- IDs/classes are file-scoped (SVG-as-image is an isolated document — no leakage to the host page, and host CSS cannot leak in). Keep IDs descriptive (`dots6`) so Phase 2/3 files won't collide if ever inlined side by side.
- The motif stroke uses the hairline token `rgba(20, 20, 19, .14)` per its defined usage "1px rules" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:100]`. It is intentionally faint (editorial restraint); if the smoke check finds it *too* faint to perceive the draw animation, that is a deliberate design tension to flag — do not invent a new token without updating UI-SPEC.
- `letter-spacing="-0.02em"` / `"0.16em"` as attributes: verify in the render check; fallback is unitless px equivalents in the `<style>` classes (see Pitfall 2).
- Title baseline y=148 leaves descenders (`p`, `y` in "Quantitative") above the rule at y=172; adjust in 4px steps after screenshot. Optical center of the block should sit near canvas center (160); the skeleton block spans y≈68–236.

### README Phase-1 wiring (only these changes)

Current hero line `[VERIFIED: README.md:2]`:

```html
<img src="assets/terminal-hero.svg" alt="CYS quantitative finance terminal, research, portfolio systems, and financial products" width="100%" />
```

Phase-1 result (src/width unchanged; alt replaced with locked copy `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:169]`; CTA added inside the centered div):

```html
<img src="assets/terminal-hero.svg" alt="CYS — Quantitative Finance: 量化研究、投資組合系統與金融產品工程個人主頁" width="100%" />
<p><a href="#selected-work">探索代表專案 <span style="color:#b83218">↓</span></a></p>
```

### Verification commands (PowerShell 5.1, run from repo root — all executed/validated this session)

1. XML well-formedness + root attributes (expect `viewBox=0 0 1200 320`, `w=1200`, `h=320`):

```powershell
[xml]$x = Get-Content -Raw -Encoding UTF8 assets/terminal-hero.svg
"root=$($x.svg.LocalName) viewBox=$($x.svg.viewBox) w=$($x.svg.width) h=$($x.svg.height)"
```

Alternate parser (Python 3.12.10 available): `python -c "import xml.etree.ElementTree as ET; ET.parse(r'assets/terminal-hero.svg'); print('XML OK')"`

2. Forbidden-token grep (expect **no output**; the `www.w3.org` negative lookahead exempts the mandatory `xmlns`):

```powershell
Select-String -Path assets/terminal-hero.svg -Pattern '<script|@import|@font-face|javascript:|<animate|<set|<image|\shref\s*=|https?://(?!www\.w3\.org)'
```

3. Required-token grep (expect a hit on every pattern; em dash intentionally matched via `Quantitative Finance` to avoid console-encoding fragility):

```powershell
Select-String -Path assets/terminal-hero.svg -Pattern '#ece8df','#b83218','#141413','font-size="48"','Georgia','Noto Serif TC','JetBrains Mono','Quantitative Finance','PORTFOLIO SYSTEMS','prefers-reduced-motion','viewBox="0 0 1200 320"'
```

4. Flat-design guards (expect **no output** — no gradients/filters/rounded corners in the new hero):

```powershell
Select-String -Path assets/terminal-hero.svg -Pattern 'linearGradient|radialGradient|<filter|\srx\s*=|\sry\s*='
```

5. File-size sanity (current hero is 4,993 bytes; new poster should be similar or smaller — fail and investigate if >20KB, which would indicate accidental raster embedding or duplicated defs):

```powershell
(Get-Item assets/terminal-hero.svg).Length
```

6. README wiring check (expect both locked strings present exactly once in the hero area):

```powershell
Select-String -Path README.md -Pattern '探索代表專案','量化研究、投資組合系統與金融產品工程個人主頁'
```

7. Visual smoke check (manual, mandatory): copy the SVG to an ASCII temp path (workspace path contains CJK) and open it, then check at full width and at ~360px width; after push, check the live profile in GitHub light **and** dark themes and on a narrow/mobile viewport. Confirm: title `CYS — Quantitative Finance` with em dash intact, no clipping against the frame, dot pulse + one-time rule draw visible, reduced-motion still lands on the static end state.

```powershell
Copy-Item assets/terminal-hero.svg "$env:TEMP\hero-check.svg" -Force
Start-Process "$env:TEMP\hero-check.svg"
```

## State of the Art

| Old Approach (current live hero) | Current Approach (Phase 1 target) | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Terminal aesthetic: dark `#080909` field, `#FFE500` chart gradient, left-aligned mono type, right chart panel, blinking cursor `[VERIFIED: assets/terminal-hero.svg:24-58]` | Centered Paper poster: `#ece8df` field, serif display title, mono label row, single motif rule + accent dot | Phase 1 (this phase) | Complete visual language switch; all terminal elements (gradient, panels, cursor) deleted |
| Grid `<pattern>` at 24px with `#D8C300` strokes `[VERIFIED: assets/terminal-hero.svg:3-5]` | 6px dot `<pattern>` at ≤4% opacity `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:116]` | Phase 1 | Same proven `<pattern>` mechanism, new texture |
| Inline `<style>` `@keyframes` (draw/flicker/blink/point) + reduced-motion collapse `[VERIFIED: assets/terminal-hero.svg:10-22]` | Inline `<style>` `@keyframes` (draw/pulse) + identical collapse rule | Unchanged mechanism | Animation pipeline needs no re-validation beyond the smoke check; techniques carry over verbatim |

**Deprecated/outdated:**

- `assets/terminal-hero.svg` terminal design: replaced wholesale this phase (kept in git history).
- Any assumption that Camo proxies repo-relative profile images: disproven this session (live HTML shows `/raw/main/...` rewrite); absolute external URLs are the Camo path.

## Assumptions Log

> Claims tagged [ASSUMED] in this research. The planner should treat these as low-risk defaults or convert them to explicit verification steps.

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Under `prefers-reduced-motion`, the `.01ms`/1-iteration collapse lands `forwards`-filled animations on their end-state keyframe (motif fully drawn) | Pitfalls #4, Pattern 1 | Low — motif might appear undrawn for reduced-motion users; caught by smoke check if executor enables reduced motion; fix would be trivial (set end-state in base CSS) |
| A2 | GitHub's README sanitizer may strip the `style` attribute on the CTA arrow span; accent coloring of `↓` degrades to link color | Pattern 2 | Negligible — copy/link remain correct; accent use (c) is decorative |
| A3 | Appending `?v=` cache-busters to a relative README image src behaves unpredictably through GitHub's `/raw/` rewrite | Don't Hand-Roll, Pitfalls #3 | Low — prescription is simply "don't do it"; same-path overwrite + `max-age=300` is verified sufficient |
| A4 | `prefers-color-scheme` inside SVG-as-image does not reflect the host GitHub page theme (relevant only to the deferred v2 ADPT-01) | Alternatives Considered | None for Phase 1 — opaque Paper field side-steps theme entirely; flag for v2 re-research |
| A5 | `letter-spacing` with `em` units as an SVG presentation attribute is honored by current browsers; fallback is unitless px via `<style>` | Pitfall 2 | Low — worst case spacing is slightly off; smoke check catches it, fallback is specified |
| A6 | `textLength`/`lengthAdjust` distorts glyphs heterogeneously across renderers (basis for the "avoid" prescription) | Pitfall 2 | Low — prescription is avoidance + visual verification either way |

## Open Questions

1. **CTA `href` target**
   - What we know: UI-SPEC locks the CTA copy and placement ("under the hero image") `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:174]` but not the destination. The existing `## Selected Work` heading `[VERIFIED: README.md:19]` slugifies to `#selected-work` under GitHub's documented section-link rules `[CITED: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax]`.
   - What's unclear: Whether the user wants the CTA to scroll to Selected Work or to a future Phase-2/3 anchor.
   - Recommendation: Ship `href="#selected-work"` in Phase 1; Phase 3 (README restructure) must retarget or preserve this anchor when headings change. Planner: encode as a Phase-3 dependency note, not a Phase-1 blocker.

2. **Motif rule visibility at hairline opacity**
   - What we know: Hairline token is `rgba(20, 20, 19, .14)` `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:100]`; the draw animation happens on this rule.
   - What's unclear: Whether .14 alpha on `#ece8df` reads as intentional restraint or as "the animation isn't working" to visitors.
   - Recommendation: Build per skeleton; judge in the smoke check screenshots. If too faint, raise it only via a UI-SPEC token amendment — do not silently invent a new alpha value.

3. **Frame inset exact value (24px prescribed, UI-SPEC only says "using spacing-scale values")**
   - What we know: Frame must be "inset from the canvas edges using spacing-scale values" `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:117]`; scale includes 24px (`lg`) and 32px (`xl`) `[VERIFIED: .planning/phases/01-ui-hero/01-UI-SPEC.md:50-51]`.
   - What's unclear: Nothing blocking — both are compliant.
   - Recommendation: 24px (skeleton). Executor may adjust to 32px if the optical check prefers it; record the final value in the plan's verification notes so Phases 2–3 reuse it.

## Environment Availability

Audited on this machine this session (Windows, PowerShell 5.1.26100.10248):

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| PowerShell `[xml]` + `Select-String` | Verification commands 1–6 | ✓ | PS 5.1.26100.10248 | Python XML parse (below) |
| Python 3.12 | Alternate XML parse | ✓ | 3.12.10 | PowerShell primary |
| Node.js | gsd-tools queries only (research phase) | ✓ | v24.19.0 | n/a for execution |
| Browser (open local SVG file) | Visual smoke check | ✓ (OS default browser) | — | GitHub profile check after push |
| ImageMagick / rsvg-convert / Inkscape | Rasterized screenshots | ✗ (none found on PATH) | — | Browser manual check at 100% / ~360px; do not install tools for this phase |

**Missing dependencies with no fallback:** none — every required check has a working path above.
**Missing dependencies with fallback:** SVG→PNG converters absent; fallback is direct browser rendering of the `.svg` file (which is also the more faithful test, since the profile loads SVG-as-image, not a raster).

## Security Domain

`security_enforcement: true`, ASVS level 1 `[VERIFIED: .planning/config.json:49-51]` — included, tailored to a static-asset phase. There is no auth, session, crypto, database, or user input anywhere in Phase 1; the only security-relevant surface is **content injection through a hand-edited SVG that GitHub serves under a restrictive CSP**.

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | no | — (no identity system in a static README asset) |
| V3 Session Management | no | — |
| V4 Access Control | no | — (public asset by design) |
| V5 Input Validation | yes (author-side) | Forbidden-token grep (§ Code Examples #2): no `<script>`, no event-handler attributes, no `javascript:` URLs, no external `href`/`http` references beyond `xmlns`. The served CSP (`default-src 'none'; sandbox`) is the backstop that neutralizes anything missed |
| V6 Cryptography | no | — |

### Known Threat Patterns for GitHub-served SVG

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Script-bearing SVG (`<script>`, `onload=`, `javascript:` hrefs) executing in a visitor's browser | Tampering / Elevation | Never author such constructs (forbidden grep); served CSP `sandbox` + `default-src 'none'` blocks execution even if present; GitHub also strips scripts from files served via raw |
| External resource exfiltration/tracking (`<image href="https://...">`, `@import`, webfont URLs) | Information Disclosure | Forbidden grep (#2); `default-src 'none'` blocks fetches in image context regardless |
| XML parser attacks via crafted entities (XXE/billion-laughs in local verification) | Tampering / DoS | Local-only check on the author's own file; PowerShell `[xml]` cast on a trusted local file — no untrusted input reaches a parser in this phase. Do not fetch-and-parse third-party SVGs with these commands |

No `security_enforcement: false` override exists in config, and no high-severity findings arise: executed correctly, this phase *reduces* attack surface relative to the current hero (fewer elements, no gradient URLs, no external references of any kind).

## Sources

### Primary (HIGH confidence)

- Live GitHub serving behavior: `curl -I https://raw.githubusercontent.com/ricky5932TW/ricky5932TW/main/assets/terminal-hero.svg` — CSP, `Cache-Control: max-age=300`, ETag, `Content-Type: image/svg+xml` (this session)
- Live profile HTML (`https://github.com/ricky5932TW`): relative hero image rewritten to `/ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg`; shields.io badges proxied via `camo.githubusercontent.com` (this session)
- `.planning/phases/01-ui-hero/01-UI-SPEC.md` — all locked tokens/copy/motion rules (read in full this session)
- `assets/terminal-hero.svg:1-59` — proven inline-`<style>` `@keyframes`, `<pattern>`, reduced-motion, per-element font attributes (read in full this session)
- `README.md:1-60`, `.planning/PROJECT.md`, `.planning/REQUIREMENTS.md`, `.planning/ROADMAP.md`, `.planning/STATE.md`, `.planning/config.json` (read this session)

### Secondary (MEDIUM confidence)

- GitHub Docs, "Basic writing and formatting syntax" — section-link slugification (`#selected-work`), relative image links, `<picture>` support `[CITED: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax]`
- GitHub Docs, "Managing your profile README" — profile README prerequisites `[CITED: https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme]`

### Tertiary (LOW confidence)

- Items tagged `[ASSUMED]` in Assumptions Log (A1–A6) — training knowledge, flagged for smoke-check confirmation rather than treated as fact

## Metadata

**Confidence breakdown:**

- Standard stack: HIGH - no stack to install; serving contract verified live via response headers and profile HTML this session
- Architecture: HIGH - pattern is copied from the currently-live hero in this repo; replacement/wiring decisions derived from verified URL-rewrite and headers
- Pitfalls: HIGH for CSP/font/theme/cache items (header- and file-verified); MEDIUM for the [ASSUMED] rendering-behavior items A1/A5, each with a specified smoke-check confirmation

**Validation Architecture note:** `.planning/config.json` sets `workflow.nyquist_validation: false` `[VERIFIED: .planning/config.json:25]` (also top-level line 90), so per the researcher template the Validation Architecture section is intentionally omitted; § Code Examples / Pattern 3 provide the executable verification block instead (XML parse + greps + visual smoke), which the planner should encode directly as task verification steps.

**Research date:** 2026-12-10
**Valid until:** 2026-12-24 (stable domain — GitHub raw/CSP serving behavior changes rarely; re-verify headers if Phase 3 switches the hero to an absolute URL)



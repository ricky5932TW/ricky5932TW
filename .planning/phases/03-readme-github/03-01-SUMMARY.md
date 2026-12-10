---
phase: 03-readme-github
plan: 01
subsystem: ui
tags: [svg, github-readme, secondary-cards, readme-restructure, css-animation]

requires:
  - phase: 01-ui-hero
    provides: "Locked UI-SPEC tokens (Paper #ece8df/#e4dfd4, ink #141413, muted label-only, hairline .14, accent #b83218 enumerated, 24/16/11px fonts, 24px frame inset, draw/pulse rhythm, exact reduced-motion rule) and the proven terminal-hero.svg skeleton"
  - phase: 02-svg
    provides: "Proven flagship card pattern (880-wide Paper cards, whole-card HTML anchor wrapping img, pathLength=100 normalized draw, accent exactly twice per file) and the PowerShell gate + Edge timed-frame verification method"
provides:
  - "Four secondary 880x352 cards under a new ## Toolbox zone in locked order — AI Investing Crew (● 進行中， crew-convergence fan, dot 768,176), Game-Theoretic Optimal Loan Pricing (● 進行中， equilibrium convergence, dot 688,176), 戲說虎婆_陳倩盤感學習 Skill (● 籌備中， @leon888 獅公傳奇 李永年 attribution, ascending ticks, dot on tallest tick 776,88), 股票出借利息計算機 (● 籌備中， bid-ask overlap band, dot 688,176) — each whole-card placeholder anchor to #toolbox"
  - "Kaggle one-line entry (● marker, one-liner, kaggle.com/ricky5932 label) closing the Toolbox zone, linking https://www.kaggle.com/ricky5932"
  - "Restructured README.md: hero img/CTA, Research & Product Focus, ## Selected Work + both flagship cards/backups, and the disclaimer byte-identical; badges, hero h1/subtitle, legacy table, Snake section, and Connect section removed; plain footer GitHub line added above the disclaimer"
  - "Deleted .github/workflows/snake.yml (git-history reversible)"
affects: [04-verification, live-push-uat]

actuals:
  tokens: 4220
  tasks: 3
  commits: 3
plan_head_before: 3053040404fe5d44c63c1a49fea908f1c2a22a4a
plan_head_after: bc28b265205da20a2bb3a1c4749241d4b61d13d0

tech-stack:
  added: []
  patterns:
    - "Small-card skeleton reused from Phase 1/2: opaque Paper field, dots6 pattern, 1px hairline frame, presentation-attribute font stacks, inline <style> keyframes (draw 1.2s / pulse 2.4s), exact prefers-reduced-motion collapse, pathLength=100 normalized draw, accent #b83218 exactly twice (8x8 marker + motif endpoint dot)"
    - "Whole-card click via HTML <a> wrapping width-100% <img> (never SVG-internal links or :hover); secondary cards use the honest section-anchor placeholder #toolbox; pure-text ● status glyphs readable after sanitizer stripping"

key-files:
  created:
    - assets/ai-investing-crew-card.svg
    - assets/game-theoretic-loan-pricing-card.svg
    - assets/leon888-pangan-card.svg
    - assets/sbl-rate-calculator-card.svg
  modified:
    - README.md
  deleted:
    - .github/workflows/snake.yml

key-decisions:
  - "No 4px optical tuning applied and the Game-Theoretic single-line 24px heading kept as prescribed: full-width and 360px frames show the heading ending clear of the panel (no touch), so the pre-authorised two-line variant was not needed"
  - "Footer GitHub contact implemented as an HTML anchor (<a href=\"https://github.com/ricky5932TW\">@ricky5932TW</a>) so the plan's bare-profile count (profile URL immediately followed by its closing quote) evaluates to exactly 1 while the visible label remains exactly 'GitHub — @ricky5932TW'"
  - "Toolbox copy rewritten only from verified positioning: AI/Game-Theoretic lines from the existing profile table copy; leon888 card from its local README first lines (@leon888 attribution, distillation positioning, no video counts/hours/scores); SBL card from its local README positioning (台股雙向借券最佳掛單利率推論 / 本地推論， no test counts, yields, probabilities, rates, or repo URL taken from that file)"
  - "The four #toolbox placeholder anchors are intentional per D-02 (upload + repo-URL backfill explicitly out of phase), not undisclosed stubs"

patterns-established:
  - "Pattern: each new SVG uses accent #b83218 exactly twice, sizes only 24/16/11, weights only 400/600, muted ink only on the two label texts, flat fills, square corners, no animation on any text element"
  - "Pattern: secondary motifs share the 1px-hairline + accent-endpoint vocabulary with a distinct decorative shape per card (convergence fan, equilibrium X, ascending ticks, overlap band) — no axes, numbers, rates, or KPI structure"

requirements-completed: [CARD-03, READ-01, READ-02, READ-03]

coverage:
  - id: D1
    description: "Four status-explicit secondary cards (880x352) stacked under ## Toolbox in locked order plus the Kaggle one-liner, visually subordinate to the flagship cards"
    requirement: CARD-03
    verification:
      - kind: other
        ref: "PowerShell XML/forbidden/required/flat greps + accent/exact-string spot-checks on all four new SVGs and README card order/alt checks (see Verification section)"
        status: pass
      - kind: manual_procedural
        ref: "Edge headless timed frames (ai-250/600/1800, gt-400/1800, lh-1800, sbl-1800, *-reduced, inline360b) inspected by executor"
        status: pass
    human_judgment: true
    rationale: "Visual adequacy (hairline motif faintness at locked .14 alpha; 11px labels at ~4.5px effective at 360px), live img-context motion playback, and the CARD-03 unclassified edge item (still open, see Deviations) need human sign-off"
  - id: D2
    description: "README restructure removals complete: badges, hero h1/subtitle, legacy table, Snake section, Connect section gone; .github/workflows/snake.yml deleted"
    requirement: READ-01
    verification:
      - kind: other
        ref: "README absence greps all zero (HEAD baselines 3/1/1/1/1/1) + Test-Path .github/workflows/snake.yml = False + diff-boundary vs phase-start HEAD 30530404"
        status: pass
    human_judgment: false
  - id: D3
    description: "Preserves byte-identical (hero img/CTA, Research block, flagship cards/backups, ## Selected Work heading, disclaimer) with footer GitHub line and Kaggle line carrying contact"
    requirement: READ-02
    verification:
      - kind: other
        ref: "README presence greps (16 hit lines incl. both headings, hero/CTA, all six card alts, Research lines, footer GitHub label, Kaggle label, disclaimer) + anchor counts MT 2 / PC repo 1 / PC live 1 / Kaggle 1 / bare profile 1 / #toolbox 4 / #selected-work 1 + diff hunks confined to @@ -2,13 and @@ -27,43 regions"
        status: pass
    human_judgment: false
  - id: D4
    description: "GitHub/Camo compliance of every new asset and tag: no scripts/SMIL/external refs/hover/SVG-internal links, pure-text statuses, reduced-motion collapse, UTF-8 CJK round-trip"
    requirement: READ-03
    verification:
      - kind: other
        ref: "Per-file forbidden-token and flat-design greps zero lines, XML parse per file, file sizes 2667/2833/2961/2708 bytes, exact-string UTF8 Contains checks, Edge direct-document + inline-360 + reduced-motion renders"
        status: pass
    human_judgment: true
    rationale: "Local gates pass, but live push-era checks (raw SHA256 equality, live profile HTML matrix, light/dark live render) are verifier/UAT scope after an orchestrator-directed push and were not executed here"

duration: 4min
completed: 2026-12-10
status: complete
---

# Phase 3 Plan 01: 次要專案層級、README 重構與 GitHub 渲染驗證 Summary

**Four small Paper secondary cards under a new ## Toolbox zone (status-explicit, placeholder-linked), a lean restructured README with all legacy furniture removed and preserves byte-identical, and the snake workflow deleted — all reusing Phase 1 tokens and the Phase 2 card pattern verbatim**

## Performance

- **Duration:** 4 min (execution wall-clock 2026-12-10T10:57:15Z to ~11:01Z)
- **Started:** 2026-12-10T10:57:15Z
- **Completed:** 2026-12-10
- **Tasks:** 3 completed (Task 1 tracer + Task 2 expansion + Task 3 restructure/verification, each committed atomically; snake.yml deletion committed via `git rm` inside Task 3)
- **Files modified:** 6 (4 created under assets/, README.md restructured, .github/workflows/snake.yml deleted)
- **Phase-start HEAD identifier (recorded in Task 1):** `3053040404fe5d44c63c1a49fea908f1c2a22a4a`

## Accomplishments

- Authored `assets/ai-investing-crew-card.svg` (880x352, 2667 bytes): text column at x=64 (`INVESTMENT RESEARCH`, `AI Investing Crew`, `AI 投資研究協作` / `估值 · 風險框架`, `VALUATION / RISK FRAMING`, `● 進行中`), crew-convergence fan converging on dot (768,176); accent exactly twice
- Authored `assets/game-theoretic-loan-pricing-card.svg` (880x352, 2833 bytes): `LOAN PRICING RESEARCH`, single-line `Game-Theoretic Optimal Loan Pricing`, `賽局理論借貸定價` / `利率推論 · 風險框架`, `OPTIMAL RATE / RISK FRAMING`, `● 進行中`, four diagonals converging on dot (688,176); accent exactly twice
- Authored `assets/leon888-pangan-card.svg` (880x352, 2961 bytes): `MARKET SENSE SKILL`, `戲說虎婆_陳倩`, `盤感學習 Skill · 逐字稿蒸餾` / `@leon888 獅公傳奇 李永年`, `SIGNALS / CHIPS / RESPONSE`, `● 籌備中`, five ascending ticks with dot on the tallest tick top (776,88); accent exactly twice, no numeric statistics anywhere
- Authored `assets/sbl-rate-calculator-card.svg` (880x352, 2708 bytes): `TAIWAN SBL INFERENCE`, `股票出借利息計算機`, `台股雙向借券最佳掛單利率推論` / `本地推論 · 本機優先`, `BEST ASK RATE / LOCAL-FIRST`, `● 籌備中`, bid-ask overlap band with dot at the midpoint (688,176); accent exactly twice, no figures and no repository URL
- Restructured `README.md` (69 → 37 lines): hero div keeps only img + CTA + `<br />`; `## Toolbox` zone with the four placeholder whole-card paragraphs (each `href="#toolbox"`, exact prescribed alts) plus the Kaggle one-liner; footer `GitHub — @ricky5932TW` line directly above the verbatim disclaimer; deleted `.github/workflows/snake.yml`

## Task Commits

Each task was committed atomically:

1. **Task 1: End-to-end AI Investing Crew secondary card (tracer)** - `34242b5` (feat)
2. **Task 2: Expand secondary zone — three toolbox cards + Kaggle line** - `3581ae0` (feat)
3. **Task 3: Restructure README and delete snake workflow** - `bc28b26` (feat; includes `git rm` deletion of `.github/workflows/snake.yml`)

**Plan metadata:** committed separately after this SUMMARY (docs commit containing only this file; STATE.md/ROADMAP.md intentionally untouched per dispatch; pre-existing uncommitted `.planning/STATE.md` modification left unstaged)

## Files Created/Modified

- `assets/ai-investing-crew-card.svg` - New: 880x352, frame (24,24,832x304), panel (544,56,280x240), draw 1.2s + pulse 2.4s, exact reduced-motion collapse. 2667 bytes.
- `assets/game-theoretic-loan-pricing-card.svg` - New: 880x352, same skeleton, equilibrium motif, single-line heading kept (see Decisions). 2833 bytes.
- `assets/leon888-pangan-card.svg` - New: 880x352, same skeleton, ascending-ticks motif. 2961 bytes.
- `assets/sbl-rate-calculator-card.svg` - New: 880x352, same skeleton, overlap-band motif. 2708 bytes.
- `README.md` - Task 1 inserted `## Toolbox` + AI paragraph after the PC backup paragraph (before the then-untouched table); Task 2 inserted the GT/LH/SBL paragraphs + Kaggle line in locked order; Task 3 deleted the badge paragraph, hero h1/subtitle lines, the entire `<table>` element, the Snake section, and the Connect section, and inserted the footer GitHub line above the disclaimer. Final source order: hero img, CTA, Research & Product Focus, `## Selected Work`, MT card, MT backup, PC card, PC backup, `## Toolbox`, AI card, GT card, LH card, SBL card, Kaggle line, footer GitHub line, disclaimer.
- `.github/workflows/snake.yml` - Deleted via `git rm` in Task 3 (git-history reversible).

## Verification

All `<automated>` commands from the three tasks were run from the repo root (PowerShell 5.1) and evaluated against their `<fails_when>` signals:

| # | Command | Result | fails_when evaluation |
|---|---------|--------|-----------------------|
| 1 | XML parse per new SVG (UTF8 cast) | `AI/GT/LH/SBL root=svg viewBox=0 0 880 352 w=880 h=352` (4 lines) | PASS - no exception, all values exact |
| 2 | Forbidden-token grep per file | Zero output lines (all 4 files, Tasks 1-3 re-runs) | PASS - no scripts, SMIL, images, hrefs, `<a>`, `:hover`, or non-w3.org URLs |
| 3 | Required-token grep per file | Hit on every pattern per file; miss-count 0 each (hexes, font-size 24/16/11, Georgia, Noto Serif TC, Noto Sans TC, JetBrains Mono, card headings, label strings, prefers-reduced-motion, exact viewBox) | PASS - no missing hits |
| 4 | Flat-design guard per file | Zero output lines (all 4 files) | PASS - no gradients, filters, rx/ry |
| 5 | File sizes | AI 2667, GT 2833, LH 2961, SBL 2708 bytes | PASS - all under 20480 ceiling, non-zero |
| 6 | Accent bound per file | `#b83218` count exactly 2 in each of the 4 files | PASS - marker rect + endpoint dot only |
| 7 | Exact-string spot-checks (UTF8 `Contains`) | Every prescribed eyebrow/heading/body/tech/status string True per file; every prescribed-dot coordinate present (`cx="768" cy="176"`, `cx="688" cy="176"` x2, `cx="776" cy="88"`); LH/SBL contain no `github.com`; all four README alt strings character-exact; Kaggle one-liner + `[kaggle.com/ricky5932](https://www.kaggle.com/ricky5932)` present | PASS |
| 8 | README absence matrix | shields=0, `<table`=0, `<h1>`=0, `## Contribution Snake`=0, `github-snake`=0, `## Connect`=0 (HEAD baselines 3/1/1/1/1/1) | PASS - every legacy string class gone |
| 9 | README presence matrix | 16 hit lines covering both headings, hero alt, CTA, both flagship alts, all four new alts, the three Research lines, `GitHub —`, `kaggle.com/ricky5932`, disclaimer wording | PASS - no missing hits |
| 10 | Anchor-target counts | MT repo 2 [HEAD 3], PC repo 1 [HEAD 2], PC live 1 [HEAD 2], Kaggle 1 [HEAD 4], bare profile 1 [HEAD 1 guard], `#toolbox` 4 [HEAD 0], `#selected-work` 1 [HEAD 1 guard]; intermediate Task 2 stage `#toolbox`=4, Kaggle=5 as prescribed | PASS - exact final matrix |
| 11 | Workflow absence | `Test-Path .github/workflows/snake.yml` = False (HEAD True) | PASS - deletion landed |
| 12 | Diff boundary vs phase-start `30530404` | README diff has exactly 2 hunks (`@@ -2,13`, `@@ -27,43`) confined to the prescribed deletions/insertions; `git diff` on the three pre-existing assets is empty (byte-identical); committed range touches exactly the 4 new SVGs + README.md + snake.yml deletion (the `STATE.md` entry in the working-tree diff is the pre-existing orchestrator modification, never staged) | PASS |

### Visual smoke check (Task 3 human-check) - evidence

Rendered locally with Microsoft Edge headless on ASCII temp copies under `%TEMP%\opencode\phase03\` (workspace path contains CJK) using `--virtual-time-budget` timed frames; executor visually inspected every PNG:

- Early/mid frames: `ai-250.png` (motif just starting — tiny ticks at the three fan origins, dot present, frame/panel/text complete and static), `ai-600.png` (fan lines ~40% drawn from the left origins toward the node, dot present), `gt-400.png` (four-diagonal stubs entering from the panel corners, centre dot present). Draw progression confirmed; no text element animates in any capture.
- End states at 1800ms: `ai-1800.png` (fan fully drawn, dot solid exactly on the convergence point 768,176), `gt-1800.png` (equilibrium X fully drawn, dot on centre 688,176; single-line heading ends clear of the panel — two-line variant not needed), `lh-1800.png` (five ascending ticks fully drawn, dot on the tallest tick top 776,88), `sbl-1800.png` (overlap band complete, dot at the midpoint 688,176). Motif hairlines at locked `.14` alpha are perceptible at full width.
- Reduced motion (`--force-prefers-reduced-motion`, budget 2500ms): `ai-reduced.png`, `gt-reduced.png`, `lh-reduced.png`, `sbl-reduced.png` all land on the complete static end states — motifs fully drawn, dots visible on their nodes, all text present.
- ~360px inline render on a dark (`#333`) surround (`inline360b.png`, svg bytes embedded at width 360px): all four cards scale proportionally with no text clipped against frame or panel, CJK copy and `●` glyphs intact with no mojibake, motifs and node dots legible, opaque Paper field keeps ink readable on the dark surround. The 11px labels shrink to ~4.5px effective and are not readable at this width — accepted by UI-SPEC (label never below 11px units; positioning duplicated in alt + README text), flagged below rather than token-changed.
- Method notes (honest): (a) the first-batch `ai-400.png` capture appeared fully drawn — re-running explicit 250/300/600ms budgets (`ai-250/300/600.png`) proved the draw progression cleanly, so timed evidence rests on those plus `gt-400.png`; (b) the first inline-360 test page let the inline `<svg>` keep its 880px intrinsic width and cropped at the window edge — a harness flaw, fixed with `.w svg{width:100%;height:auto}` and re-captured as `inline360b.png` (all four cards fit at 360px); (c) timed-motion evidence comes from direct-document captures (same SVG bytes, page timeline); live GitHub img-context playback over time remains for human verification after push, as in Phases 1-2.
- Live GitHub profile check: **not performed** — commits are local on `main` and were not pushed by the executor (per dispatch). Live push-era verification (raw SHA256 equality, live profile HTML matrix, light/dark live render) is verifier/UAT scope.

## Decisions Made

- No 4px-step optical adjustments and no Game-Theoretic two-line heading variant: full-width and 360px frames show balanced composition with the single-line heading clear of the panel and no clipping or mojibake in any card; all prescribed coordinates kept verbatim, x=64 text column kept, tokens untouched, no `textLength` forcing, no letter-spacing substitution needed.
- Footer GitHub line uses an HTML anchor (`<p>GitHub — <a href="https://github.com/ricky5932TW">@ricky5932TW</a></p>`) rather than a markdown link, so the plan's own bare-profile count gate (profile URL + closing quote = 1) holds with the visible label exactly `GitHub — @ricky5932TW`. Kaggle contact is carried by the Toolbox-zone line, as planned.
- Toolbox copy provenance: AI/GT lines adapted from the existing profile table copy; LH card attribution/positioning from its local README first lines only (no 208-video/72-hour/score figures copied); SBL card from its local README positioning lines only (its clone URL, test counts, yields, and probabilities deliberately not carried over). External repos were read-only and never modified or committed from.
- The four `#toolbox` placeholder anchors are the honest D-02 mechanism (no repository URLs exist for these projects in this phase; backfill after upload is a later task), so they are documented intent, not hidden stubs.

## Deviations from Plan

### Auto-fixed Issues

None - plan executed exactly as written. (The footer HTML-anchor form above is the count-consistent reading of the plan's own gate, recorded under Decisions; it changes no visible copy.)

### Flagged visual concerns (not token-changed, per executor scope)

**1. [Assumption flagged - motif hairline faintness]**
- **Found during:** Task 3 smoke check (full-width and 360px renders)
- **Issue:** Fan/diagonal/tick/band hairlines at locked `rgba(20, 20, 19, .14)` are perceptible but faint at full width and near-imperceptible at ~360px; the accent dots read clearly at both widths. Same locked-token consequence flagged in Phases 1-2.
- **Fix:** None applied. UI-SPEC locks the hairline token; changing alpha requires a UI-SPEC amendment, which is out of executor scope. Recorded for verifier/manual review.
- **Files modified:** none (all four SVGs kept at locked token)

**2. [Assumption flagged - 360px label legibility]**
- **Found during:** Task 3 smoke check (~360px renders)
- **Issue:** 11px labels render at ~4.5px effective glyphs when the 880-unit cards scale to 360px and are not readable; headings, 16px CJK body/status copy, and motifs remain legible and unclipped.
- **Fix:** None applied; this is the locked-scale consequence UI-SPEC already accepts (label never below 11px units; positioning duplicated in alt text + README text). Flagged for human verification rather than silently changing locked sizes.
- **Files modified:** none

### Unresolved unclassified edge assumptions (carried from planning, still open)

The three flagged-unresolved items from the plan remain open for verifier/manual review; execution proceeded on locked CONTEXT decisions D-01–D-12 but they are NOT treated as resolved:

- **CARD-03** — unclassified / unresolved (secondary-layer requirement outside classifier taxonomy; zone, copy, statuses, links, and motion fully specified by plan)
- **READ-01** — unclassified / unresolved (restructure requirement likewise; every removal/preservation/insertion prescribed line-by-line)
- **READ-02** — unclassified / unresolved (retention requirement likewise; verbatim blocks and footer/Kaggle contact paths fully specified)

---

**Total deviations:** 0 auto-fixed, 2 flagged visual concerns (0 token changes), 3 unclassified items carried open
**Impact on plan:** None on scope, geometry, tokens, or motion. All automated gates pass with exact HEAD-baseline deltas; the three pre-existing assets are byte-identical.

## Issues Encountered

- Edge headless emitted benign extension-loader errors (missing IDM extension `.crx`) on captures; screenshots unaffected. Screenshot files also flush asynchronously after process exit — two captures initially appeared missing and were confirmed present on re-check.
- First-batch `ai-400.png` showed the fan already fully drawn (dot still pale), an unreliable early frame; explicit 250/300/600ms re-captures proved clean draw progression (start ticks → ~40% → full at 1800ms).
- First inline-360 test page did not constrain inline SVG width (880px intrinsic), cropping the GT heading at the window edge — harness flaw only; fixed CSS (`width:100%`) and re-captured `inline360b.png` showing all four cards fitting at 360px.
- PowerShell console rendering mangles CJK in terminal output (codepage display only, identical to Phases 1-2). Verified as display-only: UTF-8 XML parses pass, exact-string `Contains` checks return True, and browser renders show intact CJK copy and `●` glyphs.
- Pre-existing uncommitted modification to `.planning/STATE.md` was present at dispatch (orchestrator-owned); left untouched and never staged.
- No push was performed (per dispatch); live verification remains verifier/UAT scope.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- The profile page is now in final minimal form: hero + Research + Selected Work flagships + Toolbox secondary zone + Kaggle line + footer GitHub/disclaimer, with the snake workflow deleted. After an orchestrator-directed push, wait out the ~5-minute raw cache (`max-age=300` + ETag) before judging the live profile; do not rename card files or add cache-busting queries.
- Manual follow-ups for verifier: live raw SHA256 equality for the four new SVGs, live profile HTML matrix (rewritten img sources, four `#toolbox` anchors, Kaggle/footer/flagship targets), light/dark + mobile live render including img-context motion playback and reduced-motion behaviour, disposition of the three unclassified CARD-03/READ-01/READ-02 items, and the hairline-faintness / 360px-label flags (UI-SPEC amendment required for any token change).
- Deferred by design (not this phase): uploading the two toolbox projects and backfilling real repository URLs in place of the `#toolbox` placeholders; Sumi `<picture>` variant (ADPT-01), `<details>` deep-dives (INFO-01), Actions auto-redraw (AUTO-01).

## Self-Check: PASSED

Verified before writing this SUMMARY: `assets/ai-investing-crew-card.svg`, `assets/game-theoretic-loan-pricing-card.svg`, `assets/leon888-pangan-card.svg`, `assets/sbl-rate-calculator-card.svg`, and restructured `README.md` exist with the changes above (all three task commits are ancestors of HEAD; diff 30530404..HEAD touches exactly the 4 new SVGs + README.md + the snake.yml deletion in committed history, with the three pre-existing assets byte-identical); all Task 1-3 automated gate commands produced passing results recorded in the Verification table (XML lines, zero-line greps, sizes 2667/2833/2961/2708, absence/presence/count matrix exact, workflow False); screenshots `ai-250/600/1800`, `gt-400/1800`, `lh-1800`, `sbl-1800`, all `*-reduced`, and `inline360b` were rendered and visually inspected.

---
*Phase: 03-readme-github*
*Completed: 2026-12-10*

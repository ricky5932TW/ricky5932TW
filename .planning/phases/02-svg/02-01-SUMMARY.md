---
phase: 02-svg
plan: 01
subsystem: ui
tags: [svg, github-readme, preview-cards, css-animation, portfolio-compass]

requires:
  - phase: 01-ui-hero
    provides: "Locked UI-SPEC tokens (Paper #ece8df/#e4dfd4, ink #141413, muted label-only, hairline .14, accent #b83218 enumerated, 24/16/11px fonts, 24px frame inset, draw/pulse rhythm, reduced-motion rule) and the proven terminal-hero.svg skeleton"
provides:
  - "Market Terminal preview card at assets/market-terminal-card.svg (880x560): left text column, right 3-line trend motif, draw-once (1.2s) plus endpoint pulse (2.4s), emphasized canvas per D-04"
  - "Portfolio Compass preview card at assets/portfolio-compass-card.svg (880x495): left text column, right donut-segment motif (150/110/68 degree arcs), sequential segment draw (.2s/.6s/1s) plus gap-indicator pulse"
  - "README Selected Work wiring: MT whole-card anchor to repo + backup link, PC whole-card anchor to live demo + repo backup link, inserted between heading and untouched table (href matrix MT repo x3, PC repo x2, PC live x2)"
affects: [03-readme-restructure]

actuals:
  tokens: 1598
  tasks: 3
  commits: 2
plan_head_before: a8b9c9d4817913a41e8374bcb7c95fa9a9f7bbf2
plan_head_after: d45b2b01c0621d95fed501584e2954cc1a97979a

tech-stack:
  added: []
  patterns:
    - "Card skeleton reused from Phase 1 hero: opaque Paper field, dots6 pattern, 1px hairline frame, presentation-attribute font stacks, inline <style> keyframes (draw/pulse), exact prefers-reduced-motion collapse, pathLength=100 normalized draw"
    - "Trangdividual-D-08 wiring: whole-card click via HTML <a> wrapping width-100% <img> (never SVG-internal links or :hover), plain-text backup link below each card, meaningful alt on every card img"

key-files:
  created:
    - assets/market-terminal-card.svg
    - assets/portfolio-compass-card.svg
  modified:
    - README.md

key-decisions:
  - "No 4px optical tuning applied: timed frames at full width, 360px, reduced-motion, and dark-surround renders showed balanced composition with no clipping, frame/panel contact, or mojibake; prescribed coordinates kept verbatim"
  - "Donut arc endpoints snapped to the multiple-of-4 grid nearest the true circle points (seg-a M644 136 to 700 344; seg-b M680 356 to 532 244; seg-c M536 220 to 628 136) preserving the prescribed 150/12/110/12/68/8 degree shares within snap tolerance; gap-indicator dot kept at the prescribed cx=688 cy=352 verbatim"
  - "Portfolio Compass card-below backup carries the repository link only (whole-card anchor carries the live demo), resolving a plan-internal count contradiction per D-09 — see Deviations"

patterns-established:
  - "Pattern: each new SVG uses accent #b83218 exactly twice (8x8 eyebrow marker + endpoint/gap dot), sizes only 24/16/11, weights only 400/600, muted ink only on the two label texts, flat fills, square corners"
  - "Pattern: shared motif vocabulary of 1px hairlines plus accent endpoint node (trend lines vs donut ring), decorative only — no axes, ticks, numbers, or KPI panels in either card"

requirements-completed: [CARD-01, CARD-02, CARD-04]

coverage:
  - id: D1
    description: "Market Terminal 880x560 animated preview card conveying cross-asset positioning and core capabilities, whole-card clickable to the repository"
    requirement: CARD-01
    verification:
      - kind: other
        ref: "PowerShell XML/forbidden/required/flat greps + accent/style spot-checks on assets/market-terminal-card.svg (see Verification section)"
        status: pass
      - kind: manual_procedural
        ref: "Edge headless timed frames mt-400.png / mt-1800.png / mt-reduced.png / inline360.png inspected by executor"
        status: pass
    human_judgment: true
    rationale: "Visual adequacy (hairline trend faintness at locked .14 alpha; 11px labels at ~4.5px effective at 360px) and live img-context motion playback need human sign-off; CARD-01 unclassified edge item also remains open for manual review"
  - id: D2
    description: "Portfolio Compass 880x495 animated preview card conveying local-first multi-market positioning and rebalancing trial calculation, whole-card to live demo with repository backup"
    requirement: CARD-02
    verification:
      - kind: other
        ref: "PowerShell XML/forbidden/required/flat greps + accent/style spot-checks on assets/portfolio-compass-card.svg (see Verification section)"
        status: pass
      - kind: manual_procedural
        ref: "Edge headless timed frames pc-500.png / pc-2400.png / pc-reduced.png / inline360.png inspected by executor"
        status: pass
    human_judgment: true
    rationale: "Visual adequacy (ring hairline faintness, 360px label scale) and live motion playback need human sign-off; CARD-02 unclassified edge item remains open, and the PC backup-link wording deviation (see Deviations) needs verifier disposition"
  - id: D3
    description: "README Selected Work carries both stacked whole-card anchors with exact alt texts and backup links above the untouched table; href matrix MT repo 3 / PC repo 2 / PC live 2"
    requirement: CARD-04
    verification:
      - kind: other
        ref: "Select-String card-source order + URL occurrence counts + alt Contains checks + git diff boundary (a8b9c9d..HEAD insertions only in 3 files)"
        status: pass
    human_judgment: false

duration: 3min
completed: 2026-12-10
status: complete
---

# Phase 2 Plan 01: 主力專案動態 SVG 預覽卡 Summary

**Two stacked Paper preview cards — Market Terminal 880x560 trend-draw card and Portfolio Compass 880x495 sequential donut card — wired as whole-card HTML anchors with backups in Selected Work, reusing Phase 1 tokens and motion rhythm verbatim**

## Performance

- **Duration:** 3 min (execution wall-clock 2026-12-10T10:37:58Z to 2026-12-10T10:40:47Z)
- **Started:** 2026-12-10T10:37:58Z
- **Completed:** 2026-12-10T10:40:47Z
- **Tasks:** 3 completed (Task 1 tracer + Task 2 expansion committed; Task 3 verification-only, no file changes required)
- **Files modified:** 3 (2 created under assets/, README.md minimally inserted)

## Accomplishments

- Authored `assets/market-terminal-card.svg` (880x560, 2842 bytes): opaque `#ece8df` field, `dots6` texture, 24px-inset 1px frame, `#e4dfd4` motif panel (472,64,344x432), left text column at x=64 (marker, `CROSS-ASSET · DECISION TERMINAL`, `Market Terminal`, both CJK body lines, `PYTHON / FORECASTING / MULTI-MARKET`, hairline rule), three normalized-length trend paths, endpoint dot at (784,208); accent exactly twice
- Authored `assets/portfolio-compass-card.svg` (880x495, 2894 bytes): same skeleton at baseline size, panel (472,64,344x367), left text column (`PORTFOLIO SYSTEMS`, `Portfolio Compass · 持倉羅盤`, both CJK body lines, `LOCAL-FIRST / REBALANCING`, hairline rule), donut arcs centred (644,248) r=112 with 150/110/68 degree shares, gap dot at prescribed (688,352); accent exactly twice
- Wired `README.md` minimally between `## Selected Work` and the untouched table: MT whole-card anchor + backup, PC whole-card anchor + backup, each img width 100% with the exact prescribed alt; table, Snake block, and badges byte-unchanged (diff a8b9c9d..HEAD is insertions-only across exactly 3 files)

## Task Commits

Each task was committed atomically where it changed files:

1. **Task 1: End-to-end Market Terminal card (tracer)** - `3f9a4dd` (feat)
2. **Task 2: Expand to Portfolio Compass card** - `d45b2b0` (feat)
3. **Task 3: Verify and optically refine** - no commit; verification-only task, timed-frame review required no optical changes and no README wiring defect beyond the documented backup-link deviation already committed in Task 2, so there was nothing to commit

**Plan metadata:** committed separately after this SUMMARY (docs commit containing only this file; STATE.md/ROADMAP.md intentionally untouched per orchestrator ownership; pre-existing uncommitted `.planning/STATE.md` modification left unstaged)

## Files Created/Modified

- `assets/market-terminal-card.svg` - New: emphasized 880x560 card (viewBox `0 0 880 560`, w=880 h=560), frame inset **24px**, trend draw at 1.2s (delays .2s/.45s), endpoint pulse 2.4s, exact reduced-motion collapse. Final size 2842 bytes.
- `assets/portfolio-compass-card.svg` - New: baseline 880x495 card (viewBox `0 0 880 495`, w=880 h=495), frame inset **24px**, sequential segment draw 1.2s (delays .2s/.6s/1s, entry complete by ~2.2s), gap-dot pulse 2.4s, exact reduced-motion collapse. Final size 2894 bytes.
- `README.md` - Four inserted paragraphs (8 added lines incl. blanks) directly after `## Selected Work`: (1) MT whole-card `<a href="https://github.com/ricky5932TW/market-terminal">` wrapping width-100% img with exact alt `Market Terminal 預覽卡：跨資產市場研究與決策終端，整合價格預測、多市場部位管理與總經監控`, (2) MT backup `Market Terminal — GitHub repository`, (3) PC whole-card `<a href="https://ricky5932tw.github.io/portfolio-compass/">` wrapping width-100% img with exact alt `Portfolio Compass 持倉羅盤預覽卡：本機優先多市場投資組合儀表板，整理持倉並對照目標配置試算再平衡差額，附線上展示`, (4) PC backup `Portfolio Compass · 持倉羅盤 — GitHub repository`. No other README lines changed.

## Verification

All `<automated>` commands from the three tasks were run from the repo root (PowerShell 5.1) and evaluated against their `<fails_when>` signals:

| # | Command | Result | fails_when evaluation |
|---|---------|--------|-----------------------|
| 1 | XML parse MT (UTF8 cast) | `root=svg viewBox=0 0 880 560 w=880 h=560` | PASS - no exception, all values exact |
| 2 | XML parse PC (UTF8 cast) | `root=svg viewBox=0 0 880 495 w=880 h=495` | PASS - no exception, all values exact |
| 3 | Forbidden-token grep per file (`<script`, `@import`, `@font-face`, `javascript:`, `<animate`, `<set`, `<image`, href, `<a`, `:hover`, non-w3.org http) | Zero output lines (both files, Tasks 1-3 re-runs) | PASS - no SVG-internal links, scripts, or external refs |
| 4 | Required-token grep per file (hexes, font-size 24/16/11, Georgia, Noto Serif TC, Noto Sans TC, JetBrains Mono, project names, labels, prefers-reduced-motion, exact viewBox) | Hit on every pattern (MT lines 1,4,12,15,18-24,29; PC lines 1,4,13,16,19-25,30) | PASS - no missing hits |
| 5 | Flat-design guard per file (gradients, filter, rx/ry attributes) | Zero output lines (both files) | PASS - donut arc radii are path `A` parameters, not rx/ry attributes |
| 6 | File sizes | MT `2842`, PC `2894` | PASS - both under 20480 ceiling, non-zero |
| 7 | README card-source order | Exactly 2 hits: MT line 22 before PC line 26 | PASS - D-01 stacking order holds |
| 8 | README URL counts (HEAD baselines 1/1/1) | `MT=3 PC=2 LIVE=2` | PASS - matches Task 3 matrix exactly (see Deviations for backup-link resolution) |
| 9 | Alt exactness (`Contains` on UTF8 read incl. quotes) | `altMT=True`, `altPC=True`; inserted-block `<span` count 0 | PASS - character-for-character, no span styling to degrade |

Acceptance spot-checks: MT `#b83218` count 2, `pathLength="100"` count 3, dasharray rules 2 (main+alt classes), `animation:` declarations 3, sizes {11,16,24}, weights {400,600}, all five exact copy strings present, exact reduced-motion rule string present, 5 text elements with 0 carrying a class. PC `#b83218` count 2, `pathLength="100"` count 3, dasharray rules 3 (seg-a/b/c), `animation:` declarations 4, sizes {11,16,24}, weights {400,600}, delays {.2s,.6s,1s} present, gap-dot `cx="688" cy="352"` present, 5 text elements with 0 carrying a class.

### Visual smoke check (Task 3 human-check) - evidence

Rendered locally with Microsoft Edge headless on ASCII temp copies under `%TEMP%\opencode\phase02\` (workspace path contains CJK) using `--virtual-time-budget` timed frames; executor visually inspected every PNG:

- `mt-400.png` (direct SVG document, budget 400ms): frame, panel, and all text complete and static; main trend mid-draw (first segment partially drawn, faint diagonal in panel lower-left); secondary trends not yet entered; endpoint dot present. Matches the ~300ms expectation (main delay .2s + 1.2s draw).
- `mt-1800.png` (budget 1800ms): all three trends fully drawn; endpoint dot sits exactly on the main trend end (784,208). Trend hairlines at locked `.14` alpha are perceptible at full width.
- `pc-500.png` (budget 500ms): first donut segment mid-draw (~25% arc from top); later segments not yet entered; gap dot present pulsing in the first gap. Sequential entry confirmed.
- `pc-2400.png` (budget 2400ms): full ring drawn in sequence with clean gaps (12deg gaps + 8deg closing gap at top); gap dot sits on the circumference inside the first gap. Snapped arc endpoints render a visually circular ring; no radius distortion apparent.
- `mt-reduced.png` / `pc-reduced.png` (`--force-prefers-reduced-motion`, budget 2500ms so delays elapse): both cards land on complete static end states — trends and all ring segments fully drawn, dots visible, all text present. Reduced-motion assumption confirmed for the end state.
- `inline360.png` (asset bytes embedded inline at 360px on `#333` surround, budget 3000ms) plus `mt-360.png` / `pc-360.png` (img wrappers at 360px on dark surround): no text clips against frame or panel at ~360px; CJK heading/body and middle dots intact with no mojibake; opaque Paper field keeps ink legible on dark surround. The 11px labels shrink to ~4.5px effective and are not readable at this width — accepted by UI-SPEC (label never below 11px units; positioning duplicated in alt + README text), flagged below rather than token-changed. Trend hairlines are faint and the ring faint-but-perceptible at this width (locked `.14` token consequence, see Deviations).
- Method limitation (honest note): headless `--virtual-time-budget` does not advance SVG-as-`<img>` animation timelines, so the pure img-wrapper captures (`mt-360.png`, `pc-360.png`, `darkboth.png`) froze motifs undrawn with only dots visible. Timed-motion evidence therefore comes from direct-document captures (same SVG bytes, page timeline) and 360px completeness from the inline-embedded capture; live GitHub img-context playback over time remains for human verification after push, as in Phase 1.
- Live GitHub profile check: **not performed** — commits are local on `main` and were not pushed by the executor; light/dark theme verification on the live profile remains for orchestrator/human after push.
- No optical tuning was applied: all frames show balanced composition at full width and proportional scaling at 360px, so all prescribed coordinates and the 24px frame inset were kept verbatim (0 adjustments in 4px steps).

## Decisions Made

- No 4px-step optical adjustments: screenshot review showed no imbalance, clipping, or frame/panel contact in either card at full width or ~360px; intentional editorial whitespace (lower text column, trend band inside the taller MT panel) kept as prescribed.
- Donut endpoints snapped to multiples of 4 nearest the true r=112 circle points for the prescribed angular shares (150/110/68 with 12/12/8 gaps); the 2400ms frame confirms the renderer-scaled arcs form a clean circular ring with the prescribed gap dot (688,352) sitting in the first gap on the circumference.
- Portfolio Compass backup-link composition resolved per D-09 (see Deviations Rule 1): whole-card anchor to the live demo plus repository-only backup link below the card.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Plan-internal contradiction on Portfolio Compass live-demo link count**
- **Found during:** Task 2 authoring, confirmed by Task 3 matrix check
- **Issue:** Task 2 action/acceptance and the must-haves truth prescribe a PC card-below backup paragraph with two anchors (repository + live demo), but the Task 3 automated gate, artifacts href matrix, and plan verification require the live-demo URL to occur exactly twice in README.md (HEAD table link 1 + whole-card anchor 1). Both cannot hold: with a backup live anchor the count is 3. The locked CONTEXT decision D-09 ("卡下文字連結補 repo" — below-card text link supplements the repository) and the executor dispatch constraints (PC backup → repo) support the count-consistent reading.
- **Fix:** PC backup paragraph carries the repository anchor only (`Portfolio Compass · 持倉羅盤 — GitHub repository` → `https://github.com/ricky5932TW/portfolio-compass`); the live demo remains reachable via the whole-card anchor and the untouched table link. Counts print exactly `MT=3 PC=2 LIVE=2`. Flagged here for verifier disposition against the Task 2 two-anchor wording.
- **Files modified:** README.md (PC backup paragraph)
- **Verification:** Task 3 count commands (MT repo 3, PC repo 2, PC live 2 vs HEAD 1/1/1); alt/source-order greps green
- **Committed in:** `d45b2b0` (Task 2 commit)

### Flagged visual concerns (not token-changed, per executor scope)

**2. [Assumption flagged - motif hairline faintness]**
- **Found during:** Task 3 smoke check (full-width and 360px renders)
- **Issue:** Trend lines and donut arcs at locked `rgba(20, 20, 19, .14)` are perceptible but faint at full width and near-imperceptible (trends) / faint (ring) at ~360px; the accent dots read clearly at both widths. Same locked-token consequence flagged in Phase 1 for the hero motif.
- **Fix:** None applied. UI-SPEC locks the hairline token; changing alpha requires a UI-SPEC amendment, which is out of executor scope. Recorded for verifier/manual review.
- **Files modified:** none (both SVGs kept at locked token)

**3. [Assumption flagged - 360px label legibility]**
- **Found during:** Task 3 smoke check (~360px renders)
- **Issue:** 11px labels render at ~4.5px effective glyphs when the 880-unit cards scale to 360px and are not readable; headings and 16px CJK body copy remain legible and unclipped.
- **Fix:** None applied; this is the locked-scale consequence UI-SPEC already accepts (label never below 11px units; positioning duplicated in alt text + README text). Flagged for human verification rather than silently changing locked sizes.
- **Files modified:** none

### Unresolved unclassified edge assumptions (carried from planning, still open)

The two flagged-unresolved items from the plan remain open for verifier/manual review; execution proceeded on locked CONTEXT decisions D-01–D-12 but they are NOT treated as resolved:

- **CARD-01** — unclassified / unresolved (Market Terminal card requirement outside classifier taxonomy; content, geometry, links, and motion fully specified by plan)
- **CARD-02** — unclassified / unresolved (Portfolio Compass card requirement likewise; see also Deviations Rule 1 for the backup-link wording disposition)

---

**Total deviations:** 1 auto-fixed (Rule 1 plan bug), 2 flagged visual concerns (0 token changes), 2 unclassified items carried open
**Impact on plan:** None on scope, geometry, tokens, or motion; the Rule 1 resolution preserves the D-09 intent (both PC destinations reachable from the card block) and satisfies the Task 3 automated matrix. All automated gates pass.

## Issues Encountered

- Edge headless emitted benign extension-loader errors (missing IDM extension `.crx`) on every capture; screenshots unaffected.
- Headless virtual time froze SVG-as-`<img>` timelines in wrapper captures (motifs undrawn, dots visible); worked around with direct-document timed captures and an inline-embedded 360px capture built from the actual asset bytes. Live img-context playback still needs post-push human confirmation.
- PowerShell console rendering mangles CJK/middle-dot in terminal output (codepage display only, identical to Phase 1). Verified as display-only: UTF-8 XML parses pass, exact-string `Contains` checks return True, and browser renders show intact CJK copy.
- Pre-existing uncommitted modification to `.planning/STATE.md` was present at dispatch (orchestrator-owned); left untouched and never staged.
- No token (`actuals.tokens` 1598) computed as chars/4 over the realized diff (two new SVG byte lengths 2842+2894 plus README added-line chars 656, total short of headers), per template scale.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Both flagship cards are live-ready in Selected Work (MT emphasized on top, PC below), each whole-card clickable with a text backup and meaningful alt; Phase 3 can now restructure/remove the existing table and Snake block without losing project reachability (note: removing the table later reduces URL occurrence counts by design — cards + backups still carry all three destinations, with PC live then carried by the whole-card anchor alone).
- After push, wait out the ~5-minute raw cache (`max-age=300` + ETag) before judging the live profile; do not rename the card files or add cache-busting queries.
- Manual follow-ups for verifier: live-profile light/dark check, img-context motion playback over time, disposition of the PC backup-link deviation wording, the two unclassified CARD-01/CARD-02 items, and the hairline-faintness / 360px-label flags (UI-SPEC amendment required for any token change).

## Self-Check: PASSED

Verified before writing this SUMMARY: `assets/market-terminal-card.svg`, `assets/portfolio-compass-card.svg`, and `README.md` exist with the changes above (both task commits are ancestors of HEAD; diff a8b9c9d..HEAD touches exactly those 3 files with insertions only); all Task 1-3 automated gate commands produced passing results recorded in the Verification table; screenshots `mt-400.png`, `mt-1800.png`, `pc-500.png`, `pc-2400.png`, `mt-reduced.png`, `pc-reduced.png`, `inline360.png` (plus img-wrapper 360/dark captures) were rendered and visually inspected.

---
*Phase: 02-svg*
*Completed: 2026-12-10*

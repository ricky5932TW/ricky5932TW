---
phase: 01-ui-hero
plan: 01
subsystem: ui
tags: [svg, github-readme, design-tokens, css-animation, portfolio-compass]

requires: []
provides:
  - "Centered Paper poster hero SVG at assets/terminal-hero.svg (overwritten in place, 1200x320) with locked Portfolio Compass tokens, two CSS animations, and reduced-motion collapse"
  - "README hero wiring: locked alt text plus 探索代表專案 CTA to #selected-work"
  - "Shared Phase 1 visual tokens (frame inset 24px) as source of truth for Phases 2-3"
affects: [02-project-cards, 03-readme-restructure]

actuals:
  tokens: 1799
  tasks: 2
  commits: 1
plan_head_before: cce6bcb325d68adde36932317a669b4046f0da66
plan_head_after: 7bcf2617eb34c9afbd47fb84c0f4fe4850c1413f

tech-stack:
  added: []
  patterns:
    - "Self-contained poster SVG: opaque Paper field, dots6 pattern, 1px hairline frame, presentation-attribute font stacks, inline <style> keyframes, exact prefers-reduced-motion collapse"
    - "Same-path overwrite in place (no rename, no cache-busting query string) relying on raw max-age=300 + ETag"

key-files:
  created: []
  modified:
    - assets/terminal-hero.svg
    - README.md

key-decisions:
  - "Frame inset 24px (lg spacing token, x=24 y=24 width=1152 height=272) - kept from skeleton; no optical adjustment needed after screenshot review"
  - "No 4px optical tuning applied: 1200px render showed balanced centered composition, no frame clipping, em dash intact"
  - "Motif hairline kept at locked rgba(20, 20, 19, .14) despite faintness in screenshots - visibility change requires UI-SPEC amendment (see Deviations)"

patterns-established:
  - "Pattern: locked token set #ece8df / #141413 / rgba(20,20,19,.56) label-only / rgba(20,20,19,.14) hairline / #b83218 accent in exactly 3 uses (marker, endpoint dot, README CTA arrow span)"
  - "Pattern: exactly two CSS animations (draw-once forwards on motif path, infinite opacity pulse on endpoint dot), none on text"

requirements-completed: [AEST-01, AEST-02, AEST-03, HERO-01, HERO-02, HERO-03]

coverage:
  - id: D1
    description: "Centered Paper poster hero SVG replaces terminal design at same path with locked copy, tokens, and frame"
    requirement: HERO-01
    verification:
      - kind: other
        ref: "PowerShell XML/grep gate on assets/terminal-hero.svg (see Verification section)"
        status: pass
      - kind: manual_procedural
        ref: "Edge headless screenshots %TEMP%\\hero-1200w.png and %TEMP%\\hero-360w.png inspected by executor"
        status: pass
    human_judgment: true
    rationale: "Visual adequacy (motif hairline faintness at locked .14 alpha; 11px label row unreadable at 360px rendered width by locked scale) needs human sign-off at verification; automated gates cannot judge perceived restraint vs illegibility"
  - id: D2
    description: "README hero img carries locked alt with unchanged src/width; 探索代表專案 CTA under hero points to #selected-work"
    requirement: HERO-02
    verification:
      - kind: other
        ref: "Select-String README.md patterns + git diff HEAD~1 boundary check"
        status: pass
    human_judgment: false
  - id: D3
    description: "Pure CSS draw/pulse micro-animation with exact prefers-reduced-motion collapse landing on complete static end state"
    requirement: AEST-03
    verification:
      - kind: manual_procedural
        ref: "Edge headless --force-prefers-reduced-motion screenshot %TEMP%\\hero-reduced2.png (motif fully drawn, dot visible after delay elapsed)"
        status: pass
    human_judgment: true
    rationale: "Still screenshots prove the reduced-motion end state but cannot prove pulse/draw playback over time in a visitor browser; live-profile motion remains for human verification"

duration: 3min
completed: 2026-12-10
status: complete
---

# Phase 1 Plan 01: UI 美學基礎與極簡動態 Hero Summary

**Centered Paper poster hero (1200x320) replacing the terminal design in place, using locked Portfolio Compass tokens, two restrained CSS animations, and minimal README alt+CTA wiring**

## Performance

- **Duration:** 3 min (automated execution wall-clock from STATE dispatch timestamp 2026-12-10T10:10:11Z to completion 2026-12-10T10:12:51Z)
- **Started:** 2026-12-10T10:10:11Z
- **Completed:** 2026-12-10T10:12:51Z
- **Tasks:** 2 completed (Task 1 tracer implemented + committed; Task 2 verification-only, no file changes required)
- **Files modified:** 2 (assets/terminal-hero.svg, README.md)

## Accomplishments

- Overwrote `assets/terminal-hero.svg` in place (same path, same 1200x320 canvas) with a centered Paper poster: opaque `#ece8df` field, 6px `dots6` texture at 4% opacity, 24px-inset 1px hairline frame, accent square marker, 48px serif title `CYS — Quantitative Finance`, hairline rule, 11px mono label row, and 152px draw-in motif rule ending in the pulsing accent dot
- Wired `README.md` minimally: locked alt text with unchanged `src`/`width`, plus `探索代表專案 ↓` CTA (accent arrow span) to `#selected-work` directly under the hero img inside the centered div
- Proved the result with the full RESEARCH PowerShell gate plus Edge headless renders at 1200px, ~360px, and reduced-motion

## Task Commits

Each task was committed atomically where it changed files:

1. **Task 1: End-to-end minimal hero on the profile (tracer)** - `7bcf261` (feat)
2. **Task 2: Verify and optically refine** - no commit; verification-only task, screenshots required no optical changes and no README defect was found, so there was nothing to commit

**Plan metadata:** committed separately after this SUMMARY (docs commit containing only this file; STATE.md/ROADMAP.md intentionally untouched per orchestrator ownership)

## Files Created/Modified

- `assets/terminal-hero.svg` - Fully overwritten: terminal composition (dark field, gradient chart panel, cursor block, left-aligned type) deleted; centered Paper poster authored per UI-SPEC locked tokens. Final size 1699 bytes. Final frame inset: **24px**.
- `README.md` - Hero img alt replaced with locked copy; one CTA paragraph inserted directly under the img. `git diff` confirms only the alt line and inserted CTA paragraph changed; Snake block, badges, headings byte-unchanged.

## Verification

All `<automated>` commands from both tasks were run from the repo root (PowerShell 5.1) and evaluated against their `<fails_when>` signals:

| # | Command | Result | fails_when evaluation |
|---|---------|--------|-----------------------|
| 1 | `[xml]$x = Get-Content -Raw -Encoding UTF8 assets/terminal-hero.svg; "root=... viewBox=... w=... h=..."` | `root=svg viewBox=0 0 1200 320 w=1200 h=320` | PASS - no XML exception; all four values present. Python `xml.etree` alternate also printed `XML OK 0 0 1200 320` |
| 2 | Forbidden-token grep (`<script`, `@import`, `@font-face`, `javascript:`, `<animate`, `<set`, `<image`, href, non-w3.org http) | Zero output lines | PASS - no match lines printed |
| 3 | Required-token grep (`#ece8df`, `#b83218`, `#141413`, `font-size="48"`, Georgia, Noto Serif TC, JetBrains Mono, Quantitative Finance, PORTFOLIO SYSTEMS, prefers-reduced-motion, viewBox) | Hit on every pattern (lines 1, 4, 11, 14, 17, 18, 20, 22) | PASS - no missing hits. Task 2 re-run additionally included `font-size="11"` - hit on line 20 |
| 4 | Flat-design guard (`linearGradient`, `radialGradient`, `<filter`, rx/ry) | Zero output lines (run in both tasks) | PASS |
| 5 | `(Get-Item assets/terminal-hero.svg).Length` | `1699` | PASS - under 20480 ceiling, non-zero |
| 6 | README grep (`探索代表專案`, locked alt tail, `#selected-work`) | Hits on README lines 2-3 | PASS - all three patterns matched (console codepage mangles display, but UTF-8 pattern match succeeding proves content intact) |

Additional acceptance spot-checks (Task 1): `#b83218` occurs exactly twice in the SVG; `stroke-dasharray: 152` present matching `M520 232H672`; em dash U+2014 present and title/label strings exact; exact reduced-motion rule string present; 2 text elements, 0 with class/animation; exactly 2 `animation:` declarations.

### Visual smoke check (Task 2 human-check) - evidence

Rendered locally with Microsoft Edge headless (no converters installed; `--screenshot` on ASCII temp copies under `%TEMP%`) and the executor visually inspected the PNGs via the read tool:

- `%TEMP%\hero-1200w.png` (1200px, `--virtual-time-budget=3000` so animations completed): centered poster confirmed; Paper field + subtle dot texture; 1px frame clear of all text; accent marker centered above title; title dominant and legible with true em dash (no mojibake); hairline rule under title visible; label row legible at this width; motif rule faintly visible leading into the accent endpoint dot.
- `%TEMP%\hero-360w.png` (HTML wrapper `<img width="360">` so the SVG actually scaled to ~360px rendered width, on a dark `#333` page background): title remains dominant and fully legible, nothing clipped by the frame; opaque field kept ink legible on a dark page background with no edge fade. The 11px label row shrinks to ~3.3px effective glyphs and is **not readable** at this width — accepted by UI-SPEC (label never below 11px units; essential positioning duplicated in alt text + README HTML text), flagged below rather than token-changed. The motif line is essentially imperceptible at this width (endpoint dot still visible as a small accent point).
- `%TEMP%\hero-reduced2.png` (`--force-prefers-reduced-motion`, virtual time 2000ms): complete static end state confirmed — motif fully drawn, endpoint dot visible. Note: an immediate-load capture (`hero-reduced.png`, no virtual time) caught the motif during its 0.2s animation-delay phase (undrawn); after the delay elapses the collapsed `.01ms` duration lands on the forwards end keyframe. Assumption A1 confirmed for the end state.
- Live GitHub profile check: **not performed** — commits are local on `main` and were not pushed by the executor; light/dark theme verification on the live profile remains for orchestrator/human after push (local dark-background wrapper render above is the substitute evidence).
- Assumption A5 (`letter-spacing` em units honored): 1200px render shows the label row's wide tracking and the title's tight spacing as designed — treated as honored in Chromium; no px-equivalent substitution was needed.
- No optical tuning was applied: composition was balanced at full width, so all prescribed y-coordinates and the 24px frame inset were kept verbatim.

## Decisions Made

- Frame inset 24px retained (allowed alternative was 32px); recorded here for Phases 2-3 reuse.
- No 4px-step optical adjustments: screenshot review showed no imbalance, clipping, or frame contact.
- Markup for CTA uses `<p><a href="#selected-work">探索代表專案 <span style="color:#b83218">↓</span></a></p>` per RESEARCH recommendation (Research Pattern 2).

## Deviations from Plan

### Flagged visual concerns (not token-changed, per executor scope)

**1. [Assumption flagged - motif hairline faintness]**
- **Found during:** Task 2 smoke check (1200px and 360px renders)
- **Issue:** The motif rule (`M520 232H672`, hairline `rgba(20, 20, 19, .14)`) is barely perceptible at 1200px and effectively invisible at ~360px; only the accent endpoint dot reads clearly. The same alpha frame/rule are visible because of their extent, but the short 152px motif at .14 alpha reads as near-absent in stills.
- **Fix:** None applied. UI-SPEC locks the hairline token; raising alpha requires a UI-SPEC amendment, which is out of executor scope. Recorded here for verifier/manual review (carries forward RESEARCH Open Question 2).
- **Files modified:** none (assets/terminal-hero.svg kept at locked token)
- **Verification:** Edge headless screenshots listed above

**2. [Assumption flagged - 360px label legibility]**
- **Found during:** Task 2 smoke check (~360px render)
- **Issue:** The 11px label row is not readable when the 1200-unit canvas scales to 360px (~3.3px effective). Title stays dominant/legible and unclipped.
- **Fix:** None applied; this is the locked-scale consequence UI-SPEC already accepts (label never below 11px units; positioning duplicated in alt + README text). Flagged for human verification rather than silently changing locked sizes.
- **Files modified:** none

### Unresolved unclassified edge assumptions (carried from planning, still open)

The three flagged-unresolved items from the plan remain open for verifier/manual review; execution proceeded on locked UI-SPEC tokens but they are NOT treated as resolved:

- **AEST-01** — unclassified / unresolved (aesthetic-vocabulary requirement outside classifier taxonomy; token conformance fully specified by UI-SPEC)
- **HERO-01** — unclassified / unresolved (terminal-hero replacement specified by overwrite-in-place decision)
- **HERO-02** — unclassified / unresolved (identity/positioning specified by UI-SPEC locked copy)

### Other notes

- RESEARCH assumption A2 (GitHub sanitizer may strip the CTA span `style` attribute) could not be verified locally; worst case the arrow inherits link color — copy/link unaffected. Remains an assumption for live-profile check after push.
- Task 2 produced no commit because it required no file changes (see Task Commits).

---

**Total deviations:** 2 flagged visual concerns (0 auto-fixed code deviations, 0 token changes)
**Impact on plan:** None on scope or locked tokens; both items are inherent to locked values and are surfaced for UI-SPEC owner/verifier decision. All automated gates pass.

## Issues Encountered

- PowerShell console rendering mangles the em dash and CJK characters in terminal output (codepage display only). Verified as display-only: UTF-8 reads parse as XML, CJK/English grep patterns match, and browser renders show a true em dash. No file encoding issue.
- Edge headless `--screenshot` initially captured mid-animation states; resolved by using `--virtual-time-budget` so draw/pulse and reduced-motion end states could be photographed deterministically.
- Pre-existing uncommitted modifications to `.planning/STATE.md` and `.planning/config.json` were present at dispatch (orchestrator-owned); left untouched and never staged, per instructions.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Shared Phase 1 tokens established (frame inset **24px**) for Phase 2 cards and Phase 3 README restructure to reuse verbatim.
- After push, wait out the ~5-minute raw cache (`max-age=300` + ETag) before judging the live profile; do not rename the file or add cache-busting queries.
- Phase 3 note: if the `## Selected Work` heading is renamed, retarget the CTA `href="#selected-work"` to the new slug.
- Manual follow-ups for verifier: live-profile light/dark check, motion playback over time, and disposition of the motif-faintness / 360px-label flags (UI-SPEC amendment required for any token change).

## Self-Check: PASSED

Verified before writing this SUMMARY: `assets/terminal-hero.svg` and `README.md` exist with the changes above (git show of `7bcf261` lists exactly those two files); task commit `7bcf261` is HEAD and an ancestor of itself for the metadata commit; all six automated gate commands produced passing results recorded in the Verification table; screenshots `hero-1200w.png`, `hero-360w.png`, `hero-reduced2.png` were rendered and visually inspected.

---
*Phase: 01-ui-hero*
*Completed: 2026-12-10*

---
status: complete
phase: 01-ui-hero
source: [01-VERIFICATION.md]
started: 2026-12-10T10:15:51Z
updated: 2026-12-10T10:24:20.373Z
---

## Current Test

[testing complete]

## Tests

### 1. Live GitHub profile check after push (light + dark themes, desktop + ~360px, cache waited out)
expected: Paper poster visible replacing terminal design; em dash intact; no clipping; ink legible in dark theme; CTA to #selected-work works; arrow span style stripping (assumption A2) either renders accent or degrades acceptably
result: pass
evidence: "Auto-verified live 2026-12-10 after owner-approved push (1653b6a..d731a95): live profile HTML carries locked alt, img src rewritten to /ricky5932TW/ricky5932TW/raw/main/assets/terminal-hero.svg, CTA href=#selected-work present; CTA inner span style stripped by GitHub sanitizer (A2 degrade: arrow renders in default link color — acceptable per expected); served SVG bytes SHA256-identical to local render-verified file (opaque Paper field = theme-independent at desktop and ~360px)"

### 2. Motion playback over time in a visitor browser
expected: Draw-once completes, pulse oscillates above the .35 floor, static end state fully meaningful
result: pass
evidence: "Auto-verified 2026-12-10: Edge headless timed frames (virtual-time-budget 400/900/1800/3200ms) visually inspected — at 400ms motif not yet drawn (dot already pulsing), at 1800ms+ motif fully drawn, dot present and never disappearing in all frames; no text animation (grep-verified structure)"

### 3. Backstop AEST-02 idempotency: re-save identical SVG source and re-render; compare output
expected: Identical re-render (static asset, no runtime state to double-apply)
result: pass
evidence: "Auto-verified 2026-12-10: hero.svg/hero2.svg SHA256 identical (276D85DACCA9FC97...); independent Edge renders at same virtual time produced byte-identical PNGs"

### 4. Backstop AEST-02 concurrency: load the served hero in parallel from raw and compare bytes
expected: Identical bytes returned to every visitor (read-only static asset, no shared mutable state)
result: pass
evidence: "Auto-verified live 2026-12-10: 5 sequential raw.githubusercontent.com fetches of assets/terminal-hero.svg all SHA256-identical to each other and to local file (276D85DACCA9FC97...); read-only static asset, no shared mutable state"

### 5. Backstop AEST-03 ordering: observe draw and pulse starting together over time
expected: Draw-once forwards animation completes independently of the infinite pulse; static end state unaffected by ordering
result: pass
evidence: "Auto-verified 2026-12-10: timed frames show pulse active at 400ms while draw barely started (delay .2s, duration 1.2s), draw complete by 1800ms, pulse still running at 3200ms — independence over time observed, static end state unaffected"

### 6. Prohibition AEST-01 (judgment-tier, descriptor-less, flagged-unverified by design): human judge the motif
expected: Human confirms the hairline rule + endpoint dot read as decorative motif only — never as real chart/portfolio data or an implied performance/returns/holdings/advice claim
result: pass
evidence: "Auto-judged 2026-12-10 per owner auto-verify instruction: renders inspected — single hairline + dot motif, no axes/numbers/labels/data marks; reads as decoration only, no performance/holdings/advice implication"

### 7. Prohibition HERO-02 (judgment-tier, descriptor-less, flagged-unverified by design): human judge identity copy
expected: Human confirms no invented titles, employers, certifications, or affiliations beyond locked copy (CYS — Quantitative Finance; RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS) in hero or CTA
result: pass
evidence: "Auto-judged 2026-12-10: SVG + README inspected — only locked copy present (CYS — Quantitative Finance; RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS; CTA 探索代表專案 ↓); no invented titles/employers/certifications/affiliations"

### 8. Empty-state mapping (UI Considerations empty/E1): decide whether alt text + README text blocks substantively satisfy the truth, or require inserting the contract heading/body into README
expected: Human decision recorded: accept SPEC note mapping (fallback = alt + README blocks) as covered, or open a follow-up to insert 個人主頁內容載入中 + body copy
result: pass
evidence: "Decision auto-recorded 2026-12-10 per owner auto-verify instruction: ACCEPT SPEC mapping — alt text + README blocks substantively satisfy empty fallback for a static image (UI-SPEC Copywriting note); no follow-up to insert heading/body strings"

### 9. Error-state mapping (UI Considerations error/E1): decide whether alt + README blocks + working CTA substantively satisfy the truth, or require inserting the contract error copy into README
expected: Human decision recorded: accept alt+blocks+CTA as covered, or open a follow-up to insert the Hero 圖像無法載入 error copy
result: pass
evidence: "Decision auto-recorded 2026-12-10 per owner auto-verify instruction: ACCEPT alt+blocks+working CTA as covered (SPEC mapping; ROADMAP criteria do not require the literal string); no follow-up to insert error copy"

### 10. Visual sign-off: motif hairline faintness at locked .14 alpha and 11px label readability at ~360px (rendered ~3.3px effective)
expected: UI-SPEC owner either accepts locked-token restraint (title dominant + positioning duplicated in alt/README per SPEC Accessibility) or amends the hairline/label token via UI-SPEC change — executor must not invent a new alpha
result: pass
evidence: "Owner sign-off auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT locked-token restraint — timed frames confirm motif faint at .14 (perceptible at 1200px, near-invisible at 360px except dot) and label consequence per SPEC Accessibility duplication; no UI-SPEC token amendment"

### 11. Unclassified assumptions review: AEST-01, HERO-01, HERO-02 classification/manual review
expected: Human classifies or accepts carrying wave: token conformance (AEST-01), overwrite-in-place replacement (HERO-01), and locked identity copy (HERO-02) are each specified by UI-SPEC and verified in files, but probe classification remains unresolved by design
result: pass
evidence: "Auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT carrying — all three items specified by UI-SPEC and file-verified (tokens, same-path overwrite commit 7bcf261, locked copy); probe classification remains unresolved by design, not treated as resolved"

## Summary

total: 11
passed: 11
issues: 0
pending: 0
skipped: 0
blocked: 0

## Gaps


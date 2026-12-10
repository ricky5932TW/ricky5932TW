---
status: testing
phase: 01-ui-hero
source: [01-VERIFICATION.md]
started: 2026-12-10T10:15:51Z
updated: 2026-12-10T10:15:51Z
---

## Current Test

number: 1
name: Live GitHub profile check after push (light + dark themes, desktop + ~360px, cache waited out)
expected: |
  Paper poster visible replacing terminal design; em dash intact; no clipping; ink legible in dark theme; CTA to #selected-work works; arrow span style stripping (assumption A2) either renders accent or degrades acceptably
awaiting: user response

## Tests

### 1. Live GitHub profile check after push (light + dark themes, desktop + ~360px, cache waited out)
expected: Paper poster visible replacing terminal design; em dash intact; no clipping; ink legible in dark theme; CTA to #selected-work works; arrow span style stripping (assumption A2) either renders accent or degrades acceptably
result: [pending]

### 2. Motion playback over time in a visitor browser
expected: Draw-once completes, pulse oscillates above the .35 floor, static end state fully meaningful
result: [pending]

### 3. Backstop AEST-02 idempotency: re-save identical SVG source and re-render; compare output
expected: Identical re-render (static asset, no runtime state to double-apply)
result: [pending]

### 4. Backstop AEST-02 concurrency: load the served hero in parallel from raw and compare bytes
expected: Identical bytes returned to every visitor (read-only static asset, no shared mutable state)
result: [pending]

### 5. Backstop AEST-03 ordering: observe draw and pulse starting together over time
expected: Draw-once forwards animation completes independently of the infinite pulse; static end state unaffected by ordering
result: [pending]

### 6. Prohibition AEST-01 (judgment-tier, descriptor-less, flagged-unverified by design): human judge the motif
expected: Human confirms the hairline rule + endpoint dot read as decorative motif only — never as real chart/portfolio data or an implied performance/returns/holdings/advice claim
result: [pending]

### 7. Prohibition HERO-02 (judgment-tier, descriptor-less, flagged-unverified by design): human judge identity copy
expected: Human confirms no invented titles, employers, certifications, or affiliations beyond locked copy (CYS — Quantitative Finance; RESEARCH / PORTFOLIO SYSTEMS / FINANCIAL PRODUCTS) in hero or CTA
result: [pending]

### 8. Empty-state mapping (UI Considerations empty/E1): decide whether alt text + README text blocks substantively satisfy the truth, or require inserting the contract heading/body into README
expected: Human decision recorded: accept SPEC note mapping (fallback = alt + README blocks) as covered, or open a follow-up to insert 個人主頁內容載入中 + body copy
result: [pending]

### 9. Error-state mapping (UI Considerations error/E1): decide whether alt + README blocks + working CTA substantively satisfy the truth, or require inserting the contract error copy into README
expected: Human decision recorded: accept alt+blocks+CTA as covered, or open a follow-up to insert the Hero 圖像無法載入 error copy
result: [pending]

### 10. Visual sign-off: motif hairline faintness at locked .14 alpha and 11px label readability at ~360px (rendered ~3.3px effective)
expected: UI-SPEC owner either accepts locked-token restraint (title dominant + positioning duplicated in alt/README per SPEC Accessibility) or amends the hairline/label token via UI-SPEC change — executor must not invent a new alpha
result: [pending]

### 11. Unclassified assumptions review: AEST-01, HERO-01, HERO-02 classification/manual review
expected: Human classifies or accepts carrying wave: token conformance (AEST-01), overwrite-in-place replacement (HERO-01), and locked identity copy (HERO-02) are each specified by UI-SPEC and verified in files, but probe classification remains unresolved by design
result: [pending]

## Summary

total: 11
passed: 0
issues: 0
pending: 11
skipped: 0
blocked: 0

## Gaps


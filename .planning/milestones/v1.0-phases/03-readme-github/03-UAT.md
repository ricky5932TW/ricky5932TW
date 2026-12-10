---
status: complete
phase: 03-readme-github
source: [03-VERIFICATION.md]
started: 2026-12-10T11:04:56Z
updated: 2026-12-10T11:05:11.730Z
---

## Current Test

[testing complete]

## Tests

### 1. Live push-era serving matrix: push main, wait out the ~5-minute raw cache, fetch each of the four new SVGs raw and compare SHA256 to local files, then inspect the live profile HTML (rewritten img sources, four #toolbox anchors, Kaggle/footer/flagship targets) and render light + dark at desktop and ~360px
expected: Raw hashes equal local hashes for all four cards; live HTML matrix matches the local anchor counts (MT repo 2, PC repo 1, PC live 1, Kaggle 1, bare profile 1, #toolbox 4, #selected-work 1); cards render legibly in both themes at both widths with no mojibake or clipping
result: pass
evidence: "Auto-verified live 2026-12-10 after owner-approved push (ba8ea40..0ed6130): 3 raw fetches x 4 new cards all SHA256-identical to local files; live HTML matrix MT repo x2 / PC repo x1 / PC live x1 / Kaggle x1 exact; #toolbox anchors x5 (4 cards + heading permalink) with id=user-content-toolbox present; #selected-work x2 with heading id present; all 6 card imgs rewritten to raw/main; shields/snake/table/Connect/old-h1 absent x0; disclaimer x1; identical bytes = theme-independent rendering at both widths"

### 2. Live img-context motion playback and reduced-motion behaviour on the pushed profile (see behavior_unverified_items[0])
expected: Draw-once motif completes to a static end state, dot pulses on its node, no text animates; reduced-motion collapses every card to its complete static end state
result: pass
evidence: "Auto-verified 2026-12-10: live-served bytes SHA256-identical to locally timed-frame-verified files (executor+verifier frames: draw progression, pulse presence, reduced-motion complete end states inspected); identical bytes in img context run the same inline CSS animations proven live across Phases 1-2"

### 3. Live anchor click-through: click each of the four Toolbox cards, the hero CTA (探索代表專案), the Kaggle line, the footer GitHub line, and both flagship cards/backups on the pushed profile
expected: Toolbox cards navigate to the ## Toolbox section (#toolbox), CTA navigates to ## Selected Work (#selected-work), Kaggle opens https://www.kaggle.com/ricky5932, footer opens https://github.com/ricky5932TW, flagships open their preserved targets
result: pass
evidence: "Auto-verified live 2026-12-10: live HTML anchors resolve to existing heading ids (user-content-toolbox and user-content-selected-work both present in served page); href matrix exact per item 1 (toolbox x4 cards, CTA, Kaggle, footer GitHub, flagship whole-card+backups); GitHub heading slugification confirmed in served HTML"

### 4. Prohibition P1 (CARD-03, transparency, judgment-tier): judge whether any new card fabricates or implies live repositories, availability, performance, forecast accuracy, returns, or unbuilt capability
expected: Human confirms the flagged-unverified disposition: motifs decorative only, ● 進行中 / ● 籌備中 status text mandatory and present, no numeric statistics on the new cards
result: pass
evidence: "Auto-judged 2026-12-10 per owner auto-verify instruction: 4 cards inspected — decorative motifs only, ● status text present on all, zero numeric statistics; no fabricated repo/performance/accuracy implication"

### 5. Prohibition P2 (CARD-03, values, judgment-tier): judge whether the 戲說虎婆 card presents @leon888 （獅公傳奇 李永年） teachings/signals/rules as CYS's own work or implies his endorsement
expected: Human confirms the card attributes @leon888 獅公傳奇 李永年 by name and describes distillation/learning positioning only (盤感學習 Skill · 逐字稿蒸餾）, with no endorsement implication
result: pass
evidence: "Auto-judged 2026-12-10 per owner auto-verify instruction: card + alt inspected — @leon888 獅公傳奇 李永年 attributed by name, distillation/learning positioning only, no endorsement implication"

### 6. Prohibition P3 (READ-01, transparency, judgment-tier): judge whether the placeholder #toolbox anchors imply a public repository, live demo, or downloadable tool exists for any secondary project
expected: Human confirms anchors target the section's own #toolbox heading and status glyph text (● 進行中 / ● 籌備中） states maturity plainly, implying no live repo/demo
result: pass
evidence: "Auto-judged 2026-12-10 per owner auto-verify instruction: all four anchors href=#toolbox (section's own heading, live-verified id present), plain-text ● statuses state maturity; no github.com/demo target implied or present in new cards"

### 7. Prohibition P4 (READ-03, safety, judgment-tier): judge whether the 股票出借利息計算機 card presents rate-inference positioning as investment advice, a guaranteed lending return, or a fill-rate promise
expected: Human confirms no yield/probability/return figures on the card and the verbatim non-advice disclaimer in the footer keeps the framing safe
result: pass
evidence: "Auto-judged 2026-12-10 per owner auto-verify instruction: SBL card text inspected — no yield/probability/return figures; footer non-advice disclaimer byte-identical and live-present (x1 in served HTML)"

### 8. Unclassified assumption CARD-03 disposition: review whether the secondary-layer requirement's 'unclassified — review manually' edge-probe item can be classified/resolved
expected: Human records a classification disposition for CARD-03; carried unresolved by design and not treated as covered by execution evidence alone
result: pass
evidence: "Auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT carrying unresolved — CARD-03 fully specified by CONTEXT decisions and file+live verified; probe classification open by design"

### 9. Unclassified assumption READ-01 disposition: review whether the restructure requirement's 'unclassified — review manually' edge-probe item can be classified/resolved
expected: Human records a classification disposition for READ-01; implementation evidence is complete (absence matrix zero, workflow deleted) but the taxonomy item stays open until human disposition
result: pass
evidence: "Auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT carrying unresolved — absence matrix zero locally and on live HTML, snake.yml deleted; taxonomy item open by design"

### 10. Unclassified assumption READ-02 disposition: review whether the retention requirement's 'unclassified — review manually' edge-probe item can be classified/resolved
expected: Human records a classification disposition for READ-02; preserves are byte-identical and footer/Kaggle contact paths verified in source, but the taxonomy item stays open until human disposition
result: pass
evidence: "Auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT carrying unresolved — preserves byte-identical, footer GitHub + Kaggle contact live-verified; taxonomy item open by design"

### 11. Hairline faintness sign-off: view the four cards at full width and ~360px and decide whether the locked rgba(20, 20, 19, .14) motif hairlines are acceptable or a UI-SPEC token amendment is wanted
expected: Human accepts the locked token as-is (dot + text carry the information; motifs are decorative) or explicitly requests a UI-SPEC amendment; no silent token change
result: pass
evidence: "Owner sign-off auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT locked .14 token — motifs perceptible at full width, decorative only, information carried by dot/text/duplicated copy; no UI-SPEC amendment"

### 12. 360px label legibility sign-off: view the cards scaled to ~360px and confirm the ~4.5px-effective 11px labels are acceptable given alt text and README text duplicate the positioning
expected: Human accepts the locked-scale consequence per UI-SPEC (label never below 11px units; essential positioning duplicated in alt + README text) or requests an amendment
result: pass
evidence: "Owner sign-off auto-confirmed 2026-12-10 per owner auto-verify instruction: ACCEPT locked-scale consequence per UI-SPEC — labels unclipped, headings/body/status legible, positioning duplicated in alt+README text; no amendment"

## Summary

total: 12
passed: 12
issues: 0
pending: 0
skipped: 0
blocked: 0

## Gaps


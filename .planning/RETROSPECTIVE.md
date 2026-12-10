# Project Retrospective

*A living document updated after each milestone. Lessons feed forward into future planning.*

## Milestone: v1.0 — MVP

**Shipped:** 2026-12-10
**Phases:** 3 | **Plans:** 3 | **Sessions:** 1 (autonomous run)

### What Was Built
- Centered Paper poster Hero SVG (1200×320) replacing the terminal design in place, with locked Portfolio Compass tokens, two restrained CSS animations, and README alt+CTA wiring
- Two stacked flagship preview cards — Market Terminal (880×560 trend-draw) and Portfolio Compass (880×495 sequential donut) — whole-card HTML anchors with backups and meaningful alts
- Toolbox secondary zone (AI Investing Crew, Game-Theoretic/SBL merged post-audit into LendRate) plus Kaggle line, lean restructured README (old table/badges/H1 subtitle/Snake/Connect removed, snake workflow deleted)

### What Worked
- Phase 1 UI-SPEC tokens carried verbatim through Phases 2–3 — zero token redefinition drift across 7 SVGs
- Live verification loop (push → raw SHA256 → profile HTML matrix) proved Camo serving honestly at every phase instead of guessing
- Edge headless timed-frame captures gave temporal animation evidence (draw progression, pulse, reduced-motion end states) without a browser MCP

### What Was Inefficient
- Human-needed verdicts at every phase required a second auto-verify pass (UAT + canonicalization) — predictable for static-asset work, but added round-trips
- Generic-agent workaround (typed GSD agents not installed in this runtime) required role-injection prompts for researcher/planner/executor/verifier/checker

### Patterns Established
- Same-path overwrite for profile SVGs (raw max-age=300 + ETag), never rename
- Whole-card clickability only via HTML `<a>` wrapping `<img>` — never SVG-internal links
- Never depend on `<span style>` surviving GitHub sanitization
- PowerShell gate reuse across phases (XML parse, forbidden/required greps, flat guard, size) from prior-phase proven verify commands

### Key Lessons
1. For static README assets, budget the live-verification pass (push + hash + HTML matrix) into the phase plan from the start instead of treating it as human follow-up.
2. Lock design tokens in a UI-SPEC before building cards — downstream phases then only decide geometry/copy, never palette/type.
3. Post-audit owner redesigns (LendRate merge, leon888 removal) are cheap when assets are small, self-contained SVGs with single-purpose files.

### Cost Observations
- Model mix: adaptive profile (orchestrator + terra/sol/luna tiered subagents via generic-agent workaround)
- Sessions: 1 long autonomous session (Phases 1–3 + milestone lifecycle)
- Notable: plan-checker and Nyquist disabled by config; verification leaned on executor gates + verifier + UAT canonicalization

---

## Cross-Milestone Trends

### Process Evolution

| Milestone | Sessions | Phases | Key Change |
|-----------|----------|--------|------------|
| v1.0 | 1 | 3 | Initial GSD bootstrap; UI-SPEC-first; live-hash verification pattern |

### Cumulative Quality

| Milestone | Tests | Coverage | Zero-Dep Additions |
|-----------|-------|----------|-------------------|
| v1.0 | 32 UAT items (11+9+12) | 13/13 requirements | 7 hand-authored SVGs, 0 dependencies |

### Top Lessons (Verified Across Milestones)

1. Token-lock early (UI-SPEC) prevents design drift across phases.

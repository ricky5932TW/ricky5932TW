# Walking Skeleton — ricky5932TW GitHub Profile README 改版

**Phase:** 1
**Generated:** 2026-12-10

## Capability Proven End-to-End

A visitor opening the GitHub profile sees the new centered Paper poster hero (assets/terminal-hero.svg, overwritten in place) with the locked alt text and 探索代表專案 ↓ CTA wired in README.md — the full author-to-screen path works with no server, build, or runtime code.

## Architectural Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Framework | None — pure GitHub Profile README (Markdown + restricted HTML) with hand-authored SVG assets | The platform renders only static content; no JavaScript, build step, or frontend stack can run in a profile README (UI-SPEC locked medium) |
| Data layer | N/A — no database exists in this repo | Explicitly not applicable: the hero content is locked fixed copy baked into one SVG file; there is no stored data, query, or state anywhere in the delivery path, so no scaffolding is invented for it |
| Auth | N/A — no authentication exists in this repo | Explicitly not applicable: a public profile README has no identity system, login, or session; GitHub Pages-style auth would contradict the locked pure-README architecture |
| Deployment target | Push to `main` on github.com/ricky5932TW/ricky5932TW; GitHub rewrites the relative image to `/raw/main/...` and 302s to raw.githubusercontent.com (Cache-Control max-age=300, ETag, CSP default-src 'none') | Verified live this milestone (response headers + profile HTML); same-path overwrite relies on ETag revalidation — no CDN, hosting config, or cache-busting filename exists or is wanted |
| Directory layout | `assets/terminal-hero.svg` (the sole visual asset in Phase 1) + `README.md` (hero img, alt, CTA); `.planning/phases/01-ui-hero/` holds UI-SPEC, RESEARCH, PLAN, SKELETON | Mirrors the existing tracked repo structure; Phases 2–3 add sibling SVG assets under `assets/` and reuse these tokens without redefining values |
| Serving/motion contract | Self-contained SVG: inline `<style>` CSS `@keyframes` only (CSP `style-src 'unsafe-inline'` permits it; scripts/external fetches blocked), opaque `#ece8df` field, system font stacks per text element | The only mechanism that survives GitHub raw serving + Camo-adjacent inline substitution; proven end-to-end by the hero this phase replaces |

## Stack Touched in Phase 1

- [x] Project scaffold — existing repo scaffold proven sufficient: `assets/` + `README.md` are git-tracked paths (`git ls-files` verified); no framework, build, lint, or test runner is introduced (none can execute under GitHub profile serving)
- [ ] Routing — N/A: no router exists in a static README repo; the single "route" is the profile URL rendering README.md, exercised by the img `src` rewrite to `/raw/main/assets/terminal-hero.svg`
- [ ] Database — N/A: no database exists in this repo; nothing is read or written at runtime (rationale in the Architectural Decisions table)
- [x] UI — hero poster rendered on the profile with locked alt text and the `#selected-work` CTA anchor wired in `README.md`
- [x] Deployment — push to `main` serves the asset via GitHub raw with verified headers; local full-path proof is the PowerShell verification block plus browser render of the SVG file

## Verification Path (the one real path for this repo)

- Automated: PowerShell 5.1 block from 01-RESEARCH.md — `[xml]` well-formedness parse (UTF8), forbidden-token grep (zero output expected), required-token grep (hit on every locked token/copy/motion pattern), flat-design guard, ≤20KB size sanity, README wiring grep.
- Visual: open the SVG from an ASCII temp copy at full width and ~360px, GitHub light + dark themes, and one reduced-motion pass (complete static end state).

## Out of Scope (Deferred to Later Slices)

- Project preview cards for Market Terminal / Portfolio Compass (Phase 2)
- Full README restructure: Contribution Snake removal, shields.io badge cleanup, Selected Work table rebuild (Phase 3)
- Hero filename rename away from `terminal-hero` (optional Phase 3 cleanup; same-path serving is deliberate in Phase 1)
- Dark Sumi `<picture>` / `prefers-color-scheme` variant (v2 ADPT-01), `<details>` deep-dives (v2 INFO-01), GitHub Actions auto-redraw (v2 AUTO-01)
- Raster screenshot tooling (ImageMagick/rsvg/Inkscape are absent by design; browser rendering is the faithful check)

## Subsequent Slice Plan

Each later phase adds one vertical slice on top of this skeleton without altering its architectural decisions:

- Phase 2: Market Terminal and Portfolio Compass dynamic SVG preview cards reusing Phase 1 tokens, motion rules, and the raw-serving contract, each clickable with meaningful alt text
- Phase 3: secondary project/Kaggle hierarchy, README restructure (Snake/badge removal), and full Camo/profile rendering-compliance verification of every asset

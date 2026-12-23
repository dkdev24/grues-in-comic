# HANDOFF.md

Cross-session state. **Read in full at session start; update at session end.**

**Scope rule — this file is a cost paid every session, so it holds only three things:** where the
project is, what to do next, and what is still undecided. Narrative → `WORKLOG.md`. Cautions →
`docs/PITFALLS.md`. Deferred work → `docs/FUTURE_WORK.md`. **Hard cap: 50 lines** — cut narrative first.

---
## Current Version
**0.33.12** (shorter homepage, Hall of Fame moved up) · Platform: macOS this session

## Project Status
**Grues in Comic** — repo `dkdev24/grues-in-comic`, **public since 2026-10-31** (history rewritten to the GitHub noreply email; secret scanning on; CI added; 1.0.0 still waits on 6.4/6.5). Zork I (ZIL) modernized to a
browser-native comic adventure via an IR the engine executes. **M1–M5 ✅** (parity 151/151).
- **M6 ◐** road to 1.0.0 (repo public + website ships). Detail: `docs/DEVELOPMENT_PLAN.md` §6.
  Closed this cycle: **6.2/6.3/6.6/6.7/6.5-beta**, backdrops (110/110, ADR-backed), Hall of Fame
  (ADR 0011, deployed v0.29.0). Open: **6.1e** dialogue authoring (97/110 rooms gazetteered; the
  13 others silent by design for text), **6.4** asset separation & neutral branding, **6.5** public
  release → tag `1.0.0`.
- **ADR 0006 Slice 5** (session-recap PDF export) ☐ only open ADR slice.
**Tests:** 391 web · 54 art · 151 engine · 198 IR · parity 151/151. Pixel gate: 25/25 on macOS
(this session ran everything on Windows — pixel hashes untouched, see below).

## Last Session — Dependabot PR #2 merged (2026-11-12)
PR #2 (dependabot): engine vitest `^3.0.0` → `^4.1.11`, aligned to `^4.1.12` per Daniel's call (importer/ir/web already on `^4.1.12`); bump commit `3911926` pushed to the PR branch, squash-merged as `ce33574`. Verified on 4.1.12: engine tests 12 files / 149 pass, typecheck clean. Closes Dependabot alert #1 (vitest, medium). Pushed = production deploy; live site not re-verified. (Previous session's Dependabot + code scanning work is in WORKLOG.) 2026-12-23 (basecamp prompt audit, docs only, no version bump): `AGENTS.md` ties `1.0.0` to the M6 release instead of the public launch.

## Next Actions
1. **Render-check v0.33.7 items 1–2 on macOS** — never visually confirmed (shipped from Windows).
2. **Verify the F19 fix, the new about-page table and the 4-link nav at a phone width** — still open, carried from three sessions back.
3. **6.1e** dialogue authoring ◐ · **6.4** asset separation & neutral branding ☐ · **6.5** public
   release → tag `1.0.0` ☐ (needs 6.4 + the rest of 6.1) · **ADR 0006 Slice 5** PDF export ☐.
**The M6 list is open.** Absence is not a scoping decision.
## Key Paths
| Path | Purpose |
|---|---|
| `importer/`, `ir/`, `engine/`, `web/` | ZIL→IR importer, IR schema, engine core, browser shell |
| `docs/DEVELOPMENT_PLAN.md` | Authority on what to do next |
| `docs/PITFALLS.md` | Durable cautions by subsystem — read before changing code |
| `docs/FUTURE_WORK.md` | Backlog, triaged in §2.0 (category/size/impact/priority) — F3 is the open P2 |
| `docs/adr/`, `WORKLOG.md` | ADRs 0001–0011 · persistent history, newest first, never edited |

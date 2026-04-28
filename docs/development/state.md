# Brynn's Tale — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable); this file is **state** (volatile).

## Identity

**Brynn's Tale** — original mythic-modern game in Cyrius. Pivoted from "*Braid* reimplementation from observation" on 2026-04-26 ([ADR 0003](../adr/0003-pivot-to-original-mythic-modern-ip.md)). Directory + package renamed `cyrius-braid` → `cyrius-brynns-tale` in the same session.

## Version

**0.1.0** — scaffolded 2026-04-23 via `cyrius init cyrius-braid`; renamed and pivoted to *Brynn's Tale* on 2026-04-26 with story / structure / mechanics framework documented across ADRs 0003–0007. Visual + iconographic + audio register added 2026-04-27 across ADRs 0008–0011. No gameplay code yet.

## Toolchain

- **Cyrius pin**: `5.6.19` (in `cyrius.cyml [package].cyrius`)

## Milestones

See [`roadmap.md`](roadmap.md) for the full sequence. Per-act milestone breakdown supersedes the pre-pivot M1–M7 sequence.

Immediate post-pivot sequence:

- **M0 — Scaffold** (✅ 2026-04-23, pre-pivot scaffolding still applies)
- **M0.5 — Pivot landing** (✅ 2026-04-26 — ADRs 0003–0007 + CLAUDE.md + README + roadmap rewritten)
- **M1 — Time-rewind ring buffer + determinism test suite** (Act 1 foundation; unchanged from pre-pivot bet)
- **A1.W1 — Act 1 World 1 gray-box** (base rewind variant; backward-narrative onboarding)
- **A1.W2–6 — Act 1 worlds 2–6 gray-box** (one rewind variant per world; per-world milestone)
- **A1.B — Act 1 boss tier** (threshold-keepers + Yama)
- **A2 — Husband's Tale** (Bleed mechanic + irreversible-forward + grief-aspect bosses + shadow-self + Phoenix-rebirth scene)
- **A3 — THEM / NG+** (full toolkit + emergent unified verb + shadow-of-both + Yama-for-real)
- **Art pass** — Byzantine-icon + modern-line + life-like-grounding execution per ADR 0008; metal hierarchy iconography per ADR 0009; dove iconography (life-like *Streptopelia turtur*) per ADR 0010; per-act register variations
- **Music pass** — iso-polyphonic ground state with held-unresolved drone, modal-coded character themes (*hijaz* / *rast* / *hijaz*-corrupted), per-place instrumentation (lute-family lineage: oud / sitar / *çiftelia* / *kamanche* / *lyra* / *lahuta*), bespoke Phoenix-rebirth music, held-cadence release at the rubedo frame alongside the final coo, per ADRs 0010 + 0011
- **v1.0** — end-to-end three-act playable; launch article ships alongside

## Source

_Scaffold only. Line counts populate as modules land._

Planned modules (post-pivot):

- `src/main.cyr` — entry, event loop, act-switching, scene hierarchy
- `src/time.cyr` — rewind ring buffer (Brynn's six variants), determinism invariants
- `src/bleed.cyr` — Bleed mechanic (husband's witness-of-past), visual-register coupling
- `src/forward.cyr` — irreversible-forward discipline (husband's present-is-final mechanic)
- `src/them.cyr` — NG+ verb composition (rewind+Bleed compounding, emergent unified verb)
- `src/physics.cyr` — platforming + boss-fight verb composition (wraps impetus)
- `src/render.cyr` — sprite + parallax composition + Bleed visual register (wraps mabda)
- `src/audio.cyr` — original score playback (wraps shravan)
- `src/save.cyr` — compressed + integrity-hashed save files; act-completion + NG+ unlock + merger flag (sankoch + sigil)
- `src/world.cyr` — world loading, gating, per-world rewind variant binding
- `src/boss.cyr` — boss-tier verb weaponization, hard-fail gate, Phoenix-rebirth trigger

## Tests

- `tests/main.tcyr` — unit tests (not yet written)
- `tests/determinism.tcyr` — three invariants (lands with M1 + A2):
  - Brynn invariant: rewind-forward-rewind is byte-identical
  - Husband invariant: Bleed shows the same memory in the same place across runs
  - THEM invariant: compounded rewind+Bleed in NG+ is still deterministic

## Dependencies

All folded into Cyrius stdlib at the versions pinned in the manifest. No external git deps.

## Documentation trail

Design framework lives in:
- [ADR 0003](../adr/0003-pivot-to-original-mythic-modern-ip.md) — pivot to original IP
- [ADR 0004](../adr/0004-two-perspective-diptych-structure.md) — three-act structure
- [ADR 0005](../adr/0005-verb-sets-per-half.md) — verb sets per half
- [ADR 0006](../adr/0006-boss-tier-philosophy.md) — boss tier philosophy
- [ADR 0007](../adr/0007-phoenix-rebirth-and-rebis-integration.md) — Phoenix-rebirth and rebis (+ Yama-twin etymology, Yami)
- [ADR 0008](../adr/0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md) — visual register
- [ADR 0009](../adr/0009-metal-hierarchy-composite-weapon.md) — metal hierarchy + composite weapon
- [ADR 0010](../adr/0010-dashuri-dove-iconography-final-coo.md) — dashuri + dove iconography + final coo
- [ADR 0011](../adr/0011-musical-cue-grammar.md) — musical cue grammar

Per-world / per-boss / per-verb design notes accumulate in `docs/design/` as implementation begins.

## Next

1. **GitHub remote** — when ready to push, create `MacCracken/cyrius-brynns-tale` on GitHub; the local directory + `cyrius.cyml` already point there. `git init` + first push is a user-side operation.
2. **M1 — time-rewind ring buffer.** Unchanged technical foundation. Bounded-arena allocation, full-world-state capture per frame, deterministic replay; lays the groundwork for both Brynn's six variants and the NG+ composition.
3. **A1.W1 gray-box** proving the base rewind integrates with Memento-form storytelling (backward narrative, world-1 onboarding).
4. **Original launch article** — working title TBD; replaces the pre-pivot *"Braid in Cyrius: a homage..."* outline. The article is now about *Brynn's Tale* on its own terms (mythic-modern register, diptych-becoming-triptych structure, alchemical-wedding ending). Reframe captured in `agnosticos/docs/articles/_outlines.md` §5.

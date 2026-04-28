# Brynn's Tale — Roadmap

> Milestone plan through v1.0 and beyond. State lives in [`state.md`](state.md); this file is the sequencing.

## Per-act milestone structure

The pre-pivot M1–M7 sequence (rewind buffer → world 1 gray-box → worlds 2–6 → art pass → soundtrack → boss encounters → epilogue) is replaced by a **per-act milestone structure** that matches the three-act design ([ADR 0004](../adr/0004-two-perspective-diptych-structure.md)):

- **M0 — Scaffold** (already shipped, pre-pivot)
- **M0.5 — Pivot landing** (ADR set + doc refresh, 2026-04-26)
- **M1 — Time-rewind ring buffer + determinism (Act 1 foundation)**
- **Act 1 — Brynn's Tale** (worlds W1–W6 gray-box → boss tier → Act 1 closeout)
- **Act 2 — Husband's Tale** (Bleed → irreversible-forward → grief-aspect bosses → shadow-self → Phoenix-rebirth scene → Act 2 closeout)
- **Act 3 — THEM / NG+** (full-toolkit composition → emergent unified verb → cosmic-test final boss → rubedo / true ending)
- **Art pass** (post-mechanics; original art direction across all three acts)
- **Music pass** (original score + bespoke Phoenix-rebirth music)
- **v1.0 — End-to-end three-act playable + launch article**

## Milestones

### M0 — Scaffold (v0.1.0) — ✅ shipped 2026-04-23

- `cyrius init cyrius-braid` (pre-pivot name) + library-binary manifest tuning
- Pre-pivot ADRs 0001 (reimplementation thesis) + 0002 (original assets) — now superseded
- Docs scaffolded per [first-party-documentation.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md)
- Registered in [shared-crates.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/shared-crates.md) under Non-Library Projects

### M0.5 — Pivot landing (v0.1.0, no version bump) — ✅ shipped 2026-04-26

- Project pivoted from "*Braid* reimplementation" to original IP "*Brynn's Tale*"
- ADRs 0003–0007 written; ADRs 0001–0002 marked Superseded (retained as historical record)
- CLAUDE.md, README.md, CHANGELOG.md, `cyrius.cyml` description, `state.md`, this roadmap rewritten
- **Directory + package rename completed** — `cyrius-braid` → `cyrius-brynns-tale` across local directory, `cyrius.cyml [package].name` + `[build].output`, repository URL, source comments. Stale pre-pivot binary cleaned. Agnosticos sibling references swept (shared-crates.md, MEMORY.md, articles/_outlines.md §5, summer-2026-arc.md).
- **Remaining**: GitHub remote creation (`MacCracken/cyrius-brynns-tale`) and first push are user-side ops when ready.

### M1 — Time-rewind ring buffer + determinism (v0.2.0)

*Foundational technical bet for Act 1. Lays groundwork for Act 2 Bleed and Act 3 NG+ composition.*

- `src/time.cyr` — rewind ring buffer allocated in bounded arenas (no unbounded growth)
- Per-frame world-state capture → rewind → forward invariant
- `tests/determinism.tcyr` — Brynn invariant (byte-identical world-state across rewind-forward-rewind)
- Playtest gate: input-lag perceptibility check (subjective, documented in CHANGELOG Feel subsection)

**Acceptance**: rewind-then-forward through identical inputs produces byte-identical output; 60 FPS playback during rewind; no perceptible input lag.

### Act 1 — Brynn's Tale

#### A1.W1 — World 1 gray-box, base rewind (v0.3.0)

*Memento-form onboarding. The opening world introduces backward-narrative storytelling and base rewind before any variant lands.*

- `src/world.cyr` — world loading, scene graph, world-1 layout
- Base rewind variant (no twist) bound to World 1
- Death-as-frame-one opening cinematic gray-box
- Camera + parallax composition via mabda
- Gray-box art only — stylized art pass waits on art-pass milestone

**Acceptance**: World 1 playable end-to-end in gray-box, with base rewind affecting all relevant world state, opening cinematic establishing the backward-narrative contract.

#### A1.W2–W6 — Worlds 2–6 gray-box, rewind variants (v0.4.0–v0.5.0+ across patches)

*One rewind variant per world per the verb design ([ADR 0005](../adr/0005-verb-sets-per-half.md)). Each world ships as its own patch — single-focus-per-patch per cyrius rule.*

- **W2** — *the path you can't unwalk* (time tied to position)
- **W3** — *the doppelgänger / former self* (time-shadow)
- **W4** — *the Eurydice-zone* (ring-of-time, slowed gaze)
- **W5** — *the labyrinth* (fine-grained rewind, every second a turning)
- **W6** — *the arrow* (forward-only meeting world; structurally last in Act 1, chronologically earliest)

Variant-specific puzzle design lands in `docs/design/worlds/` as each world ships.

**Acceptance per world**: world playable end-to-end; variant-specific determinism invariant green; playtest gate passed.

#### A1.B — Act 1 boss tier (v0.6.0)

- Threshold-keepers (one per world; their fight wields the world's specific variant against Brynn)
- Yama as Act 1 final boss — multi-phase die-to-merge structure mirroring Act 2's shadow-self ([ADR 0006](../adr/0006-boss-tier-philosophy.md))
- Hard-fail boss tier; soft-fail everyday play preserved per [ADR 0006](../adr/0006-boss-tier-philosophy.md)

**Acceptance**: Act 1 playable end-to-end including all boss encounters; Yama-fight ends Act 1 cleanly with Brynn's death and the trade activation.

### Act 2 — Husband's Tale

#### A2.M — Bleed + irreversible-forward (v0.7.0)

*The husband's verb set is the foundation. Bleed and irreversible-forward have to land before any Act 2 world ships.*

- `src/bleed.cyr` — Bleed mechanic, witness-only, visual-register-coupled
- `src/forward.cyr` — irreversible-forward discipline; soft-fail outcome routing
- Husband invariant test in `tests/determinism.tcyr` — Bleed shows the same memory in the same place across runs
- Bleed visual register implemented in `src/render.cyr` (painterly bleed-through, watercolor-edges)

**Acceptance**: husband can Bleed at memory anchors; bleeds render with the seam-aesthetic; choices in everyday play resolve as soft-fail outcomes (different content per choice, no game-over).

#### A2.W — Husband's worlds (v0.8.0–v0.9.0)

*Act 2 world structure — fewer chambers than Act 1, denser, more reflective. Specific count and shape tuned during this milestone.*

- Each chamber a place-where-grief-lives; Bleed anchors at memory points
- Soft-fail outcomes branch content per chamber; Tale's spine canonical
- Mundane verbs (walk, look, speak, choose) sit alongside Bleed at boss-tier weaponization

**Acceptance**: Act 2 chambers playable end-to-end; soft-fail branching renders distinct content; Bleed anchors all firing correctly with no determinism drift.

#### A2.B — Grief-aspects + shadow-self (v0.10.0)

- Grief-aspect bosses at threshold milestones (anniversary, near-death, the choice whether to love again, etc. — per [ADR 0006](../adr/0006-boss-tier-philosophy.md))
- Shadow-self multi-phase boss — five aspects (anger-at-her, survivor's-guilt, denial-of-the-cost, despair-at-being-saved, the question-of-living-on) per [ADR 0007](../adr/0007-phoenix-rebirth-and-rebis-integration.md)
- Die-to-merge resolution — "YOU DIED" screen at chosen death; Phoenix-rebirth cinematic
- Brief playable epilogue (rebirth scene) closing Act 2

**Acceptance**: shadow-self boss playable; chosen-death input recognized; Phoenix-rebirth scene plays; Act 2 closes with brief THEM-epilogue confirming the merger.

### Act 3 — THEM / NG+

#### A3.M — Full toolkit composition (v0.11.0)

- `src/them.cyr` — NG+ verb composition; rewind variants + Bleed + irreversible-forward all available
- THEM invariant test in `tests/determinism.tcyr` — compounded rewind+Bleed is deterministic
- The emergent unified verb — design lands here ([ADR 0005](../adr/0005-verb-sets-per-half.md) holds it open)

**Acceptance**: NG+ unlocks at end of Act 2; THEM playable with full toolkit; compounded mechanics open content gated to Act 3 only.

#### A3.W — Act 3 world retrace (v0.12.0)

- All world geometry from Acts 1 and 2 reused, traversed by THEM
- Hidden moments accessible only with rewind+Bleed compounding — paintings, memories, places one half saw but the other half could enter
- Brynn's interiority during her descent witnessed through the husband's Bleed; his grief seen through her rewind

**Acceptance**: Act 3 retrace playable end-to-end; all NG+-only content accessible; visual register shifts to mark THEM-perspective.

#### A3.B — Cosmic-test final boss (v0.13.0)

- Shadow-of-both + Yama-for-real — three-phase fight per [ADR 0006](../adr/0006-boss-tier-philosophy.md)
- Win condition requires the emergent unified verb (proves marriage is real)
- Hard-fail; rubedo / true ending unlocks on win

**Acceptance**: Act 3 final boss playable; rubedo cinematic confirms cosmic recognition; true-ending state recorded.

### Art pass (v0.14.0)

- Original art direction across all three acts — placeholder → stylized
- Bleed visual-register coupling polished with final assets
- Phoenix-rebirth scene gets bespoke art treatment (mythic apex earns its own visual language)
- All assets original or clearly licensed (no external IP derivation)

### Music pass (v0.15.0)

- Original score across the Tale
- Bespoke music for Phoenix-rebirth scene specifically (the Tale's mythic apex)
- Slot-loading remains available as a player-facing option for those who want their own ambient layer
- Original audio carries; players don't need to bring their own

### v1.0 — End-to-end playable + launch article

**Target date**: TBD post-pivot. Pre-pivot June 21 solstice target was tied to the Braid-homage rhetorical move; with original IP, the date can be repinned to whatever serves the work and the summer arc best. Coordination with the broader summer-2026-arc (June solstice / Black Hat / DEF CON beats) lands as a separate scheduling decision.

**Scope at v1.0**:
- All three acts playable end-to-end
- All boss encounters tuned (Souls-style hard-fail at boss tier; soft-fail in everyday play)
- True ending reachable via NG+
- Art pass, music pass, save format finalized
- Launch article ships alongside — original IP framing, mythic-modern register, design-framework reveal post-launch

## Post-v1.0 (not scheduled)

- **Speedrun support** — deterministic rewind makes frame-perfect speedruns practical
- **Accessibility / story mode** — softer boss tier for players who want narrative without the mastery curve
- **Translation / localization** — if text content reaches translation-warranting volume
- **Soundtrack release** — original score as a standalone release; bespoke Phoenix-rebirth track as a single
- **Behind-the-design / design-framework article series** — post-launch deep-dive on the diptych structure, Bleed mechanic, and rebis-integration ending

## Why the diptych-becoming-triptych

*See [ADR 0004](../adr/0004-two-perspective-diptych-structure.md).* Summary: the rewind mechanic is unified with the storytelling form on Brynn's side (Memento-form descent); the *absence of rewind* (irreversible-forward + Bleed) is unified with the storytelling form on the husband's side (forward-irreversible survival); NG+ as Act 3 makes the marriage of opposites *playable* (alchemical rebis, full toolkit). Mechanic-narrative coupling is total on all three acts, and the diptych-becoming-triptych is the proof.

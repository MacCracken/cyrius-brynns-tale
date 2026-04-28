# 0006 — Boss tier philosophy (soft-fail everyday + hard-fail bosses)

**Status**: Accepted
**Date**: 2026-04-26

## Context

[ADR 0004](0004-two-perspective-diptych-structure.md) and [ADR 0005](0005-verb-sets-per-half.md) established the structure and verbs. This ADR captures *how failure works* across the Tale, and *what bosses are* in each act.

Two design pressures conflict:

- The Tale's everyday register is **honor-and-witness** — grief-as-craft, the ordinary work of carrying-forward (his side) and reconstructing-the-past (her side). Punishment-vibe is the wrong note for the everyday register.
- The Tale's mythic register requires **moments of crisis** — places where the universe pushes back, where outcomes carry weight, where the player has to *earn* the next layer. Without crisis, mythic stakes don't earn their cosmic weight.

The reconciliation: **soft-fail everyday + hard-fail bosses.** The everyday is grief-as-discipline (no failure states, only outcomes — choice-as-self-defining). Bosses are crucibles where grief becomes crisis, and crisis doesn't have soft outcomes.

The "almost Souls-like" register hedges deliberately: take the boss-as-gate weight and the tragic-figure tradition without inheriting the full Souls package (currency drops, bonfire economy) by default.

## Decision

### Failure model

**Soft-fail in everyday play. Hard-fail at bosses.**

- **Soft-fail (everyday)** — wrong choice still progresses, reveals different content than a different choice would have. No game-over state from ordinary play. The mechanic is *choice-as-self-defining*, not *choice-as-puzzle-solving*. Closest precedent: *Disco Elysium*'s no-failure register applied at the moment-by-moment frame.
- **Hard-fail (boss)** — failure has consequences: failure-screen, restart from the boss arena's entry, possibly a memory or path-fragment locked until retry. The cosmic gate doesn't soft-pass. *Brynn's Tale*'s hard-fail register specifically honors the Souls lineage: "YOU DIED" screen at boss death is acceptable; the genre's iconography is part of what makes the hard-fail land.

### Why selective Souls-like (not full)

- **Take**: boss-fights-as-gates, tragic-figure tradition, pattern-recognition as win condition, hard-fail iconography, atmospheric weight.
- **Leave behind by default**: bonfire/checkpoint economy, currency drops on death, equipment/upgrade grind, multi-zone interconnection requiring level-up scaling.
- **Reserve for design refinement**: respawn tuning, retry penalty (memory-lock vs. memory-deferred-reveal), boss-arena traversal between attempts.

The hedge "almost Souls-like" is load-bearing — it lets the boss tier feel *Soulsian* in atmosphere and stakes without committing to the full systems baggage. *Hellblade: Senua's Sacrifice* and *Sekiro* are closer cousins than *Dark Souls* mainline; *Lies of P* is in the lineage.

### Brynn's bosses (Act 1)

**External mythic figures.** She wrestles the cosmos.

- **Threshold-keepers (1 per world)** — guardians of each rewind-layer. Each world's threshold-keeper personifies the resistance of going further back: *the labyrinth-keeper, the path-keeper, the doppelgänger-keeper, the Eurydice-zone-keeper, the arrow-keeper.* Each demands the world's specific rewind variant be wielded with precision.
- **Yama (final boss of Act 1)** — Death itself. The negotiation that ends in the trade. The climactic boss of Brynn's side. Win condition: she pays. The death-mechanic IS the narrative climax. (See [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) for how Yama's encounter is structured — beat aspects of cosmic resistance out of Yama, then "die" — surrender her own life. Mirrors the husband's shadow-self structure across the trade-line.)

### The husband's bosses (Act 2)

**Internal mythic figures.** He wrestles himself.

- **Grief-aspects in crisis form** — manifestations of grief that overflow into corporeal opponents during specific milestones in his life-after-her. Anger, survivor's guilt, despair, the question-of-living-on. Each aspect a separate boss; each shows up at a milestone moment that earned it (anniversary, his own near-death, the choice whether to love again, a place she would have been). Hellblade-lineage.
- **Shadow-self (final boss of Act 2)** — the version of him that died. The timeline-that-was-supposed-to-happen. *Why me and not him? What right do I have to live? Am I the same person, or am I living his life now?* Multi-phase: each phase is one aspect of grief left in the shadow's grief-armor, beaten out one phase at a time. Win condition is **not defeat — it is die-to-merge** (see [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)). The shadow can't be killed because the player's will to survive is the obstacle. Phoenix-rebirth follows.

### THEM's bosses (Act 3 / NG+)

**Cosmic test of the integration.** The marriage proves itself.

- **Shadow-of-both (the anti-rebis)** — the corrupted-integration. The timeline-where-the-tale-failed: husband refused the shadow-merge, Brynn paid for nothing, THEM never emerged. Hollowed-out negative version. Mirror-fight: shadow-of-both has all THEM's verbs (rewind variants + Bleed + irreversible-forward) but lacks the marriage; can't *coordinate* the way THEM does.
- **Yama-for-real (alongside the shadow-of-both)** — Death returns at the climax not as punishment for the trade but as cosmic order verifying the marriage is real. Yama applies cosmic constraints during the fight: time-locks zones, withdraws certain rewinds, narrows what THEM can reach.
- **Three-phase shape**: shadow-of-both attacks while Yama observes the test → Yama joins, applies cosmic constraints → they merge into corrupted-rebis-fused-with-Death, and THEM has to demonstrate the marriage is *more than the sum* by doing what the corrupted-fusion mechanically cannot.
- **Win = rubedo. The philosopher's stone. THEM sanctified by the cosmos.** The true ending isn't just "they survived" — it's "the order of the world has *recognized* what they became." Deepest mythic resolution available.
- **Hard-fail.** This is the cosmic gate; soft-fail would dilute. (See [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) for how rebis emerges and what the rubedo unlocks.)

### Combat verb at boss tier

Per [ADR 0005](0005-verb-sets-per-half.md): no combat verb in everyday play. At boss tier, the existing verbs weaponize:

- **Brynn**: rewind variants — read patterns, undo positioning mistakes, coordinate against the threshold-keeper's specific resistance. Yama-fight uses ALL learned variants.
- **The husband**: **Bleed weaponizes**. He bleeds during fights to read the boss's patterns, to remember a moment that grants strength, to step into a memory that lights the way. Crisis is the *only* time Bleed weaponizes; everyday Bleed is contemplative. Mechanic-myth tightness: in crisis he reaches for what she gave him.
- **THEM**: full toolkit + the emergent unified verb. The win condition specifically requires the unified verb — proving the marriage is real by doing what neither solo set could do alone.

This is *Sekiro*-grade mechanic-narrative fusion at the boss tier. Fights become *moments where his discipline of remembering becomes the way he survives*.

### Scope of this ADR

- **In**: failure model (soft-fail everyday, hard-fail bosses); selective Souls-like register; what bosses are per act; how verbs weaponize at boss tier.
- **Out**: specific aspect-set for the husband's shadow-self phases (lands in [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)); per-boss patterns and pacing (lands in `docs/design/bosses/` per-boss notes); respawn-tuning specifics (refinement work post-M1-equivalent).

## Consequences

- **Positive**
  - **Failure model honors both registers.** Everyday is grief-as-craft; crisis is grief-as-crucible. Neither register imposes on the other. Mirrors how grief actually works at the human level.
  - **Boss tier carries the mythic weight.** Without hard-fail, mythic stakes don't earn cosmic weight. Without soft-fail everyday, the Tale becomes punishment-simulator. The hybrid is the right shape.
  - **Brynn's side and the husband's side feel structurally different at boss tier too.** External vs. internal opponent register. She faces the cosmos; he faces himself. Each side's boss design reinforces its mythic position.
  - **NG+ true boss is the alchemical rubedo.** Mythically canonical: integration achieved → final test that proves the integration → cosmic blessing. Same shape as Osiris-vs-Apophis, Heracles' final fire, Christ's final return. The Tale lands at a place every tradition that takes love-and-death seriously has landed.
  - **Souls iconography lands the YOU DIED moment** at the husband's chosen-death scene. Genre's most iconic screen used straight, no irony — the craft moment that turns the boss-fight inversion into the Phoenix-rebirth (see [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)).

- **Negative**
  - **Boss-tier production is heavy.** Each boss needs its own moveset, arena, pattern, defeat condition. ~7 threshold-keepers + Yama + ~5 grief-aspects + shadow-self + shadow-of-both + Yama-for-real = ~16 boss encounters across the Tale. Mitigated by the threshold-keepers being world-coupled (their behavior IS the world's variant), but still a substantial sub-discipline.
  - **Souls-genre comparison invites scrutiny.** Players who expect full Souls (bonfire economy, equipment grind) will read the absence as missing-features. Marketing has to set expectation that this is *almost* Souls, not Souls.
  - **Hard-fail at every boss raises the difficulty floor.** Players who finish the everyday register may bounce off the bosses. Difficulty-tuning + accessibility options matter; the mythic register has to land *because of* the difficulty, not in spite of it.

- **Neutral**
  - **`docs/design/bosses/` becomes a real directory** — per-boss design note, including which aspect of grief / which mythic figure each boss embodies, and which verb wielding is required.
  - **Death-mechanic data model.** Save format records boss attempts, locked memories from prior failed attempts (if that's the chosen retry penalty), unlock state for the Phoenix-rebirth gate. Saves are sankoch-compressed + sigil-integrity-hashed already; this is the schema work.
  - **Accessibility track.** Hard-fail at boss tier needs a story-mode option for players who want the Tale's narrative without the boss mastery curve. Standard *Hellblade*-pattern: accessibility mode lowers the wall without dissolving it.

## Alternatives considered

- **Soft-fail everywhere, including bosses.** Rejected — dilutes the cosmic weight at the moments the Tale most needs it. Without hard-fail at bosses, the trade-as-boss-fight (Yama) and the die-to-merge (shadow-self) lose their stakes; soft-fail there reads as the universe not caring.
- **Hard-fail everywhere.** Rejected — punishment-simulator vibe wrong for the everyday honor-and-witness register. The Tale isn't about being good at choosing; it's about being honest about choosing.
- **Pure Souls-like (full bonfire economy, currency drops, equipment grind).** Rejected — imports systems baggage that doesn't serve the mythic register. The Tale isn't about leveling up to be strong enough to face Death; it's about *who you are* facing Death. Souls-economy contradicts that.
- **Boss-fights as ritualized pattern-puzzles only (no execution skill required).** Rejected — Souls-lineage's execution-skill requirement IS what makes the catharsis land. Pure pattern-puzzles read as *Myst*-with-extra-steps; combat-execution earns the catharsis Souls fans expect.
- **Different grief-aspect set (Kübler-Ross stages: denial, anger, bargaining, depression, acceptance).** Rejected — too-literal a model. The Tale uses a custom aspect-set tuned to *this* story's grief: anger-at-her, survivor's-guilt, denial-of-the-cost, despair-at-being-saved, the question-of-living-on. The aspects should be this Tale's grief, not generic grief. (See [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) for the specific aspect-set.)
- **Boss-fights with combat-as-violence verbs (sword, gun, magic).** Rejected — neither character has a sword. Combat verbs are the existing verbs (rewind, Bleed) weaponized at boss tier. Adding violence-verbs contradicts the verb-sets-per-half discipline ([ADR 0005](0005-verb-sets-per-half.md)).

## Related

- [ADR 0004](0004-two-perspective-diptych-structure.md) — three-act structure.
- [ADR 0005](0005-verb-sets-per-half.md) — verb sets that weaponize at boss tier.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — die-to-merge specifics for shadow-self and Yama; aspect-set for the husband's shadow-self phases; Phoenix-rebirth and rebis emergence.

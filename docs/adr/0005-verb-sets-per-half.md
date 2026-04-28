# 0005 — Verb sets per half (Rewind / Bleed + Irreversible-Forward / THEM full toolkit)

**Status**: Accepted
**Date**: 2026-04-26

## Context

[ADR 0004](0004-two-perspective-diptych-structure.md) established the three-act structure: Brynn's backward descent, the husband's forward survival, THEM's integrated NG+ retrace. Each act needs its own verb set — the gameplay grammar that gives the act's mythic position its mechanical reality.

The design conversation established a specific principle: **the verb encodes the mythic position.** Brynn descends, intervenes, pays — her verb is *rewind*. The husband receives, witnesses, lives — his verbs are *Bleed* (let through, honor) and *irreversible-forward* (every choice final). THEM is the union of opposites — its verb is the *full toolkit + an emergent unified verb* born of the marriage.

The asymmetry between halves matters at the verb-count level too: Brynn has many ways to bend time (six rewind variants across her worlds); the husband has *two* ways to live with time (Bleed + irreversible-forward). She has tools; he has a discipline. Different relationships to the same medium.

## Decision

### Brynn's verbs (Act 1)

**Rewind, in six variants — one per world** — modeled on Braid's design lineage but rebuilt with original interpretations matched to *Brynn's Tale*'s narrative structure (each variant carries an unnamed mythic resonance):

- **The labyrinth** — fine-grained rewind, every second a turning. Day-of the death; closest temporal layer.
- **The path you can't unwalk** — time tied to position. Steps backward in space rewind time; steps forward advance it.
- **The doppelgänger / former self** — time-shadow. Rewinding spawns a shadow that performs prior actions; coordinates with present-Brynn.
- **The Eurydice-zone** — ring-of-time. A bubble around Brynn slows local time; the gaze freezes whatever it lands on (the look that loses, inverted).
- **The arrow** — the meeting-world. Plays *forward* (no rewind) — linear, fragile, the meeting and falling-in-love. Brynn passes through this layer not by intervening but by witnessing it whole.
- **Plus a base rewind** as the world-1 onboarding — straight rewind with no twist, establishing the mechanic before variants begin.

Each variant is the world's puzzle-grammar. Boundaries are firm: no variant from World N is available in World M ≠ N. The world IS the variant; the variant IS the world.

### The husband's verbs (Act 2)

Two verbs, no rewind:

- **Bleed** — witness past memories. Time becomes permeable around moments he reaches for; he revisits hers, theirs, his. **Cannot change anything.** Pure witness. The mechanic IS the grief work — bleeding time to honor what was, refining Orpheus past the looking-back failure mode (not *Orpheus who looks back and loses her* — *Orpheus who has already lost her and turns memory into music*).
- **Irreversible-forward** — every present choice is final. No take-backs in the moment. Walk through the door, walk through the door — can't unwalk it. The present is the only place where choice matters, and every choice is final.

The combination produces a specific time-ontology: *past = permeable but unchangeable; present = irreversible*. He bleeds to honor; he chooses-and-lives-with. The mechanic models the actual existential condition of grief: you can't go back, you can only carry forward.

Bleed has visual register coupled tightly to the mechanic: painterly bleed-through, watercolor-edges, a moment from another time leaking into the frame. **The aesthetic shifts when he bleeds.** The visual language and the mechanic are the same thing.

Bleed in everyday play is contemplative. **Bleed weaponizes only in boss fights** — see [ADR 0006](0006-boss-tier-philosophy.md). In crisis he reaches for what she gave him.

### THEM's verbs (Act 3 / NG+)

Full toolkit:

- **All six of Brynn's rewind variants**, available in every world (not gated to one variant per world like Brynn's solo run).
- **The husband's Bleed**, deepened — he can witness *her* past now, not just his and theirs. Possibly: a residual rewind-fragment that's *hers*-acting-through-him during Bleed (her hand on the lever even after she's gone).
- **The irreversible-forward discipline**, preserved. The union doesn't undo the cost; it gives the toolkit to live with it. Choices THEM makes in NG+ are still final.
- **An emergent unified verb** born of the marriage — design space held open. Possibilities: a mechanic that compounds rewind+Bleed (rewind a Bleed-witnessed memory to *step into it*, then rewind again to step further); a perception-mode that shows both Brynn's and the husband's seams in the same frame; a single-moment verb that exists only in NG+ and is the whole act's signature mechanic. Specific shape is a follow-on design call.

THEM's verbs aren't modular. They aren't "turn off Brynn's rewind, use the husband's Bleed." They are *integrated* — coordinated, compounding, working together to produce moments neither solo run could produce. The mechanical fact of having the full toolkit IS the narrative fact of being one being.

### Cross-cutting principles

- **Verbs are not unlocks.** Each act ships with its full verb set from frame one. No skill trees, no progression-gated abilities. The verbs are the act's grammar; the puzzles teach the player to wield them. Mythic positions aren't earned through XP — they're inhabited.
- **No combat verb in everyday play.** Brynn doesn't have a sword. The husband doesn't have a sword. THEM doesn't have a sword. Combat-as-such enters only at boss tier, and even there it's mythic-confrontation, not violence-as-exchange (see [ADR 0006](0006-boss-tier-philosophy.md)).
- **No closures, no negative literals, byte-counted buffers.** Per Cyrius conventions. Time-rewind ring buffer sizing documented per-frame in `docs/architecture/` when the M1-equivalent work lands.

## Consequences

- **Positive**
  - **Each act feels distinct mechanically.** Player who finishes Act 1 and starts Act 2 knows immediately they're in a different relationship with time. The contrast IS the narrative.
  - **Bleed is genuinely original verb design.** Most games' "memory" mechanics are exposition delivery (audio logs, flashback cutscenes). Bleed is a *practice* — the player learns alongside the husband that bleeding time isn't a tool to use up but a discipline to keep.
  - **THEM's verb design rewards finishing the diptych.** Compounded mechanics in Act 3 unlock places solo runs cannot reach. The reward for completion is *more game*, not just *the same game with credits*.
  - **Mechanical asymmetry maps cleanly to narrative asymmetry.** She has many tools; he has a discipline; they have integration. The verb-count asymmetry is itself a creative choice, not an oversight.

- **Negative**
  - **Six rewind variants is a lot to design well.** Each must feel distinct, each must teach itself within its world, each must support a full world's worth of puzzles. Production-heavy; mitigated by per-world milestone breakdown.
  - **Bleed's mechanic-design is non-obvious.** "Witness past, can't change" is mechanically subtle — easy to get wrong as either a walking-sim with extra steps or a rewind-with-guardrails. The visual register coupling has to do real lifting.
  - **THEM's unified verb is a design hole, deliberately.** Holding it open for now is a creative choice; it has to land before NG+ ships.
  - **Asymmetric verb-counts may read as imbalance.** Player expectation in NG+ is "more powerful"; the husband's solo run feels *less* powerful than Brynn's (by design). Marketing/onboarding has to set the expectation that *less verb* is the *point* on the husband's side.

- **Neutral**
  - **Per-verb design doc lives in `docs/design/verbs/`.** Each variant gets a numbered note; the doc-trail accumulates with each verb's playtest gate.
  - **Time-rewind ring buffer architecture** (the foundational technical bet) supports six variants on Brynn's side + Bleed on the husband's side + the full-toolkit composition in NG+. The data structure is one ring per variant, with composition rules for THEM. Architecture note lands in `docs/architecture/` with the M1-equivalent milestone.
  - **Determinism guarantee scope expands.** Not just "rewind-forward-rewind is byte-identical" (Brynn's invariant) — also "Bleed shows the same memory in the same place across runs" (the husband's invariant) and "compounded rewind+Bleed in NG+ is still deterministic" (THEM's invariant). All three become test-suite requirements.

## Alternatives considered

- **Same verb set on both halves.** Rejected — defeats the diptych. The two halves' verbs ARE their distinction; making them identical erases the structural claim.
- **Husband can also rewind, just less powerfully.** Rejected — *irreversible-forward* is load-bearing for the husband's mythic position. A husband-with-a-little-rewind isn't Eurydice-as-survivor; he's just a slower-Brynn.
- **Bleed lets him change the past in limited ways.** Rejected — collapses the fundamental contrast. If bleed-affects-past, then his arc isn't grief-as-craft, it's another descent. The "permeable but unchangeable" constraint is the whole point.
- **Skill-tree progression within each act.** Rejected — verbs are mythic-position, not RPG-loadout. Acts ship with full verb sets; puzzles teach the wielding.
- **THEM has to re-earn each verb in NG+.** Rejected — the rebis is the integration; gating verbs in NG+ contradicts what the NG+ act is about.
- **Stereo verb on the husband's side** (e.g., Bleed + a second mechanic that's NOT irreversible-forward, like a partial-rewind or precognition). Rejected — the irreversible-forward discipline is what makes Bleed land. Without the present-is-final constraint, Bleed becomes a strategy tool rather than a grief practice.

## Related

- [ADR 0004](0004-two-perspective-diptych-structure.md) — three-act structure that the verbs furnish.
- [ADR 0006](0006-boss-tier-philosophy.md) — when Bleed weaponizes (boss tier only); how verbs map to boss design.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — die-to-merge mechanic; how THEM emerges with the full toolkit.

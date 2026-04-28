# 0004 — Two-perspective diptych structure (Memento-form + forward-irreversible + NG+ as integrated act)

**Status**: Accepted
**Date**: 2026-04-26

## Context

[ADR 0003](0003-pivot-to-original-mythic-modern-ip.md) committed *Brynn's Tale* to original IP. This ADR captures the structural shape that makes the Tale work: **two perspectives in sequence, completed by a third in NG+.**

The design conversation landed on a specific structural move: *the rewind mechanic is not a puzzle tool — it is the form of the storytelling itself.* Brynn's side of the Tale is told **in reverse chronological order**, *Memento*-style, starting at her husband's death and working backward through the events that led there. Each world is one step further back; the player and Brynn are reconstructing the past together.

The husband's side, played second, runs **forward** — linear time, from the moment after the trade onward. He has no rewind. Every choice is irreversible. He carries the gift Brynn paid for and lives with what it cost.

A third act unlocks on completion of both: **NG+ as THEM** — playing the integrated being that emerges from the Phoenix-rebirth (see ADR 0007), retracing the whole path with the full skill package of both halves and access to content neither solo run could reach.

This is the same lineage as Memento (modern noir, mythic memory-loss, structural mechanic = reverse cut), Eternal Sunshine (modern relationship, mythic underworld-of-memory, mechanic = backwards collapse), Arrival (mythic determinism-and-loss, mechanic = the language IS the time-perception), The Fountain (modern oncologist trying to save his dying wife — gender-inverse of Brynn's plot), and Outer Wilds (cosmic mystery, all mechanics). None have the diptych-becoming-triptych structure.

## Decision

***Brynn's Tale* is structured as a three-act work where the third act unlocks through completion of the first two:**

### Act 1 — Brynn's Tale (backward, rewind, descent)

- **Narrative form**: reverse chronological. Opens at the husband's death; each world steps further back through events leading to it.
- **Player verb**: rewind, in six variants per world (see [ADR 0005](0005-verb-sets-per-half.md)).
- **Dramatic engine**: not "will he die" (he is dead at frame one) — *why did he die, and can this rewind reach the cause?* Mystery shifts to elegy until the reveal that Brynn is not just remembering but actively intervening.
- **Final world** (chronologically earliest, structurally last): **plays forward**. Their meeting. Falling in love. Linear time, after a whole act of moving backward through everything that came after. Symmetric inversion of Braid's reverse-final-world reveal — Braid's reveal is *unmasking*; Brynn's is *re-illumination*.

### Act 2 — The Husband's Tale (forward, irreversible + Bleed, survival)

- **Narrative form**: linear chronological, beginning at the moment after the trade.
- **Player verbs**: **Bleed** (witness past memories — hers, theirs, his) and **irreversible-forward** (every present choice is final). See [ADR 0005](0005-verb-sets-per-half.md).
- **Dramatic engine**: shared-knowing between player and character — both know what Brynn did. Not dramatic-irony; *Orpheus-as-survivor*. The grief work is the gameplay.
- **Final encounter**: the shadow-self boss (see [ADR 0006](0006-boss-tier-philosophy.md), [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)). Win condition is not defeat — it is die-to-merge.

### Act 3 — THEM (NG+, full toolkit, the integrated being walks the whole path)

- **Unlocked by**: completion of both Act 1 and Act 2 + the Phoenix-rebirth scene at the end of Act 2.
- **Player identity**: not Brynn, not the husband — *them*. The integrated rebis. Three perspectives in one body: his eyes, the shadow's eyes, her eyes.
- **Player verbs**: full toolkit — all of Brynn's rewind variants + the husband's Bleed + the irreversible-forward discipline + an emergent unified verb that exists only post-merger.
- **Content**: retraces the whole path. Compounded mechanics unlock places and moments neither solo run could enter; Brynn's interiority during her descent witnessed through the husband's Bleed; his grief seen through her rewind; possibly a true final boss only THEM can face (see [ADR 0006](0006-boss-tier-philosophy.md)).
- **Mechanical fact = narrative fact.** The full skill package IS the marriage of opposites. Playing THEM is enacting the integration, not just watching it.

### Why this structure

- **The rewind mechanic is unified with the storytelling form** in a way Braid never did. Braid's rewind was a puzzle mechanic; its narrative had separate time-themes. *Brynn's Tale*'s structure makes the rewind the **form of the storytelling itself** on Brynn's side, and the *absence of rewind* (irreversible time) the form on the husband's side. The mechanic-narrative coupling is total on both sides, and the diptych is the proof.
- **Both halves are required for full meaning.** This puts *Brynn's Tale* in *Nier:Automata*'s lineage — multi-perspective as structural payload, not optional content — but tighter (just the two perspectives, balanced as a diptych).
- **NG+ adds meaning, not difficulty.** Most NG+ recycles content with harder enemies. Act 3 / NG+ is *the marriage made playable* — the integrated being retracing the path the solo halves walked alone. The mechanical fact of having all skills IS the narrative fact of being one being.
- **Symmetric mythic positions across acts.** Act 1 = Brynn's descent (Savitri / Orpheus-descending). Act 2 = the husband's survival (Eurydice-as-survivor, who knows). Act 3 = the integration (rebis / coniunctio). Each act has its own distinct mythic shape; together they cover the territory.

### Scope of this ADR

- **In**: three-act sequencing; reverse-then-forward narrative form across acts 1 and 2; NG+ as Act 3 with full toolkit; mechanic-narrative coupling per act.
- **Out**: per-world content (lands as world-design docs in `docs/design/`); specific verb mechanics (lands in [ADR 0005](0005-verb-sets-per-half.md)); boss design (lands in [ADR 0006](0006-boss-tier-philosophy.md)); the Phoenix-rebirth + rebis integration scene specifically (lands in [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)).

## Consequences

- **Positive**
  - **Mechanic-narrative unification on both sides.** Tighter design than Braid achieved. Each side's gameplay form *is* its narrative form.
  - **Two distinct play experiences in one work.** Brynn's side has high mechanical variety (six rewind variants); husband's side has emotional weight and one-pass tension. They feel different to play, which keeps the diptych from monotony.
  - **NG+ has genuine creative payload.** Most NG+ is filler; Act 3 is the work's actual completion. Players who finish both solo runs are rewarded with the *meaning* of completion, not just bigger numbers.
  - **Symmetric inversion of Braid's signature.** Braid's reveal is unmasking via reverse-final-world. *Brynn's Tale* lands re-illumination via reverse-narrative-as-default + forward-final-world + integrated NG+. Same family of move; very different emotional register.
  - **Scope is bounded.** Three acts, each with its own structural purpose, is finite. Not a sandbox; not a procedurally-generated grief experience. Specific worlds, specific verbs, specific bosses, specific ending.

- **Negative**
  - **Production cost is real.** Two distinct gameplay modes + a third combined mode = three implementation paths for verbs, three for level-design language, three for visual register. Mitigated by NG+ reusing world geometry, but verb integration in Act 3 is genuine new work.
  - **Players who only finish Act 1 see only the descent.** Depending on completion rates, a meaningful fraction of players may never reach the husband's side. The Tale's full meaning lives in completion of all three acts; the marketing register has to set expectations honestly.
  - **The reverse-narrative-as-default is a structural risk.** Some players will bounce off Memento-form storytelling. The opening (death-as-frame-one) is load-bearing for the whole act; if players don't engage with elegy-as-engine they may not commit to the descent. Mitigation: opening cinematic must establish this is *her* tale and that knowing the ending is the point.
  - **Three-act structure invites comparison to Nier:Automata directly.** Comparison is fair — same lineage. The Tale has to earn its place by being its own thing, not a Nier-clone in a different setting.

- **Neutral**
  - **Per-act milestone breakdown becomes the natural roadmap shape.** See `docs/development/roadmap.md`.
  - **Save-format design has to handle act-completion-state and NG+ unlock.** Sankoch + sigil cover compression and integrity; the data model (act completed, NG+ unlocked, NG+ progress) is its own design call.
  - **`docs/design/` becomes a real directory** with per-act and per-world design docs; the Memento-form alone needs a dedicated design note for level designers.

## Alternatives considered

- **Single-perspective (Brynn only).** Rejected — half the design framework's claim is that the Tale lives in the diptych. Cutting the husband's side cuts the *receiving* half of the lover's-sacrifice trade; what Brynn pays for never gets shown being lived.
- **Single-perspective (husband only).** Rejected — same reason, opposite side. Without Brynn's descent the trade has no weight; her sacrifice has to be *played*, not narrated.
- **Two-perspective without Act 3.** Rejected — the Phoenix-rebirth produces THEM; if the player never plays as THEM, the integration is just narrative voiceover. Acting-as-THEM is the *enactment* of the union, which is the Tale's deepest claim.
- **Single timeline that flips midway** (some games — *Twin Peaks: The Return*-style narrative) — Rejected — the cleanness of the act boundaries (her tale, his tale, their tale) outweighs the seamlessness of a flipping timeline. The seam between halves is itself meaningful: the trade.
- **Forward-narrative-as-default for both halves with Bleed/rewind as in-act mechanics.** Rejected — drops the Memento-form move that unifies mechanic and narrative on Brynn's side. The reverse-narrative is load-bearing; it's not a stylistic choice.
- **Separate game for NG+ / THEM act.** Rejected — the integration is the *completion* of the diptych. Selling it separately would split the work.

## Related

- [ADR 0003](0003-pivot-to-original-mythic-modern-ip.md) — pivot to original IP.
- [ADR 0005](0005-verb-sets-per-half.md) — verb sets per half (rewind / Bleed+irreversible / THEM full toolkit).
- [ADR 0006](0006-boss-tier-philosophy.md) — boss tier philosophy.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — Phoenix-rebirth and rebis integration.

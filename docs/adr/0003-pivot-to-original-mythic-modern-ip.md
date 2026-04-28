# 0003 — Pivot to original mythic-modern IP "Brynn's Tale"

**Status**: Accepted
**Date**: 2026-04-26

> **Headline thesis**: The project pivots from "*Braid* reimplementation from observation" to **original IP — *Brynn's Tale***, a mythic-modern game whose mechanics engage Braid's design lineage but whose story, world, characters, and structure are wholly the project's. Supersedes ADR 0001 and ADR 0002. Subsequent ADRs (0004–0007) refine the design framework this ADR establishes.

## Context

ADR 0001 committed the project to "reimplementation from observation" — rebuilding *Braid*'s documented mechanics in Cyrius as an homage to Jonathan Blow's 2008 title and a reference consumer for the Cyrius game stack. ADR 0002 closed the asset gap by committing to original art in the spirit of the original.

Two events forced a re-evaluation:

1. **The original artist passed.** David Hellman declined involvement. The "homage to Hellman's painterly direction" path closed; an original art direction was already needed. (The reasoning behind that decision is not the project's to relitigate — recorded as private context, not as a public artifact.)
2. **A design conversation produced a complete original-IP framework.** What started as "what would the husband-saving-from-death story look like in Braid's mechanic-form" rapidly became a full mythic-modern game design — *Brynn's Tale* — with a backward-narrative descent (Brynn's side), a forward-irreversible survival arc (the husband's side), a Phoenix-rebirth integration scene, and a true ending in a third NG+ act played as the integrated being THEM. That framework no longer makes sense to ship as a "Braid homage" — it is more original than the homage frame can hold, and the Braid-homage frame actively diminishes what the design now is.

The reimplementation-from-observation thesis was a defensible move while the project was a gesture toward Braid. Once the project became a story of its own, the reimplementation framing was no longer load-bearing — it was a vestigial constraint inherited from the previous shape.

The **Refusal as Architecture** master frame applies cleanly: every inherited layer must justify itself with a living reason. "Because we started as a Braid homage" is the inherited layer; "we now have an original IP that the homage frame diminishes" is the living reason to refuse it.

## Decision

**The project is now *Brynn's Tale*, an original mythic-modern game.** It engages the design lineage of Braid (time-as-mechanic, mechanic-as-narrative-spine) without reimplementing Braid's story, characters, world, or specific level mechanics.

### What carries forward from the previous scaffold

- **Time-mechanic as central technical bet.** Still load-bearing. Refined: now two distinct time-relationships (Brynn's *rewind* + the husband's *Bleed*) plus a unified third in NG+.
- **Cyrius game stack dependencies.** mabda, kiran, impetus, shravan, hisab, sankoch, sigil — all unchanged.
- **No C, no FFI.** Same rule.
- **Sovereignty stance on build process.** Original art and audio; nothing extracted from any other game's binary; no ML-trained-on-someone-else's-art pipeline.
- **GPL-3.0-only.** License unchanged.
- **LIGHT\*OCEAN\*STUDIOS production banner.** Banner survives the IP shift.

### What changes

- **Project identity.** *cyrius-braid* (Braid homage) → *Brynn's Tale* (original IP). Repo + directory rename to `cyrius-brynns-tale` is a coordinated user-side git operation.
- **Story / world / characters.** Wholly original. See ADR 0004 (diptych structure), ADR 0005 (verb sets per half), ADR 0006 (boss tier philosophy), ADR 0007 (Phoenix-rebirth and rebis integration).
- **ADR 0001 (reimplementation thesis).** Superseded by this ADR. The "no reverse-engineering of Braid's binary" clause becomes moot when there's no Braid in the build at all; the broader sovereignty stance on build process carries forward to *all* external IP, not just Braid specifically.
- **ADR 0002 (original assets).** Superseded by this ADR. Original art was always the path forward; this ADR makes original *story* the same. The slot-loaded-soundtrack mechanic survives only as one option among many for music — a project with original characters can ship its own music too.
- **Roadmap and milestones.** Reshaped per the diptych-becoming-triptych structure. Old M1–M7 sequence (rewind buffer → world 1 gray-box → world gating → worlds 2–6 → art pass → soundtrack → boss encounters) gets replaced by act-tiered milestones documented in `docs/development/roadmap.md`.

### What this ADR does NOT decide

This ADR is the meta-decision (pivot + framework summary). The specific design calls land in subsequent ADRs:

- **ADR 0004** — Two-perspective diptych structure (Memento-form on Brynn's side; forward-irreversible on the husband's side; THEM as Act 3 NG+).
- **ADR 0005** — Verb sets per half (rewind variants for Brynn; Bleed + irreversible-forward for the husband; full toolkit + emergent unified verb for THEM).
- **ADR 0006** — Boss tier philosophy (soft-fail everyday + hard-fail bosses, "almost Souls-like"). What bosses are on each side.
- **ADR 0007** — Phoenix-rebirth and rebis integration. The husband's shadow-self boss requires die-to-merge (not defeat). Rebirth as THEM (alchemical wedding / coniunctio). NG+ true ending = rubedo.

## Consequences

- **Positive**
  - **Frees the design from Hellman-direction inheritance.** Original art direction can land on its own terms, with its own artist, in service of *Brynn's Tale*'s mythic-modern register — not a Hellman homage.
  - **Aligns with the project's broader stance.** AGNOS refuses to copy; the game project follows the same principle to its conclusion. *Reference, don't mimic*: incumbents define the problem, not the solution.
  - **Stronger creative claim.** Two-perspective diptych beats Braid's single-perspective reveal. Phoenix-rebirth-into-THEM beats the unmasked-obsessive-pursuer twist. Mythic-modern register lands on stakes Braid's tragic-irony architecture couldn't reach. None of these moves were available to a faithful homage.
  - **Better marketing posture.** A new IP carries its own story; the homage frame would have permanently positioned the project as derivative regardless of execution quality.
  - **Eliminates the legal-courtesy ambiguity.** "Reimplementation from observation" is a defensible posture but invites comparison and confusion. An original IP is just an original IP.

- **Negative**
  - **Repo + directory rename is a one-time friction.** Git remote rename, directory rename, cross-repo documentation updates (shared-crates.md, MEMORY.md, dependent recipes if any). Cyrius package name in `cyrius.cyml` updates with the directory rename.
  - **Knife article retitles.** The previously-planned *"Braid in Cyrius: a homage to the sovereign stance, from a stack that shipped first"* becomes its own thing — likely an article *about* Brynn's Tale specifically, not about a Braid homage. Working-title slot in `agnosticos/docs/articles/_outlines.md` updates.
  - **Larger production scope.** A homage with a known shape is a smaller commitment than an original IP with original story, original art, original characters, original music, original soundtrack-licensing strategy, original marketing posture. Acknowledged; the design framework justifies the cost.
  - **Loses the "JBlow-on-JBlow" rhetorical move.** The previous framing carried a pointed argument (sovereign-language-shipped-before-Jai). That argument can still ship — as an article-only piece — without being yoked to the game's identity.

- **Neutral**
  - **Article-track separates from game-track.** The sovereign-language-vs-Jai argument can land as an article on its own merits; the game lands as a game on its own merits. Neither has to carry the other.
  - **Anniversary Edition contingency drops away.** ADR 0001's "if Blow ships an Anniversary Edition, we defer to it" clause becomes moot — *Brynn's Tale* is its own work and has no deference relationship to anyone else's title.
  - **Repo rename forces a clean cutover.** Old `cyrius-braid` references in sibling repos are a one-time sweep, not a permanent confusion.

## Alternatives considered

- **Keep the Braid-homage frame and ship the game as "cyrius-braid" with a different story underneath.** Rejected — the homage frame doesn't fit a story that has nothing to do with Braid. Identity-frame mismatch creates confusion in marketing, in audience expectation, and in the project's own self-understanding.
- **Ship two projects: a Braid homage AND an original Brynn's Tale.** Rejected on scope grounds. Two games is two productions; the design-framework conversation that landed produced one game's worth of clarity, not two.
- **Pause cyrius-braid indefinitely; revisit if Hellman or the rights situation changes.** Rejected — the design framework is too strong to sit on. Pausing forfeits the energy that produced it.
- **Ship the original IP under a brand-new repo and let cyrius-braid sit dormant.** Rejected — the scaffold work (deps, build manifest, doc structure, ADR registry) carries over cleanly. Renaming the existing repo is lower-friction than starting fresh.

## Related

- [ADR 0001](0001-reimplementation-from-observation.md) — *Superseded by this ADR.*
- [ADR 0002](0002-original-assets-in-the-spirit-of-the-original.md) — *Superseded by this ADR.*
- [ADR 0004](0004-two-perspective-diptych-structure.md) — Memento-form descent + forward-irreversible survival + NG+ as Act 3.
- [ADR 0005](0005-verb-sets-per-half.md) — Rewind / Bleed+irreversible / THEM full toolkit.
- [ADR 0006](0006-boss-tier-philosophy.md) — Soft-fail everyday + hard-fail bosses; what bosses are on each side.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — Die-to-merge, Phoenix-rebirth, rebis (alchemical wedding) ending, NG+ as rubedo.

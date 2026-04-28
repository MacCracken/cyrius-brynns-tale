# Design + Asset Creation

> Art direction, asset pipeline, music direction, and licensing standards for *Brynn's Tale*.

---

## Aesthetic targets

*Brynn's Tale* is **mythic-modern**: contemporary setting, mythic register, mechanic-as-narrative coupling on every visual choice. The art direction has to land both shoulders simultaneously — the *modern* register makes the stakes reachable; the *mythic* register earns the cosmic weight.

Per-act visual register:

- **Act 1 — Brynn's Tale (backward, rewind).** Reconstruction-with-seams. The world is *being remembered*, not lived; visual treatment leans painterly, dreamlike, with subtle uncanny edges. Rewinding is fluid; the world flows backward as memory.
- **Act 2 — The Husband's Tale (forward, irreversible + Bleed).** Photography-grounded contemporary realism for "real" scenes; the Bleed moments drift *uncanny* — painterly bleed-through, watercolor-edges, a moment from another time leaking into the frame. The aesthetic *shifts* when Bleed activates. The visual language and the mechanic are the same thing.
- **Act 3 — THEM (NG+, integrated being).** Both registers superimposed. Both figures phasing around the central body, or the body itself shifting to suggest both presences. Three perspectives in one body — his eyes, the shadow's eyes, her eyes.

The mythic register lands at specific moments — not as constant register but as earned crescendo:

- **Brynn's worlds' threshold-keepers** carry mythic-figure presence (the labyrinth, the path-keeper, the doppelgänger, the Eurydice-zone, the arrow). Visual design pushes archetype without naming it.
- **Yama-fight at end of Act 1** is overtly mythic — Death-as-character. Specific iconographic vocabulary to be established during scoping (not borrowed from any one tradition; multivalent enough that Egyptian, Greek, Vedic, Christian readers all see something familiar).
- **Phoenix-rebirth scene at end of Act 2** is the mythic apex of the work. Bespoke visual treatment. Fire, ash, three-way merger imagery. Original work specifically commissioned for this scene; the Tale's highest-stakes craft moment.
- **Shadow-of-both + Yama-for-real at Act 3 climax** is the alchemical *rubedo* — the philosopher's stone. Visual language signals cosmic recognition without explanation.

## What counts as an original asset

Every shipped asset — sprites, backgrounds, characters, UI, icons, music, sound effects — is one of:

- **Newly created for this project** — hand-painted digital work, vector-drawn, pixel-drawn, photographed-from-real-world and processed, originally composed and recorded music. Clear authorship trail.
- **Commissioned with clear license** — artist / composer retains credit; project has distribution rights; contract in `docs/design/commissions/`.
- **Public domain reference material** — classical paintings, CC0 texture packs, public-domain photography, public-domain field recordings. URL + license confirmation per asset in `assets/ATTRIBUTIONS.md`.
- **CC-BY licensed with attribution** — community art / music packs with clear license. Attribution lives with the asset.

## What does NOT count

- Anything extracted or derivable from any other game's binary, installer, or game files.
- Pixel-accurate recreations of any existing IP's compositions, silhouettes, or palette curves.
- ML-generated art trained on any specific artist's published work or any external IP.
- "Inspired by" assets that reference an existing IP closely enough that a reasonable player would associate the two.

The test: could the asset stand on its own in any other context? If yes, it's original. If it only makes sense as a copy of an existing asset, it's a derivation.

## Asset pipeline milestones

Aligned with the per-act roadmap ([`../development/roadmap.md`](../development/roadmap.md)):

- **Through Act 1 + Act 2 mechanics work**: gray-box / placeholder assets. Functional shapes, clear silhouettes, no aesthetic pretense. Ship-blocker only for gameplay gating, not art.
- **Art pass (post-mechanics-complete)**: systematic replacement of gray-box with stylized original work. Per-act art direction established; palette locked; character design final; Bleed visual register polished with final assets. Phoenix-rebirth scene gets its bespoke art treatment.
- **Music pass (post-art-pass)**: original score across the Tale; bespoke music for the Phoenix-rebirth scene specifically.

## Music direction

**Original score across all three acts.** The Tale's mythic apex (Phoenix-rebirth) earns bespoke commissioned music. Other scenes get original score from the same composer (or composer team) for tonal coherence.

**Slot-loading remains available as a player-facing option.** Players who want to layer their own ambient or replace specific tracks can do so via documented slot paths. The game ships its own audio; slot-loading is enrichment, not requirement.

Per the original-asset standard above: no ML-generated music. No external IP's tracks. No "inspired by" tracks that read as someone else's work.

## Art direction reference materials

Reference accumulates as the project grows — public-domain painting studies, color palette pulls, mythological iconography research (multivalent, cross-tradition), contemporary photography for the modern-register baseline. Lands here with attribution and source URLs as it accumulates. Currently empty; populate during art-pass scoping.

## Commissioning

If budget permits commissioning artists / composers:

- Commission scope and contract templates live at `docs/design/commissions/` (not yet populated).
- Artist / composer retains credit; project has distribution rights for the game + related promotional materials; original source files (Procreate / Photoshop / DAW project files / etc.) delivered to project at contract close.
- No work-for-hire language that strips moral rights to display the work in their portfolio.
- Compensation transparent and public where the artist / composer consents.
- Phoenix-rebirth scene + cover art are the highest-priority commissions if budget appears.

## Per-world / per-boss design notes

As implementation begins, world-by-world and boss-by-boss design notes accumulate in `docs/design/worlds/` and `docs/design/bosses/` respectively. Each gets a short numbered note covering: visual register, key compositions, character art needs, music needs, mechanic-narrative coupling specifics. Not in scope until the art-pass milestone.

# 0002 — Original assets in the spirit of the original

**Status**: Superseded by [ADR 0003](0003-pivot-to-original-mythic-modern-ip.md)
**Date**: 2026-04-23
**Superseded**: 2026-04-26 — project pivoted to original IP "*Brynn's Tale*"; with no Braid in the build at all, the asset-stance-toward-Braid is moot. The broader principle (original art only; no ripping; no ML-trained-on-someone-else's-art) carries forward to all external IP. The slot-loaded soundtrack mechanic survives only as one option among many — a project with original characters can ship its own music. Retained as historical record.

## Context

[ADR 0001](0001-reimplementation-from-observation.md) committed cyrius-braid to rebuilding mechanics from public documented sources, without touching the original binary. That ADR deliberately scoped *mechanics*, not *assets*. This ADR closes the asset gap.

Braid's aesthetic is specific and recognizable: David Hellman's painterly / impressionist 2D art, Magnus Pålsson's score plus licensed tracks from Shira Kammen. Those assets are not the rebuild's to ship, and ripping them from the original binary contradicts ADR 0001's stance on how sovereignty extends to the build process.

But "no assets" isn't a shippable answer. The rebuild needs some asset strategy.

Three paths were available:

1. **Rip / port the original assets** — contradicts ADR 0001 and is commercially disrespectful.
2. **Ship with no art / silent** — functional but strips the homage of any meaning.
3. **Create original assets in the spirit of the originals** — preserves the homage register without appropriating.

## Decision

**Original assets, impressionist-spirit, attribution-clean.** Every shipped asset — sprites, backgrounds, UI, icons, sound effects — is either newly created for this project, commissioned with clear license, or drawn from public-domain / CC-BY reference material. No asset is extracted from the original binary, recreated pixel-identical to the original, or produced by ML-training on the original's assets.

**Soundtrack is slot-loaded, not bundled.** The score file path is configurable via `~/.cyrius-braid/music/<track>.ogg`; if absent, the game plays silent. Users who own the original soundtrack provide their own files. We do not ship Magnus Pålsson's score, the Shira Kammen licensed tracks, or any substitute-pretending-to-be-them.

**Concept-art reference is fine; pixel-matching isn't.** Hellman's published concept art is public reference material. Matching its *spirit* (watercolor / impressionist 2D, warm palette, hand-painted backgrounds) is the goal. Matching specific compositions, character silhouettes, or color curves pixel-accurately is not — that slides into asset derivation.

**Runtime / platform info is fair game.** Knowing Braid targeted DirectX 9 + VC++ 2008 runtime on Windows, OpenGL 2.1 on Mac / Linux — that's public documentation (Blow has discussed it at GDC, in interviews, in publicly-distributed redistributable packaging). Using that info to choose the Cyrius rebuild's capability baseline is a normal engineering decision, not reverse-engineering. The line is at *Braid's own code*, not at *what runtime Braid assumed*.

Scope of this decision:

- **In**: original art in the spirit of the original's aesthetic; public-domain / CC-BY reference material; commissioned work with clear license; procedurally-generated art; placeholder / gray-box for pre-M5 builds; slot-loaded user-provided soundtrack.
- **Out**: ripped assets of any kind; ML models trained on the original's art or music; pixel-accurate recreations; pretending-to-be-the-original audio substitutes; soundtrack bundling.

## Consequences

- **Positive**
  - The homage posture stays clean. Every shipped asset is defensible on its own terms.
  - The rebuild can accept community art contributions under the same standard (original / licensed-reference-material / commissioned).
  - Commissioning art — if budget permits — supports working artists, which is a better homage to Hellman's craft than copying him would be.
- **Negative**
  - Art production is slow. Gray-box → stylized will take longer than asset-ripping would.
  - The *feel* of the original leans heavily on Hellman's specific hand. An original-art-in-spirit approach won't match that feel exactly; we lose some fidelity in exchange for keeping the stance clean.
  - Silent-by-default soundtrack is jarring for new players who don't know to slot-load their own files.
- **Neutral**
  - `docs/design/` becomes a real directory — art direction notes, palette references, public-domain source links, commission scope docs if applicable.
  - The asset pipeline becomes its own milestone (M5 in the roadmap) with its own playtest-validation approach.

## Alternatives considered

- **Procedurally-generated art in a Braid-reminiscent style.** Tempting because it sidesteps asset-ripping entirely. Rejected as the primary path — procedural art in 2026 reads as programmer-art regardless of quality. Fine as a supplement (generated particles, foliage detail) layered over original illustrated assets.
- **Commission a single artist to produce everything.** Expensive, slower, but produces the strongest aesthetic coherence. Accepted as *viable if budget appears* — not gated on, but welcomed.
- **Accept a Creative Commons art pack from community contributors.** Viable; needs license audit per contribution. Lower quality bar is the risk; upside is faster + community-rooted.
- **Ship placeholder forever.** Abandons the homage posture. Rejected.
- **ML-generate the art by training on Hellman's published work.** Rejected — contradicts the sovereignty stance (feeding someone's art to ML is a derivation pipeline) and would likely violate Hellman's moral rights even if statutory copyright claims were unclear.

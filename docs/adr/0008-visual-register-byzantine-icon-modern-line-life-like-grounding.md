# 0008 — Visual register: Byzantine icon + modern line + life-like grounding

**Status**: Accepted
**Date**: 2026-04-27

## Context

[ADR 0003](0003-pivot-to-original-mythic-modern-ip.md) committed *Brynn's Tale* to the **mythic-modern register** as the bridge between mythic stakes and contemporary setting. [ADR 0004](0004-two-perspective-diptych-structure.md) established that visual register varies per act (three implementation paths). [ADR 0005](0005-verb-sets-per-half.md) coupled Bleed's mechanic to a painterly-bleed-through visual treatment. None of these locked in a unifying aesthetic frame.

The design conversation produced a specific aesthetic decision that resolves "mythic-modern" into legible visual language: **Byzantine icon + modern line + pastel protagonists / hard-saturated antagonists + life-like grounding for natural elements (animals, metals, materials).** The protagonists live in the iconographic register because they're characters in a myth. Animals, metals, and materials live in the life-like register because they're *witnesses from outside the myth* — the player's reality-anchor in a stylized world. Same paint language across both, different fidelity: forms-and-motion of the natural-world elements are taken from observation; forms-and-motion of the human characters are taken from the icon tradition.

This is the same move *Wolfwalkers* and *Song of the Sea* (Cartoon Saloon) make: stylized humans, life-like natural elements. The contrast is part of why those works feel sacred — the world has weight the characters don't, and the characters earn that weight through the journey. *Brynn's Tale* uses the same playbook with a Byzantine-icon top layer.

## Decision

### Framework, four pieces

#### 1. Byzantine icon + modern line

- **Iconographic conventions** for human figures and divine encounters: hieratic poses (front-facing, symmetric where it serves), flat space, no shadows, gold-leaf halos *only* for sacred figures, layered planes like a paper diorama. **Skip literal Byzantine reverse perspective in a platformer** — it fights parallax. Steal the *flatness* (no cast shadows, layered planes), keep camera-space modern.
- **Modern line aesthetic** over the icon foundation: clean, confident, contemporary linework — not the heavy variable-weight medieval ink. The icon is the *grammar*; the line is the *voice*.
- **Closest existing reference**: Cartoon Saloon (*Wolfwalkers*, *Song of the Sea*). The differentiator is the allegiance-based color split below — they unify palettes per scene; we split by allegiance.

#### 2. Pastel protagonists / hard-saturated antagonists

- **Pastel palette for protagonists** (Brynn, the husband, allies, civilians).
- **Hard-saturated colors for enemies** — the threat register. Enemy reads-as-threat without UI cues; eye knows danger by chroma.
- **The split is also a storytelling lever, not just a palette decision.** Corruption = palette shift toward saturation; redemption = shift back toward pastel. The visual language carries plot beats for free. A protagonist whose palette is pulling saturated is being seen mid-corruption; an enemy with pastel veins is partially redeemable. Bake this as a *system*, not a paint job.

#### 3. Life-like grounding for natural elements

- **Animals, metals, materials, and natural elements** (water, fire, weather, plant life) are rendered with **behavioral and proportional truth** — taken from observation, not from icon tradition. Real anatomy, real motion, real material physics.
- **Life-like ≠ photoreal.** Photoreal-on-stylized is uncanny. The natural elements are painted in the *same brush language* as the rest of the world — illuminated-manuscript brushwork, observer's eye for *form and motion*, not photographic texture.
- The natural-element register is the **player's reality-anchor**. Stylized world, real bird, real metal. When a turtle dove arrives in a personal-story beat ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)), it's the only thing in the frame that exists in the player's reality register. That's why the iconography lands — the dove is real in a way the figures aren't.
- **Materials anchor the iconographic world to physical truth.** Gold reflects like real gold (catches light, has weight). Bronze patinas like real bronze (orange-brown when polished, verdigris when ancient). Copper oxidizes like real copper. A gold relic in a stylized world that *itself* looks stylized-yellow reads as decoration. A gold relic that catches light like actual gold reads as *holy*. See [ADR 0009](0009-metal-hierarchy-composite-weapon.md) for the metal hierarchy that makes this load-bearing.

#### 4. Per-act register variations (framework only; specifics are design-doc territory)

This ADR sets the **frame**; per-act specifics live in `docs/design/visual/` as they're authored. Established framework constraints:

- **Brynn's Act 1 (backward narrative)**: pastel-strong, but the palette *brightens and warms* as the player moves chronologically backward — descent toward the meeting recovers color. Mythically: descent toward source = recovery of warmth. The latest-in-time world (day of his death, played first) is the most muted; the earliest-in-time world (the meeting, played last) is the fullest in chroma. Inverts the "color drains as story progresses" cliché.
- **Husband's Act 2 (forward narrative + Bleed)**: more desaturated overall — grief-tinting. Bleed-moments overlay painterly translucency from past memories ([ADR 0005](0005-verb-sets-per-half.md) already locks the Bleed-couple). The visual language and the mechanic are the same thing; this ADR doesn't override it.
- **THEM's Act 3 (NG+ retrace)**: integrated register. Both palette-states present and layered. Per-frame composition shows both Brynn's-side warmth and husband's-side grief-tinting in the same image — visible integration. NG+ also activates the [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) dove-pair-revelation rule.

#### 5. The antagonist's domain (Yama's territory) inverts the framework

- **Hard-saturated palette concentrated**, no pastel relief, no life-like natural-element ambient. Animals are *defaced static iconography* — carved with chipped wings, mosaics with dove-tiles pried out. **No living animals at all.** No metal patinas in working state — bronze is only verdigris (ancient/abandoned). No fresh oud-burning, no warm light.
- **Iconography stripped to corrupted form.** Halos broken or absent on figures that should bear them. Reverse perspective only used here, where it *should* feel wrong.
- The framework's elements aren't replaced — they're *removed* or *broken*. Presence-by-absence, the same logic [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) applies to the dove behavior cycle and [ADR 0011](0011-musical-cue-grammar.md) applies to the iso-polyphonic underbed.

### Scope of this ADR

- **In**: Byzantine-icon-with-modern-line foundation; pastel/hard-saturated allegiance-color split *as a storytelling system*, not just palette; life-like grounding for natural elements as reality-anchor; framework constraints for per-act register variation; antagonist domain inversion principle.
- **Out**: per-world palette specifics (`docs/design/visual/per-world.md` as worlds are authored); per-character design (`docs/design/visual/characters/`); Bleed visual coupling specifics ([ADR 0005](0005-verb-sets-per-half.md) holds; this ADR doesn't override); the metal-as-iconographic-vocabulary specifics ([ADR 0009](0009-metal-hierarchy-composite-weapon.md)); dove-iconography rules ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)).

## Consequences

- **Positive**
  - **Mythic-modern resolved into legible visual grammar.** "Mythic-modern" was a register stance; now it has a paint language. Future design and production work has a clear framework instead of repeated invention.
  - **Allegiance-as-color is a free storytelling system.** Once the player learns the rule, every frame carries plot information. Corruption arcs read visually. Redemption arcs read visually. No UI required.
  - **Life-like grounding gives the iconography its weight.** Without real birds, real metals, real fire, the stylized humans float. With them, the icon-figures stand on something. Cartoon Saloon's playbook applied to a game.
  - **Antagonist domain has automatic visual identity.** "Subtract the framework" is a stronger rule than "design a different framework for the villain's space." Players feel something missing without naming it; the absence of pastel/life-like/iso-polyphony reads as wrongness directly.

- **Negative**
  - **Three per-act registers is real production cost.** [ADR 0004](0004-two-perspective-diptych-structure.md) already flagged this; this ADR makes the three registers concrete (which makes the cost concrete). Mitigated by NG+ reusing geometry and by per-act registers being *layered modifications* of one base framework rather than three independent visual languages.
  - **Life-like-not-photoreal is a thin line.** Crossing it gives uncanny-valley natural elements; missing it gives stylized fakeness that breaks the reality-anchor. Painterly observation requires real reference work — actual turtle dove footage, actual oud-wood photography, actual metal-reflectance studies. This is a research dependency, not just a style choice.
  - **Reference proximity to Cartoon Saloon is unavoidable.** *Wolfwalkers* / *Song of the Sea* live in adjacent visual territory. The differentiation has to come from the Byzantine-icon top layer, the allegiance-color split, and the metal/dove iconography systems doing work Cartoon Saloon doesn't do. Stated openly here so future production decisions defend the differentiation rather than drift toward homage.
  - **The pastel-protagonist rule is in tension with grief-saturation in Act 2.** The husband's act needs to *feel* grief-tinted, but he's still a protagonist. Resolution: pastel as *base palette*, grief-tint as *processing layer*, both true at once. The husband isn't unsaturated — he's pastel-under-grief. Worth flagging because it's a non-trivial reconciliation that Bleed-coupling has to honor.

- **Neutral**
  - **`docs/design/visual/` becomes a real subdirectory.** Per-world palette charts, per-character art bibles, the antagonist-domain breakdown each get their own design doc.
  - **Reference research becomes its own work item.** Turtle dove footage, agarwood/oud photography, metal-reflectance studies, Byzantine-icon corpus, Cartoon Saloon analysis. Lands as a `docs/design/visual/references.md` index when art-pass milestone work begins.
  - **Color-state machine becomes architecture.** "Saturation is plot" requires a per-character-and-per-enemy color-state value that travels through the renderer. Documented when implementation begins.

## Alternatives considered

- **Pure Byzantine icon (no modern line).** Rejected — too distant from the modern-setting half of mythic-modern. The icon is the grammar; the line keeps it contemporary.
- **Pure modern aesthetic (skip the Byzantine).** Rejected — the mythic register has nowhere to live visually. Mythic-modern has to be visible in the paint, not just narrated.
- **Unified palette per scene** (Cartoon Saloon's exact playbook). Rejected — loses the allegiance-color storytelling system. Same family of move; this work earns its place by doing the per-allegiance split.
- **Photoreal natural elements** (animals, metals, materials at film-level fidelity). Rejected — uncanny-valley risk in a stylized world; production cost grossly out of scale. Life-like-not-photoreal is the right line.
- **Stylized natural elements** (icon-style turtle doves, gold rendered as flat yellow). Rejected — collapses the reality-anchor function. The iconography needs real birds to stand against; if everything is stylized, nothing carries weight differently.
- **Per-act independent visual frameworks** (three completely separate art directions). Rejected — production cost too high; loses the unifying frame that makes the diptych legible as one work. Layered modifications of one base framework is the right shape.
- **Antagonist domain with its own positive visual framework** (its own palette, its own style). Rejected — "subtract the framework" is stronger. The villain's space reads as wrong by absence of what the rest of the world has, which is harder to design but lands deeper.

## Related

- [ADR 0003](0003-pivot-to-original-mythic-modern-ip.md) — mythic-modern register stance.
- [ADR 0004](0004-two-perspective-diptych-structure.md) — per-act variation acknowledged.
- [ADR 0005](0005-verb-sets-per-half.md) — Bleed visual coupling (this ADR honors, doesn't override).
- [ADR 0009](0009-metal-hierarchy-composite-weapon.md) — metal hierarchy as iconographic vocabulary.
- [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) — dove iconography (life-like grounding's most charged use).
- [ADR 0011](0011-musical-cue-grammar.md) — musical cue grammar (audio-side counterpart to this ADR's visual framework).

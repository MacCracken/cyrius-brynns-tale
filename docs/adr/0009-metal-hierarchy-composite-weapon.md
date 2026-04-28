# 0009 — Metal hierarchy as iconographic vocabulary, and the composite weapon

**Status**: Accepted
**Date**: 2026-04-27

## Context

[ADR 0008](0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md) established life-like grounding for materials — gold reflects like real gold, bronze patinas like real bronze. This ADR sets the **semantic system** the materials carry: which metal means what, and how their combinations encode story.

The design conversation produced a complete five-pole alchemical-register system, mapped onto materials the player encounters across the game. Each metal carries a specific meaning; combinations are compositional; one named composite artifact emerges as the iconographic instantiation of THEM's verb-integration.

A separate constraint shapes the artifact specifically: [ADR 0005](0005-verb-sets-per-half.md) locks "no combat verb in everyday play" and "combat-as-such enters only at boss tier, and even there it's mythic-confrontation, not violence-as-exchange." So the **composite weapon is not a damage tier or stat upgrade.** It is an iconographic / ritual artifact — the visible form of what THEM brought to the cosmic test. The metals on it visualize the *verbs*, glowing per active verb during the Yama-fight ([ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)).

## Decision

### Metal hierarchy — five poles + one upgrade tier

The system is **complete** at five metals (each filling a distinct functional register) plus one optional upgrade tier within the iron register. No sixth metal class. Materials outside this list (stone, wood, organic) sit outside the alchemical system and read as filler/setting.

| Metal | Register | Temperature | Alchemical stage |
|---|---|---|---|
| **Gold** | sacred origin | warm | citrinitas |
| **Bronze** | armor / mortal warrior | warm | — |
| **Copper** | currency / mortal economy | warm | — |
| **Iron** | weapons / mortal violence | cold | nigredo |
| **Silver** | magical items / supernatural | cold | albedo |
| **Steel** *(optional)* | refined iron / late-game upgrade tier | cold | — |

Three warm metals (the body of mortal life and the divine touch on it: worn, traded, gifted). Two cold metals (the tools that change the world: kill, enchant). The cold/warm split is itself a visual grammar the player can internalize without being told.

### Per-metal rules

#### Gold = sacred origin

The single most-protected rule in the system. **Gold means: how you got it determines what it is.**

- **Divine gift, divine forging, or divine origin only.** Hermes' sandals, Achilles' shield inlay, the Golden Fleece. Crafted/bought/looted gold does not exist in this world.
- **No gold currency.** No gold-tier upgrade at any merchant. No gold loot in chests. The gold contract holds only because the only way to acquire gold is to *receive it from above*.
- **Gold-veined enemies are sacred-corrupted, not mortal.** A boss with gold veining is a fallen god / sacred-corrupted entity, not a regular enemy with chrome. Different stakes — possibly redeemable, possibly only resolvable by *restoration* not destruction.
- **Gold acquisition events are story beats, not progression beats.** Each gold piece is named, mythic, plot-bearing. Across the entire game, the player should accumulate ~3–5 gold-class objects (the relics that gate the SMB3-overworld-style act 1 worlds; the gold inlay layer of the composite weapon; possibly one or two more). If a sixth shows up, the design has drifted.
- **Audio reinforces:** gold *rings* divine. Different sound signature from copper *clinks* and bronze *thunks*.

#### Bronze = armor / mortal warrior

- **Bronze Age warrior register.** Mythically and historically exact: Achilles, Hector, the Argonauts (all bronze panoply, in pursuit of the Golden Fleece). Inheriting that whole stratum for free.
- **Bronze accents = warrior-class read.** Pastel protagonist with no bronze = civilian/vulnerable. With bronze pauldrons + greaves = equipped, in their quest-state. UI-free progression marker.
- **Patina state carries meaning:**
  - *Polished orange-brown bronze* = active, in use, recent.
  - *Verdigris green bronze* = ancient, abandoned, old-gods register, possibly Yama's-territory iconography.
- **Disambiguation from copper is contextual:** same warm-brown family, but bronze lives on bodies; copper lives in purses and piles.

#### Copper = currency / mortal economy

- **Byzantine *follis* register.** Historically grounded: Byzantine economy ran exactly this way (copper *follis* for daily trade, gold *solidus* for imperial/sacred). Recovered, not invented.
- **Patina aesthetic.** Warm browns and verdigris green. Sits middle-register between pastels and hard-saturated colors without competing for read.
- **Wealth without sacrilege.** Rich merchants, royal treasuries, dragon hoards — all copper-class. Mortal abundance has its own metal; the gold contract stays intact.

#### Iron = weapons / mortal violence

- **Cold register, mortal violence.** Bites mortal enemies. Folkloric: cold iron breaks fairy enchantments and severs glamours.
- **Bows themselves are wood/horn/sinew (organic, outside the metal system).** Iron arrowheads = mortal arrows. Stone sling-bullets sit outside the system, fine for filler.

#### Silver = magical items / supernatural

- **Lunar / mirror / mercury register.** Channels enchantment, holds spells, kills supernatural creatures. Functional class, not weapon class.
- **NO silver weapons.** No silver daggers, no silver bullets — that breaks the rule. Folkloric "silver weapon" archetypes resolve as **iron weapons with silver-inlaid patterns** (the iron does the cutting; the silver is the enchantment worked into it; the *combination* is what bites the supernatural).
- **No firearms / no bullets.** The era stays mythic. The functional analog of "magic bullet" is a **conjured silver projectile cast from a silver focus** (wand, sling, mirror, talisman) — projectile is *expended in the casting*, an expensive small spell. Apollo's silver arrows (Iliad Book 1, the plague-bow) are the canonical mythic precedent.

#### Steel = refined iron / optional upgrade tier

- **Late-game progression axis within the weapon tier, not a metaphysical addition.** Iron Age beats Bronze Age beats Stone Age — historical layer inheriting itself.
- **Stays in iron family.** Steel is iron's high-end form. Steel kills mortal enemies *better*; it does *not* suddenly bite supernatural enemies. Steel-with-silver-inlay is the late-game form of the anti-supernatural weapon.
- **Visual disambiguation from silver:** sharper grey, possibly with pattern-welded Damascus marbling. Silver = warmer-grey, lunar-charged. If a player can't tell them apart at a glance, it's a paint problem, not a system problem.
- **Bank as "if needed."** If iron-tier never feels thin in late-game pacing, steel never has to enter.

### Combinatorics — how the metals compose

- **Iron blade with silver inlay** = enchanted weapon that bites the supernatural.
- **Bronze armor with silver wards** = enchanted protection.
- **Iron arrowhead with silver inlay** = anti-fey/anti-supernatural arrow.
- **Steel blade with silver inlay** = late-game anti-supernatural weapon.
- **Bronze with gold trim** = blessed warrior gear (divine touch on mortal armor — Achilles' shield exactly).
- **Gold sandals with silver lacing** = divine-gifted magical item (origin + workings, both signed).

The grammar holds across every combination: **metals declare both origin and function; combinations are sentences in the grammar.**

### The composite weapon — iconographic instantiation of THEM's verb-integration

Singular named blade. The game IS its forging. Each metal layer corresponds to one of THEM's verbs ([ADR 0005](0005-verb-sets-per-half.md)):

| Layer | Metal | Verb | Alchemical stage |
|---|---|---|---|
| **Body** | steel (or iron, if steel is held back) | irreversible-forward (the husband's discipline; mortal body-grammar) | nigredo |
| **Inlay 1** | silver | Bleed (the husband's witnessing; supernatural permeability of past) | albedo |
| **Inlay 2** | gold | rewind (Brynn's intervention; sacred reaching-back) | citrinitas |

The weapon is not a damage tier. It is the **visible form of what THEM brought to the Yama-test** ([ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)). It is the proof, made physical, that the verbs have been integrated.

#### How the weapon participates in the Act 3 climax fight

- **Metals glow per active verb.** Steel-glow when irreversible-forward fires (a present choice locks). Silver-glow when Bleed activates (witness past). Gold-glow when rewind triggers. **The weapon visualizes the verb-state** for the player and for Yama-as-cosmic-observer, who is *testing the integration* (per [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md), Yama observes phase 1 → joins phase 2 → fuses with shadow-of-both phase 3).
- **The emergent unified verb** ([ADR 0005](0005-verb-sets-per-half.md), held open as design space) **lights the weapon in all three colors at once** — the moment THEM does what the corrupted-fusion mechanically cannot. That tri-color instant is the climactic image.
- **The weapon does not damage Yama.** The fight resolves through verb-composition, not through chip-damage. The weapon is the visible vector through which the verbs fire — its metals catch light when each verb does work — and the win condition is the player demonstrating the marriage by combining verbs in ways only the integrated being can. Yama's "verification" is recognition of the proof, not defeat by the artifact.

### The forge IS the threshold — Act 3 climax compression

- The Act 3 NG+ climax is one continuous sequence: **gold-inlay-completion + dashuri integration ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)) + threshold-step into the Yama confrontation**, with no transition cutscene, no travel, no "now journey to the boss."
- Sequence: hammer-stroke sets the gold inlay → the dashuri stone integrates ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)) → doves alight in pair on the lintel ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)) → THEM turns → door opens → step through.
- **Mythically grounded.** The hero who has just received the divine gift turns immediately to face the final foe is one of the oldest beats in the tradition: Beowulf with Hrunting, Arthur with Excalibur, Perseus with the harpe and mirror-shield. Hephaestus' forge is on Olympus among the gods; the smithy lives at the heart of the temple. THEM doesn't carry the finished weapon anywhere. Hammer-stroke and door-opening are the same threshold.
- **One frame the entire game must nail.** All systems collapse into this single sequence — metal hierarchy, dove iconography ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)), audio rule ([ADR 0011](0011-musical-cue-grammar.md)), visual register ([ADR 0008](0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md)), verb composition ([ADR 0005](0005-verb-sets-per-half.md)). The "calm before the storm" beat lives in one breath-length of stillness *between* hammer-stroke and door-opening.

### Yama's relationship to the metal system — "binder"

Sanskrit etymology of *Yama* carries two meanings: *twin* (Yama has a twin sister, Yami) and *binder* (derived from *yam*, "to restrain"). Both are now load-bearing for this work. *Twin* is in [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md). *Binder* is here:

- **Yama binds souls.** The composite weapon has to *break what Yama binds*, which is why the gold inlay is structurally necessary: without divine sanction, you cannot break a divine binding. The metal hierarchy and the Yama figure map onto each other with no slack — *each metal answers a layer of what Yama is doing*.
- **Yama-blooded lieutenants** (corrupted servants under Yama's binding) need only steel + silver to put down. That gives Act 3 a mid-tier enemy class — supernatural-mortal hybrid, no divine register required — and reserves the full composite for Yama himself. If every Yama-aligned enemy required all three metals, the gold contract above would thin within Act 3.
- **"Yara" was the same figure surfacing through a different cultural register in design conversation.** Albanian/Slavic/Indic phonetic drift toward the same archetypal figure. Cognate set: Hades (Greek), Ymir (Norse), Remus / Dis Pater / Pluto (Roman), Osiris / Sokar (Egyptian), Thongalel (Manipuri), Yarila/Jarilo (Slavic, death-rebirth twin), Iara (Brazilian). The figure is named in many traditions because the figure is *real* in human experience. Project canon is **Yama**, matching [ADR 0006](0006-boss-tier-philosophy.md) and [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md).

### Scope of this ADR

- **In**: complete metal-hierarchy semantics; combinatoric grammar; the composite weapon as iconographic instantiation of verb-integration; Yama-binder relationship to the metal system; the forge-IS-the-threshold Act 3 climax compression.
- **Out**: per-relic design (`docs/design/relics/`); per-world relic placement (the gold relics that gate the SMB3-style act 1 worlds — that's level/world design); per-frame VFX for verb-glow on the weapon (`docs/design/vfx/`); the dashuri-stone-specific rules ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)); the emergent unified verb's specific shape ([ADR 0005](0005-verb-sets-per-half.md), already held as design space).

## Consequences

- **Positive**
  - **Metals are a complete grammar.** Five poles, one optional upgrade. Every material the player encounters in the world declares both origin and function; combinations are sentences. No cargo-cult fantasy "rare metal tier 7." The system says what it means.
  - **The composite weapon doesn't break the no-combat-in-everyday-play rule.** It's an iconographic / ritual artifact, not a damage upgrade. It carries narrative weight without violating [ADR 0005](0005-verb-sets-per-half.md). Weapon-as-visible-verb-state is also a real innovation in player-side feedback for verb-composition mechanics.
  - **Yama's two etymological meanings (twin + binder) become load-bearing.** The work named its antagonist with the figure baked in. Twin = the rebis image at the antagonist's level. Binder = the function the metal hierarchy answers. Trans-cultural cognate stratum supports the mythic-modern crossings.
  - **Forge-IS-threshold compresses two climaxes into one frame.** Production focus is sharper: one set-piece sequence to nail rather than two scenes to land separately. All design systems collapse into that frame.
  - **Wealth without sacrilege.** Copper-as-currency means treasure can be visually rich without ever stealing focus from a gold relic in the same scene. The gold contract holds even in dragon-hoard scenes.

- **Negative**
  - **The gold contract is brittle.** Five gold-class items across the whole game is a tight budget. Every "we should add a sixth" thought needs to be checked against what would actually thin in the system. Easy to drift; hard to hold.
  - **Player education on weapon-doesn't-damage-the-boss is real work.** Players will reach for "hit Yama with the weapon." The fight has to teach by demonstration: verb fires → metal glows → Yama's reaction reads as recognition, not damage. Telegraphing without spoiling.
  - **Steel-vs-silver disambiguation is ongoing visual work.** Same cold-grey family. If a player can't tell them apart, the metal system fails at point-of-confusion. Solvable with paint discipline (sharper edge / Damascus pattern for steel; lunar-warmth / iridescence for silver) but it's a discipline, not a free property.
  - **No firearms is a hard genre constraint.** Players who want gun mechanics aren't this game's audience. Stated openly so production decisions don't drift toward "but what if there's a magic crossbow that's basically a gun." The conjured silver projectile is the only ranged-magical mechanic.

- **Neutral**
  - **`docs/design/relics/` becomes a real subdirectory.** Each gold-class object (the act 1 world-gate relics, the gold inlay, possibly one or two more) gets a design doc with origin-myth, recovery-event, and sacred-meaning fields.
  - **VFX architecture for verb-glow on weapon.** Per-metal-layer glow timing tied to verb-state machine. Documented in `docs/architecture/` when the Act 3 implementation begins.
  - **Audio signature per metal.** Gold rings, copper clinks, bronze thunks, iron rasps, silver chimes, steel sings. Foley reference list lands in `docs/design/audio/metals.md` with the music-pass milestone.
  - **The composite weapon needs a name.** Not in this ADR; lands as a design decision when Act 3 narrative writing begins. Possibility space: an Albanian, Sanskrit, or Greek name — all live within the project's etymological register, all carry weight.

## Alternatives considered

- **Flat metal system (gold = "shiny good thing," bronze = "warrior thing").** Rejected — loses the divine-origin rule that makes gold mean anything. Without "received from above only," gold is just yellow.
- **More than five metals (add platinum, lead, mercury, tin, etc.).** Rejected — five poles is *complete*. Each additional metal would either duplicate a register or split a register into less-meaningful sub-categories. Steel is an upgrade *within* the iron register, not a sixth pole.
- **Composite weapon as a damage-tier upgrade.** Rejected — violates [ADR 0005](0005-verb-sets-per-half.md) hard. Weapon as iconographic instantiation of verb-integration is the only frame that respects the no-everyday-combat rule and gives the artifact real narrative weight.
- **Metals don't glow during Yama fight; they're purely cosmetic.** Rejected — the weapon-as-visible-verb-state is the player-side feedback that tells the player why their verb-composition succeeded. Without per-metal glow, the integration moment is abstract.
- **Weapon damages Yama directly.** Rejected — [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) frames the fight as cosmic verification through verb-composition, not chip-damage. Weapon is vector, not cudgel.
- **No composite weapon at all; THEM faces Yama unarmed.** Considered. Rejected — leaves the metal system without its capstone, and removes the iconographic artifact that makes the integration *visible*. The work earns its alchemical resolution by *showing* the integration in metal as well as in motion.
- **Silver weapons (silver dagger, silver bullet) as a fourth weapon class.** Rejected — collapses the no-silver-weapons rule. Iron-with-silver-inlay does the work folklorically AND preserves the rule that silver is functional/magical, not violent.
- **Firearms / bullets in any form.** Rejected — anachronism, breaks the mythic register. Conjured silver projectile is the only ranged magical mechanic.
- **Yama as separate from the metal system.** Rejected — the etymology (binder) maps onto the metal hierarchy with no slack. The system answers what Yama does. Decoupling them gives up structural unity.
- **Use "Yara" as canonical name** (the design-conversation phonetic drift). Rejected — [ADR 0006](0006-boss-tier-philosophy.md) and [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) are written with Yama. The drift is acknowledged in this ADR as the same figure surfacing through a different cultural register; canon stays Yama, with the Sanskrit etymology now load-bearing.

## Related

- [ADR 0005](0005-verb-sets-per-half.md) — verb sets that the composite weapon visualizes; no-combat-in-everyday-play rule that makes the weapon iconographic.
- [ADR 0006](0006-boss-tier-philosophy.md) — Yama as Act 3 cosmic-test boss.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — Phoenix-rebirth, rebis, Yama-fight structure, rubedo win condition, Yama-twin etymology.
- [ADR 0008](0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md) — life-like grounding for materials (gold reflects like real gold, etc.).
- [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) — dashuri stone (the rubedo stone integrated alongside the gold inlay at the forge); dove pair-revelation at the threshold frame.
- [ADR 0011](0011-musical-cue-grammar.md) — audio-side counterpart; metal-glow synchronizes with held-resolution at the rubedo frame.

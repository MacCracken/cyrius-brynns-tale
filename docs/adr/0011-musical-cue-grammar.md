# 0011 — Musical cue grammar: iso-polyphony, modal coding, withheld cadence

**Status**: Accepted
**Date**: 2026-04-27

## Context

[ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) committed to original score work for the Phoenix-rebirth scene specifically — "the Tale's mythic apex earns bespoke music." That ADR named the *necessity* of music for one set-piece moment but left the **grammar** of the score open: when does music play, what does it sound like, what's its structural relationship to the gameplay?

The design conversation produced a musical framework that mirrors the audio discipline of [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) (silent doves, held coo) at the score level: most of the game stays sparse and ambient; specific cues mark specific things; the *biggest* musical statement is held for the climax. Same compositional move at score-level. The result is a unified audio architecture where the score and the diegetic audio design *both* withhold and *both* release at the same frame.

The framework also draws on a specific cultural-musical lineage that the project is already sitting inside: **Albanian iso-polyphony, Persian / Ottoman / Arabic *maqam* modes, the lute-family stringed instruments (oud / lyra / sitar / *çiftelia* / *kamanche* / *lahuta*), and the Bektashi Sufi musical tradition that connects the Balkans to Persia.** These aren't ornamental world-music borrowings — they're the *living musical grammar* of the cultural strata the work emerged from (see [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) on dashuri's lineage).

## Decision

### Iso-polyphonic ground state — held drone underneath everything

- **Ambient gameplay carries an iso-polyphonic underbed:** sustained low drone tone(s), with occasional voice or instrument rising above. Albanian iso-polyphony (the south's UNESCO-recognized vocal tradition) is the structural reference: held drone, single rising voice, sometimes a second voice that joins or counterpoints. The *grammar* of the held tone underneath, rising voice above.
- **The drone is *unresolved* the entire game.** Held, never cadencing. The player has been inside an unresolved harmonic field for 30+ hours. They aren't told this; they feel it as the world's tonal default.
- **The drone is the score-level analog of the silent dove cycle in [ADR 0010](0010-dashuri-dove-iconography-final-coo.md).** Both are "this thing has been here all along, doing quiet work, waiting for release." The audio-design and the score *both* withhold what they will *both* release at the same frame.
- **Real-world structural reference — the sitar's *chikari* strings.** Drone strings running underneath the melodic strings. The instrument itself encodes iso-polyphony. The Cretan *lyra* does the same with bowed drone strings beneath the singing melody string. The *grammar of held-tone-with-rising-voice* is built into the instrumental family the score draws from. The score isn't *imitating* iso-polyphony — it's playing instruments that *evolved to play it*.

### Modal coding per character — *hijaz, rast, hijaz-corrupted*

The Ottoman / Persian / Arabic **maqam** system carries each character's mythic position. Modes are not exotic ornamentation — they are *the* sound of love-as-yearning, of grounded-mortal-life, of corrupted-devotion across the entire Mediterranean-Persian belt. Albanian folk inherits these modes through Ottoman cultural transmission.

| Character | Mode | Why |
|---|---|---|
| **Brynn** (Act 1) | *hijaz* (the longing/love mode) | The sound of yearning across the entire Mediterranean-Persian belt. Brynn descends, intervenes, pays *for* love — *hijaz* is what love-as-loss-and-pursuit *sounds like*. |
| **The husband** (Act 2) | *rast* (grounded, mortal, ground-toned) | The receiver, the survivor, the one who lives with the cost. *Rast* is the mortal-ground mode; it carries the irreversible-forward discipline ([ADR 0005](0005-verb-sets-per-half.md)) sonically. |
| **THEM** (Act 3) | *hijaz* + *rast* layered in iso-polyphonic structure | **The marriage is audible.** Both modes present and woven together; her longing and his grounding in one harmonic frame. |
| **Yama** (Act 3 climax) | *hijaz* inverted — broken intervals, distorted drone, modal corruption | **Sounds like Brynn's love *corrupted*.** Mythically exact: the anti-rebis ([ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)) IS the love-trade gone wrong, and that has to be audible without explanation. The villain's theme is the protagonist's mode bent. Same source-material, broken. |

The modal coding is *grammatical*, not melodic. Specific themes / leitmotifs per character are design-doc territory; this ADR locks the *modal field* each character lives in.

### Per-place texture — instrumentation as locale signature

Each major place-class has an instrumental signature within the iso-polyphonic underbed:

- **The forge** — percussive, hammer-and-bellows over iso-polyphonic underbed. Real metalwork-derived audio textures plus the held drone.
- **Temple / shrine spaces** — Byzantine chant register, single voice over drone, sacred mode. Silent in actual chapels (chant only at moments of devotion); ambient drone otherwise.
- **Markets / urban quotidian** — *çiftelia* plucks, *valle* dance rhythms (Albanian folk), warm major-mode entries.
- **Wilderness / between-worlds** — minimal, almost empty. Iso-polyphonic underbed alone; bird calls, wind, distant water.
- **Yama's domain — *no drone, no chant, no cultural ground state*.** The iso-polyphonic underbed that's been there the entire game **vanishes** in his territory. Just wind, footfall, distant nothing. **That absence is louder than any villain theme could be.** The player feels something fundamental missing without naming what. Same logic as the broken doves ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)) and the iconographic inversion ([ADR 0008](0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md)).

### Instrumental palette — the lute-family lineage

The score's primary instrumentation comes from one ancestral string family that fragmented across the Mediterranean-Persian-Indic belt — the same belt the project's cultural strata cross. **They are not borrowed for exotic flavor; they are inherited.** All the relevant cultural traditions (Persian, Arabic, Greek, Albanian, Sufi) play these instruments.

- **Plucked branch:**
  - *Lyre* (Greek) → *kithara* → *al-ʿūd* (Arabic, "the wood") → *oud* → European lute → eventually back to "guitar"
  - *Sitar* (Persian *seh-tar*, "three strings") and *setar* — Persian branch, with *chikari* drone strings encoding iso-polyphony into the instrument's body
  - *Çiftelia* (Albanian two-string lute) — Balkan member of the same family
- **Bowed branch:**
  - Persian *kamanche*
  - Greek / Cretan *lyra* (bowed drone strings beneath singing melody string)
  - Albanian *lahuta*
- **Voice:** unaccompanied or drone-supported; iso-polyphonic when paired (Albanian *kënga e vajit*-derived; Bektashi devotional vocal practice).
- **Percussion:** *def* / *daf* / frame drums for ritual and ceremonial moments; sparing — the score privileges sustained tone over rhythm.

**Note on cultural depth, not borrowing.** The user / project lead has studied Rumi and Sufism deeply, lives in a sensory environment that includes oud-burning (the Aquilaria-resin perfume note that shares the Arabic root *al-ʿūd* with the instrument), and the central word *dashuri* sits in the Bektashi-Albanian transmission of the same Persian Sufi mystical tradition. The instrumental palette is **the work describing the room it has been living in**, not adopting a pose. Project sensitivity-readers and cultural advisors at production stage will be asked to confirm respectful use, not asked to legitimize an outsider's adoption.

### Cue discipline — paralleling the cooing rule

- **Most of the game has no melodic cue.** The iso-polyphonic underbed runs; the place-specific texture overlays it; specific cues are reserved for marked moments.
- **Reserved cue triggers (where music is *allowed* to enter beyond ambient):**
  - **Boss-tier confrontations** — the boss's mode statement enters with full harmonic body (*hijaz* for grief-aspect bosses, *rast* for shadow-self, *hijaz*-corrupted for shadow-of-both / Yama). See [ADR 0006](0006-boss-tier-philosophy.md) for boss-tier philosophy.
  - **Phoenix-rebirth scene** at end of Act 2 — bespoke (already mandated by [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)). Original score work.
  - **Personal-story beats** (where doves appear) — *minimal* score. Almost silence, allowing the dove ambient to carry. Conspicuous absence of cue is the cue.
  - **Forge-IS-threshold sequence** at Act 3 climax (the gold-inlay → dashuri → doves alight → door-step) — a single sustained iso-polyphonic build, voices entering one at a time, all instruments dropping out one at a time until just the drone remains, and *then* the coo lands as the final voice on top of the drone, and *then* the drone resolves.
- **Doves get NO musical cue.** Same withholding rule as the cooing itself ([ADR 0010](0010-dashuri-dove-iconography-final-coo.md)). The score is **not allowed** to "tell" the player about the doves. They live in their own ambient register. Music never points at them. The iconographic system stays self-contained.
- **The held resolution — the score-level analog of the held coo.** The iso-polyphonic drone has been *unresolved* (held, never cadencing) for the entire game. **At the rubedo frame — alongside the coo — it finally resolves.** The score withholds what the audio design is withholding; both walls break together. **One sound, one cadence, after a whole game of held tension.**

### The Mevlevi *sema* possibility — embodied alchemy as gameplay verb

[ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) holds the **emergent unified verb** open as design space ([ADR 0005](0005-verb-sets-per-half.md) §THEM's verbs). The Mevlevi *sema* — the whirling — is **embodied alchemy**: right hand turned up to receive divine grace, left hand turned down to transmit it to earth, body as the axis between heavens and earth. That is the integrated being *in motion*.

There is a natural design candidate for the emergent unified verb: **the *sema* as gameplay verb**. The husband alone couldn't whirl. Brynn alone couldn't whirl. **THEM whirls because the marriage is what the whirl *is*.** The *sema* would be the locomotion-grammar of the integrated being — not cosmetic flourish, but the actual movement-form of THEM in Act 3. Specifically charged with verb-composition (rewind + Bleed compounding into rotation; the body as the axis around which both timelines coordinate).

This ADR holds the *sema* as a candidate, not a decision. The emergent unified verb's specific shape lands when NG+ implementation begins. But it would close the cultural-musical loop with the embodied loop: the same Sufi tradition the score sits in becomes the source of the player's own movement grammar at the work's apex.

### Scope of this ADR

- **In**: iso-polyphonic ground state with held-unresolved drone; modal coding per character; per-place instrumental signatures; the lute-family instrumental lineage (with cultural-depth grounding); cue discipline (when music is allowed beyond ambient); the held-cadence release at the rubedo frame paralleling the held-coo release.
- **Out**: specific themes / leitmotifs per character (`docs/design/audio/themes/`); per-scene cue lists (`docs/design/audio/cues/`); the *sema*-as-verb specifics (held with [ADR 0005](0005-verb-sets-per-half.md)'s emergent unified verb); the bespoke Phoenix-rebirth music ([ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)); cultural-advisor review process (production-stage operational).

## Consequences

- **Positive**
  - **One unified audio architecture, score and diegetic together.** The score's held-cadence-release and the diegetic audio's held-coo-release land at the same frame, on the same alchemical beat. Audio design and music aren't two systems sharing a soundtrack; they're one system with two voices.
  - **Modal coding gives villains automatic mythic resonance.** Yama-as-*hijaz*-corrupted means the antagonist's theme IS Brynn's theme bent. The mode does narrative work the librettist would otherwise have to write into dialogue.
  - **Cultural-musical lineage is the project's lineage.** The instrumentation isn't world-music ornamentation — it's the score describing the room it has been living in. Defensible at every production review against drift toward "more accessible" Western-pop scoring.
  - **Iso-polyphony is uncommon enough to be a signature.** Held-drone-with-rising-voice is rare in mainstream Western game scoring. *Brynn's Tale* will sound *different* on first listen, not as exotic distance, but as a tonal world the player learns to live in.
  - ***Sema*-as-emergent-verb candidate closes the cultural loop.** The same Sufi tradition the score lives in becomes the source of the player's apex movement grammar. Held as candidate now; if it lands, it's the most-integrated mechanic-narrative-aesthetic move in the work.

- **Negative**
  - **Sustained-tone-first scoring contradicts mainstream game-music expectations.** Players expecting orchestral swells at boss fights or melodic themes for Brynn will not find them. Acceptable; the work establishes its own register and the audience self-selects.
  - **Cultural-depth claims have to be backed at production stage.** Sensitivity readers, Albanian / Bektashi / Sufi cultural advisors, traditional-instrument performers. Real production work, not a marketing tagline. Stated openly here so the production budget includes it.
  - **Doves-get-no-cue is hard to enforce.** Composers will instinctively want to score the dove moments. The discipline has to be defended at every audio review. Same as the Disney-avoidance discipline in [ADR 0010](0010-dashuri-dove-iconography-final-coo.md).
  - **Held-unresolved drone for 30+ hours risks fatigue.** Real risk: the player may stop *hearing* the drone after enough exposure. Mitigation: per-place texture variation keeps the underbed *fresh* without resolving it; voicing changes (which voice of the iso-polyphonic field is rising at any moment) add micro-variation; some scenes drop the drone entirely (Yama's domain) so the contrast re-sensitizes the ear.

- **Neutral**
  - **`docs/design/audio/themes/`** captures per-character thematic specifics within the modal frame.
  - **`docs/design/audio/cues/`** captures per-scene cue lists.
  - **`docs/design/audio/instrument-palette.md`** captures the specific instrumental allocations and recording approach.
  - **`docs/design/audio/cultural-advisors.md`** tracks the cultural-review work at production stage.
  - **Score architecture in code** is real work — modal-state machine that knows which character's frame the player is in, drone-voicing engine, place-texture overlay system. Lands in `docs/architecture/` with the music-pass milestone.

## Alternatives considered

- **Mainstream orchestral scoring** (Western symphonic tradition). Rejected — cultural mismatch with the work's actual lineage; collapses the iso-polyphonic ground state; defaults to Hollywood emotional-cue grammar that the work is specifically *not* using.
- **Pure ambient / drone-only scoring** (no modal coding, no place-textures, no boss themes). Rejected — too much withholding. The player needs *some* musical signal at boss tier and at the rubedo. The discipline is *withholding most of the time*, not withholding always.
- **Per-character leitmotifs in Western counterpoint tradition.** Rejected — leitmotifs as discrete melodic phrases over functional harmony imports a different musical grammar than iso-polyphony. The modal-coding-with-instrumental-signature approach gives the same character-identification benefit within the chosen grammar.
- **Score that "tells" the player about doves** (a leitmotif on dove appearances). Rejected hard — see [ADR 0010](0010-dashuri-dove-iconography-final-coo.md). Doves are self-contained iconographically; the score does not narrate them.
- **Cooing in the score** (doves vocalizing as a recurring musical motif). Rejected — collapses the held-coo discipline. The single coo at end-of-game is the only vocalization; nothing in the score may foreshadow or echo it.
- **Modal coding without cultural-depth claims** ("we just like the sound of *hijaz*"). Rejected — disrespectful to the traditions, and structurally weaker. The cultural-depth is real in the work's metaphysical register; naming it commits the production to honoring it (sensitivity readers, advisors, performers).
- ***Sema*-as-emergent-verb as a locked decision in this ADR.** Rejected — premature. The emergent unified verb design is held open ([ADR 0005](0005-verb-sets-per-half.md)) until Act 3 implementation. *Sema* is a strong candidate, not a commitment.
- **Held drone resolves at the Phoenix-rebirth scene** (end of Act 2) **rather than at the Act 3 climax**. Rejected — the Phoenix-rebirth has its own bespoke score ([ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md)); resolving the iso-polyphonic underbed there would dilute the rubedo cadence at end-of-Act-3. The drone's release waits for the *rubedo*, not just the rebirth.

## Related

- [ADR 0005](0005-verb-sets-per-half.md) — the emergent unified verb (the *sema* candidate sits with this ADR's open design space).
- [ADR 0006](0006-boss-tier-philosophy.md) — boss-tier confrontations are when modal statements enter beyond ambient.
- [ADR 0007](0007-phoenix-rebirth-and-rebis-integration.md) — bespoke Phoenix-rebirth scene; held-drone resolution at Act 3 climax (after rebirth).
- [ADR 0008](0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md) — antagonist-domain inversion principle (mirrored here as iso-polyphony-vanishes in Yama's territory).
- [ADR 0009](0009-metal-hierarchy-composite-weapon.md) — the forge-IS-the-threshold sequence (this ADR specifies the score's behavior across that sequence).
- [ADR 0010](0010-dashuri-dove-iconography-final-coo.md) — silent-coo audio rule; held-coo-release at the same frame as this ADR's held-cadence-release.

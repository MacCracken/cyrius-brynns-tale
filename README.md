# Brynn's Tale

> Original mythic-modern game in Cyrius. A wife uses a time-rewind power to save her husband from dying; the cost is herself.
> A **LIGHT\*OCEAN\*STUDIOS** production.

---

## What this is

***Brynn's Tale*** is an original mythic-modern game built on a tightly-coupled mechanic-narrative spine across two perspectives, completed by a third in NG+:

- **Act 1 — Brynn's Tale.** Backward narrative from the husband's death; six worlds = six steps further back. Six rewind variants per world. *Memento*-form on Brynn's side: the rewind is the form of the storytelling itself.
- **Act 2 — The Husband's Tale.** Forward narrative from the moment after the trade. No rewind. Two verbs: **Bleed** (witness past memories — hers, theirs, his — without changing them), and **irreversible-forward** (every present choice final). The mechanic IS the grief work.
- **Act 3 — THEM.** NG+, unlocked by completing Acts 1–2 + the Phoenix-rebirth scene at the end of Act 2. The integrated being — the alchemical *rebis*, the marriage of opposites — retraces the whole path with the full toolkit + an emergent unified verb. True ending = the rubedo: cosmic recognition of what THEM became.

Bosses are **selectively Souls-like** — soft-fail in everyday play, hard-fail at boss tier. Brynn's bosses are external mythic figures (threshold-keepers per world + Yama at climax); the husband's are internal (grief-aspects + the shadow-self at climax); THEM's true final boss is the cosmic test (shadow-of-both + Yama-for-real).

The husband's shadow-self boss requires **die-to-merge**, not defeat. Phoenix-rebirth follows; THEM emerges from the three-way merger of husband, shadow-self, and Brynn.

## What this isn't

- **Not a Braid port or homage.** The project pivoted from a *Braid* reimplementation to original IP on 2026-04-26 ([ADR 0003](docs/adr/0003-pivot-to-original-mythic-modern-ip.md)). *Brynn's Tale*'s story, characters, world, music, and art are wholly the project's. Time-mechanic-as-narrative-form is the design lineage (Memento, Eternal Sunshine, Arrival, The Fountain, Outer Wilds, Hellblade, Sekiro, Nier:Automata are closer cousins than Braid is).
- **Not a souls-like with a bonfire economy.** "Almost Souls-like" — the boss-as-gate weight, the tragic-figure tradition, and the hard-fail iconography ("YOU DIED" screen at the chosen-death scene); the bonfire/currency/equipment-grind systems are left behind by default.
- **Not a walking-sim with extra steps.** Bleed is a *practice*, not exposition delivery. Players who want elegy without mechanical weight will find it heavy; players who want a difficulty-recycle NG+ will find Act 3 doing something else entirely.

## Dependencies

All first-party. The scaffold uses none of them yet. **kiran** is still a Rust crate and has to be ported to Cyrius before the game can use it; the others are Cyrius libraries, and mabda, sankoch and sigil come with the Cyrius toolchain.

| Subsystem | Purpose |
|-----------|---------|
| [mabda](https://github.com/MacCracken/mabda) | GPU rendering (sprite + parallax composition; Bleed visual register) |
| [kiran](https://github.com/MacCracken/kiran) | Game engine (ECS, scene hierarchy, input) |
| [impetus](https://github.com/MacCracken/impetus) | Physics (platforming + boss-fight verb composition) |
| [shravan](https://github.com/MacCracken/shravan) | Audio codec (original score + ambient + Phoenix-rebirth bespoke music) |
| [hisab](https://github.com/MacCracken/hisab) | Vector / transform math |
| [sankoch](https://github.com/MacCracken/sankoch) | Save-file compression (act state, NG+ unlock, merger flag) |
| [sigil](https://github.com/MacCracken/sigil) | Save-file integrity hashing |

No C. No FFI. Cyrius stdlib + sibling Cyrius crates, end to end.

## Build

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-brynns-tale
cyrius test
```

## Status

**0.1.0 — scaffold.** The program prints one line; there is no gameplay code yet. ADR set + design framework documented. Pre-pivot scaffold (M1–M7 sequence) replaced by per-act milestone breakdown ([roadmap](docs/development/roadmap.md)).

## Design framework

Nine active ADRs document the framework end-to-end:

- [ADR 0003 — Pivot to original mythic-modern IP "Brynn's Tale"](docs/adr/0003-pivot-to-original-mythic-modern-ip.md)
- [ADR 0004 — Two-perspective diptych structure](docs/adr/0004-two-perspective-diptych-structure.md)
- [ADR 0005 — Verb sets per half](docs/adr/0005-verb-sets-per-half.md)
- [ADR 0006 — Boss tier philosophy](docs/adr/0006-boss-tier-philosophy.md)
- [ADR 0007 — Phoenix-rebirth and rebis integration](docs/adr/0007-phoenix-rebirth-and-rebis-integration.md)
- [ADR 0008 — Visual register: Byzantine icon + modern line + life-like grounding](docs/adr/0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md)
- [ADR 0009 — Metal hierarchy as iconographic vocabulary, and the composite weapon](docs/adr/0009-metal-hierarchy-composite-weapon.md)
- [ADR 0010 — Dashuri, dove iconography, and the silent-coo audio rule](docs/adr/0010-dashuri-dove-iconography-final-coo.md)
- [ADR 0011 — Musical cue grammar: iso-polyphony, modal coding, withheld cadence](docs/adr/0011-musical-cue-grammar.md)

ADRs 0001 and 0002 are superseded; retained as historical record of the pre-pivot framing.

## License

GPL-3.0-only.

---

*Part of [AGNOS](https://github.com/MacCracken/agnosticos). See also: [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [cyrius-super-plumber-twins](https://github.com/MacCracken/cyrius-super-plumber-twins), [encom-hits](https://github.com/MacCracken/encom-hits).*

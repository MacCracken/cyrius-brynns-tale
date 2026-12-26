# Brynn's Tale — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** —
> durable rules that change rarely. Volatile state (current version,
> module line counts, milestone status, consumers, binary size)
> lives in [`docs/development/state.md`](docs/development/state.md).
> Do not inline state here.

## Project Identity

***Brynn's Tale*** — original mythic-modern game in Cyrius. A wife uses a time-rewind power to save her husband from dying; the cost is herself. A LIGHT\*OCEAN\*STUDIOS production.

- **Type**: Binary (game), original IP
- **License**: GPL-3.0-only
- **Language**: Cyrius (toolchain pinned in `cyrius.cyml [package].cyrius`)
- **Version**: `VERSION` at the project root is the source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Standards**: `first-party-standards.md` and `first-party-documentation.md` in `docs/development/first-party/` of an agnosticos checkout (that folder is not on GitHub)

## Goal

Ship an original mythic-modern game with a tightly-coupled mechanic-narrative spine on both halves of a two-perspective diptych, plus an integrated NG+ act. Three structural bets:

1. **Memento-form storytelling on Brynn's side** — backward narrative from the husband's death, six worlds = six steps further back, rewind variants per world.
2. **Bleed + irreversible-forward on the husband's side** — forward time, no rewind; Bleed as witness-of-the-past discipline; every present choice final.
3. **NG+ as the alchemical wedding** — Phoenix-rebirth at end of Act 2 produces THEM (the rebis); Act 3 is THEM with the full toolkit retracing the path, climaxing in the rubedo / cosmic-recognition true ending.

The full design framework lives across [ADR 0003](docs/adr/0003-pivot-to-original-mythic-modern-ip.md), [ADR 0004](docs/adr/0004-two-perspective-diptych-structure.md), [ADR 0005](docs/adr/0005-verb-sets-per-half.md), [ADR 0006](docs/adr/0006-boss-tier-philosophy.md), and [ADR 0007](docs/adr/0007-phoenix-rebirth-and-rebis-integration.md). The visual + iconographic + audio register lives across [ADR 0008](docs/adr/0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md), [ADR 0009](docs/adr/0009-metal-hierarchy-composite-weapon.md), [ADR 0010](docs/adr/0010-dashuri-dove-iconography-final-coo.md), and [ADR 0011](docs/adr/0011-musical-cue-grammar.md). Read all nine before any non-trivial design work.

## Current State

> Volatile state — current version, milestone status, module line counts,
> binary size, save-format version, music asset status —
> lives in [`docs/development/state.md`](docs/development/state.md).
> Refreshed every release.

This file (`CLAUDE.md`) is durable rules.

## Scaffolding

Project was scaffolded with `cyrius init cyrius-braid` and renamed to `cyrius-brynns-tale` on 2026-04-26 with the pivot to original IP. **Do not manually create project structure** — use the tools. If the tools are missing something, fix the tools.

## Quick Start

```bash
cyrius deps                                                     # fill lib/ from cyrius.cyml
cyrius build src/main.cyr build/cyrius-brynns-tale             # build
cyrius test                                                     # src/test.cyr + tests/*.tcyr
CYRIUS_DCE=1 cyrius build src/main.cyr build/cyrius-brynns-tale # release-parity build
```

## Key Constraints

- **Original IP — no reference to Braid in shipped artifacts.** Braid was the design lineage; *Brynn's Tale* is the work. Story, characters, world, music, art are all wholly the project's. No Braid mechanics named in code or shipped docs (per [ADR 0003](docs/adr/0003-pivot-to-original-mythic-modern-ip.md)).
- **Time mechanics are the central technical bet on both sides.** Brynn's side: rewind ring buffer, six variants, byte-identical determinism across rewind-forward-rewind. Husband's side: Bleed (witness past, cannot change) + irreversible-forward (no take-backs). NG+: full toolkit composition with deterministic rewind+Bleed compounding. See [ADR 0005](docs/adr/0005-verb-sets-per-half.md).
- **Mechanic-narrative coupling is non-negotiable on both halves.** Brynn's side: rewind IS the form of the storytelling (Memento-form). Husband's side: irreversible-forward IS grief's existential condition. THEM in NG+: full toolkit IS the marriage of opposites. If a mechanic doesn't carry mythic weight, it doesn't ship.
- **Mythic-modern register, both shoulders.** Mythic stakes (lover's-sacrifice, alchemical wedding, cosmic recognition); modern setting (contemporary man and woman, contemporary world). NOT medieval-fantasy lift. NOT prestige-indie-grief-realism. The bridge is the register.
- **Verb sets are act-locked.** Acts ship with full verb sets from frame one. No skill trees, no progression-gated abilities. Verbs are mythic-position, not RPG-loadout. (See [ADR 0005](docs/adr/0005-verb-sets-per-half.md).)
- **Soft-fail everyday + hard-fail bosses.** "Almost Souls-like" — boss-as-gate weight, tragic-figure tradition, hard-fail iconography (including "YOU DIED" screen at the husband's chosen-death scene); leave behind by default the bonfire economy / equipment grind. (See [ADR 0006](docs/adr/0006-boss-tier-philosophy.md).)
- **Three-way merger at Phoenix-rebirth.** Husband + shadow-self + Brynn = THEM. Symmetric rebirth would dilute the cost; the asymmetry (her death real, his death symbolic) IS the trade. (See [ADR 0007](docs/adr/0007-phoenix-rebirth-and-rebis-integration.md).)
- **No C, no FFI.** mabda / kiran / impetus / shravan / hisab / sankoch / sigil carry the stack.
- **Sovereignty stance on build process.** No reverse-engineering of any other IP's binary; no ML-trained-on-someone-else's-art pipeline; no asset extraction from any external work. Same principle ADR 0001 applied to Braid, generalized post-pivot.

## Development Process

### Work Loop

1. Pick the next item from `docs/development/roadmap.md`
2. Implement against the Cyrius stdlib + sibling game crates (mabda, kiran, impetus, shravan)
3. `cyrius build` → `cyrius test` → run the built binary
4. Playtest — if the mechanic matters, the run matters; a unit test alone doesn't prove the feel is right
5. Update `CHANGELOG.md` and `docs/development/state.md` if milestone boundary crossed
6. Version bump only at milestone close

### Playtest Discipline

Every gameplay mechanic gets manual playtest before the patch ships. Unit tests prove determinism (e.g., rewind from frame N to frame 0 returns the initial state; Bleed from a moment shows byte-identical memory across runs); playtest proves *feel* (e.g., rewind doesn't introduce input lag; Bleed transitions are emotionally readable; soft-fail outcomes feel meaningful, not arbitrary). Neither substitutes for the other.

### Closeout Pass (before minor/major bump)

1. Full test suite — all `.tcyr` green
2. Manual playthrough of implemented worlds, end to end
3. `cyrius lint src/*.cyr` — clean
4. `CYRIUS_DCE=1 cyrius build` — release binary; note size in CHANGELOG + `state.md`
5. Version triple (`VERSION`, `cyrius.cyml`, CHANGELOG header) in sync
6. `state.md` current — supported worlds, milestone status, music asset status

## Key Principles

- **Mechanics before aesthetics** — ship Memento-form descent + Bleed-discipline survival in gray-box form before any art pass
- **Determinism is load-bearing across all three acts** — rewind, Bleed, and the NG+ full-toolkit composition must each produce byte-identical world-state across replay through the same inputs
- **Mechanic-narrative coupling is the deliverable** — we're not shipping a clever rewind tool, we're shipping a Tale where the rewind IS the storytelling form on Brynn's side and the *absence* of rewind IS the storytelling form on the husband's side
- **Mythic register lives in receipts** — the alchemical wedding lands as gameplay, not as voiceover. If a player can finish without feeling the mythic weight, the receipts are off; tune until the Tale lands
- **Honor-and-witness is the everyday register; crisis-is-crucible is the boss register** — neither imposes on the other
- **Playtest what ships** — unit tests can't catch input lag, the feel of a Bleed transition, or whether the chosen-death moment lands

## Rules (Hard Constraints)

- **Read the genesis repo's CLAUDE.md first** — `CLAUDE.md` at the root of an agnosticos checkout (it is not on GitHub)
- **Read ADRs 0003–0011 before non-trivial design work** — the framework is documented; don't reinvent it. 0003–0007 cover story / verbs / boss tier / Phoenix-rebirth + rebis; 0008–0011 cover visual register / metal hierarchy + composite weapon / dashuri + dove iconography + final coo / musical cue grammar.
- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to the GitHub API if needed
- Do not ship art / music / audio / level geometry derived from any other game. Original or clear-licensed only
- Do not reverse-engineer any external IP's binary — original work, period
- Do not add FFI. No SDL, no OpenAL, no miniaudio — mabda / shravan / kiran / impetus carry it
- Do not inline volatile state in this file — `docs/development/state.md`
- Do not bypass `cyrius build` with raw `cycc` invocations
- **Do not ship branching endings.** The Tale's mythic claim is single-spine; soft-fail in everyday play already gives outcome-variety per scene. The ending is canonical (Phoenix-rebirth at end of Act 2, rubedo at end of Act 3).
- **Do not break the verb-locked-per-act discipline.** Brynn doesn't get Bleed; the husband doesn't get rewind; only THEM in NG+ has both. Cross-contamination breaks the diptych.

## Cyrius Conventions

- `var buf[N]` in a function is N **bytes**; at module scope it is N × 8 bytes. For N words in either place, write `var buf: i64[N]`
- Time-rewind ring-buffer sizing: document per-frame world-state bytes × target window in `docs/architecture/` when M1-equivalent work lands
- `&&` / `||` short-circuit; in a mix without parens, `&&` binds first
- Closures: `var f = |x| x + k;`, called as `callptr(f, 4)`
- Negative literals work: `-5`
- A program ends in a bare `_entry();`, which calls `sys_exit_group(main())`. Not `syscall(60, …)`: 60 is `winsize` on AGNOS, and on Linux it ends only the calling thread
- A test exits 1 on any failure, not with the count from `assert_summary()`: an exit status has 8 bits, so 256 failures would read as a pass

## Docs

- [`docs/adr/`](docs/adr/) — architecture decision records. *Why did we choose X over Y?* Active set: ADRs 0003–0011 (the design framework — story / verbs / boss tier / Phoenix-rebirth + rebis, then visual register / metal hierarchy + composite weapon / dashuri + dove iconography + final coo / musical cue grammar). Superseded set: ADRs 0001–0002 (pre-pivot framing, retained as historical record).
- [`docs/architecture/`](docs/architecture/) — non-obvious constraints and quirks (time-rewind buffer sizing, Bleed visual-register coupling, NG+ verb-composition rules)
- [`docs/design/`](docs/design/) — design notes (per-world variant design, per-boss design, art-direction notes, music-direction notes)
- `docs/guides/` (task-oriented how-tos) and `docs/examples/` (runnable examples) do not exist yet; create them with their first file
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — milestone sequence (per act)
- [`docs/development/state.md`](docs/development/state.md) — **live state snapshot**
- [`CHANGELOG.md`](CHANGELOG.md) — source of truth for all changes

New quirks and constraints land in `docs/architecture/` as numbered items (`NNN-kebab-case.md`). New decisions land in `docs/adr/` using [`template.md`](docs/adr/template.md). **Never renumber either series.**

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Gameplay-mechanic changes are the primary entry type; bug fixes get their own section; playtest-observation notes (feel tweaks, timing adjustments, mythic-register calibration) get a **Feel** subsection.

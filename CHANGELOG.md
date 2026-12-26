# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- **Cyrius toolchain 5.7.9 → 6.7.24.** `cyrius.cyml` now names only the stdlib modules that the code uses: `string`, `alloc` and `syscalls`, plus `assert` and `bench` for the tests. It listed 19, mabda, sankoch and sigil among them, for code that does not exist yet. `lib/` goes from 71 files to 21, and the new `cyrius.lock` records their checksums. The build warned of 20 undefined functions and warns of none now. The binary goes from 465,792 to 41,664 bytes.
- The program, the tests, the fuzz stub and the benchmark end in a bare `_entry();`, which exits through `sys_exit_group`. The tests, the fuzz stub and the benchmark used the literal call number 60, which on AGNOS is `winsize`.
- `cyrius build` works without arguments and writes to `build/`. The old toolchain needed the paths, and the output named in `cyrius.cyml` was in the root of the repository.
- CI checks `lib/` against `cyrius.lock`, runs the binary, checks formatting and lint, and runs the fuzz stub and the benchmark. Both workflows get Cyrius with its own installer, which they download first and then run, so a failed download stops the job at that step. The actions are pinned to commits.
- A release is built with `CYRIUS_DCE=1` (8,712 bytes) and carries `SHA256SUMS`.
- **Project pivoted from "*Braid* reimplementation from observation" to original IP "*Brynn's Tale*"** (2026-04-26). The pivot is documented across [ADR 0003](docs/adr/0003-pivot-to-original-mythic-modern-ip.md) and refined in ADRs 0004–0007.
- **Directory + package + build-output renamed** from `cyrius-braid` to `cyrius-brynns-tale` in the same pivot session. `cyrius.cyml [package].name`, `[build].output`, repository URL, and source comments all updated. Stale pre-pivot binary at `build/cyrius-braid` removed; next `cyrius build` produces `build/cyrius-brynns-tale` cleanly.
- README, CLAUDE.md, roadmap, and state docs rewritten to reflect *Brynn's Tale* identity, mythic-modern register, and the three-act structure (diptych + NG+).

### Fixed
- CI never ran the test suite: it ran only `src/test.cyr`, which checks nothing. It now runs `cyrius test`, which covers both. In the suite, `assert(1, …)` could not fail; two checks on `strlen` and `alloc` replace it.
- The test program exits 1 on any failure. It exited with the number of failures, and an exit status has only 8 bits, so 256 would have read as a pass.
- The release workflow could not start: it calls `ci.yml`, which did not allow that (`workflow_call` was missing).
- The benchmark crashed: it called a function `bench` that the stdlib does not have.
- README, `docs/development/state.md` and the comments in `cyrius.cyml` said that every library the design calls for is written in Cyrius or part of its stdlib. Only mabda, sankoch and sigil come with the toolchain; impetus, shravan and hisab are separate Cyrius libraries; kiran is still a Rust crate and has to be ported first.
- `state.md` named a wrong toolchain version and a test file that does not exist, and still planned the first push to GitHub, as the roadmap did. README listed five of the nine active ADRs. CLAUDE.md spoke of eleven, and said that Cyrius has no closures and no negative literals. Links in CLAUDE.md, the roadmap and `docs/architecture/README.md` to pages that do not exist are removed.

### Added
- [ADR 0003 — Pivot to original mythic-modern IP "Brynn's Tale"](docs/adr/0003-pivot-to-original-mythic-modern-ip.md) — supersedes ADRs 0001 + 0002.
- [ADR 0004 — Two-perspective diptych structure](docs/adr/0004-two-perspective-diptych-structure.md) — Memento-form on Brynn's side; forward-irreversible on the husband's; NG+ as Act 3 (THEM).
- [ADR 0005 — Verb sets per half](docs/adr/0005-verb-sets-per-half.md) — Rewind (six variants) for Brynn; Bleed + irreversible-forward for the husband; full toolkit + emergent unified verb for THEM.
- [ADR 0006 — Boss tier philosophy](docs/adr/0006-boss-tier-philosophy.md) — soft-fail everyday + hard-fail bosses ("almost Souls-like"); thresholds + Yama for Brynn; grief-aspects + shadow-self for the husband; shadow-of-both + Yama-for-real for THEM.
- [ADR 0007 — Phoenix-rebirth and rebis integration](docs/adr/0007-phoenix-rebirth-and-rebis-integration.md) — die-to-merge, three-way merger producing THEM (rebis), Act 3 / NG+ true ending = rubedo.
- [ADR 0008](docs/adr/0008-visual-register-byzantine-icon-modern-line-life-like-grounding.md), [ADR 0009](docs/adr/0009-metal-hierarchy-composite-weapon.md), [ADR 0010](docs/adr/0010-dashuri-dove-iconography-final-coo.md), [ADR 0011](docs/adr/0011-musical-cue-grammar.md) (2026-04-27) — visual register, metal hierarchy and composite weapon, dove iconography and final coo, musical cue grammar.

### Deprecated
- [ADR 0001 — Reimplementation from observation, not source port](docs/adr/0001-reimplementation-from-observation.md) — superseded by ADR 0003. Retained as historical record.
- [ADR 0002 — Original assets in the spirit of the original](docs/adr/0002-original-assets-in-the-spirit-of-the-original.md) — superseded by ADR 0003. Retained as historical record.

## [0.1.0]

### Added
- Initial project scaffold (pre-pivot framing — see Unreleased for the 2026-04-26 pivot to *Brynn's Tale*)

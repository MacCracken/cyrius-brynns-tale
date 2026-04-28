# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- **Project pivoted from "*Braid* reimplementation from observation" to original IP "*Brynn's Tale*"** (2026-04-26). The pivot is documented across [ADR 0003](docs/adr/0003-pivot-to-original-mythic-modern-ip.md) and refined in ADRs 0004–0007.
- **Directory + package + build-output renamed** from `cyrius-braid` to `cyrius-brynns-tale` in the same pivot session. `cyrius.cyml [package].name`, `[build].output`, repository URL, and source comments all updated. Stale pre-pivot binary at `build/cyrius-braid` removed; next `cyrius build` produces `build/cyrius-brynns-tale` cleanly.
- README, CLAUDE.md, roadmap, and state docs rewritten to reflect *Brynn's Tale* identity, mythic-modern register, and the three-act structure (diptych + NG+).

### Added
- [ADR 0003 — Pivot to original mythic-modern IP "Brynn's Tale"](docs/adr/0003-pivot-to-original-mythic-modern-ip.md) — supersedes ADRs 0001 + 0002.
- [ADR 0004 — Two-perspective diptych structure](docs/adr/0004-two-perspective-diptych-structure.md) — Memento-form on Brynn's side; forward-irreversible on the husband's; NG+ as Act 3 (THEM).
- [ADR 0005 — Verb sets per half](docs/adr/0005-verb-sets-per-half.md) — Rewind (six variants) for Brynn; Bleed + irreversible-forward for the husband; full toolkit + emergent unified verb for THEM.
- [ADR 0006 — Boss tier philosophy](docs/adr/0006-boss-tier-philosophy.md) — soft-fail everyday + hard-fail bosses ("almost Souls-like"); thresholds + Yama for Brynn; grief-aspects + shadow-self for the husband; shadow-of-both + Yama-for-real for THEM.
- [ADR 0007 — Phoenix-rebirth and rebis integration](docs/adr/0007-phoenix-rebirth-and-rebis-integration.md) — die-to-merge, three-way merger producing THEM (rebis), Act 3 / NG+ true ending = rubedo.

### Deprecated
- [ADR 0001 — Reimplementation from observation, not source port](docs/adr/0001-reimplementation-from-observation.md) — superseded by ADR 0003. Retained as historical record.
- [ADR 0002 — Original assets in the spirit of the original](docs/adr/0002-original-assets-in-the-spirit-of-the-original.md) — superseded by ADR 0003. Retained as historical record.

## [0.1.0]

### Added
- Initial project scaffold (pre-pivot framing — see Unreleased for the 2026-04-26 pivot to *Brynn's Tale*)

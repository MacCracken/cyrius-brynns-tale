# 0001 — Reimplementation from observation, not source port

**Status**: Superseded by [ADR 0003](0003-pivot-to-original-mythic-modern-ip.md)
**Date**: 2026-04-23
**Superseded**: 2026-04-26 — project pivoted from "*Braid* reimplementation from observation" to original IP "*Brynn's Tale*". The reimplementation thesis is no longer operative; the broader sovereignty stance on build process (no reverse-engineering of any other IP's binary, no ML-trained-on-someone-else's-art) carries forward to all external IP, not just Braid specifically. Retained as historical record of the pre-pivot framing.

> **Headline thesis**: cyrius-braid rebuilds *Braid* from **public documented sources only** — interviews, talks, gameplay footage, and developer writeups. The original binary is never reverse-engineered; the original source (never publicly released) is never read. The rebuild works from the same artifacts any public researcher has access to, which is the only way the homage preserves its own sovereignty stance.

## Context

*Braid* (Jonathan Blow, 2008) has three available artifacts:

1. **The shipped binary** — closed-source, commercial product, covered by the title's license.
2. **Public documentation** — interviews, GDC talks, developer writeups, postmortem commentary, and extensive gameplay footage. The mechanics are exhaustively discussed across ~15 years of public record.
3. **The original source code** — never publicly released. Not in 2008 at launch, not in 2021 when the Anniversary Edition was announced, not as of 2026.

A Cyrius rebuild has two viable paths:

- **Source port**: requires source access. Source isn't public. Not available.
- **Binary reverse-engineering**: technically possible, legally ambiguous, culturally wrong for this project.
- **Reimplementation from observation**: rebuild the mechanics from the public documentation trail. The same path any external researcher uses to write a Braid-mechanics article or a GDC talk.

The third path is the only one available that preserves both the original's commercial interest (we aren't republishing what isn't ours) and AGNOS's sovereignty stance (we aren't feeding someone else's binary to our tooling).

## Decision

**cyrius-braid is a reimplementation from observation.** Every mechanic in the rebuild must trace to a documented public source (interview, talk, gameplay footage timestamp, writeup URL). The original binary is never disassembled, decompiled, instrumented, or fed to any tool — including ML-based analysis. The original source is never read (it is not accessible anyway; this clause is the formal commitment that if it becomes accessible later, we still won't read it for this build).

Art direction is a homage to David Hellman's visual style; any shipped assets are original work in the spirit of, not copies of, the original. Soundtrack integration uses slot-based loading of user-provided files; we do not bundle Magnus Pålsson's score or the Shira Kammen licensed tracks.

Scope of this decision:

- **In**: documented mechanics (time-rewind model, puzzle-piece progression, world gates, physics feel, input response curves where Blow has discussed them publicly).
- **Out**: pixel-for-pixel behavior matching (we don't have the source; we match mechanics, not bit-equivalence). Art asset ripping. Audio asset ripping. Level-geometry extraction from the binary. Any LLM-assisted binary analysis.

## Consequences

- **Positive**
  - Preserves commercial respect for the original title. Nothing shipped is the original team's work in disguise.
  - Preserves AGNOS's sovereignty stance — same stance that refuses C dependencies refuses analyze-the-incumbent-binary shortcuts.
  - Produces a legitimately independent implementation. Every feel-tuning decision lands through playtest, not by matching a reference binary; the feel is ours to own or fail at.
  - Creates a cleaner story for a potential Anniversary Edition collaboration — if Blow ever ships an Anniversary, cyrius-braid is a parallel tribute, not a cloned competitor.
- **Negative**
  - Feel-fidelity is harder. Without a reference binary to match against, every input-response decision is interpretive.
  - Longer scaffolding phase. Documentation-trail research is part of the build, not a pre-existing source tree.
  - Some edge-case mechanics may be under-documented and will require best-guess interpretive implementation.
- **Neutral**
  - Documentation-trail research itself becomes a deliverable — `docs/references/` accumulates source citations for each mechanic, which is useful for a future GDC-style talk *about* cyrius-braid.

## Alternatives considered

- **Wait for a potential Anniversary Edition source release and port from that.** Currently no timeline. Anniversary Edition was announced 2021; as of 2026 no ship date is public. Rejected — the homage lands now, while the conversation about sovereign languages vs. Jai is actively relevant. A later source release can be honored by this repo deferring to it or by pivoting into a parallel implementation.
- **Reverse-engineer the binary.** Technically feasible. Rejected on both ethical (commercial product) and cultural (AGNOS sovereignty stance includes the build process) grounds.
- **Build a generic "Braid-like" game instead.** Abandons the homage. Rejected — the point is the specific JBlow-on-JBlow gesture: Blow's own game, in a sovereign language that shipped before Jai did. A generic time-rewind platformer doesn't carry the argument.
- **Don't ship anything; just write the knife article.** Viable but strictly inferior to shipping a game *with* the knife article. The game is the receipt; the article without the receipt is a manifesto.

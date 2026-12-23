# Roadmap v1.0 — Technology Expansion

![An illustrated path from a home computer toward a bright city horizon](../assets/branding/roadmap-hero.png)

**Direction:** Native First / Expansion First. **Current milestone: M00.** This is a reset of the active roadmap, not an intermediate stage of the previous overhaul. The owner requested the pivot on 22 December 2026. Milestone labels beyond M00 and release numbers are planning proposals; no delivery dates or future systems are promised.

| Milestone | Scope | Exit criteria | Indicative release |
|---|---|---|---|
| M00 | Technical proof of concept | Existing nine checks have evidence or documented blockers; establish which native paths can be extended and agree a viable fallback or pivot | 0.0.x |
| M01 | Computer & Programming Expansion | Small first playable set of verified computer activities/programs; at least one complete interaction with clear outcome, correct actor, cancellation and compatibility; use native skill progression where supported | 0.1.0 |
| M02 | Technology Freelancing, Cybersecurity & Zer0 | A limited set of fictional authorized assignments and/or closed educational puzzles; a proposed first Zer0 application slice (contracts, profile, history) if supported; native freelance integration only if verified | 0.2.x |
| M03 | Community Technology Activities | Investigate and prototype the Hackerspace concept, shared learning, electronics and fictional competitions only if venue/event APIs or an existing-location fallback are viable | 0.3.x, conditional |
| M04 | Stabilization & Public Release | Playtest, fix regressions, review compatibility and distribution requirements, document installation and supported versions | TBD |

## Current work — M00

The existing technical tasks remain valid:
- [#1](https://github.com/s097t0r1/inzoi-technology-expansion/issues/1): configure Windows ModKit and Codex/MCP tooling.
- [#6](https://github.com/s097t0r1/inzoi-technology-expansion/issues/6): create and load a minimum mod.
- [#8](https://github.com/s097t0r1/inzoi-technology-expansion/issues/8): verify individual integration capabilities on disposable saves.

Keep the nine POC identifiers and research evidence in [TECHNICAL_POC.md](TECHNICAL_POC.md) and [API_CAPABILITIES.md](API_CAPABILITIES.md). Prioritize loading/tooling, existing computer interaction observation and extension, UI, actor identity and skill reads. Time, in-game money and persistence are investigated separately; an unavailable capability must have a documented blocker or agreed fallback, not an artificial success. Do not add mandatory PoC gates.

In parallel, the Game Designer can refine the [MVP candidate](design/COMPUTER_EXPANSION.md) without promising APIs. The Project Lead coordinates licensing and contribution work ([#5](https://github.com/s097t0r1/inzoi-technology-expansion/issues/5), [#3](https://github.com/s097t0r1/inzoi-technology-expansion/issues/3)). No game implementation beyond experiments is authorized by this roadmap until the M00 decision.

## M01 scope gate

After M00, select the simplest supported way to add an interaction. Prefer an additive native computer action, otherwise a clearly accessible overlay using verified game signals; if neither is workable, revise scope rather than simulate the whole game. Check whether native program types and rewards can be extended without overriding unrelated content. Keep necessary adapters and standalone rules/tests in M01, not a separate general-purpose simulation foundation.

Candidate: one small useful program or technology activity with a meaningful user-facing result and verified native skill integration if feasible. The exact list, duration, rewards and progression depend on the installed build and a short playtest.

Out of M01: Zer0, full freelance platform, elaborate progression, real-world security tooling, venue creation, company/market simulation, and replacement of native programming.

## Later design gates

- M02: validate how assignments can coexist with native freelance and career mechanics. Scope [Zer0](design/ZER0.md) as a separate in-game contract application, with an optional later social community increment. Use only fictional authorized assignments, invented game data and non-operational educational challenges. Custom application entry, activity completion and character/save isolation must be verified before implementation. Social features may move to a later increment; no change to M00 or M01 exit criteria.
- M03: investigate existing locations, group events and interactive equipment before proposing a new venue. A venue and membership business are optional; they are not required to ship M01 or M02.
- M04: prioritize compatibility, quality and documentation over feature count. A playable preview may be shared earlier after required checks and distribution review.

## Historical scope

The prior Software Engineering, ZoiHub, market, startup, hardware-product and crowdfunding overhaul is paused. Do not treat its milestone sequence, simulations, formula drafts or estimates as active requirements. See the [archive](archive/README.md) for retained experiments and design documents. Reintroducing any such system requires a new owner-approved decision.

# Roadmap v0.2 — proposed refinement

Status: draft, subject to Product Owner review after each milestone. This refinement follows the [software engineering design review (PR #12)](https://github.com/s097t0r1/inzoi-technology-overhaul/pull/12); it does not authorize implementation or advance M00. No calendar estimates until technical feasibility is established.

| Milestone | Scope | Exit criteria | Target |
|---|---|---|---|
| M00 | Technical proof of concept | Evidence-backed results for all nine capability checks; blockers and fallbacks documented; proceed/pivot decision | 0.0.x |
| M01 | Simulation foundation | Engine-independent simulation, clock, events, persistence and tests; a minimal integration adapter where possible | 0.0.x |
| M02 | Software engineering | One complete playable solo product lifecycle: limited fixed type/features, work sessions, design and quality choices, defects, release, feedback and update or stop; meaningful choices tied to character life | 0.1.0 |
| M03 | ZoiHub and open source | Contribution, review, maintenance and reputation loop; autonomous projects | 0.2 |
| M04 | Market | ZoiStore, aggregate demand, buyer segments, simplified autonomous competitors, pricing, phased monetization and promotion, operating costs | 0.3 |
| M05 | Technology business | Companies, employees, separate finances, simulated investment, failure and ownership transfer (subject to design review) | 0.4 |
| M06 | Hardware engineering | Component selection, prototype, firmware, testing and manufacturing loop | 0.5 |
| M07 | ZoiStarter | Crowdfunding with fulfillment and consequences | 0.6 |
| M08 | Technology ecosystem | Coherent interactions, research, obsolescence and progression | 0.9 |
| M09 | Public release | Compatibility, balance, regression tests, documentation and distribution review | 1.0 |

## Current sprint: 001

- SDK researcher: review official documentation and plan reproducible M00 experiments.
- Software architect: draft minimal integration boundaries, without binding to unverified APIs.
- Game designer: propose the independent software developer loop and smallest enjoyable vertical slice.
- Project lead: coordinate decisions and reassess scope after M00.
- Codex: configure and execute experiments once prerequisites are known.

## Proposed design boundaries and validation

- **M00:** Windows setup and experiments remain the implementation priority (#1, #6, #8). Text playtesting may run in parallel, without changing capability status. No production gameplay or numeric balance commitments during this stage.
- **M02:** Begin with one fixed product type, a small feature catalogue and meaningful prerequisites, manual working sessions, stage decisions, independent effort, hidden defects, one release and one feedback/update-or-stop decision. Use a simple prepared reward/feedback model. Native skill mapping and life integration depend on M00; paper tests may supply their own values. Full ZoiStore, six monetization models, paid promotion and recurring expenses are out of scope for this slice.
- **M03:** Introduce open collaboration and reputation; expand only after the core product lifecycle works.
- **M04:** Add market mechanics incrementally: aggregate demand and simple store first, then competing products and acquisition, then pricing/monetization and costs. Keep a simulated product ledger independent of native household funds. No requirement to implement all six monetization models in the first market increment. Validate adoption cadence, user conservation, trends and hosted-service shutdown obligations.
- **M05:** Introduce company ownership, transfer and separate accounts where feasible. Never assume household money is personal or corporate money; use only verified game bridges. Transfer/open-source maintenance rules may span M03 and M05; defer the exact contract.
- **Later:** Hardware and crowdfunding retain their existing milestones. Full professional specializations, languages/frameworks, hybrid product categories, autonomous schedules, detailed competitor operations and intergenerational inheritance remain backlog ideas without a delivery milestone.

### Design review gate before M02

1. Run paired text playtests of a small early release and an ambitious release against identical time/skill constraints; change one condition and replay.
2. Check pacing, meaningful stage decisions, beginner viability, independent effort tradeoffs, and the release/defect state lifecycle; keep observations separate from rules.
3. Refine the candidate rules and only then propose a mathematical balance model. An optional standalone interactive prototype requires owner agreement. No numerical targets or production code are approved by the design review.
4. After M00, review native integration evidence, agree the smallest feature catalogue, skill mapping, reward and fallbacks, and obtain owner approval before starting M02.

## Community track

Public repository, contribution guidelines, license review, community feedback and development logs. Consider broader announcements after a demonstrable prototype. Community ideas go into Issues; scope changes require review.

## Gates

M00 is the current implementation focus. Design exploration may run in parallel. Later milestones are a backlog, not commitments. M02 should include a minimal reward/feedback loop; full market simulation follows later. Do not add entire subsystems to the MVP without a scope decision.

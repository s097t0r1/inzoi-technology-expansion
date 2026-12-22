# Roadmap v0.2 — Expansion First

Status: draft PR; Product Owner approved the Expansion First direction and M01.5 on 22 December 2026. The implementation gate remains M00. Detailed scope, balance, and SDK bindings are conditional on evidence. This refinement preserves the [Software Engineering design (PR #12)](https://github.com/s097t0r1/inzoi-technology-overhaul/pull/12). No calendar estimates until technical feasibility is established.

| Milestone | Scope | Exit criteria | Target |
|---|---|---|---|
| M00 | Technical proof of concept | Evidence-backed results for all nine capability checks; blockers and fallbacks documented; proceed/pivot decision | 0.0.x |
| M01 | Simulation foundation | Minimal independent core and verified adapters needed for the first expansion; clock, persistence and tests only to the extent required by the approved scope | 0.0.x |
| M01.5 | Computer & Programming Expansion | First playable extension of native computer activities and programming; at least one complete new activity with clear outcome, verified skill integration where feasible, and no regressions to native gameplay | 0.1.0 |
| M02 | Software engineering | One complete playable solo product lifecycle: limited fixed type/features, work sessions, design and quality choices, defects, release, feedback and update or stop; meaningful choices tied to character life | 0.1.x |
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
- Game designer: prior Software Engineering draft and exploratory PT-001 are retained for M02; propose a small native-first expansion candidate only after SDK constraints are known.
- Project lead: coordinate decisions and reassess scope after M00.
- Codex: configure and execute experiments once prerequisites are known.

## Expansion First — approved direction

Native First: extend and reuse existing game mechanics when supported rather than reimplementing programming, publication, freelance licensing, jobs or life simulation. The [official v0.8.0 notes](https://playinzoi.com/en/news/9960) establish existing career, team project and freelance/publishing systems; they do not establish extension APIs. Record actual game version and inspect the installed build. The scope of every integration remains conditional.

M01.5 comes between M01 and M02. A technical spike after M00 determines whether new native computer interactions, program types and progression can be extended safely. If native extension is not possible, evaluate a distinct overlay activity using verified integration, or revise scope with the Product Owner. Avoid duplicate rewards, parallel skill systems and destructive changes to existing data.

### Proposed first playable scope (M01.5)

- A small set of new computer activities and/or fictional programs or utilities, preferably using native interaction, animation and skill mechanisms where verified.
- One end-to-end activity with clear skill prerequisite (if verified), completion/cancellation and player-visible outcome. Verify repeat use, save compatibility where state is stored, and no interference with original interactions.
- Authorized, fictional security-audit or educational puzzle activities may be considered if the existing extension mechanism supports them. No real targets, tools or operational attack mechanics.
- Exclude full product lifecycle, market simulation, independent finance and career systems, fictional underground storylines, and new venues from the first release.
- No mandatory number of activities or fixed implementation technology before M00. The exact first playable scope is a post-PoC owner decision.

### SDK research allocation

- M00: retain all nine existing experiments. Within POC-08 observe an existing computer action and test whether a distinct new action can be registered; POC-05 covers skill reads and POC-03 covers UI. Do not add new mandatory capability gates.
- Post-M00 spike: program type/category extensibility, native skill progress, animation reuse and additive versus overriding data changes. Check publication/reward ownership and compatibility where applicable.
- M01.5 follow-up: freelance extension only if needed for the approved scope. Career, venue and group-event integration remain later backlog research.

## Proposed design boundaries and validation

- **M00:** Windows setup and experiments remain the implementation priority (#1, #6, #8). Text playtesting may run in parallel, without changing capability status. No production gameplay or numeric balance commitments during this stage.
- **M01:** Implement only the necessary simulation boundaries and verified adapters; avoid building future domain modules in advance.
- **M01.5:** Release the smallest useful native-first expansion, subject to the technical and owner gates above.
- **M02:** Begin with one fixed product type, a small feature catalogue and meaningful prerequisites, manual working sessions, stage decisions, independent effort, hidden defects, one release and one feedback/update-or-stop decision. Use a simple prepared reward/feedback model. Native skill mapping and life integration depend on M00; paper tests may supply their own values. Full ZoiStore, six monetization models, paid promotion and recurring expenses are out of scope for this slice.
- **M03:** Introduce open collaboration and reputation; expand only after the core product lifecycle works.
- **M04:** Add market mechanics incrementally: aggregate demand and simple store first, then competing products and acquisition, then pricing/monetization and costs. Keep a simulated product ledger independent of native household funds. No requirement to implement all six monetization models in the first market increment. Validate adoption cadence, user conservation, trends and hosted-service shutdown obligations.
- **M05:** Introduce company ownership, transfer and separate accounts where feasible. Never assume household money is personal or corporate money; use only verified game bridges. Transfer/open-source maintenance rules may span M03 and M05; defer the exact contract.
- **Later:** Hardware and crowdfunding retain their existing milestones. Full professional specializations, languages/frameworks, hybrid product categories, autonomous schedules, detailed competitor operations and intergenerational inheritance remain backlog ideas without a delivery milestone. A community technology makerspace (Hackerspace) is a proposed later venue for learning, electronics, creative collaboration and educational competitions; no venue or group-event system is in the MVP.

### Design review gate before M02

Prior exploratory PT-001 received a 4/5 player rating. It was a single text session, not a game integration or controlled balance test. Preserve the Software Engineering draft and observations for M02; its playtesting is not a gate for M01.5.

1. Run paired text playtests of a small early release and an ambitious release against identical time/skill constraints; change one condition and replay.
2. Check pacing, meaningful stage decisions, beginner viability, independent effort tradeoffs, and the release/defect state lifecycle; keep observations separate from rules.
3. Refine the candidate rules and only then propose a mathematical balance model. An optional standalone interactive prototype requires owner agreement. No numerical targets or production code are approved by the design review.
4. After M00, review native integration evidence, agree the smallest feature catalogue, skill mapping, reward and fallbacks, and obtain owner approval before starting M02.

## Community track

Public repository, contribution guidelines, license review, community feedback and development logs. Consider broader announcements after a demonstrable prototype. Community ideas go into Issues; scope changes require review.

## Gates

M00 is the current implementation focus. Design exploration may run in parallel. Later milestones are a backlog, not commitments. M01.5 is the first playable expansion; M02 remains a deeper lifecycle with a minimal reward/feedback loop, and full market simulation follows later. The provisional release labels are 0.1.0 for M01.5 and 0.1.x for M02; subsequent labels are unchanged. Do not add entire subsystems to the MVP without a scope decision.

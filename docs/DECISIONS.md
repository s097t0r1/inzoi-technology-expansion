# Decision log

Current project: Technology Expansion. Strategic decisions are distinct from verified SDK capabilities and approved implementation details.

| ID | Status | Decision |
|---|---|---|
| D-001 | Accepted | Public development and an open project; applicable game/SDK redistribution requirements remain under review. |
| D-002 | Accepted | GitHub is the shared documentation/backlog; Codex supports implementation and testing. |
| D-003 | Proposed, conditional | [Separate custom rules from native integrations](adr/003-m00-simulation-boundary.md) only where custom rules are necessary. No general simulation core required. |
| D-004 | Accepted | Keep M00 as the technical feasibility gate; design exploration may run in parallel. |
| D-005 | Proposed | English public documentation; Russian internal discussions. |
| D-006 | Recorded, review pending | The repository already contains an MIT LICENSE file. The pivot does not alter it. Review applicable modding/distribution requirements separately in issue #5. |
| D-007 | Proposed | Use short-lived branches and PR review; owner authorizes merges. |
| D-008 | Superseded | Independent software development as first playable slice is replaced by the native-first computer expansion. |
| D-009–D-014 | Archived | Previous product lifecycle and market design proposals from PR #12/#13 are not active requirements. |
| D-015 | Accepted | Native First / Expansion First: reuse supported native mechanics before creating additional systems. |
| D-016 | Superseded | Intermediate M01.5 in the old overhaul sequence is replaced by M01 in the reset roadmap. |
| D-017 | Archived | Previous software lifecycle design and PT-001 observations are retained for historical reference, not scheduled development. |
| D-018 | Proposed | A Hackerspace community venue and technology activities are a future concept, subject to capability and scope review. |
| D-019 | Accepted | Rename and refocus the project as Technology Expansion. Pause the overhaul vision and its milestone sequence; focus on computer/programming expansion and later technology activities. |
| D-020 | Proposed | Use the reset milestone sequence M00–M04 and provisional release labels; owner reviews exact M01 feature list after the PoC. |
| D-021 | Proposed | Keep technology freelancing and fictional educational cybersecurity challenges as a later increment, not a prerequisite for the first release. |
| D-022 | Accepted (concept only) | Zer0 is a separate fictional in-game cybersecurity contract application and potential social community, not a narrative-only mystery or minigame. [Concept](design/ZER0.md). Its exact feature set, M02 delivery, balance and integration remain proposed. |
| D-023 | Accepted (gameplay targets only) | Keep A06, A10, A11 and P01–P27 from [the catalog](design/PROGRAMMER_ACTIVITIES.md). Apply the owner-selected rules for [ZoiCode](design/A06_ZOICODE.md) and [ZOverflow](design/A10_ZOVERFLOW.md). A02 remains undecided. |

D-019 records the Product Owner's direction on 22 December 2026. D-015 remains accepted. D-016 and D-017 are replaced in practice by the reset; the former proposals and decisions remain accessible in [archive/README.md](archive/README.md).

D-022 records the Product Owner's clarification on 22 December 2026. It refines D-021 without changing the M00 gate or approving production work. The first Zer0 slice and deferred social features are planning recommendations.

D-023 records the Product Owner's selections on 23 December 2026. A11 covers contributing to a project on ZoiHub. The full platform remains archived. The [research note](research/PROGRAMMING_XP_AND_EMOTIONS.md) separates table observations from runtime checks. M00 and release scope remain unchanged.

No new SDK capability has been experimentally confirmed by the pivot. Do not approve specific APIs, game balance, detailed feature counts or release dates without evidence and a scope decision. Preserve historical context when recording changes.

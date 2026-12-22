# Decision log

| ID | Status | Decision |
|---|---|---|
| D-001 | Accepted | Pursue public development and an open-source project, with licensing review before granting a license. |
| D-002 | Accepted | Use the GitHub repository as shared project documentation and backlog, with Codex for code and test work. |
| D-003 | Proposed | [Separate simulation core from inZOI via adapters](adr/003-m00-simulation-boundary.md). |
| D-004 | Proposed | Prioritize M00 before full implementation; explore gameplay in parallel. |
| D-005 | Proposed | English public documentation, Russian internal discussions. |
| D-006 | Proposed | MIT license, subject to review of applicable terms and owner approval. |
| D-007 | Proposed | Use short-lived feature, fix, experiment and docs branches with PR review after initial setup. |
| D-008 | Superseded | First playable vertical slice is independent software development. Replaced for the initial release by D-016; retained as the direction of M02 under D-017. |
| D-009 | Proposed | Use a universal fixed-product-type and feature-level system with explicit prerequisites; deeper language/framework selection and hybrid types are deferred. |
| D-010 | Proposed | Favor manual work sessions and independent characteristic effort with diminishing returns; skill and difficulty influence quality more than speed. Pacing and opportunity costs need playtesting. |
| D-011 | Proposed | Prefer a minimal skill mapping (Programming for technical work/testing, Creativity for design and later promotion), conditional on native skill availability and progression experiments. No extra testing skill in the proposed M02 slice. |
| D-012 | Proposed | Use persistent hidden defects per development pass, separate discovery and repair, release warnings and an update-or-stop loop. Define behavior for scope changes, unchanged builds and reloads before implementation. |
| D-013 | Proposed | Limit the first M02 vertical slice to one fixed product type, simple reward and feedback; introduce full ZoiStore, market, monetization and costs in M04, and company ownership/transfer in M05 subject to review. |
| D-014 | Proposed | Test the gameplay loop in text before tuning numeric formulas or approving a standalone interactive prototype for M02. M00 technical experiments remain the implementation priority. |
| D-015 | Accepted | Adopt Native First / Expansion First: reuse and expand supported native computer and programming mechanics before replacing them; retain independent core boundaries for custom simulation. SDK support remains unverified. |
| D-016 | Accepted | Insert M01.5 Computer & Programming Expansion as the first playable release after M00 and a minimal M01 foundation. Exact feature scope awaits SDK evidence and Product Owner review. M00 priority and nine checks remain unchanged. |
| D-017 | Accepted | Preserve Software Engineering (PR #12) and PT-001 observations for later M02; do not treat the draft or its numbers as approved implementation rules. |
| D-018 | Proposed | Retain Hackerspace as a separate long-term community venue concept, outside M01.5. Schedule only after relevant SDK research and owner approval. |

D-009–D-014 remain proposed recommendations derived from [PR #12](https://github.com/s097t0r1/inzoi-technology-overhaul/pull/12), applicable to the deeper M02 design. D-015–D-017 record the Product Owner's approval of the revised direction on 22 December 2026. No SDK capability or game balance has been experimentally validated by this review.

Accepted means established project direction, not proof of feasibility. Proposed decisions require owner review. Record changes with context, alternatives, rationale and consequences. Avoid retroactively marking hypotheses as facts.

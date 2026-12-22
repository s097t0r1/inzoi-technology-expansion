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
| D-008 | Proposed | First playable vertical slice is independent software development. |
| D-009 | Proposed | Use a universal fixed-product-type and feature-level system with explicit prerequisites; deeper language/framework selection and hybrid types are deferred. |
| D-010 | Proposed | Favor manual work sessions and independent characteristic effort with diminishing returns; skill and difficulty influence quality more than speed. Pacing and opportunity costs need playtesting. |
| D-011 | Proposed | Prefer a minimal skill mapping (Programming for technical work/testing, Creativity for design and later promotion), conditional on native skill availability and progression experiments. No extra testing skill in the first slice. |
| D-012 | Proposed | Use persistent hidden defects per development pass, separate discovery and repair, release warnings and an update-or-stop loop. Define behavior for scope changes, unchanged builds and reloads before implementation. |
| D-013 | Proposed | Limit the first M02 vertical slice to one fixed product type, simple reward and feedback; introduce full ZoiStore, market, monetization and costs in M04, and company ownership/transfer in M05 subject to review. |
| D-014 | Proposed | Test the gameplay loop in text before tuning numeric formulas or approving a standalone interactive prototype. M00 technical experiments remain the implementation priority. |

D-009–D-014 are Project Lead recommendations derived from [PR #12](https://github.com/s097t0r1/inzoi-technology-overhaul/pull/12), pending Product Owner approval and design validation. D-008 remains proposed; no SDK capability or game balance has been validated by this review.

Accepted means established project direction, not proof of feasibility. Proposed decisions require owner review. Record changes with context, alternatives, rationale and consequences. Avoid retroactively marking hypotheses as facts.

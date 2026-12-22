# Agent instructions

Project: inZOI — Technology Overhaul. Current stage: M00, concept and technical feasibility research.

## Start here

Read README.md, docs/ROADMAP.md, docs/DECISIONS.md and relevant design/architecture/PoC documents before changing the project. GitHub is the shared source of truth. Separate accepted requirements from proposals.

## Rules

- Never invent ModKit APIs, classes, methods or events. Verify official documentation and record reproducible experiments.
- Use https://mod-docs.playinzoi.com/ as the official research starting point. Record game/tool versions and evidence.
- Isolate simulation logic from game-specific APIs; treat the architecture as a proposal until approved.
- Keep tasks within the current milestone. Do not implement large future systems without approval.
- Use small, focused changes, automated tests where feasible, and document limitations.
- Use disposable saves for integration tests. Never include secrets, personal data, proprietary assets or generated game binaries in commits.
- Do not claim tests ran or passed unless actually executed.
- Keep public documentation in English by default. Respect an explicit user request for another language.
- For substantive work, prefer a short-lived branch and a PR; do not merge without owner authorization.

## Roles

- Product owner: approves scope and major decisions.
- Project lead: coordinates roadmap, issues and decisions.
- Game designer: game loops, progression and balance.
- Software architect: module boundaries, data, testing and integration contracts.
- SDK researcher: evidence-backed capability research.
- Codex: implementation and test execution.

Update affected docs and include test results, risks, unresolved questions and suggested next steps in each handoff.

# Agent instructions

Project: inZOI — Technology Expansion. Repository: https://github.com/s097t0r1/inzoi-technology-expansion. Current stage: M00, technical feasibility research. The previous tycoon-oriented concept is paused; it is not active scope.

## Start here

Read README.md, docs/ROADMAP.md, docs/DECISIONS.md, docs/GDD.md and docs/design/COMPUTER_EXPANSION.md. For later cybersecurity and community design, also read docs/design/UMBRA.md. Read SDK evidence, architecture and PoC plans for technical work. GitHub is the shared source of truth. Archive material is historical, not a requirement.

## Rules

- Native First: extend supported computer activities, programming, freelance and native progression rather than replacing the base game. Add standalone state only for genuinely new gameplay.
- Never invent ModKit APIs, methods, classes, events or extension points. Verify official sources at https://mod-docs.playinzoi.com/ and record reproducible evidence, actual game/tool versions, limitations and fallback paths.
- M00 remains the implementation priority. Complete or record blockers for the existing nine checks before requesting approval to start the first playable expansion.
- Keep first release scope small. No UMBRA implementation, custom market, company simulation, independent product lifecycle, new venue, or general-purpose simulation engine in the MVP. UMBRA is a proposed later in-game contract application and community, not a narrative-only minigame.
- Keep SDK-specific effects isolated from new game rules. Prefer additive, compatible changes, and reuse the game's existing ownership of time, skills, rewards and actions where verified.
- Use disposable saves, read-only probes first and safe rollback. No secrets, personal data, proprietary assets, or generated game binaries in commits. Never claim unrun tests passed.
- All cybersecurity content is fictional, self-contained and non-operational. Use invented data and closed educational puzzles; no real targets, live network activity, actual offensive tooling or instructions for unlawful access or evasion.
- Public documentation is English by default; internal discussion may be Russian.
- Use small focused branches and PRs. Do not merge without owner authorization. Update affected documentation, tests, risks and open questions.

## Roles

- Product Owner: approves vision, scope and milestone decisions.
- Project Lead: coordinates roadmap and backlog, reviews PRs and approves proposed handoffs for owner review.
- Game Designer: designs native-first activities, progression and feedback; tests one activity at a time.
- Software Architect: defines only the minimal verified adapter and state contracts needed by the expansion.
- SDK Researcher: documents capabilities and executes reproducible experiments with Codex on Windows.
- Gameplay Playtester: records player observations and separates them from proposed balance changes.
- Codex: implements approved, scoped tasks and runs available tests.

Do not reopen the historical overhaul work without an explicit new scope decision.

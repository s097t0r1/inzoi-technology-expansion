# Computer & Programming Expansion — first playable design

**M01 candidate, draft.** The project direction is approved; no particular interaction, value or implementation is approved yet. M00 experiments remain first.

## Player experience

A Zoi already has a computer, everyday obligations and possibly a programming-related career. The player can choose a new activity that offers something distinct from the existing game. The Zoi completes the activity as part of normal gameplay, receives an understandable result, and returns to normal life.

## Candidate activities

| Idea | Added player choice | Possible outcome | Dependency |
|---|---|---|---|
| Create a small utility | Select a simple purpose from a limited catalog | Completed fictional program or a result shown in the game's existing workflow | New native program type or verified additive activity |
| Run fictional diagnostics | Choose what to check in a simulated sample | Readable report, optional follow-up | New computer interaction or overlay |
| Organize or recover fictional data | Select a harmless in-game task and review outcome | Completed task, clear feedback | Same interaction mechanism; no real filesystem access |

Start with one of these, not all three. Evaluate the installed game first so an activity never duplicates a native option without adding value. All input and output is fictional game content.

See the [technical specification](PROGRAMMER_ACTIVITIES.md) for individual activities, software project briefs and acceptance tests. The proposed first test is A01, a short diagnostic exercise with a sample report. The remaining entries are candidates for later review.

## Interaction lifecycle

- Entry: use the native computer menu or verified overlay access. Display available choices and prerequisites.
- Start: bind to the correct Zoi and context. A click alone is not proof that work started.
- Work: prefer native action lifecycle and game time. The activity must coexist with interruptions and player control.
- End: distinguish completion, cancellation, failure and unavailable capability. Show a short result and avoid awarding the outcome twice.
- Repeat: verify another use and any native skill/reward progression. A missing native API does not justify an artificial second skill or financial system.

If native Programming is available, reuse it for eligibility/progression only after evidence; any new skill mutation needs its own read-back test. Do not choose a parallel skill system automatically.

## Acceptance criteria for the first playable release

- One complete new activity can be accessed and completed in the installed game, with a recognizable effect or result.
- Requirements and feedback are visible; unsupported data is handled without misleading the player.
- It applies to the right Zoi and does not affect an unrelated player's household or character.
- Cancellation, repeated execution, actor switching, pause and normal native computer activities are checked where relevant.
- If mod-owned state is required, save isolation and reload behavior are verified; otherwise prefer stateless design.
- The existing computer actions remain usable; verify the mod disabled and enabled in disposable saves.
- No real-world networking, actual file recovery, operational security tooling or hidden activity outside the game.

## Deferred

Native freelance extension, different programs/levels, educational competitions, the separate [Zer0 application](ZER0.md) and Hackerspace are later options. A full independent software product lifecycle or market is explicitly not required for M01.

## Next steps

Finish M00, select the smallest confirmed extension path and produce a short implementation issue with version, dependencies, scope and test evidence requirements. Playtest that activity before increasing the catalog. Do not freeze formulas, thresholds, durations or rewards before evidence.

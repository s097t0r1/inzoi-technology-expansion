# Computer & Programming Expansion — first playable design

**M01 candidate.** [D-023](../DECISIONS.md) records the selected gameplay targets. Implementation depends on M00 review.

## Player experience

A Zoi already has a computer, everyday obligations and possibly a programming-related career. The player can choose a new activity that offers something distinct from the existing game. The Zoi completes the activity as part of normal gameplay, receives an understandable result, and returns to normal life.

## Proposed first test

Test [A06 — ZoiCode](A06_ZOICODE.md) alone first, subject to the M00 decision. Verify the Programming requirement, duration, XP and emotional effects through native feedback. Check cancellation before testing repeated runs.

The [catalog](PROGRAMMER_ACTIVITIES.md) also contains [A10 — ZOverflow](A10_ZOVERFLOW.md), A11 contributions to ZoiHub projects and 27 program types. Validate one action at a time. Compare against the unmodified game before introducing an addition.

## Interaction lifecycle

- Entry: use the native computer menu or verified overlay access. Display available choices and prerequisites.
- Start: bind to the correct Zoi and context. A click alone is not proof that work started.
- Work: prefer native action lifecycle and game time. The activity must coexist with interruptions and player control.
- End: distinguish completion, cancellation, failure and unavailable capability. Use native feedback for A06 and A10. Avoid duplicate rewards.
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

Finish M00, select the smallest confirmed extension path and produce a short implementation issue with version, dependencies, scope and test evidence requirements. Playtest that activity before increasing the catalog. Report any mismatch between the design targets and observed behavior for owner review.

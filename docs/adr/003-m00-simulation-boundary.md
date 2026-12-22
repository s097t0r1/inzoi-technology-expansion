# ADR 003 — Isolate the M00 simulation step from inZOI

**Status** — Proposed under [D-003](../DECISIONS.md). Product Owner review pending. All ModKit bindings remain provisional pending SDK Researcher confirmation.

## Problem

We need to check whether one computer action can produce a reproducible result for the right Zoi. A failed game integration should be distinguishable from a broken simulation rule.

## Context and constraints

[M00](../ROADMAP.md) investigates feasibility. The [nine checks](../TECHNICAL_POC.md) may succeed independently. An observable balance change, for example, says little about account ownership or retry safety. Runtime, save lifecycle and action delivery remain open. [Issue #4](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/4) calls for a design only.

## Options

| Approach | Benefit | Cost or risk |
|---|---|---|
| Put rules in game callbacks | Shortest path to a single integration experiment | Replays depend on the host. Callback order and UI state can silently change results. |
| Pure transition plus a small application layer | Replays use plain data. Each adapter can be tested or disabled independently. | Requires explicit normalization and a few fake adapters. Fakes can disagree with the game. |
| Persist an event log and build a general scheduler | Supports detailed history and autonomous activities | Requires ordering, replay and migration policies before the host's timing and storage constraints are known. |

## Recommendation and rationale

Choose the pure transition. Pass values in, return state and facts, and keep effects in the application. The [worked example and contracts](../ARCHITECTURE.md) exercise identity, elapsed time, cancellation and restore without coupling those concerns to a funds write. A small snapshot is sufficient because the probe deliberately drops unfinished work on reload.

## Incremental plan and dependencies

1. **M00 design.** Review the contracts, failure behavior and standalone cases. No production modules or runtime selection.
2. **M00 evidence.** After environment setup and minimal loading checks, the SDK Researcher and Codex can run [the individual probes](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/8). Record unsupported paths and blockers in the [register](../API_CAPABILITIES.md). A synthetic action or in-memory store leaves its game check open.
3. **M01, conditional on the milestone decision.** Implement the pure step and fake suite first. Substitute verified adapters one at a time, starting with read-only observations. Compare recorded inputs against standalone replay before enabling writes.

## Risks and verification criteria

- **Unstable identity or restore point.** Keep state session-only until two actors and two saves remain distinct after reload and rollback.
- **Ambiguous time or action order.** Verify pause, speed changes, cancellation and duplicate completion. Reject ambiguous attempts even if that loses provisional progress.
- **Uncertain financial outcome.** Simulate a lost response. Verify one submission and no replay after restore. Keep live writes isolated from gameplay.
- **Fake adapter drift.** Compare each verified game trace with the corresponding fixture. Revise the contract if the adapter cannot supply its inputs reliably.

The Project Lead and Product Owner can review each fallback against the M00 exit gate. Approval of this design alone cannot establish SDK feasibility.

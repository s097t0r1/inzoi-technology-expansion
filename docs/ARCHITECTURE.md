# M00 simulation architecture

**Proposed · [D-003](adr/003-m00-simulation-boundary.md) · [Issue #4](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/4)**

Can we account for one Zoi's time at a computer, stop on cancellation, and restore the right result after reload? This small example tests the boundary. It sets no gameplay rules, prices or rewards.

All names below are project pseudocode. **Every inZOI binding is provisional** until the SDK Researcher records evidence in the [capability register](API_CAPABILITIES.md). Evaluate each [M00 experiment](TECHNICAL_POC.md) separately once its prerequisites are met. POC-01 and POC-02 cover loading and tooling. Neither is a runtime dependency of the core.

## Responsibilities

Arrows show the flow of inputs and results. Only the outer adapters know game types.

```mermaid
flowchart TD
    UI["UI or test driver"] -->|Intent| App["Application"]
    App -->|View data| UI
    Host["Game or fake adapters"] -->|Observations| App
    App -->|Explicit requests| Host
    App -->|State and ordered input| Core["Pure simulation step"]
    Core -->|Next state and facts| App
    App -->|Checkpoint| Store["Save adapter or memory"]
    Store -->|Snapshot| App
```

- **Core** owns the transition rules and plain values. No callbacks, SDK objects, UI, storage, system time or implicit randomness. Identical state and ordered inputs yield identical state and facts.
- **Application** owns the ports below. It validates context, orders inputs, calls the core and handles effects. Process one input at a time. A fact describes a completed transition and cannot authorize a payment.
- **Adapters** translate observations and requests. The UI submits intent and renders a read-only view. A button click alone cannot establish that work started.

Keep these as logical boundaries. One small module per responsibility is enough if [M01](ROADMAP.md) proceeds. Defer the [gameplay domains](GDD.md), including Engineering, Skills, Finance and Market, until their rules are needed. Reading a skill or probing funds does not require building either domain.

## Application ports

Each port can report `Unavailable(reason)`. Keep missing data distinct from zero, cancellation and an empty save. Disable only the affected path and record the blocker.

| Experiment | Proposed contract | Evidence needed for a game adapter |
|---|---|---|
| POC-03 | `submit(intent)`, `render(view)` | Observe an interaction and return control to the game. Use a test driver meanwhile. |
| POC-04 | `currentActor() → ActorKey` | Distinguish two Zois, switch back and test stability after reload. |
| POC-05 | `readSkills(actor) → levels` | Compare each actor's levels with the game UI. Keep this read optional. |
| POC-06 | `sample() → (tick, paused)` | Establish units, ordering, rollover, pause and speed behavior before converting samples. |
| POC-07 | `balance(target) → amount`, `apply(operation) → outcome` | Establish the account owner, units, permitted changes and read-back behavior. |
| POC-08 | `requestComputerWork(actor)`, `observe() → lifecycle input` | Demonstrate a new action and correlate start, cancellation and completion with the correct actor and attempt. |
| POC-09 | `currentScope() → SaveKey`, `load(key) → snapshot or Missing`, `save(key, snapshot) → result` | Identify the loaded save, its restore point and safe write timing. Prove isolation across restarts. |

### Identity and save scope

Use opaque keys. `SaveKey` identifies the loaded save at its restore point. `ActorKey = (SaveKey, characterKey)` distinguishes actors within that scope. Display names, list positions and live object handles are unsuitable for durable lookup. Keep the mapping in the adapter. If stability is unknown, allocate session-only keys and disable durable writes and restores.

Bind each attempt to its original actor and a fresh attempt ID. On actor switch, abandon the active probe and discard uncommitted time. On load, invalidate the prior session and its pending requests before restoring. Ignore stale responses even when the same save and actor are selected again.

### Game time and action lifecycle

Normalize game time to integer ticks in a fixed unit for the snapshot schema. Sample at action boundaries and on pause or resume when observable. The `paused` flag describes the elapsed interval. Close a playing interval before entering pause. Paused or repeated samples add zero. Speed affects the observed clock, so never multiply elapsed ticks by speed. If time goes backwards, becomes unavailable or jumps ambiguously, abandon the attempt and require a fresh start. Never count real time spent outside the game.

The application builds `Input(kind, attempt, actor, tick, paused)` from lifecycle observations and clock samples. It accepts only fresh starts and matching subsequent inputs in observation order. On actor switch, missing time or ambiguous ordering, send `Cancelled` for the active attempt. Cancellation needs no clock sample. A stale result cannot cancel a newer attempt.

```text
Attempt = (attempt, actor, last, pending)
State = { totals: Map<ActorKey, ticks>, active: optional Attempt }

step(state, input):
    if input.kind == Started:
        if state.active exists: return state, []
        state.active = Attempt(input.attempt, input.actor, input.tick, 0)
        return state, []

    a = state.active
    if a is absent or (input.attempt, input.actor) != (a.attempt, a.actor):
        return state, []
    if input.kind == Cancelled or input.tick < a.last:
        state.active = empty
        return state, []

    if not input.paused: a.pending += input.tick - a.last
    a.last = input.tick
    state.active = a
    if input.kind == Sampled: return state, []

    # The only remaining validated kind is Completed.
    state.totals[a.actor] += a.pending
    state.active = empty
    return state, [WorkRecorded(a.actor, a.pending)]
```

Updates above apply to a local copy, with missing totals initialized to zero. No event bus, scheduler or random draws are needed. If chance becomes necessary later, pass an explicit draw as input and include it in replay fixtures.

### Financial operations

Keep POC-07 separate from work completion. Use one explicit `Operation(id, target, signedUnits)` with integer units and a verified target. A household balance cannot stand in for a personal or company account. Without reliable targeting or read-back, leave writes disabled.

For an authorized disposable-save probe, record the initial balance, submit once and compare the resulting balance with the expected value. Report `Applied` only on confirmed success and matching read-back, `Rejected` on definite refusal, and `Unknown` on timeout or conflicting evidence. Block duplicate IDs within the session. Stop on uncertainty and reconcile manually before any further write. Never retry automatically or replay operations on restore. The ID provides no guarantee of engine-side deduplication.

### Checkpoints and compatibility

The snapshot stores one save scope. Its encoding and storage location remain open.

```text
SnapshotV1 {
    schemaVersion = 1
    saveKey
    completedTicksByCharacter = { characterKey -> nonnegative integer }
}
```

Checkpoint only completed totals for the current `SaveKey`. Rebuild actor keys from the validated scope and character keys on restore. Reload starts idle with a new time baseline. Do not persist live handles, pending attempts or financial requests. Mod preferences alone cannot establish per-save isolation.

- On confirmed `Missing`, start empty. On read failure, malformed data, scope mismatch or unknown version, preserve the original and block writes. Never silently reset.
- Validate the entire snapshot before replacing live state. Introduce ordered, one-version migrations on copies when a second schema exists. Keep a fixture for each supported version.
- On write failure, report unsaved progress. Require a recoverable previous checkpoint before enabling durable writes. Test loading an older save separately from restarting the current one. If restore points cannot be matched, keep the probe in memory.

## Standalone verification plan

Run these cases without the game, SDK, network, real clock or filesystem. Feed action and time cases directly into `step`. Repeat them through the application and test the remaining ports there. Compare ordered facts, final state and recorded port calls against expectations. These are proposed tests.

| Fixture | Input or failure | Expected result |
|---|---|---|
| Scripted action and manual clock | Start at 10, sample at 13, pause and resume at 13, finish at 18, repeat finish | Exactly 8 ticks and one `WorkRecorded`. A direct 10 → 18 run gives the same result. |
| Action cancellation | Start at 10, sample at 13, cancel, receive late completion | No committed ticks or facts. No funds call. |
| Clock discontinuity | Start at 10, then 9 or unavailable | Attempt cleared. A fresh start at 20 and finish at 22 add only 2. |
| Fake roster and skills | Two same-name actors, switch mid-action, deliver old result, omit skills | No transferred progress. Missing skill stays unavailable. |
| Recording funds adapter | Initial 100, request +5, read 105 on success. Separately inject refusal or lost response and repeat the ID | Applied, rejected or unknown respectively. At most one write per case. |
| In-memory store | Save 8 ticks in A and 2 in B under the same character key. Recreate the application and load A, B, A | Read 8, 2, 8. No active attempt or repeated financial effect. |
| Faulting store | Corrupt, future or wrong-scope snapshot, then a separate write failure | Invalid input never replaces state or triggers a write. Failed write leaves prior checkpoint readable. |

A passing fake suite would establish internal consistency only. Run real adapter checks separately on backed-up disposable saves and record versions, steps, observations and limitations in the [experiment format](TECHNICAL_POC.md). Runtime, packaging, callback availability, storage format and test runner remain open.

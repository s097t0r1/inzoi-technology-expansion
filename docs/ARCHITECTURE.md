# Architecture — Technology Expansion

**Proposed technical design for M00/M01.** Prefer native integration over a new simulator. No production technology, API binding or extension mechanism is confirmed. The prior pure-step prototype is a historical reference; use it only if mod-owned logic requires it.

## Boundaries

```mermaid
flowchart TD
    Game[Native inZOI systems] --> Adapter[Verified integration adapters]
    Adapter --> Feature[Small feature rules]
    Feature --> Adapter
    UI[Existing computer or custom overlay] --> Feature
    Feature --> UI
    Feature -. optional .-> State[Mod-owned state]
```

- **Native game** owns character identity, skills, actions, clock, needs, rewards and saves wherever a supported integration exists.
- **Integration adapter** translates supported observations and requests. Keep game-specific identifiers, permissions, UI triggers and data edits at this boundary.
- **Feature rules** model only new decisions/outcomes. Prefer plain data and deterministic transitions when custom behavior is needed. A native activity that needs no custom core should not acquire one.
- **UI** uses native menus when feasible or a distinct verified overlay. Do not duplicate entire native apps or claim a native input event without evidence.
- **Mod-owned persistence** is optional. Separate settings from gameplay state. Never assume configuration storage is save-scoped.

## Minimal integration research

| Capability | M00 evidence or constraint |
|---|---|
| Loading / authoring | POC-01, POC-02: verified package and MCP tool inventory; no runtime architecture decision before discovery |
| UI and activity | POC-03, POC-08: distinguish request, native start, cancellation and completion; demonstrate additive extension or evaluate a fallback |
| Actor and skills | POC-04, POC-05: identity, correct actor and actual skill levels; treat identifiers as session-scoped until reload stability is verified |
| Elapsed time | POC-06: native clock units, pause, speed and rollback semantics; never count real time outside the game |
| Rewards | POC-07: controlled household-funds experiment only; prefer native rewards, do not duplicate payment or infer personal accounts |
| State | POC-09: isolation across saves and restoration; disable persistent writes when safe ordering, scope or durability is unknown |

Detailed evidence belongs in [API_CAPABILITIES.md](API_CAPABILITIES.md) and [TECHNICAL_POC.md](TECHNICAL_POC.md). Existing candidate APIs are not guarantees of behavior on the installed build.

## Lifecycle and consistency

- Use a unique attempt/session identity whenever new rules track an activity. Validate the actor and action at start and result. Ignore stale or duplicate results, including stale starts across reload or actor switches.
- A queued request is not a completed action. Distinguish cancellation, failure, missing data and success. If time or identity is ambiguous, do not issue an outcome.
- Use the native activity/reward path if available. If a custom write is approved, read back the verified target, submit once and stop on unknown results. Never replay or auto-retry an uncertain write. Do not count or grant both native and custom rewards.
- If state is necessary, distinguish loaded save identity, restore point, session and character. Validate the complete snapshot before replacement, keep a recoverable checkpoint and never silently reset incompatible data. Do not store native handles or pending effects.
- Prefer additive data changes, minimal shared-resource modifications and clear ownership. Test competing mods or data overrides where applicable; do not copy proprietary assets.

## Deferred UMBRA integration (M02, proposed)

[UMBRA](design/UMBRA.md) is a separate in-game application concept, not a replacement for native career or freelance screens. Its possible custom UI, fictional contract records and character-specific profile/history are later feature boundaries, not M00/M01 requirements. Any required save-linked state and activity/reward integration must use verified adapters; reuse native skills and outcomes where supported. The community represents fictional in-game participants only: no external service, real user accounts, messaging network or live network access. Evaluate a minimal verified UI entry or defer the feature if integration is unavailable. No implementation technology or additional module is approved here.

## Implementation process

M00: isolated probes only. M01: choose one feature, adopt the smallest required authoring and runtime strategy, define explicit contracts only for the used adapters, and test before broadening scope. No general event bus, scheduler, market engine, product catalog or standalone career system in the first release.

Use an independent test driver or fake adapters for mod-owned rules when helpful. Compare native observations with recorded expected outcomes. Test cancellation, both characters, duplicate completions, pause/speed, reload and no native regression as relevant to the selected feature. When native extensions are data-only, prioritize reproducible in-game behavior and compatibility checks instead of artificial domain layers.

The [previous simulation-boundary ADR](adr/003-m00-simulation-boundary.md) is retained as a conditional approach. Its original worked example is preserved in the [archive](archive/README.md), not a required implementation plan.

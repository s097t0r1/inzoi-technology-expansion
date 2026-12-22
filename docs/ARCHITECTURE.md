# Architecture — proposal

## Goal

Keep a standalone simulation core independent of inZOI APIs and UI.

```mermaid
flowchart TD
    Game[inZOI] --> Adapter[Integration adapters]
    Adapter --> App[Application orchestration]
    UI[UI] --> App
    App --> Core[Simulation core]
    App --> Store[Persistence adapter]
```

## Proposed domain boundaries

Technology, Skills, Research, Engineering, Products, Components, OpenSource, Crowdfunding, Market, Consumers, Companies and Finance. Cross-cutting concerns: SimulationClock, Persistence, InZOIIntegration and UI. Boundaries remain subject to research and design.

## Principles

- Explicit interfaces for character identity, skills, time, finances, actions and saves.
- Core owns simulation rules; UI renders state and submits commands.
- Deterministic tests using injected time and randomness where practical.
- Versioned save data, migration strategy and isolated integration tests.
- Keep early architecture simple. Avoid premature frameworks and performance assumptions.
- Never assume an API exists until supported by evidence.

## Technical PoC scope

Minimal adapter experiments, no full domain implementation. Sketch fake adapters and standalone test strategy only where useful. Runtime language, loading mechanism, execution model and persistence format remain undecided. Lua, HTML/CSS/JS and MCP are candidates pending SDK research.

## Open questions

Identity lifetime across saves, supported clock semantics, transaction consistency, UI bridge, execution constraints, save lifecycle, test harness and compatibility.

# ADR 003 — Conditional isolation of custom gameplay rules

**Status:** Proposed reference, narrowed after the project pivot. See [D-003 and D-015](../DECISIONS.md). The first expansion does not require a general simulation core.

## Problem

If one new computer activity needs mod-owned rules that cannot be represented by native data, we must be able to test the rules without assuming an inZOI binding works. If the game can already own the action and outcome, avoid adding a duplicate simulation.

## Options

| Approach | Benefit | Cost or risk |
|---|---|---|
| Additive native data/action extension | Reuses game behavior and minimizes custom code | Depends on verified SDK extension support and compatibility |
| Small feature rules plus application/adapter | Testable custom behavior with explicit effects | Additional normalization, state and fake adapters |
| General event log/scheduler/engine | Potentially supports large simulations | Unjustified for first expansion; out of active scope |

## Recommendation

Prefer verified native mechanics. Use plain-value deterministic transitions and a small adapter only if required by a custom feature. Keep effects and persistence outside those rules, and avoid duplicate native rewards or skill progression. Choose the approach after the [M00 experiments](../TECHNICAL_POC.md), not on this ADR alone.

Validate actor, attempt, action and save scope; treat unknown outputs as unavailable, handle cancellation and stale results, and never retry uncertain mutations. Preserve the earlier worked example as a [historical technical reference](../archive/README.md). Current contracts and compatibility conditions are in [ARCHITECTURE.md](../ARCHITECTURE.md).

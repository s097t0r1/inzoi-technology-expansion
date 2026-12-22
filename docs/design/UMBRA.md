# UMBRA — cybersecurity freelance application and community

**Status:** concept clarified by the Product Owner; feature details remain Draft. Proposed placement: M02, after the first playable Computer & Programming Expansion. No implementation or new SDK capabilities are approved.

## Purpose

UMBRA is a distinct fictional application inside inZOI where a Zoi can find cybersecurity-related freelance assignments and, over time, participate in a technology-focused social community. It is neither a browser nor a standalone minigame or narrative storyline. The application gives the programming skill and computer gameplay another direction while preserving the Zoi's daily life.

The native freelance system remains available independently. Authorized technology work can also be offered through native freelance integration if feasible; UMBRA provides its own thematic presentation and community context rather than replacing all freelance or career mechanics.

## Proposed application areas

| Area | Player-facing purpose | Proposed scope |
|---|---|---|
| Contracts | Browse available fictional assignments, see requirements and review results | First slice |
| Profile | View the Zoi's in-game display name, professional reputation and achievements | First slice, minimal |
| History | Review past assignments and their outcomes | First slice |
| Community | Discover fictional NPC participants, discuss projects and educational events | Later candidate |
| Messages | View fictional NPC communications about community or authorized assignments | Later candidate |
| Dashboard | Summarize current work and relevant community updates | Later candidate |

The information architecture is provisional, not a final screen specification. All participants, assignments, messages and profiles are fictional. No real user accounts or external community connections are intended.

## Gameplay scope

Assignments may concern fictional software auditing, diagnostics, recovery of invented data or closed educational logic challenges. A Zoi performs an abstract in-game activity and receives a readable outcome; UMBRA provides the assignment and feedback context. Native skills, time, needs and rewards should remain native whenever verified. Do not duplicate their effects.

Professional reputation is a proposed fictional progression signal, not a new general programming skill. Detailed rules, thresholds, payments, duration and progression are intentionally unspecified until feasibility and playtesting.

The application does not connect to real networks, external systems, actual security tooling, real contacts or real data. It does not model operational unauthorized access, concealment or evasion. All content stays inside the fictional game setting.

## First playable UMBRA slice (proposal, not M01)

- A distinct in-game application entry, using a verified extension path or an approved overlay fallback.
- A small contract board with fictional authorized assignments and clear requirements/results.
- A minimal character-specific profile and assignment history, if safe save isolation is demonstrated.
- Clear completion, cancellation and unavailable-state feedback.

Community interactions, messages, expanded reputation, achievements and events are optional later increments. Do not build a full social simulation simply to deliver the contract board.

## Technical questions and gates

- Can a custom application be accessed from a native computer or a supported overlay and return control reliably?
- Can the correct controlled Zoi, native programming skill and completion state be observed?
- Can any necessary profile and assignment history be safely isolated across characters, saves and reloads?
- Can approved assignments coexist with native freelance activities without duplicate reward or progression effects?

Reuse M00 evidence. These are follow-up scope questions, not additional mandatory M00 checks. If an essential capability is unavailable, reduce the scope or defer UMBRA. Specific API binding, UI technology and persistence strategy remain unverified.

## Related documents

- [Game design](../GDD.md)
- [Roadmap](../ROADMAP.md)
- [Decisions](../DECISIONS.md)
- [SDK capability register](../API_CAPABILITIES.md)
- [First playable expansion](COMPUTER_EXPANSION.md)

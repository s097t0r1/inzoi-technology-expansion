# Game design — Technology Expansion

**Status.** The owner selected the A06 and A10 gameplay targets in [D-023](DECISIONS.md). Implementation feasibility and release scope remain under review.

## Vision

Expand what a Zoi can do with technology while preserving the sense of living in a city, maintaining relationships and choosing how to spend time. The computer should offer more useful and interesting activities, not become an entirely separate management game.

### Design principles

- Reuse native programming, freelance, career, time, skills and rewards where the SDK permits extension. Do not recreate existing gameplay by default.
- Every new activity should add a distinct reason to use the computer or learn a skill.
- Preserve ordinary life: the base game handles needs, interruptions, schedules and relationships. Avoid duplicating them in a mod panel.
- Make choices understandable to non-programmers. Prefer small decisions, visible feedback and clear prerequisites over repetitive minigames.
- Add new systems incrementally and validate one activity end-to-end before adding more.
- Cybersecurity content is fictional, educational and self-contained, not a simulation of real-world unauthorized access.

## Core activity loop

1. Use a computer and inspect the new available activity.
2. Choose an activity, review skill prerequisites, expected time and outcome.
3. Let the Zoi perform the activity within the normal life schedule.
4. Show completion, cancellation or failure and visible results. Use existing progression/reward paths only if verified.
5. Return control to the native game; the player chooses whether and when to repeat or try a different activity.

Detailed M01 candidates and acceptance criteria: [Computer & Programming Expansion](design/COMPUTER_EXPANSION.md).

## Design directions

### Computer and programming (M01)

Extend existing computer interactions and the native Programming skill. Candidate types include small local utilities, diagnostic software, creative tools and data-management programs. Determine whether official extension mechanisms allow new types within the native creation/publishing flow. Do not introduce a second product catalog or payment system merely to add a program.

The [programmer catalog](design/PROGRAMMER_ACTIVITIES.md) includes [ZoiCode challenges](design/A06_ZOICODE.md), [answers on ZOverflow](design/A10_ZOVERFLOW.md), contributions to ZoiHub projects and 27 program types. The first proposed playtest after M00 covers just ZoiCode.

### Technology freelancing and cybersecurity (M02, proposed)

Fictional authorized software audits, diagnostics and data recovery assignments can complement the native freelance system if integration is feasible. Closed CTF-style logic puzzles use invented examples and feedback. Keep unrelated native professions unchanged.

### Zer0 (M02, planned concept)

Zer0 is a distinct in-game cybersecurity freelance platform and social community, not a standalone story or minigame. Zois can browse fictional contracts, develop their professional profiles, review their completed work and, in later increments, interact with fictional community members. Assignments represent authorized work or closed educational challenges and resolve through abstract game activities. The ordinary freelance service and Zer0 should remain distinct without duplicating rewards or skill progression. A contract board, profile and history are the proposed first slice; community discussions and other social functions are future candidates. See [Zer0 design](design/ZER0.md).

### Hackerspace (M03, concept only)

A friendly community setting for computer workspaces, electronics, maker equipment, study, lectures, hackathons, educational challenges and collaboration. Explore using existing community locations first. A new venue, membership model or management gameplay is conditional on feasibility and a separate scope decision.

### ZOnion (later concept)

At Programming level 3, a Zoi receives an immediate invitation from Anonymous to install a fictional darknet browser. Installation is optional and follows that Zoi across computers. **Use ZOnion** offers seven social, creative and leisure activities, from chatting on IRC to making audiovisual demos. See [ZOnion activities and access rules](design/ZONION.md) for the proposed effects, feasibility questions and scope boundaries.

## Out of scope

Full replacement of programming careers, lifecycle simulation, the full ZoiHub repository platform, ZoiStore, company management, market competitors, hardware production chains and crowdfunding are not active roadmap items. The [historical designs](archive/README.md) remain available but do not define the new project.

## Evidence and open questions

The [base-game v0.8.0 notes](https://playinzoi.com/en/news/9960) describe IT careers, team projects, freelance licensing and publication. This documents baseline gameplay, not the SDK's ability to extend it. See the [capability register](API_CAPABILITIES.md) and [PoC plan](TECHNICAL_POC.md). Validate the selected gameplay targets against observed behavior before committing to a release.

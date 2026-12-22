> **Archived — previous Technology Overhaul concept.** Retained for reference on 22 December 2026; not an active requirement, milestone or approved balance model. See the [current project roadmap](../ROADMAP.md). Original relative references below point to the historical document revisions.

# Independent software developer — first playable loop

**Proposal for [issue #7](https://github.com/s097t0r1/inzoi-technology-expansion/issues/7) · M00 design review · candidate for M02.** [D-008](https://github.com/s097t0r1/inzoi-technology-expansion/blob/662047a421bebc3821ec17d6d2103c4977a13ded/docs/DECISIONS.md) remains proposed. The rules below are paper prototype assumptions. They establish neither SDK support nor implementation scope for M00.

## Goal and player motivation

*The photo club needs a way to collect pictures during tomorrow's show. Your Zoi has a working importer. The event desk wants to use it unattended. Dinner starts in ten minutes. Do you promise more?*

The player decides what kind of independent developer this Zoi becomes. A useful small release can earn a place in a portfolio and leave the evening free. A wider launch can earn a public credit. Staying with the product can turn an unhappy user into a returning one. The player can pursue any of these outcomes without starting a company.

**Design question.** Does knowing *how* the software works change what the player promises, how they spend an evening and what they do after launch?

## Minimum playable scope

One Zoi, one local photo utility, two users, one release and one follow-up. The player chooses between a manual club tool and an unattended edition for the event desk. Both use the same importer. All photos, reports and rewards are fictional. No real files are involved.

Use a pencil, a calendar and two folded sample cards. A facilitator can run the entire loop from this page. The smallest successful run ends with a useful club release, a request from the desk and a choice to keep the tool small. A second run can demonstrate professional progression.

The [roadmap](https://github.com/s097t0r1/inzoi-technology-expansion/blob/662047a421bebc3821ec17d6d2103c4977a13ded/docs/ROADMAP.md) reserves the full product lifecycle for M02. Exclude team management, salaries, market demand, pricing, competitors, ZoiHub, hardware, research trees and crowdfunding. No background support queue or permanent career class is needed.

## Inputs and daily life

Before the first decision, show the calendar, both users' requirements, the launch cutoff, the possible sample conditions and the rewards. Keep the actual sample folded. Use the same card when comparing two routes.

| Time | Choice and consequence |
|---|---|
| Thursday afternoon | One work session. A rested Zoi can start either design. |
| Thursday evening | Keep a family dinner or use the slot for work and record a missed promise. A solo household can use a plan with a friend. |
| Friday morning | One session. In the tired starting scenario, reserve it for recovery instead. Show this at setup. |
| Friday afternoon | Last session before the show. Publication at the end of this slot still counts. |
| After the show | Friday evening is free. Saturday evening conflicts with a planned outing. Sunday morning is free. The desk needs its answer by Saturday night for the next event. |

Start rested for the first comparison. In the tired variant the Zoi has two free sessions before the show instead of three. Neither variant requires missing dinner. For a character who values family, invite the player to prioritize keeping the promise. For a meticulous character, suggest a verified launch. These are optional role-playing goals. Record the result in the recap without imposing a personality lock or inventing in-game relationship penalties.

A session completes one named action. Starting, pausing between actions, reading a report and publishing cost no extra slot. An interruption costs the current slot. Retry the unfinished action later. Earlier work stays complete. Nothing publishes automatically.

## Loop and player actions

1. **Choose a promise.** Start with manual import for a club member or aim to include the event desk. Both want each distinct picture exactly once. The club member selects one clean folder once. The desk expects new arrivals to be picked up automatically.
2. **Build the importer** in one session. Choose a rule from the table below. A built-in check with two different filenames must return both pictures. This gives the Zoi a working manual tool immediately.
3. **Decide how far to go.** Add folder watching in one session to enable the desk edition. Spend a session testing the desk sample, change the importer, or stop. Testing is available as soon as the manual build exists.
4. **Publish once.** Choose club only, or club plus desk if watching is ready. A club-only release leaves watching disabled. Before confirming, show who can use it, what has been checked, any known failure and the time left. For a late release, use the same weekend slots as support. Once those run out, continue at one session per day. Both event deadlines still stand.
5. **Read the result.** Resolve the launch table below. Give one message explaining what the user did and what happened. Offer one follow-up, then record the outcome, lesson and personal cost. The player can start a new project with that experience.

## Engineering decisions and tests

| Import rule | Why choose it? | Where it breaks |
|---|---|---|
| Append each arrival under a fresh number | Two cameras can both send `001.jpg` and both shots survive. | Resending the same shot creates an extra copy. |
| Skip filenames already seen | A retry leaves the album unchanged. | Two cameras can send different pictures called `001.jpg`. The album omits the second. |

The desk mentions either a flaky transfer or a guest photographer. Treat that as a hint, never a guarantee. The facilitator chooses a hint and one card before play. For a blind solo run, shuffle the two cards face down and omit the hint. Revealing a card is permanent for this run.

| Card | Input | Expected | Append | Skip by name |
|---|---|---|---|---|
| Retry | Camera A sends the same shot twice | 1 photo | 2, duplicate | 1, pass |
| Collision | Cameras A and B each send a different shot called `001.jpg` | 2 photos | 2, pass | 1, missing |

**Test the desk sample** in one session. Reveal the card and compare the actual album with the expected one. A passing test only covers that sample. Retesting an unchanged build yields nothing. If still folded at a desk launch, reveal the card then. A club-only launch never depends on the desk sample.

A failed test or report gives the player three ways to respond.

- **Patch the reported case** in one session. Switch to the other rule and replay the failing sample as part of the fix. This solves today's problem but exposes the opposite case. Show the new limitation before accepting. This is the technical debt the player takes on.
- **Handle both cases** in two sessions. First record a stable source photo ID with each import, then use it to recognize retries and replay both samples. Assume each distinct shot has a unique, persistent ID in this exercise. The old rule stays active until both steps finish. This option is also available proactively after building.
- **Limit the promise.** Choose a manual-only launch, or withdraw unattended support after a failure. Keep the club benefit and free the remaining time. Neither action fixes the importer.

A rule change refreshes the result for any revealed sample. A launch uses the current rule. Publishing with a known defect is allowed after showing the predicted consequence. No hidden quality roll overrides the album.

## Results, feedback and maintenance

Award the **club portfolio entry** once on either release, even if late. The manual path always works on the club folder. The desk adds a separate outcome. Never convert the entry, public credit or returning user into cash or a single score.

| First release | Feedback example | Consequence |
|---|---|---|
| Club only | “The album is ready. Could it pick up new shots while I'm on stage?” | The crew still imports by hand. The desk asks for watching. |
| Desk passes by the cutoff | “We ran the show from your folder. Can we bring a second camera and retry uploads next time?” | Earn the show credit once. The desk requests both cases next time. |
| Desk fails, early or late | “I retried one photo and got two copies.” Or “Both cameras sent 001. We lost a shot.” | The crew sorts manually. No show credit. Keep the report and offer recovery. |
| Desk passes after the cutoff | “It works for rehearsal. We already assembled the show by hand.” | No retroactive credit. The desk requests both cases next time. |

**One follow-up.** The desk's next event always involves two cameras and retries. Show this requirement at planning. Resolve the follow-up after both the show and publication. Reuse completed work. Work on Saturday costs the outing, just as working on the first evening costs dinner.

- Maintain the product. Add watching if absent and complete the two ID steps if needed. Passing both samples with watching by Saturday night earns a **returning user** once, even after a failed launch. If already ready, accept the request directly before the deadline. Finishing later leaves a reliable portfolio piece but the desk has moved on.
- After a failure, issue the one-session patch for the original sample. The user confirms the correction. The desk still needs manual help and makes no return commitment. Leave the other limitation visible.
- Keep only the manual edition or archive the project. Keep past credit and the portfolio entry, record any unresolved report and free future evenings. The desk finds another tool.

Close the loop after this decision. An updated build never replays opening night. Show the release outcome, which plans the Zoi kept, sessions spent, remaining limitation and which option carries into the next project.

## Professional progression and replay

The first milestone is shipping something another person uses. The next is earning a technique through a specific result. Keep the portfolio entry as history. For the next run, the Zoi can bring **one** of the following if earned.

| Practice | Evidence required in the previous run | New choice on the next run |
|---|---|---|
| Testing | Run the desk test before release and publish a build that passes that sample, including a corrected one. | Arrange a sample at planning. Reveal the new desk card before choosing the rule. This counts as the desk test once the build checks the sample. |
| Maintenance | Earn a returning user by handling both cases. | Reuse the existing watcher at build time for free. The new importer still needs its own rule and tests. |

Pick before seeing the new hint. A tester can select a suitable rule before building. A maintainer can afford a more ambitious build but may guess wrong. Neither benefit stacks or grows with hours worked. If neither was earned, all starting choices remain available. Reset launch rewards and obligations with the new brief. For the paper comparison, reuse the same utility with a fresh event, different sample or tighter calendar.

Beyond this slice, vary the work itself. A specialist could carry a diagnostic technique to another product while a maintainer chooses between a compatibility commitment and starting over. Test that tension before adding skill trees, income or permanent specializations.

## Strategies and worked comparison

Start rested with no inherited technique. Use a flaky-transfer hint, **Collision** card and the skip-by-name rule in every row. Each row starts from a fresh copy of the same scenario.

| Route | Thursday afternoon / evening | Friday morning / afternoon | Launch and next choice |
|---|---|---|---|
| Protect the evening | Build and publish club only / dinner | Free / free | Portfolio entry. Decline the desk request and finish in one session. |
| Investigate first | Build / dinner | Test, see one missing / switch to append and publish club only | Keep dinner and earn testing practice. Three more sessions would miss Saturday. Stop or finish for the portfolio. |
| Risk an early release | Build / dinner | Add watching and publish / free | Missing shot, no credit. Use Friday and Saturday for the ID steps to win the desk back, or patch on Friday and keep the outing. |
| Cover the show | Build / add watching | Record IDs / match IDs and publish | Miss dinner. Earn credit and accept the next event immediately. |

Change only the card to **Retry**. The early release now earns credit with dinner intact in two sessions. With **Collision**, a rested Zoi can also build, test, patch and add watching in four sessions. This earns testing practice and credit but leaves two sessions of future work. With a tired start and dinner kept, there is time for a manual build and just one other action.

## Balance risks and playtest criteria

| Risk | What to check | First adjustment to try |
|---|---|---|
| Always choose the same importer | Reverse the hint and sample separately. Ask why the player picked that rule. | Make the two failure examples clearer. If hints feel arbitrary, show the actual equipment list before work. |
| Always rush or always build both safeguards | Compare the same brief with two, three and four available sessions. Track credit, repeat use, work and dinner separately. | Change the cutoff or the cost of the second ID step, one at a time. |
| Testing feels like wasted time | Ask whether a failed test changed the release promise or earned a useful next choice. | Let the test include a limited manual workaround and check whether it crowds out the patch. |
| Family becomes a routine sacrifice | Repeat with the tired calendar. Ask if keeping dinner still feels like a successful career choice. | Strengthen club feedback before adding any penalty for missed plans. |
| One technique wins every replay | Offer both techniques in a tired run, then in a rested run. Record choices and reasons. | Restrict reuse to related briefs if the watcher always wins. |

**Proposed review gate.** Run the comparison with fresh players before committing to implementation. Ask each to predict a failure, explain the actual feedback, recover without restarting and identify what they would change on replay. Look for at least two different plans justified by the situation and one decision changed by the calendar. If players only count sessions or cannot explain a lost photo, revise the choices and repeat. Player validation is still pending.

## Technical dependencies and fallback scope

Consult the [capability register](https://github.com/s097t0r1/inzoi-technology-expansion/blob/662047a421bebc3821ec17d6d2103c4977a13ded/docs/API_CAPABILITIES.md) and [M00 experiments](https://github.com/s097t0r1/inzoi-technology-expansion/blob/662047a421bebc3821ec17d6d2103c4977a13ded/docs/TECHNICAL_POC.md) for current evidence. No integration is assumed here. The following fallbacks are for evaluating the design only.

| Desired player experience | Evidence needed | If unavailable during review |
|---|---|---|
| Begin at a computer and see a report | POC-03 and POC-08 | Use paper actions and read the messages aloud. |
| Resume the right Zoi's project and carry a technique | POC-04 and POC-09 | Keep a separate sheet per Zoi for two consecutive runs. |
| Spend actual game time and honor interruptions | POC-06 plus evidence for action cancellation | Advance the printed calendar by hand. |
| Reflect fatigue, personality and family plans | Separate evidence for each signal. POC-05 covers skills only. | Pick a starting schedule and role-playing goal manually. |
| Relate techniques to existing skills | POC-05 if native skills are used | Award techniques from observed project outcomes alone. |

POC-01 and POC-02 concern the project setup and tooling. POC-07 is unnecessary for these non-cash rewards. A successful paper run cannot establish in-game feasibility or close an M00 check. Integration and storage choices remain with the architect and SDK researcher.

## References and adaptations

| Source | Principle studied | Adaptation or boundary |
|---|---|---|
| [Software Inc. — software types](https://softwareinc.coredumping.com/wiki/index.php/Software_Types) | QA trades development time for reliability. | A test takes one session and identifies a specific bad album. |
| [Computer Tycoon — game overview](https://store.steampowered.com/app/686680/Computer_Tycoon/) | Product design weighs different attributes and combinations. | Choose what counts as the same shot. Either rule can serve a real use case. |
| [GearCity — overdesign and underdesign](https://wiki.gearcity.info/doku.php?id=gamemanual:over_under_desinging) | Excess capability costs resources while inadequate designs lose appeal. | A robust importer can cost dinner. A manual release still helps the club. |
| [Startup Company — game overview](https://store.steampowered.com/app/606800/Startup_Company/) | Feature growth competes with operating capacity. | More automation puts another user's workflow at risk and creates support work for one Zoi. |
| [CORES — developer design notes](https://nythrok-games.itch.io/cores-ht/devlog/1019780/cpu-core-design) | The developer describes reuse constrained by compatibility. | Try carrying one useful technique across projects. Treat the devlog as design intent. |
| [GitHub — about issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues) | Bug reports and feature requests represent different work. | Give the player one reproducible failure or one request. Leave collaboration for M03. |
| [Kickstarter — how it works](https://www.kickstarter.com/how-it-works) | A visible window defines when a goal counts. | Use a show date for public credit while preserving late utility. Leave funding rules for M07. |

## Open questions for review

1. Does a portfolio entry and a visible user outcome make a small release rewarding enough before the market exists?
2. Should the player see an uncertain hint or a confirmed equipment list? Compare both against the value of testing.
3. Is a missed dinner meaningful as a recorded promise alone? If live integration is limited, which daily-life interaction must survive for M02?
4. Does an inherited technique change a second decision enough to justify carrying it across projects?

**Next step.** Compare the four routes, then repeat with a different card and one earned technique. Bring the observed choices and integration gaps to the owner before deciding on D-008.

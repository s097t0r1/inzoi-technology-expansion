> **Archived — previous Technology Overhaul concept.** Retained for reference on 22 December 2026; not an active requirement, milestone or approved balance model. See the [current project roadmap](../ROADMAP.md). Original relative references below point to the historical document revisions.

# Software engineering

**Draft · 22 December 2026 · Gameplay design for review**

A Zoi has two evenings free before a weekend away. MoonChat can already send messages. The player can spend those evenings improving file transfers, investigating crashes or releasing a simpler app and seeing who uses it. Each choice leaves a different product and a different week ahead.

The goal is to make creating and supporting software a satisfying life path for a solo Zoi. Players choose what to build, how much of their time to invest and which promises to keep. The Zoi writes the code. The same decisions should work for a calculator, a messenger and a graphics editor without requiring programming knowledge or a separate minigame for each.

## How to read this draft

- **Working direction** records the choices to carry into the next design discussion. Every rule here is provisional. The [decision log](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/DECISIONS.md) governs approval. D-008 remains proposed.
- **Examples** illustrate choices and arithmetic. All names, numbers, thresholds, timings and interface details are illustrative. Balance and player validation are pending.
- **Scope** follows the [roadmap](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/ROADMAP.md). M00 covers feasibility. The core loop informs M02. The market and ownership sections describe longer-term interactions across milestones.
- The [photo importer exercise](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/INDEPENDENT_DEVELOPER.md) from [issue #7](https://github.com/s097t0r1/inzoi-technology-expansion/issues/7) tests a short decision about time and reliability. Its import algorithms, fixed calendar and inherited techniques belong to that exercise. The general loop below uses product choices, working hours and skills.

## The player loop

Start work manually at a computer. Choose a project, action and stopping point. Only time spent working advances the solo project. Offer a short session, a longer block or work until interrupted. Stopping for a meal, a shift or a family plan preserves completed work. The player decides when to resume. A released product can attract users and incur costs while the Zoi is away.

| Step | Player decision | What the player learns or changes |
|---|---|---|
| Create | Name the product, choose its type and platform, select features and levels. | See prerequisites, expected effort, difficulty and operating costs. |
| Design | Choose which user needs to prioritize and how much time to spend on usability and visual design. | See the planned experience and a revised time estimate. |
| Implement | Build the selected functions. Set effort for speed, stability and resource use independently. | See which functions work, the release minimum and the cost of unfinished work. |
| Refine | Review weak areas. Improve one, reduce scope or keep the current result. | Compare likely gains with extra working hours. |
| Test and fix | Look for defects, repair selected severities or accept the risk. | See known issues and the time needed to address them. |
| Publish | Check the minimum, review warnings and choose how to distribute the app. | The release becomes available. The player can observe use and feedback. |
| Support | Respond to reports, upgrade a feature, change priorities or leave the product alone. | The next update starts from existing work. The Zoi can also start a different project. |

Design, implementation and refinement are the three production stages. Their precise controls are open. A stage review should present a new decision. For example, after seeing that file transfer performs poorly, a player can defer it and keep basic messaging ready for release. Avoid asking the player to confirm the same priorities every evening.

## Product types and feature levels

Choose a **fixed product type** within a category. Each type defines its minimum useful functions and its optional feature list. A shared feature such as spell checking may appear in several lists. Cross-category assembly is deferred.

| Category | Example type | Minimum for release | Optional directions |
|---|---|---|---|
| Utilities | Calculator | Evaluate a basic calculation | History, scientific functions |
| Office | Text editor | Create, edit and save documents | Spell checking, formatting, cloud sync |
| Communication | Messenger | Send and receive messages | Group chat, file transfers, calls |
| Graphics | Image editor | Draw and save an image | Layers, filters, retouching |
| Media | Media player | Play a media file | Playlists, subtitles |

Other candidate families include browsers, developer tools, games and system software. The table illustrates the rule and leaves the launch catalogue open.

Each feature has a name, available levels, prerequisites, work per level and any operating costs. Levels describe what the user can do. Overall product characteristics describe how well the product works. For example, file transfer levels I, II and III might support 10 MB, 100 MB and 2 GB respectively. A higher transfer limit can coexist with a slow app.

Require only meaningful dependencies. For example, group video calls could require video calling and support for groups. A group feature upgrade can require the previous level. Offer to include missing feature prerequisites together and show their cost before adding them. If a player removes a prerequisite, identify affected features before confirming the change.

### Learning and professional growth

Technologies are broad capabilities such as image processing, audio, video and cloud services. A Zoi studies them manually over multiple sessions. A technology can require a minimum Programming level. Self-study and paid online courses are candidate routes. Keep language, framework and algorithm selection outside the player loop.

| Design input | Role |
|---|---|
| Programming | Technical quality, moderate changes in work speed, defect risk, discovery and repair |
| Creativity | Visual design, usability and the effectiveness of later marketing work |

These are design roles. Whether suitable native skills can supply either input remains open. The draft folds testing into Programming and marketing into Creativity. A specialist career, team skills and management progression can be explored later.

Practice should improve the skills a Zoi uses. A beginner should be able to make an excellent simple tool. More demanding projects give the same Zoi a reason to study and practice. Even after learning every technology, the player still has to choose which users to serve and how much support to take on.

## Effort, time and results

**Scale** is the amount of work. **Difficulty** is the skill the product demands. A long list of familiar editor features can take more hours than a short, technically difficult video utility. Derive both from the type, selected features and levels. A size label summarizes the estimate without capping the feature count.

Set each priority independently. There is no shared 100% budget. Raising every priority is possible and adds time. The last improvements should take progressively longer for smaller gains. Compare skill with difficulty when estimating the attainable result. Extra time alone cannot make an inexperienced Zoi an expert. Skill affects quality more strongly than speed.

| Characteristic | Player-visible meaning |
|---|---|
| Performance | How quickly actions complete |
| Stability | How reliably normal sessions run |
| Usability | How easily people learn and complete tasks |
| Visual design | Presentation and visual appeal |
| Optimization | How much memory and other device resources the app needs |
| Defects | Specific problems discovered so far, grouped by severity |

Keep performance and resource use distinct. An app might load images faster by using more memory. Count a reported crash only once when assessing user dissatisfaction. The exact relationship between stability and individual defects needs testing.

### Worked example · MoonChat

Assume feature effort is cumulative. Upgrading an existing level costs the difference. The following estimates deliberately separate work units from the calendar.

| Feature | Level I | Level II | First release |
|---|---:|---:|---:|
| Messaging | 10 | 20 | II · 20 |
| Contacts | 10 | — | I · 10 |
| Group chat | 15 | 30 | I · 15 |
| File transfer | 20 | 35 | I · 20 |

The first selection costs **65 work units**. Deferring file transfer reduces it to **45**. If transfer I shipped, a later upgrade to II adds **15** units. If it was deferred entirely, reaching II costs **35**. Show extra time for refinement, testing and fixes separately.

For an independent pacing example, suppose the resulting estimate is **180 working hours** after effort and skill adjustments. Working two hours every day takes 90 days. Six hours every day takes 30 days. There is no fixed conversion from the example units to hours yet.

**Effort example.** Suppose the next usability improvement takes three hours and a further improvement takes six. With two free evenings of three hours each, the player can make the first improvement and spend the second evening testing. Pursuing both improvements means finding another three hours before any testing. Review how often the last increment is worth that delay.

Long projects should span meaningful life events. Give the player an intermediate result to act on at each stage. Compare the time to finish with a Zoi's available lifespan before fixing durations.

## Defects and the release decision

Generate hidden defects once when development of a release candidate finishes, before testing. Consider the scope and difficulty of the work, Programming and stability effort. This keeps generation independent of unverified fatigue and mood signals.

1. **Test.** Spend working time to reveal existing defects. The player sees discovered, fixed and outstanding counts. The hidden total stays unknown. As fewer issues remain, each extra hour of testing should typically uncover less. Repeating a test never generates more defects.
2. **Repair.** Spend separate work time on critical issues, critical and ordinary issues, or everything known. A cosmetic glitch is minor, a failed attachment is ordinary and a crash or data loss is critical.
3. **Release.** Require the type's minimum functions. Allow unfinished optional features to be left out. Warn about known critical issues and allow publication. A clean report means no known issues remain.
4. **Support.** Users can uncover missed defects. Carry unresolved issues forward. Generate new defects from the changes in a subsequent development pass. Retesting or republishing an unchanged build must never reroll the original set.

For example, if messaging works but sending a large file crashes the app, offer a smaller release, a delay for repair or a warned release. Feedback should name the affected experience in plain language. Detailed defect simulation per feature is deferred.

## Updates and the end of support

Use one current release. Everyone receives updates automatically. Version numbers and a short history can show progress without creating parallel supported editions. An update can add, upgrade or remove features, improve characteristics or fix defects. Revisit only the decisions affected by the change.

Age alone never reduces quality. An old calculator can stay useful for years. A messenger can lose users because another app serves them better. This allows a solo developer to maintain a portfolio and choose where a weekend of work will matter most.

| Player choice | Consequence |
|---|---|
| Stop updates | Leave the product listed. Use, income, reports and costs can continue. |
| End distribution | Stop new acquisitions. Treatment of existing users and hosted services remains open. |
| Sell the rights | Receive a one-time payment and transfer control. Valuation is unresolved. |
| Give the product to another developer | Transfer control without payment. The recipient takes over support. |
| Open the source through ZoiHub | Invite community maintenance. Contributor participation and ownership rules belong to later design. |

The last three paths depend on future ownership or collaboration mechanics. They are outside the standalone release exercise.

## ZoiStore and the market

**Longer-term direction.** ZoiStore is the single fictional storefront. It displays the results of the same market in which competitors participate. The [roadmap](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/ROADMAP.md) places full market simulation in M04. A first lifecycle exercise can use a prepared user report and a simple outcome instead.

- **Home** shows trending apps, popular apps and new releases. Categories and free or paid filters help players compare similar products.
- **Product pages** show features, ratings, reviews, price and usage. The developer area covers publication, updates, feedback and finances.
- **Popularity** can use active users. **Trending** can use growth in new downloads against the preceding week. Keep automatic updates separate from new downloads. A threshold for tiny or zero baselines is an open balance question.

### How users choose

Model audience segments in aggregate. Product types have different potential audiences. The following preferences are starting hypotheses.

| Segment | Likely priorities |
|---|---|
| General users | Ease of use, appearance and price |
| Students | Affordability and useful features |
| Enthusiasts | New capabilities and performance |
| Professionals | Depth of features and speed |
| Small businesses | Reliability and cost |
| Large businesses | Reliability, features and support |

**Free competition.** People consider products they know about. Within each segment, compare useful features, quality, known problems, pricing and distribution terms. A competing app can win users as soon as they reassess their options. A segment can prefer a small fast app to a more capable one. Omit loyalty bonuses and network effects. How quickly users switch remains open.

**Simplified rivals.** Represent a publisher through its name, identity and catalogue. Competitors periodically release, improve, reprice or retire products. An update can change the best choice for a segment even after the player has learned all technologies. Simulating rival payroll, staff, offices or insolvency is deferred.

**Promotion.** Satisfied users can spread the word without a budget. Paid options could include social media, web ads, creator coverage and specialist publications. Budget, audience fit and Creativity influence awareness. Exposure gives an app a chance to compete without guaranteeing adoption.

A possible rhythm is daily audience and financial updates, weekly trend comparisons and occasional competitor moves. Timing and any limits on audience movement require playtesting.

### Revenue and operating costs

Pick one model per product at a time. The consequences of changing terms for existing users need review.

| Model | Player decision and tradeoff |
|---|---|
| Free | Reach more users without direct revenue. |
| One-time purchase | Set a price. Revenue depends on new purchases. |
| Subscription | Set a recurring price. Users expect ongoing value. |
| Advertising | Choose ad intensity. More exposure can hurt the experience. |
| Freemium | Choose which features require payment and the unlock price. |
| Donations | Let users contribute voluntarily. Revenue is unpredictable. |

Calculate operating costs automatically from enabled features, their levels and active use. A local calculator can cost almost nothing to run. Hosted storage or video can create fixed and per-user expenses. Server management stays outside the loop.

**Illustrative monthly statement.** MoonChat earns 12,500 from ads. Hosting costs 3,200, storage 1,800, traffic 2,100 and promotion 1,500. The product has **3,900** left before any other costs. A new calling feature that adds 4,000 in monthly costs with unchanged revenue would turn that into a **100 loss**. Scaling back or waiting can be a sound product decision.

## Scope and dependencies

| Area | Boundary for review |
|---|---|
| M00 | Design discussion and feasibility research only. This document changes no milestone, architecture or capability status. |
| Candidate M02 exercise | One Zoi, one fixed type, basic and optional features, manual sessions, stage priorities, hidden defects, release, one report and one update or stop decision. Use a simple reward. Exact scope still needs owner review. |
| Later milestones | ZoiHub and open source (M03), the full market (M04), companies and separate finances (M05), hardware (M06), crowdfunding (M07) and ecosystem interactions (M08). |
| Parked ideas | Hybrid product types, deeper engineering, specialized careers, teams, startup founders and succession across generations. Preserve the option for several people to work on one product without designing team management here. |
| Further options | Autonomous schedules, per-session defect generation, advanced testing, alpha or beta distribution, multiple stores, loyalty and network effects. |

See the [capability register](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/API_CAPABILITIES.md) for evidence and the [M00 test plan](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/TECHNICAL_POC.md) for pending checks. Check interaction and display (POC-03, POC-08), identity and save isolation (POC-04, POC-09), skills (POC-05), elapsed work time (POC-06) and any real funds change (POC-07) separately. None is assumed to work in-game. A paper exercise can track the same decisions with a clock, two skill values and a fictional ledger. See the [architecture proposal](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/ARCHITECTURE.md) for technical boundaries.

## Next review and playtest

**Design references.** Game Dev Tycoon informs stage choices, Software Inc. informs features and support, Computer Tycoon informs technology progression, and Startup Company informs the cost of running a service. The [earlier reference notes](https://github.com/s097t0r1/inzoi-technology-expansion/blob/6ad409645ca955f23c03386f19013fc384f453c5/docs/INDEPENDENT_DEVELOPER.md#references-and-adaptations) cover related tradeoffs. The life simulation supplies the daily clock and competing personal goals.

**Suggested first comparison.** Give two players the same MoonChat brief, an evening job and a weekend commitment. One wants a useful small release. The other wants a feature-rich app. Ask each to choose scope, set effort, decide when to stop testing and respond to one report. Then change a single constraint and replay. No player results have been recorded for this draft.

| Risk or open question | What to observe |
|---|---|
| Long projects turn into waiting | Does the player change a plan after seeing the stage result? Record stretches with no decision. |
| Maximum effort wins every time | Does an earlier release ever justify less polish? Try a competing launch or fewer free evenings. |
| Beginners face several penalties at once | Compare a novice and an expert on a calculator and a messenger. Tune quality, speed and defect effects separately. |
| Testing becomes an endless routine | Can a player explain why they stopped testing without knowing the hidden count? Compare a clean report and a known critical issue. |
| Similar features or metrics get counted twice | Distinguish speed from resource use and crash reports from stability. Check the forecast against the actual outcome. |
| One pricing model dominates | Compare a local tool and a hosted app at low and high adoption. Track both reach and net income. |

For a handoff, record the brief, skills, learned technologies, available hours, selected levels, stage choices, known defects, release decision, user report and next action. Keep observations separate from proposed tuning. Resolve the smallest feature catalogue, stage controls, work estimates and release feedback before expanding the scope.

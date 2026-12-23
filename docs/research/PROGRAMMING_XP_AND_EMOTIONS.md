# Programming XP and emotional effects

**Evidence note · 23 December 2026 · [A06](../design/A06_ZOICODE.md) · [A10](../design/A10_ZOVERFLOW.md)**

## Source and limits

The project SDK research report *ZoiCode emotional buff balance* records read-only ModKit MCP queries using `modkit_list_tables`, `modkit_list_table_rows` and `modkit_get_row_batch`. The installed game was inZOI v0.12.3, Windows Steam BuildID `27428727`, executable `20261215.18070.W-368919`. ModKit was `20261204.17819.W.MODKIT.EGS`.

Game MCP refused the connection during this study. The following observations come from editor tables. The live game values, localized labels, timing and stacking behavior still need verification. The earlier [M00 Windows tests](../TECHNICAL_POC.md) covered a different session. No additional M00 checks are required here.

## Native comparison cases

The report traced all eight Coding and ten Writing recipes from `Recipe_Skill.FinishScriptIds`, including `Script_Recipe.Coding_Crafting_Effect` and `Script_Recipe.Writing_Crafting_Effect`. It followed study effects from `Book` through `Script_Book`. The rows below belong to `Buff` unless marked `Buff_Trait`. All listed rows had `EmotionReasonPriority = Invalid`.

| Activity and condition | Row | EmotionId | Value | Raw Duration |
|---|---|---|---:|---:|
| Coding, Good or High, or Fair without Perfectionist | `Emotion_Programming_Preoccupied` | Preoccupied | 3 | 120 |
| Coding, Superb | `Crafting_Programming_Quality_Superb` | Convinced | 1 | 60 |
| Coding, Fair or Bad with Perfectionist | `Buff_Trait.Trait_Perfectionist_Crafting_Programming_Quality_Poor` | Irritated | 2 | 120 |
| Writing, Good or High without Bookworm | `Emotion_Writing_Preoccupied` | Preoccupied | 3 | 120 |
| Writing, Superb | `Crafting_Writing_Quality_Superb` | Convinced | 1 | 60 |
| Writing with Bookworm, during activity | `Buff_Trait.Trait_Bookworm_Writing_InProgress` | Preoccupied | 2 | -1 |
| Writing with Bookworm, finished or cancelled | `Buff_Trait.Trait_Bookworm_Writing_After` | Preoccupied | 1 | 120 |
| Research for writing, likes SelfDevelopment | `Perspective_Achievement_Computer_Write` | Convinced | 1 | 120 |
| Math book, default | `Object_Book_StudyMath` | Preoccupied | 1 | 180 |
| Speech book, default | `Object_Book_Speech` | Convinced | 1 | 180 |
| Speech book, already confident | `SpeechBook01_Convinced_Buff` | Convinced | 1 | 120 |
| Certificate study, one possible outcome | `Object_Certificate_P` | Preoccupied | 1 | 180 |
| Reach Programming level 10 | `Skill_Achieve_Programming_Lv10` | Convinced | 3 | 300 |

The [emotion enum](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/enum/eb1emotiontype/) identifies `Preoccupied` as focused and `Convinced` as confident. The [buff structure](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/struct/fb1buffbasicinfo/) describes Duration in seconds and -1 as infinite. Measure expiry against the in-game clock before translating the required one or two game hours into configuration values.

**Balance interpretation.** A06 Focus +2 lies between the math book and good coding examples. Its Confidence +1 matches the Superb coding contribution. Those native coding rows describe separate quality outcomes. Applying both together is a design choice for A06. A10 Confidence +2 for one game hour is also a design choice. No native activity in this comparison establishes that exact combination.

## Programming experience

The report found 2.83 base Programming XP per `Script_Interaction.Tick_Crafting_Coding` invocation. Four programming textbooks gave 1.42 Programming XP per invocation and the inspected logic textbook gave 0.85 Logic XP. Their inspected reading scripts contained no direct `AddBuff`. Invocation frequency can differ. The report lists crafting speed separately in `Modifier_Crafting.Progress_Coding`.

| Activity | Relative base Programming rate | Example per invocation at identical cadence |
|---|---:|---:|
| Native coding | 100% | 2.83 |
| A06 | 125% | 3.5375 |
| A10 | 75% | 2.1225 |

A10 Rhetoric XP and social restoration each have their own 50% reference. The study did not measure either baseline. For matched 30-minute controls, record which native Rhetoric activity and online conversation are used, their baseline gains, elapsed game time and passive need decay.

The `Emotion` table points to the following `Modifier_Emotion` rows with `SkillExp / Programming / Multiply`. The last columns show **calculated rates relative to neutral native coding** if the modifier is active and applies once.

| Modifier row | ValueGreaterThan | Factor | A06 | A10 |
|---|---:|---:|---:|---:|
| `Preoccupied_Level1` | 0 | ×1.5 | 187.5% | 112.5% |
| `Preoccupied_Level2` | 4 | ×2 | 250% | 150% |

These are comparison scenarios. Do not hard-code the extra multiplier or assume that a positive contribution becomes the dominant emotion. A06 grants its emotional effects at completion. Test a subsequent session separately from a neutral start.

## Pending runtime checks

1. **Identity and data.** Confirm the two IDs and localized names using [emotion commands](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/emotion/). Check exposed aliases and relevant rows using [data commands](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/data/). Record actual builds.
2. **Reapplication.** Observe a native repeat before expiry. Verify the same BuffId was used both times. The speech book can select a different row. Compare remaining time, contribution and expiry to distinguish refresh, extension, stacking or no change. Leave repeat handling to the game.
3. **Coexistence.** Compare [emotion snapshots](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/emotion/emotion-get-snapshot/) before and after overlapping math and speech book effects. Capture totals, current emotion and dominant candidate when exposed. Verify XP modifiers separately.
4. **Rate and attribution.** Use a Zoi below the skill cap, the same computer, equal active game time and matched traits and mood. Check actual within-level progress, native modifiers, cancellation and repeated runs. A whole skill level alone cannot establish a percentage. Record any missing readout as a blocker.
5. **Timing.** Measure each effect in isolation from confirmed completion to expiry, including pause and speed changes. Compare against the game clock. Check cancellation leaves earlier effects intact and adds none.

The [SDK capability register](../API_CAPABILITIES.md) tracks verified integration behavior. These checks are follow-up research for the two activities.

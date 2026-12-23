# A06 — Solve Problems on ZoiCode

**Owner-approved gameplay requirements · [Issue #19](https://github.com/s097t0r1/inzoi-technology-expansion/issues/19)**

Add one repeatable, player-initiated computer action. Use these localized labels.

| Locale | Computer → Programming |
|---|---|
| EN | Solve Problems on ZoiCode |
| RU | Решать задачи на ZoiCode |

## Action and rewards

| Parameter | Required behavior |
|---|---|
| Access | Programming level 2 or higher. Use native presentation for locked actions. |
| Execution | Manual only. Use the native queue, allow cancellation and use the standard coding animation (candidate `Creation_Computer_Coding`). |
| Duration | 60 in-game minutes of active work. Exclude queue time and pauses. |
| Skill | Programming only, at 125% of the native coding XP rate. Apply native skill modifiers once. |
| Needs | Preserve normal changes during computer use. |
| Successful completion | Apply Focus (`Preoccupied`) +2 and Confidence (`Convinced`) +1 once each for 2 in-game hours. Use native priority (`EmotionReasonPriority = Invalid`) and native repeat behavior. |
| Feedback | Use native skill and emotion feedback. No extra notification or money. |

Prefer gradual XP. Keep earned XP after interruption and stop further accrual. If gradual credit is unavailable, grant the full session XP once on confirmed completion. Never grant both. Cancellation, failure or a queued action that never starts grants no completion XP or new emotional effects.

## Acceptance checks

- [ ] Check both localizations. A Zoi at Programming 1 cannot start and a Zoi at Programming 2 can. Confirm no autonomous selection.
- [ ] Start manually, pause, resume and change game speed. Confirm the coding animation and completion after 60 active game minutes.
- [ ] Compare Programming XP with 60 minutes of native coding under matching conditions below the skill cap. Verify the 1.25 ratio and no other activity XP.
- [ ] Cancel in the queue and halfway through a fresh run. Check the selected XP method and absence of completion effects. Switch Zois and verify no reward transfers.
- [ ] Verify both contributions at completion and expiry after 120 game minutes in an isolated run. In a separate run, repeat before expiry and compare with native reapplication. Do not force a dominant emotion.
- [ ] Verify no money or additional notification. Confirm ordinary computer actions still work after completion, cancellation and disabling the mod.

## Checks before implementation

The supplied ModKit table research found 2.83 base Programming XP per invocation of `Script_Interaction.Tick_Crafting_Coding`. At identical cadence the target is 3.5375 per invocation. Verify cadence and [base XP handling](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/script-execution/exec-addskillexp/) before using that number. The acceptance criterion is the rate over equal game time.

Verify the menu, native lock behavior, animation reuse, completion detection, concurrent [emotion contributions](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/enum/eb1emotiontype/) and [effect duration](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/struct/fb1buffbasicinfo/) against the game clock. Do not assume a raw duration of 120 gives two game hours. See [measured table values and runtime checks](../research/PROGRAMMING_XP_AND_EMOTIONS.md).

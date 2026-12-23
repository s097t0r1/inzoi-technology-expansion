# A10 — Answer Questions on ZOverflow

**Owner-approved gameplay requirements · [Issue #19](https://github.com/s097t0r1/inzoi-technology-expansion/issues/19)**

Add one repeatable, player-initiated computer action. Use these localized labels.

| Locale | Computer → Programming |
|---|---|
| EN | Answer Questions on ZOverflow |
| RU | Отвечать на вопросы на ZOverflow |

## Action and rewards

| Parameter | Required behavior |
|---|---|
| Access | Programming level 3 or higher. No Rhetoric requirement. Use native presentation for locked actions. |
| Execution | Manual only. Use the native queue, allow cancellation and use the standard coding animation (candidate `Creation_Computer_Coding`). |
| Duration | 30 in-game minutes of active work. Exclude queue time and pauses. |
| Programming | 75% of the native Programming XP rate. |
| Rhetoric | 50% of the native Rhetoric XP rate. |
| Social need | Restore 50% of the amount from native online conversation over the same active time. Preserve ordinary need changes and native limits. |
| Successful completion | Apply Confidence (`Convinced`) +2 once for 1 in-game hour. Let the game handle repeated applications. |
| Feedback | Use native skill, need and emotion feedback. No extra notification or money. |

Measure each rate independently. If native 30-minute sessions give P Programming XP, R Rhetoric XP and S social restoration respectively, a full A10 session targets **0.75 × P**, **0.50 × R** and **0.50 × S**. Measure S as the contribution from conversation, accounting for ordinary need decay. Use matching conditions and apply native modifiers only once.

Prefer gradual XP for both skills. Retain earned XP on interruption and stop further accrual. If gradual credit is unavailable, award the relevant skill's full amount once on confirmed completion. Never combine both methods for the same skill. Cancellation, failure or a queued action that never starts grants no completion XP or new Confidence effect.

## Acceptance checks

- [ ] Check both localizations. A Zoi at Programming 2 cannot start. A Zoi at Programming 3 can start even with no Rhetoric training. Confirm no autonomous selection.
- [ ] Start manually, pause, resume and change game speed. Confirm the coding animation and completion after 30 active game minutes.
- [ ] Compare both XP gains and social restoration against the three matched controls below their caps. Verify that only Programming and Rhetoric receive activity XP.
- [ ] Cancel in the queue and again halfway through a fresh run. Check the selected XP method and absence of completion effects. Switch to another Zoi and verify no reward transfers.
- [ ] Complete once, verify +2 Confidence for 60 game minutes, then test a repeat before expiry separately. Preserve the native repeat rule. Check that no money or additional notification is issued.
- [ ] Confirm ordinary computer actions still work after completion, cancellation and disabling the mod.

## Checks before implementation

Verify the Programming menu, native lock behavior, animation reuse, two skill targets and reliable completion detection on the target build. Record the native comparison actions and how their rates were measured. The exact Rhetoric and online conversation references remain unverified. Report missing support instead of substituting an arbitrary rate.

The owner specified social restoration over a full session. Credit timing on cancellation still needs confirmation against native online conversation. Verify the [emotion ID](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/enum/eb1emotiontype/) and [effect duration](https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/structguide/struct/fb1buffbasicinfo/) against the game clock. See [measured table values and runtime checks](../research/PROGRAMMING_XP_AND_EMOTIONS.md).

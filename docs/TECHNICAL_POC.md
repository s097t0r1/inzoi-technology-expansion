# M00 — Technical proof of concept

Technology Expansion retains all nine existing M00 experiments and their evidence requirements. POC-01 and POC-02 have Windows results below. POC-03 passed an owner-run in-game check. POC-04 and POC-05 have single-Zoi results. POC-06 passed the Game MCP clock checks. POC-08 passed on the tested all-in-one computer. POC-07 verified the current household balance change. POC-09 found that UI mod configuration is shared across saves. Use disposable test saves and development-only mods. Back up test data before writes.

| ID | Goal | Minimum success evidence |
|---|---|---|
| POC-01 | Create and load an empty mod | [Local artifact and observed application with disabled control](#poc-01-windows-test-plan) |
| POC-02 | Connect MCP to Codex | Tool discovery and harmless verified request |
| POC-03 | Display custom UI | Visible in-game UI and basic interaction |
| POC-04 | Read character ID | Identifiers for two characters; inspect stability after reload |
| POC-05 | Read skills | Compare observed values against game UI |
| POC-06 | Read game time | Compare changes under play, pause and speed changes |
| POC-07 | Modify game funds | Controlled in-game household balance change in a disposable save and read-back verification; not an MVP reward decision |
| POC-08 | Trigger custom computer action | Observable action lifecycle on a compatible object |
| POC-09 | Persist mod state | Round trip across reload and isolation between saves |

## Priority after the project pivot

Loading and tooling (POC-01/02), UI (03), actor/skill reads (04/05) and computer interaction extension (08) are the first useful integration paths. Time, household funds and save isolation (06/07/09) remain separate checks; document blockers or fallbacks rather than assume support. Evidence of a completed action must distinguish native start, cancellation and completion. A list or successful queue of an existing action does not prove that a distinct action can be added.

Within POC-08, record the original computer's available actions on a disposable save before and after a minimal test extension, if supported. Confirm the new action is distinct, check correct actor and lifecycle, and ensure original actions still work. Do not replace game-owned systems. A verified existing action or overlay alone is only partial evidence; report it separately and evaluate a fallback after M00.

After M00, run only the additional program-type, skill-progress, animation or freelance research needed by the approved first activity. No new mandatory check introduced.

## POC-01 Windows test plan

**Goal.** Determine whether the Windows game applies a locally packaged, completely empty ModKit project. [Issue #2](https://github.com/s097t0r1/inzoi-technology-expansion/issues/2) covers planning. [Issue #6](https://github.com/s097t0r1/inzoi-technology-expansion/issues/6) covers execution.

**Evidence before the run.** Creating an [empty project][project], [local packaging][export] and [activation][manage] are individually **DOCUMENTED**. The end-to-end empty load is a **HYPOTHESIS**. The export guide uses a furniture example and mentions missing asset errors. It does not guarantee a successful export with zero content.

**Actual result (2026-12-23).** Windows NT build 26300, Steam build 27428727, ModKit build 20261204.17819.W.MODKIT.EGS. The SDK version was not captured. Game MCP initially returned zero toggleable mods. Two empty projects were created through My Mod Projects and packaged for Windows through ModKit MCP. AutomationTool rejected both ITE_POC01_491ECC26 and ITE_POC01_R2_975AAAD5 at packaging with exit code 28 and “Packaging cannot proceed” because neither contained a supported content file. No installable artifact was generated. Validation, activation and the disabled control could not run. The game was running during packaging. The nonempty fallback reused ITE_POC01_491ECC26 after the empty attempts. ITE_POC01_R2_975AAAD5 remains empty. The hello_inzoi UI app passed ModKit validation with zero errors and warnings. The owner confirmed that the packaged mod worked in-game and that pressing F2 no longer opened the panel after the mod was disabled and the game restarted. This confirms the nonempty load path through visible UI behavior. No runtime active flags were captured.

**POC-02 connection result (2026-12-23).** Codex discovered ModKit MCP and successfully invoked modkit_list_projects and modkit_list_workspaces. The running game accepted a local HTTP MCP session, identified itself as inzoi-cli 1.0.0, and returned phase loading from cli_call with game.get_state. It also answered mod.list_toggleable. Game MCP was tested directly over HTTP because it was not exposed as a tool in the current Codex session.

### Prepare the Windows session

- Follow the [Windows prerequisites](API_CAPABILITIES.md#windows-prerequisites). Use a disposable test profile and a backed-up disposable save. Keep project and package output outside Git.
- Record the Windows version, Steam game build, Epic ModKit build, SDK version if shown, observation client and version, and date. Mark unavailable version fields as unknown. The [v0.12.3 release build][hotfix] is a reference only.
- Check that My Mod Management opens before introducing the test package. End any [Live Preview][workspace] session and restart the game. An existing preview could otherwise affect the observation.
- Choose a read-only observation method. If using Game MCP, first confirm tool discovery and a harmless query as described in [POC-02 setup](API_CAPABILITIES.md#codex-and-mcp). Without a runtime observer, creation, packaging and validation can still be tested.

### Procedure

1. **Establish a baseline.** Record the active mod list and confirm the disposable save loads. Confirm that no existing mod uses `ITE_POC01`. Close the game.
2. **Create.** In [My Mod Projects][project], right-click and choose **Create Empty Project**. Use `ITE_POC01`, a fresh writable project folder outside the repository, author `ITE` and description `M00 empty load test`. Select **Create**. Record the generated folder name including its suffix. Add no assets, scripts, UI or data edits.
3. **Package.** Choose [Create Local Mod Package][export] for **Windows**. If prompted, select `Documents\inZOI\Mods\Local`. The [patch notes][patch] also describe automatic output under `inZOI\Mods`. Record the actual relative path, mod ID, package result and file list. Avoid managed subfolders `InGame`, `ModKitPreview` and `88849`.
4. **Validate and activate.** Launch inZOI. Open [Creative Mode → Mod → My Mod Management][manage] and find the exact package. Capture the build and status. If the game updated during testing, restart the baseline on the new build. If validation is required, run **Validate** and wait for **Normal**. Activate the mod, follow any restart prompt and load the disposable save.
5. **Observe.** In the running session use a verified game command client, for example Game MCP if its discovered tools expose CLI execution. Request [`mod.list_toggleable`][mods] with no parameters. Match `mod_id` exactly and record both `enabled` (setting) and `active` (applied). Alternatively, capture an explicit [`Active` runtime state][errors] for that ID if exposed. A listing, toggle or successful build alone is insufficient.
6. **Control and clean up.** Deactivate only the test package, restart and repeat the observation in the disposable session. Record the same fields. Restore the initial mod settings even after a failed run. Exit without overwriting personal saves.

### Expected result and decision

The [command contract][mods] distinguishes a saved setting from runtime application. The following is the expected observation for one matching `mod_id`, with no changes to other mods.

| Session | `enabled` | `active` | Equivalent explicit state evidence |
|---|---|---|---|
| Enabled after validation | `true` | `true` | The game reports `Active` for that ID. |
| Disabled after restart | `false` | `false` | The game explicitly reports that the same ID is no longer applied. |

- **Pass.** Record the artifact and both observations for the same package and builds. Only then mark the empty-load path `EXPERIMENTALLY_VERIFIED` for that configuration.
- **Fail.** Capture an explicit package rejection, a validation failure, or a reproducible mismatch between requested and applied state. Repeat the failing stage once with a fresh empty project named `ITE_POC01_R2`. Check [mod error codes][errors]. Preserve the original failure separately.
- **Inconclusive.** Record missing tools, an inaccessible management screen, ambiguous controls or missing runtime evidence. The command covers only eligible asset-free or string-table-only mods. Absence from its results cannot prove inactivity. Avoid assigning `UNSUPPORTED` from an observation gap.

**Fallback.** If empty packaging is blocked, retain that result. A separate project with the [Hello inZOI overlay][scripting] can test a minimal nonempty package. Keep a different ID and report its result separately. A visible preview cannot satisfy POC-01.

### Evidence to return to the repository

Use the template below for each attempt. Include the relative output path, sanitized artifact listing, first failing stage if any, and the matching runtime row or state capture for both sessions. Redact unrelated mods, account data, personal paths and credentials. Keep game files and generated binaries local. Update the [capability register](API_CAPABILITIES.md#m00-evidence) with the result, scope and link to the record.

## POC-03 in-game result

The owner confirmed that F2 opened the packaged hello_inzoi panel, two presses of **Test input** advanced its counter to 2, and F2 closed the panel. Camera controls and object selection worked again after closing. The build was not separately captured for this run.

## POC-04 and POC-05 single-Zoi results

- POC-04. Game MCP returned the same controlled entity ID before and after the owner reloaded the save. The save contains one controllable Zoi. The owner deferred the two-Zoi switching check.
- POC-05. Game MCP returned 22 skills for the controlled Zoi. The Programming entry reported level 10 with a maximum of 10. The owner confirmed that the in-game Skills panel showed Programming level 10. The second-Zoi comparison remains pending.

## POC-06 in-game clock result

On 2026-12-23, the owner selected Pause, Normal and Fast in the active game. Game MCP sampled environment.get_time and environment.get_simulation twice in each mode on day 1010. Pause held at 22:00 for 5.15 real seconds with effective scale 0. Normal advanced from 22:08 to 22:12 in 8.15 real seconds at scale 1.0. Fast advanced from 22:26 to 22:32 in 8.15 real seconds at scale 1.5. The samples matched the reported base rate of two real seconds per game minute, adjusted by the effective scale. The displayed clock was not independently transcribed from the UI.

## POC-08 computer baseline

On 2026-12-23, Game MCP found an all-in-one computer about 1.2 m from the controlled Zoi (session entity 24849). interaction.list_available returned 55 entries, including the enabled native action Launch_Coding_Craft_UI. ModKit MCP found the corresponding InteractionBag row by that ID. The Windows test package ITE_POC08_2FB6FBBD added ITE_POC08_MouseCheck to the Normal and OnOff lists of ObjectSelectionSet: Computer01, retaining the original entries in every state on ModKit read-back. The new entry reused the native mouse-cleaning animation. With the mod active, Game MCP returned 56 interactions and reported the new entry, native mouse cleaning and native Programming as enabled. Game MCP observed the new entry Playing on target 24849. The owner canceled one run from the action queue and observed a separate run finish normally. After that run, Game MCP reported the native Creation_Computer_Coding animation playing on target 24849 with an empty queue. Completion and cancellation were owner observations. A post-disable menu comparison has not been run.

## POC-07 household balance result

With owner approval, Game MCP ran currency.add_money once with amount 1 in the current paused game session. The HUD showed 20,647 before and 20,648 after, and the game displayed confirmation that AddMoney 1 had been applied. This verifies the live household balance change. No manual save or post-reload check was performed.

## POC-09 configuration isolation result

The owner loaded disposable slots POC09_A, POC09_B, then POC09_A. Game MCP wrote marker A with uimod.cfg_save under the ITE_POC01_491ECC26 mod configuration while A was loaded. Before any write in B, uimod.cfg_load returned A. Writing B from slot B replaced the marker, and reloading A returned B. The same mod, section and key were used throughout. This fails the isolation criterion for the configuration API. The game process was not restarted. A save-bound storage mechanism remains untested.

## Experiment record template

- ID, attempt, date and goal
- Windows, game, ModKit, SDK and observation tool versions
- Initial conditions, disposable save and active mod baseline
- Documentation links and hypothesis under test
- Minimal code or exact steps, including cleanup
- Expected result and success criterion
- Actual observations, sanitized evidence and outcome
- Capability status, scope, limitations and unresolved questions
- Alternative approach and next step

## Exit gate

All checks have evidence or a documented blocker; essential paths for the first computer expansion are confirmed or viable fallbacks accepted. If native extension is not possible, the owner chooses a smaller verified alternative or a further pivot. The project lead and owner decide whether to proceed or revise scope. Do not call the PoC complete merely because a checklist was written.

[project]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/how-to/getting-started/03project/
[export]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/export/local/
[manage]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-page/
[hotfix]: https://playinzoi.com/en/news/11509
[workspace]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/03-workspace/
[patch]: https://playinzoi.com/en/news/11409
[mods]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/mod/mod-list-toggleable/
[errors]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-errors/
[scripting]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/04-scripting/

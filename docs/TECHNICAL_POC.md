# M00 — Technical proof of concept

Technology Expansion retains all nine existing M00 experiments and their evidence requirements. All experiments are pending. Use disposable test saves and development-only mods. Back up test data before writes.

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

**Actual result.** Pending. No editor, game or MCP session was run for this review. No test artifacts or measured versions exist yet.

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

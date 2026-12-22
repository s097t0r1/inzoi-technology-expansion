# SDK capability register

**M00 · Windows · Reviewed 2026-12-22 · [Issue #2](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/2)**

The [official ModKit documentation][docs] describes a path from an empty project to a local Windows package. The open question for [POC-01](#poc-01-windows-test-plan) is whether a completely empty package can be built and applied. **No Windows experiments have run.** All nine checks in [the M00 test matrix](TECHNICAL_POC.md) remain pending.

## Windows prerequisites

- Install [inZOI through Steam][steam] for runtime tests. Add the free [inZOI ModKit][epic] to the Epic Games library, then install and launch it with the [Epic Games Launcher][install]. Confirm that the game reaches the main menu and the editor opens **My Mod Projects**.
- Both stores list Windows 10/11, an i5-10400 or Ryzen 5 3600, 12 GB RAM, an RTX 2060 or RX 5600 XT with 6 GB VRAM, DirectX 12 and **40 GB free per installation** as minimums. Steam specifies 64-bit Windows and broadband. Reserve additional space for project files and builds. The [editor's DX11 fallback][install] changes preview lighting.
- Use the [v0.12.0 Windows Steam build `20261201.17726.W`][patch] and [CLI and Lua changelog][changelog] as reference points. Record the actual game and ModKit build strings separately at test time. The [validation guide][errors] lists a minimum ModKit changelist of `11246` for UE 5.6+ builds. Recheck compatibility after updates.
- The [project wizard][project] and [local export][export] steps use the editor. Neither guide requires a separate Unreal Engine installation, Visual Studio, Rider or a native compiler for this test.

### Codex and MCP

The [official connection guide][docs] describes two local Streamable HTTP servers. Use an installed client such as Codex CLI on the Windows PC. Browser chat cannot connect directly. Each server needs its host running.

| Server | Default endpoint | Host and purpose |
|---|---|---|
| `inzoi-game` | `http://localhost:11212/mcp` | Running game, inspect runtime state |
| `inzoi-modkit` | `http://localhost:11213/mcp` | Running editor, work with projects |

[Issue #1](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/1) covers setup and POC-02. Record the client version, discovered tools and a read-only response for each host tested. Confirm that the client can reach each registered server. The [v0.12.0 notes][patch] describe automatic AI metadata when MCP creates or edits mods. Use the editor manually for the empty baseline.

## Scripting and UI

- **Data Editor.** The [project guide][project] shows how to copy source records such as `InteractionBag` into working data. Leave working data untouched for POC-01.
- **Lua.** [ModKit added a Lua editor in v0.11.0][luaRelease]. The [Lua API][lua] places script execution and override hooks on the B2 simulation side. B1 covers presentation. Check each type's override list before relying on a hook. [Validation][errors] can reject mixed `.lua` and `.luapak` files or static analysis errors.
- **UI.** An [overlay app][ui] uses HTML, CSS, JavaScript and `uimod_manifest.json`. The [scripting guide][scripting] loads `cohtml.js` before `inzoi-sdk.js`, then handles key or game triggers with `inzoi.trigger.onActivated`. Use `inzoi.data` for queries or subscriptions and `inzoi.cli.execute` for commands. Interactive panels use `overlay` with `inzoi.view.hover` on entry and exit. Test input in the running game after editor preview.
- **Command access.** Lua and UI JavaScript share the [game command catalog][cli] through different bindings. The [Command Finder][access] marks `Public` and `UserCheat` as callable in release builds, excludes `ScriptCheat` and warns about shipping no-ops and experimental changes. Check the individual command and handle errors. The catalog and finder list different totals, so confirm availability on the installed build.

## M00 evidence

Status applies only to the capability described in the evidence column. The last column lists proposed tests or unresolved assumptions.

| ID | Capability | Status | Official evidence | Still to verify |
|---|---|---|---|---|
| POC-01 | Minimal project | DOCUMENTED | [Empty project][project], [Windows export][export] and [activation][manage] are documented separately. | Can an empty package reach `active: true`? |
| POC-02 | Codex connection | DOCUMENTED | [Local MCP hosts and Codex setup][docs] | Discover tools and obtain a harmless response. |
| POC-03 | Custom UI | DOCUMENTED | [Triggered overlay and input handling][scripting] | Open a panel in-game, interact and return input to the world. |
| POC-04 | Character identity | DOCUMENTED | [`entity.get_possessed`][identity] returns the controlled Zoi's `entity_id`. | Switch between two Zois and compare IDs after reload before using them as durable keys. |
| POC-05 | Existing skills | DOCUMENTED | [`skill.get_all`][skills] accepts an optional entity ID and returns skill IDs, names and levels. | Compare levels with the game's UI for both Zois. |
| POC-06 | Game clock | DOCUMENTED | [`environment.get_time`][time] reads B1 day and time. [`environment.get_simulation`][speed] exposes B2 pause and speed. | Compare samples during play, pause and speed changes. Check for drift. |
| POC-07 | Household funds | DOCUMENTED | [`currency.add_money`][funds] is a `UserCheat` command targeting the current household. | In a backed-up disposable save, compare the balance before and after one small addition. Personal and company accounts remain unproven. |
| POC-08 | New computer action | HYPOTHESIS | [List][available], [queue][execute] and [inspect][current] existing interactions. The [Data Editor][project] exposes interaction records. | Demonstrate a distinct new computer menu entry, start, cancellation and completion. Existing actions alone leave this open. |
| POC-09 | Save-linked state | HYPOTHESIS | [`uimod.cfg_save`][cfg] writes mod configuration. [`game.list_saves`][slots] enumerates slots. Neither specifies automatic per-save storage. | Persist distinct markers in disposable saves A and B, restart and reload A, B, A. Check for leakage. |

## POC-01 Windows test plan

[Issue #6](https://github.com/s097t0r1/inzoi-technology-overhaul/issues/6) owns execution. Test whether an unmodified empty project can load from disk in a fresh game session. Keep artifacts local.

1. **Establish a baseline.** Record the date, Windows build, game and ModKit versions, active mods and observation method. Back up a disposable save. Confirm that no existing mod uses `ITO_POC01`. Close the game and avoid Live Preview.
2. **Create.** In [My Mod Projects][project], right-click and choose **Create Empty Project**. Use `ITO_POC01`, a fresh writable project folder outside the repository, author `ITO` and description `M00 empty load test`. Select **Create**. Record the generated folder name including its suffix. Add no assets, scripts, UI or data edits.
3. **Package.** Choose [Create Local Mod Package][export] for **Windows**. If prompted, select `Documents\inZOI\Mods\Local`. The [patch notes][patch] also describe automatic output under `inZOI\Mods`. Record the actual relative path, mod ID, package result and file list. Avoid managed subfolders `InGame`, `ModKitPreview` and `88849`.
4. **Validate and activate.** Launch inZOI. Open [Creative Mode → Mod → My Mod Management][manage] and find the exact package. Capture the build and status. If validation is required, run **Validate** and wait for **Normal**. Activate the mod, follow any restart prompt and load the disposable save.
5. **Observe.** In the running session use a verified game command client, for example Game MCP if its discovered tools expose CLI execution. Request [`mod.list_toggleable`][mods] with no parameters. Match `mod_id` exactly and record both `enabled` (setting) and `active` (applied). Alternatively, capture an explicit [`Active` runtime state][errors] for that ID if exposed. A listing, toggle or successful build alone is insufficient.
6. **Control and clean up.** Deactivate only the test package, restart and repeat the observation in the disposable session. Confirm it is no longer active. Restore the initial mod settings and exit without overwriting personal saves.

**Pass** requires the empty project's artifact record, positive runtime evidence for its ID and a consistent disabled control. The command only covers eligible mods without assets or with only qualifying string tables. If the ID is missing or the command is unavailable, seek explicit runtime state. If that evidence is also unavailable or the control is ambiguous, record an inconclusive result.

**Fail** if the game explicitly rejects the package or the target remains inactive after activation. **If blocked**, repeat the failing step once from a fresh project with a distinct name. Record the first failing stage, exact error, versions and sanitized diagnostics. Check [packaging requirements][export] and [validation errors][errors]. The furniture example mentions missing assets, so an empty export remains uncertain. A separate [Hello inZOI overlay][scripting] can test a nonempty package. Keep its result separate from the empty test.

Record results using the [experiment template](TECHNICAL_POC.md#experiment-record-template) and update this register. Exclude game binaries, proprietary content, credentials and personal paths.

## Status definitions

| Status | Meaning |
|---|---|
| UNKNOWN | No investigation yet. |
| DOCUMENTED | Official sources support the stated capability. Runtime tests may still be pending. |
| EXPERIMENTALLY_VERIFIED | A reproducible test recorded the behavior. |
| COMMUNITY_REPORTED | Others report it. Independent verification is pending. |
| HYPOTHESIS | A proposed capability still needs evidence. |
| UNSUPPORTED | Evidence rules out the capability for the specified configuration. |

Do not upgrade a status without evidence. Distinguish negative results from missing permissions, tooling failures or incomplete investigation.

[docs]: https://mod-docs.playinzoi.com/
[steam]: https://store.steampowered.com/app/2456740/inZOI/
[epic]: https://store.epicgames.com/en-US/p/inzoi-modkit
[install]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/how-to/getting-started/01install/
[project]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/how-to/getting-started/03project/
[export]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/export/local/
[manage]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-page/
[errors]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-errors/
[patch]: https://playinzoi.com/en/news/11409
[luaRelease]: https://playinzoi.com/en/news/11172
[changelog]: https://mod-docs.playinzoi.com/docs/modkit-docs/changelog/0-12-0/changelog/
[lua]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/luaapi/
[ui]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/01-overview/
[scripting]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/04-scripting/
[cli]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/
[access]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/commands/
[mods]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/mod/mod-list-toggleable/
[identity]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/entity/entity-get-possessed/
[skills]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/skill/skill-get-all/
[time]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/environment/environment-get-time/
[speed]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/environment/environment-get-simulation/
[funds]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/currency/currency-add-money/
[available]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-list-available/
[current]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-get-current/
[execute]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-execute/
[cfg]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/uimod/uimod-cfg-save/
[slots]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/game/game-list-saves/

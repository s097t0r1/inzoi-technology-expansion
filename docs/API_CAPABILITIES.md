# SDK capability register

**Technology Expansion · M00 · Windows · Research reviewed 2026-12-22 · [Issue #2](https://github.com/s097t0r1/inzoi-technology-expansion/issues/2)**

The [official ModKit documentation][docs] covers project creation and Windows packaging separately. The Windows test for [POC-01](TECHNICAL_POC.md#poc-01-windows-test-plan) found that ModKit rejects a completely empty package. Windows results are available for POC-01 and POC-02. POC-03 passed an owner-run in-game check. POC-04 and POC-05 have single-Zoi results. POC-06 passed the Game MCP clock checks. POC-08 passed on the tested all-in-one computer. POC-07 verified the current household balance change. POC-09 found that UI mod configuration is shared across saves. See [the M00 experiment record](TECHNICAL_POC.md#poc-01-windows-test-plan).

## Windows prerequisites

- Install [inZOI through Steam][steam] for runtime tests. Add the free [inZOI ModKit][epic] to the Epic Games library, then install and launch it with the [Epic Games Launcher][install]. Confirm that the game reaches the main menu and the editor opens **My Mod Projects**.
- Both stores list Windows 10/11, an i5-10400 or Ryzen 5 3600, 12 GB RAM, an RTX 2060 or RX 5600 XT with 6 GB VRAM, DirectX 12 and **40 GB free per installation** as minimums. Steam specifies 64-bit Windows and broadband. Reserve additional space for project files and builds. The [editor's DX11 fallback][install] changes preview lighting.
- Use the [v0.12.0 Windows Steam build `20261201.17726.W`][patch] and [CLI and Lua changelog][changelog] as reference points. Record the actual game and ModKit build strings separately at test time. The [validation guide][errors] lists a minimum ModKit changelist of `11246` for UE 5.6+ builds. The [v0.12.3 hotfix][hotfix] lists Windows Steam build `20261215.18070.W` and warns that patches disable mods. Check validation and activation again after updating.
- The [project wizard][project] and [local export][export] steps use the editor. Neither guide requires a separate Unreal Engine installation, Visual Studio, Rider or a native compiler for this test.

### Codex and MCP

The [official connection guide][docs] describes two local Streamable HTTP servers. Use [native Windows PowerShell][windows] and an installed Codex CLI on the same PC. Browser chat cannot connect directly. Each server needs its host running.

| Server | Default endpoint | Host and purpose |
|---|---|---|
| `inzoi-game` | `http://localhost:11212/mcp` | Running game, inspect runtime state |
| `inzoi-modkit` | `http://localhost:11213/mcp` | Running editor, work with projects |

[Issue #1](https://github.com/s097t0r1/inzoi-technology-expansion/issues/1) covers setup and POC-02. Check [Codex MCP configuration][codex] with `codex mcp list`. For missing entries only, the [ModKit guide][docs] gives these PowerShell commands.

```powershell
codex mcp add inzoi-game --url http://localhost:11212/mcp
codex mcp add inzoi-modkit --url http://localhost:11213/mcp
```

In the Codex terminal UI, inspect `/mcp` for active servers. Record the client version, actual tool names and one harmless read result per host. A configured URL alone proves only registration. If Game MCP exposes command execution, compare [`environment.get_time`][time] with the clock in a running disposable save. Choose an advertised read-only editor query for ModKit MCP. The Windows host tool inventory is **UNKNOWN** until discovery.

The [v0.12.0 notes][patch] describe automatic AI metadata when MCP creates or edits mods. Use the editor manually for the empty baseline.

## Scripting and UI

- **Data Editor.** The [project guide][project] shows how to copy source records such as `InteractionBag` into working data. Leave working data untouched for POC-01.
- **Lua.** [ModKit added a Lua editor in v0.11.0][luaRelease]. The [Lua API][lua] places script execution and override hooks on the B2 simulation side. B1 covers presentation. Check each type's override list before relying on a hook. [Validation][errors] can reject mixed `.lua` and `.luapak` files or static analysis errors.
- **UI.** An [overlay app][ui] uses HTML, CSS, JavaScript and `uimod_manifest.json`. The [scripting guide][scripting] loads `cohtml.js` before `inzoi-sdk.js`, then handles key or game triggers with `inzoi.trigger.onActivated`. Use `inzoi.data` for queries or subscriptions and `inzoi.cli.execute` for commands. Interactive panels use `overlay` with `inzoi.view.hover` on entry and exit. Test input in the running game after editor preview.
- **Command access.** Lua and UI JavaScript share the [game command catalog][cli] through different bindings. The [Command Finder][access] marks `Public` and `UserCheat` as callable in release builds, excludes `ScriptCheat` and warns about shipping no-ops and experimental changes. Check the individual command and handle errors. The catalog and finder list different totals, so confirm availability on the installed build.

### Test methods and examples

| Method | What it can establish | What remains open |
|---|---|---|
| [Editor preview and Trigger Simulator][workspace] | Layout, JavaScript errors and callback handling with a simulated payload. | Whether the game emits that event and routes input correctly. |
| [Live Preview][workspace] | The running game can mount a temporary UI copy under `Mods/ModKitPreview`. | A packaged mod loading on a fresh start. End Preview and restart before measuring a local build. |
| [Local Windows package][export] | The build can be inspected and [validated][manage] by the game. | Confirm application for the exact ID with [`mod.list_toggleable`][mods] or [runtime state][errors]. See the [POC-01 procedure](TECHNICAL_POC.md#poc-01-windows-test-plan). |

The [UI guide][ui] describes Clock Widget, Mood Panel, Event Toast and Tools Demo. Start with the read-only [Hello inZOI walkthrough][scripting] for a later UI test. The [manifest reference][manifest] distinguishes `game_event` from `ui_event`. It does not establish a custom computer-action event. The [sample library][samples] also lists character and build-object projects. Local sample availability is **UNKNOWN** until installation.

**COMMUNITY_REPORTED** — A [Windows Steam v0.12.2 report][report] describes a blank CurseForge browser with no mods installed. If the UI fails, record which screen failed and whether it worked before packaging. Local package loading remains a separate check.

## M00 evidence

Status applies only to the capability described in the evidence column. The last column lists proposed tests or unresolved assumptions.

| ID | Capability | Status | Official evidence | Observations and remaining checks |
|---|---|---|---|---|
| POC-01 | Minimal project | BLOCKED at empty packaging in the tested build | [Empty project][project], [Windows export][export] and [activation][manage] are documented separately. | The owner confirmed the packaged Hello inZOI fallback worked and its panel was absent after disable and restart. Empty packages were rejected before runtime. |
| POC-02 | Codex connection | Verified ModKit MCP and direct Game MCP reads | [Local MCP hosts and Codex setup][docs] | Both servers answered read-only requests. Game MCP was tested over local HTTP. |
| POC-03 | Custom UI | Verified in-game by the owner | [Triggered overlay and input handling][scripting] | F2 opened and closed the panel. Two clicks advanced the counter to 2. Camera and object controls worked after closing. |
| POC-04 | Character identity | Verified across one reload for one Zoi | [`entity.get_possessed`][identity] returns the controlled Zoi's `entity_id`. | Switch between two Zois and compare IDs after reload before using them as durable keys. |
| POC-05 | Existing skills | Programming level matched for one Zoi | [`skill.get_all`][skills] accepts an optional entity ID and returns skill IDs, names and levels. | Compare levels with the game's UI for both Zois. |
| POC-06 | Game clock | Verified through Game MCP on Pause, Normal and Fast | [`environment.get_time`][time] reads B1 day and time. [`environment.get_simulation`][speed] exposes B2 pause and speed. | MCP samples matched the reported speeds. The on-screen clock was not independently checked. |
| POC-07 | Household funds | Verified in-game with HUD read-back | [`currency.add_money`][funds] is a `UserCheat` command targeting the current household. | The HUD confirmed a one-unit increase. Persistence after reload and other account types remain unverified. |
| POC-08 | New computer action | Verified on Computer01 in the tested build | [List][available], [queue][execute] and [inspect][current] existing interactions. The [Data Editor][project] exposes interaction records. | A distinct menu entry appeared and started. The owner observed cancellation and completion in separate runs. Native Programming remained enabled and ran. |
| POC-09 | Save-linked state | Configuration isolation failed in A → B → A | [`uimod.cfg_save`][cfg] writes mod configuration. [`game.list_saves`][slots] enumerates slots. Neither specifies automatic per-save storage. | Both slots read the same key. Save-bound storage and persistence across a game restart remain unverified. |

## Native-first expansion research (proposed)

The [official v0.8.0 gameplay notes](https://playinzoi.com/en/news/9960) establish native IT careers, team projects, freelance assignments/licenses and publication rewards; they do not document APIs to add new program types, licenses or assignments. Inspect the current installed build. During existing POC-08, compare a standard computer action with a distinct additive extension. During POC-05, record actual existing skill IDs/levels from the test character. Do not add new mandatory M00 checks.

Post-M00 research candidates (all **UNKNOWN** until investigated in scope):
- Additive program types and interaction categories; distinguish modifying an existing record from registering a new one.
- Native skill progression and animation reuse; distinguish a read from a safe, supported write.
- Native publication/reward ownership and freelance extension; avoid duplicate credit or conflicting overrides.
- Dedicated in-game application access for [Zer0](design/ZER0.md): reuse evidence from POC-03, POC-04, POC-05, POC-08 and POC-09; check whether the installed build supports an independent app entry and a reliable return to normal gameplay. The documented overlay is not proof of registration inside native computer menus. Review native reward support only if needed in approved scope.
- Venue and group-event support for a future Hackerspace concept.

A documented data editor or command to execute an existing action does not prove any of these additive extension mechanisms. Choose the smallest useful supported path for M01 and leave unneeded capabilities deferred.

## Integration constraints for architecture review

- Treat character IDs as session-scoped until POC-04 tests stability. Keep per-save persistence behind a separate interface until POC-09 proves isolation. A mod configuration key alone offers no documented save lifecycle.
- Keep UI triggers separate from simulation updates. A time read is a snapshot. Pause, speed changes and reloads need explicit tests before choosing a clock strategy.
- **UNKNOWN** — No measured performance budget for this mod. During later Windows tests compare the same scene with the mod disabled and enabled. Record entity count, query frequency, response latency and frame times before selecting a polling interval.
- After each game or editor update, record both builds, review the [API changes][changelog], revalidate and rerun the affected checks. Keep prior results scoped to their original builds.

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
[patch]: https://playinzoi.com/en/news/11409
[changelog]: https://mod-docs.playinzoi.com/docs/modkit-docs/changelog/0-12-0/changelog/
[errors]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-errors/
[hotfix]: https://playinzoi.com/en/news/11509
[project]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/how-to/getting-started/03project/
[export]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/export/local/
[windows]: https://developers.openai.com/codex/windows/
[codex]: https://developers.openai.com/codex/mcp/
[time]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/environment/environment-get-time/
[luaRelease]: https://playinzoi.com/en/news/11172
[lua]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/luaapi/
[ui]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/01-overview/
[scripting]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/04-scripting/
[cli]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/
[access]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/commands/
[workspace]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/03-workspace/
[manage]: https://mod-docs.playinzoi.com/docs/modkit-docs/faq/mod-page/
[mods]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/mod/mod-list-toggleable/
[manifest]: https://mod-docs.playinzoi.com/docs/modkit-docs/modkit/project/uimod/02-files/
[samples]: https://mod-docs.playinzoi.com/docs/modkit-docs/resources/samples/
[report]: https://forum.playinzoi.com/t/topic/19358
[identity]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/entity/entity-get-possessed/
[skills]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/skill/skill-get-all/
[speed]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/environment/environment-get-simulation/
[funds]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/currency/currency-add-money/
[available]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-list-available/
[execute]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-execute/
[current]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/interaction/interaction-get-current/
[cfg]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/uimod/uimod-cfg-save/
[slots]: https://mod-docs.playinzoi.com/docs/modkit-docs/wiki/cli/game/game-list-saves/

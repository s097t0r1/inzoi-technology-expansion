# M00 — Technical proof of concept

All experiments are pending. Use disposable test saves and development-only mods; back up test data before writes.

| ID | Goal | Minimum success evidence |
|---|---|---|
| POC-01 | Create and load an empty mod | Project/build artifact and observed game load |
| POC-02 | Connect MCP to Codex | Tool discovery and harmless verified request |
| POC-03 | Display custom UI | Visible in-game UI and basic interaction |
| POC-04 | Read character ID | Identifiers for two characters; inspect stability after reload |
| POC-05 | Read skills | Compare observed values against game UI |
| POC-06 | Read game time | Compare changes under play, pause and speed changes |
| POC-07 | Modify game funds | Controlled in-game change in a disposable save and read-back verification |
| POC-08 | Trigger custom computer action | Observable action lifecycle on a compatible object |
| POC-09 | Persist mod state | Round trip across reload and isolation between saves |

## Experiment record template

- Experiment ID and hypothesis
- Game, SDK and tool versions
- Official references and prerequisites
- Minimal reproducible steps/code
- Expected result and pass/fail criterion
- Actual result, logs or screenshots
- Capability status and limitations
- Fallback options and next steps

## Exit gate

All checks have evidence or a documented blocker; essential integration paths are confirmed or viable fallbacks accepted. The project lead and owner decide whether to proceed or revise scope. Do not call the PoC complete merely because a checklist was written.

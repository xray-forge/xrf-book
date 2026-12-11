# XRF Editor

<img src="../../images/xrf-editor-main-window.png" alt="XRF Editor main window" />

XRF Editor is a Tauri desktop application with a Rust backend and a React UI. Use it for interactive inspection and
one-off data operations; use the [Tools CLI](../cli/cli.md) when the task must be repeatable, scripted, or run in CI.

It groups its work into editors for archives, configs, dialogs, script exports, equipment icons, levels, spawns, and
translations. The level decompiler and level compiler run the same code as the CLI's
[`level decompile`, `level build` and `level compile`](../cli/level.md), with progress, cancelling between steps, and a
list of what each run left out; the level compiler builds a scene and compiles it with the steps and light quality
chosen in one run, refusing the whole run before the build writes anything where the compile would refuse, the light's,
the details' and the AI map's rays traced on the GPU chosen in the renderer settings, or on the CPU.

The gamedata decompiler and gamedata compiler take a whole gamedata to rawdata and back, as the CLI's
[`gamedata decompile` and `gamedata compile`](../cli/gamedata.md#decompile-and-compile-a-whole-gamedata) do. Before a
compile, the compiler reads each kind of file and each level as up to date, changed since compiled, or never compiled,
and names the rawdata files no compile takes. Tick the kinds and levels to build, or none to build everything; the rest
is named stale where it is not up to date. A gamedata keeps the profile it was first compiled with, so the compiler
offers the choice only for a new one. Clean deletes the gamedata's files no rawdata file gives.

Which screens and actions each one currently offers changes with the editor, so the editor is the authority on that, not
this book. Some routes are read-only or prototype workflows, and several write files — packing, unpacking, formatting,
and saving spawn data all overwrite their targets.

Keep a backup before writing over game data.

## Source

- `xrf-tools/bin/xrf-editor`: Tauri backend plugins and commands;
- `xrf-tools/packages/xrf-editor-ui`: React routes, pages, stores, and components;
- `xrf-tools/crates/*`: reusable parsers, verifiers, packers, and project readers.

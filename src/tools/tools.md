# XRF Tools

`xrf-tools` is the XRF companion workspace. It contains reusable Rust format crates, a CLI, and XRF Editor, a Tauri
desktop application.

Use it for tasks that are awkward to do by hand:

- reading and unpacking X-Ray archives;
- verifying and formatting LTX configs;
- converting and checking translations;
- inspecting script exports;
- packing and unpacking equipment icons and texture descriptions;
- inspecting or converting spawn, particles, OGF, and OMF data.

## Repository layout

- `crates/`: reusable Rust crates for X-Ray formats and project validation.
- `bin/xrf-cli`: command-line tool. The folder is the binary itself; `crates/` holds the infrastructure its commands
  share (`xrf-cli-core`) and one crate per command group.
- `bin/xrf-editor`: Tauri backend for the editor. The folder is the editor itself; `crates/` holds the infrastructure
  its tools share (`xrf-editor-core`) and one crate per tool area.
- `packages/xrf-editor-ui`: React frontend for the editor.

The engine repository uses a bundled tools binary from `cli/bin` for some build and asset operations.

## Choose an interface

Use the CLI when the command must be repeatable, run in CI, or become part of an engine build step. Examples include LTX
verification, translation builds, archive unpacking, spawn conversion, and texture packing.

Use the [editor](editor/editor.md) when you need to inspect structured project data with navigation: archives, configs,
dialogs, exports, icons, spawns, and translations. Some editor routes are read-only or prototype workflows; the editor
itself is the authority on what each tool currently supports.

## Implementation source

Tool behavior comes from the tools workspace, not from the book text:

- CLI commands: `xrf-tools/bin/xrf-cli/crates`;
- editor backend commands: `xrf-tools/bin/xrf-editor/crates`;
- editor frontend tools: `xrf-tools/packages/xrf-editor-ui/src/tools`;
- reusable format logic: `xrf-tools/crates`.

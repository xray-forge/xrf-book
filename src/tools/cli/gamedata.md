# Gamedata CLI

Gamedata commands verify assembled assets, show which files a game installation resolves, and take a whole gamedata
apart into editable sources and back. Run verification after a build or asset import, before launching or packaging the
result. For the round trip, see [Decompile and compile a whole gamedata](#decompile-and-compile-a-whole-gamedata).

## `gamedata verify`

From a project containing `target/gamedata`:

```powershell
xrf-cli gamedata verify ./target/gamedata --report ./verification-report.json
```

Example output excerpt — verify textures:

```text
Verify textures:
Verified gamedata textures in 6 ms, 3/3 textures valid; 0/0 declared bumps resolved
Gamedata project checked in 9 ms
Gamedata project: passed
```

Exit code: `0`.

The input must name an existing gamedata directory or an installation declaring its mounted sources. The resolved tree
must contain `configs/system.ltx`; it may come from a loose file or an archive.

All asset checks run unless `--checks` selects a subset. Add `--strict` to fully validate expensive payloads and apply
the checks' stricter content requirements:

```powershell
xrf-cli gamedata verify ./target/gamedata --checks scripts,ltx
xrf-cli gamedata verify ./target/gamedata --checks sounds --strict
```

A check that finds something prints one failure line naming the check, its status, and its finding count. Add
`--verbose` to print each finding beneath it as `[rule] subject: message`, or read the findings from the
[report](#json-report).

`--jobs` controls parallel work; `-j 1` makes execution sequential. Worker count should not change the findings for
unchanged input, but durations, cache statistics, and execution metadata can differ.

By default the run ignores `.git`, `.idea`, `particles_unpacked`, `textures_unpacked`, `.gitignore`, `.gitattributes`,
`README.md`, and `LICENSE`. Supplying `--ignore` replaces this list; include every exclusion the run still needs. Repeat
the flag for each entry:

```powershell
xrf-cli gamedata verify ./target/gamedata --ignore .git --ignore textures_unpacked --ignore docs
```

## Patched installations

For Anomaly and Monolith-based installations, enable the [DLTX dialect](ltx.md#the-dltx-patch-dialect):

```powershell
xrf-cli gamedata verify "C:/Games/Anomaly" --dltx --report ./anomaly-report.json
```

Checks then resolve patched config values. Leave `--dltx` off for standard vanilla or OpenXRay LTX trees.

Anomaly's Monolith engine also reads some configs differently from OpenXRay. Its weather keyframes carry no sun angles,
for example, because it positions the sun from a table instead. By default, `--engine auto` detects the engine from the
tree: Anomaly's launcher or renderer executables, its `$warfare_presets$` mount in `fsgame.ltx`, or its
`[weather_cycles]` graph in `configs/environment/dynamic_weather_graphs.ltx` mark it `extended`; anything else reads as
`vanilla` (OpenXRay and Call of Pripyat). The report names the evidence. Name the engine explicitly when the tree shows
none of these:

```powershell
xrf-cli gamedata verify "C:/Games/Anomaly" --dltx --engine extended --report ./anomaly-report.json
```

The two options are independent: `--dltx` picks how configs are resolved, and `--engine` picks how the resolved values
are read.

## Inspect resolved assets

Use `gamedata list` to locate a winning file and inspect files hidden by higher-priority mounts:

```powershell
xrf-cli gamedata list "C:/Games/Anomaly" --prefix textures --shadowed `
  --report ./asset-list.json
```

Example output — list textures:

```text
Listing ./gamedata
  directory ./gamedata (gamedata)
  textures\act_cat_bump.thm [./gamedata]
  textures\prop_lampa_g.dds [./gamedata]
  textures\ui\ui_test_sheet.dds [./gamedata]
  textures\ui_empty.dds [./gamedata]
4 asset(s) across 1 mount(s) in 1 ms
```

Exit code: `0`.

The default source mode searches for a containing installation. Use `--source directory` to inspect only a loose tree,
or `--loose` to omit archived entries. Give several roots to layer them, highest priority first.

Each mount line names the mount's kind, `directory` or `archive`, then its root and label. The report's `mounts` lists
the same mounts in search order as `{ kind, label, root }` objects, where `root` is the directory, or the directory
holding the archive volumes.

Console output shows at most 40 entries per section; the report retains the full list. Review skipped-source warnings as
well as the winning paths: a successfully produced listing may still be incomplete.

## Checks and rules

Select checks by their group names: `animations`, `dialogs`, `environment`, `info-portions`, `levels`, `ltx`,
`materials`, `meshes`, `particles`, `particles-usage`, `scripts`, `shaders`, `sounds`, `spawns`, `textures`, and
`weapons`.

Findings carry a stable rule identifier. These groups expose the following rules:

- **Animations:** `animations.hud-item`, `animations.motion-collision`, `animations.player-hud`,
  `animations.object-motion-read`, `animations.object-motion-round-trip`, `animations.object-motion-value`,
  `animations.post-process-read`, `animations.post-process-round-trip`, `animations.post-process-value`,
  `animations.post-process-noise-granularity`. Besides the HUD animations a weapon or device names, this check reads
  every object motion (`.anm`, `.anm1`) and post-process effect (`.ppe`) the game holds.
  - `animations.player-hud`: a problem with the player hands. Each hands section gets one finding when its visual is
    missing, its motion refs or a linked motion bank does not read, or it plays no animations. A motion a weapon's HUD
    section plays is found as the engine finds it, under its own name or as one of the numbered variants `name1` to
    `name8`. One that some hands lack is one finding, naming the HUD sections and fields that ask for it, the hands that
    lack it, and what the engine then does: the vanilla engine asserts, and the extended engine plays `hand_idle_doun`
    in its place where the hands have it. A motion ref that resolves to no bank is reported by the meshes check.
  - `*-read`: the file does not read, for example because it is truncated or declares a version the engine does not
    load.
  - `*-round-trip`: the file does not write back to the bytes it was read from. An object motion that carries a chunk
    besides its motion is the usual case: the engine skips that chunk, and the tools do not keep it.
  - `*-value`: a channel evaluates to something other than a finite number, at a key, between two keys, or past them
    where the envelope's behaviour takes over. The finding names the channel and the time, in seconds.
  - `animations.post-process-noise-granularity`: an effect's keyed noise granularity reaches zero or below at a time the
    effect plays, from its start to its length. The engine stops with an assertion once the effect plays at full
    strength there. The finding names the granularity and the time, in seconds.
- **Dialogs:** `dialog.offer-missing`, `dialog.functor-missing`, `dialog.character-flags`, `dialog.phrase-entry`,
  `dialog.phrase-next`, `dialog.logic-missing`, `dialog.heal-missing`, `dialog.spawn-unresolved`,
  `dialog.squad-missing`, `dialog.profile-unresolved`, `dialog.phrase-unreachable`, `dialog.text-missing`,
  `dialog.file-missing`, `dialog.file-invalid`, `dialog.file-unlisted`, `dialog.duplicate`, `dialog.unreadable`,
  `dialog.partner-unreadable`. This check reads the dialog, character, profile and info portion files `system.ltx` lists
  under `configs\gameplay` (or, where it lists none, every such file by name), the `meet` and `wounded` logic sections
  of every config, and the NPCs the spawn files under `spawns` place, with the logic their custom data carries. Each id
  is judged by its first declaration, which is the one the engine reads. Each rule has one severity: those for what the
  engine stops on are failures, and those marked reported below are warnings, which fail the check only under
  `--strict`.
  - `dialog.offer-missing`: a character's start or actor dialog, or a dialog an info portion opens, that no dialog file
    declares.
  - `dialog.functor-missing`: a precondition, action or script text of a dialog or of a phrase the engine reaches, or a
    scripted dialog's `init_func`, naming a `namespace.function` no script defines. A function is defined as any
    non-local function `scripts\<namespace>.script` declares, in `_g.script` for a name without a dot, or registered
    through xrf-engine's `extern`, by name or as a member of the table it registers. A phrase `0` condition the engine
    never reads is not judged, nor is any function in a tree holding no scripts.
  - `dialog.spawn-unresolved`: an NPC a spawn file or a spawned squad places as a character no file declares, or with a
    profile no file declares or no character resolves. A new game reads every object of the spawn and resolves its
    character there; a squad resolves its NPCs as it creates them. The squads read as spawned are those
    `misc\simulation.ltx` starts a new game with, those a smart terrain's `spawn_squads` names, and those a condlist's
    `create_squad` effect names; each places the stalker and trader sections its `npc` and `npc_random` list, with their
    `character_profile` or `default`. Start positions are read as the game reads them: `[start_position_<level>]` for
    each level of the game spawn's game graph in id order, stopping at the first level with none, so the sections
    vanilla keeps for its test levels are not read.
  - `dialog.squad-missing`: a squad a config spawns that no section declares, or an NPC section a spawned squad lists
    that no section declares; the game stops when it creates either. An NPC section that only squads nothing in the
    configs spawns list is reported instead: scripts create squads by names they pick as they run, which the check
    cannot follow, so every `ON_OFF_S` section counts as a squad something may create.
  - `dialog.profile-unresolved` (reported): a profile no NPC can be spawned with, or a `character_profile` in
    `system.ltx` naming a profile no file declares, where neither a spawn file nor a spawned squad places an NPC with
    it. A profile is unresolvable when the character it pins is not declared, or when no character of its class is
    marked `team_default` without `no_random`. The engine asserts on either only when a script spawns an NPC with the
    profile by a name the configs do not hold: vanilla ships fifty profiles and several sections nothing spawns.
  - `dialog.character-flags`: a character marked both `no_random` and `team_default`, which the engine refuses.
  - `dialog.phrase-entry`: a dialog whose phrase list has no phrase `0`, or that has no phrase list and no `init_func`
    to build one.
  - `dialog.phrase-next`: a phrase reached from phrase `0` whose `next` names a phrase the dialog does not list.
  - `dialog.logic-missing`: a `meet_dialog` or `help_start_dialog`, in a config or in a spawned object's custom data,
    naming a dialog no file declares, which the engine opens as the NPC's start dialog.
  - `dialog.heal-missing` (reported): a `help_dialog` naming a dialog no file declares. It only marks which dialog heals
    a wounded NPC, so the NPC is never healed.
  - `dialog.phrase-unreachable` (reported): phrases no path from phrase `0` reaches, which the engine never loads.
  - `dialog.text-missing` (reported): a phrase line with no text in a language the game ships, shown as its key.
  - `dialog.file-missing`: a dialog, character or profile file `system.ltx` lists that the tree does not hold, which the
    engine asserts on.
  - `dialog.file-unlisted` (reported): a dialog or partner file `system.ltx` does not list, so the engine never loads
    what it declares.
  - `dialog.duplicate` (reported): a second declaration of a dialog, character, profile or info portion id, which the
    engine skips.
  - `dialog.file-invalid`: a dialog, character or profile file `system.ltx` lists that does not read as the engine reads
    configs, with `#include` lines spliced in: an XML parse error, or an include the tree does not hold. The engine
    asserts on either.
  - `dialog.unreadable`, `dialog.partner-unreadable` (reported): a file whose contents go unjudged though the engine
    does not stop on it. That is an info portion file that is missing or does not read, which Call of Pripyat skips; a
    dialog file the engine reads but the check does not model, such as one splicing dialogs in through `#include`; or
    any unreadable file in a tree whose `system.ltx` lists none, which the engine may not load.
- **Environment:** `environment.engine`, `environment.reference`, `environment.convention`, `environment.asset`. This
  check covers everything under `configs\environment` that the engine reads: weather cycles and effects, suns,
  thunderbolts, ambients with their sound channels and effects, and Anomaly's sun table.
  - `environment.engine`: something the engine refuses to load, or reads as something other than what is written, such
    as a short vector read with zeros.
  - `environment.reference`: a section names another section the engine cannot find.
  - `environment.convention`: something the engine loads but warns about or silently corrects, such as a colour outside
    its checked range, a clamped value, or text after a number. Problems in a definition that nothing references are
    reported under this rule too, because the engine never loads that definition.
  - `environment.asset`: a sky or clouds texture that the game does not contain.
- **Info portions:** `info-portion.read-only`, `info-portion.unread`, `info-portion.unreachable` (all reported). The
  game accepts any info portion name and never warns about one nothing gives, so a misspelling between the side that
  gives a portion and the side that reads it stalls a quest without an error. This check gathers every portion the tree
  names: those `info_*.xml` declares, those condlists in configs and in spawned objects' custom data read (`{+name}`,
  `{-name}`), give (`%+name%`) and take (`%-name%`), those dialogs in the files `system.ltx` lists read (`has_info`,
  `dont_has_info`), give (`give_info`) and take (`disable_info`), and those spawned documents give. An NPC's known info
  section (the section its logic's `known_info` names, or `[known_info]`) gives each portion it lists, since the actor
  takes them on searching the body, and each debug scene in `scripts\scenes.ltx` gives the portion it starts with, the
  author's way into the quest. The engine itself gives `ui_pda` and `ui_pda_hide` as the PDA opens and closes,
  `ui_talk_show` and `ui_talk_hide` as the talk window shows and hides, and `ui_pda_map_local`.
  - Scripts are read by the function each name is passed to. `give_info_portion`, `give_info` and `giveInfoPortion`
    give; `disable_info_portion`, `disable_info` and `disableInfoPortion` take; `has_alife_info`, `dont_has_alife_info`,
    `has_info`, `dont_has_info` and `hasInfoPortion` read. A name passed to any other function, kept in a table as a key
    or a value, or built onto a prefix of at least two parts ending in `_`, such as `zat_b51_ordered_item_`, may be
    given or read; so may a name a condlist function receives as a parameter. A table that maps a name to itself, as a
    list of constants does, names nothing.
  - `info-portion.read-only`: a portion something reads that nothing gives. The finding names a dialog in a file
    `system.ltx` does not list that would give the portion, and suggests the given or scripted name it may be a
    misspelling of, at most two edits away.
  - `info-portion.unread`: a portion something gives that nothing reads, and that does nothing by being held: its
    declaration opens no dialog and takes no other portion away (`<disable>`). Such a portion is dead state, or a
    misused effect, such as `%+restore_health%` written for `%=restore_health%`.
  - `info-portion.unreachable`: a portion whose declaration opens a dialog or takes other portions away, but which
    nothing gives, so what the declaration does never happens. Vanilla still declares Shadow of Chernobyl's
    `ui_inventory`, `ui_trade`, `ui_car_body` and `ui_talk` pairs, which Call of Pripyat's engine no longer gives. A
    declaration that does nothing and that nothing uses is not reported.
  - A tree holding no scripts is skipped, since what its scripts give and read is unknown.
- **Levels:** `levels.ai-guid`, `levels.ai-node-count`, `levels.ai-version`, `levels.cform-version`,
  `levels.details-pair`, `levels.file-empty`, `levels.file-truncated`, `levels.game-material`, `levels.graph-duplicate`,
  `levels.graph-guid`, `levels.header-version`, `levels.level-guid`, `levels.ltx-read`, `levels.map-texture`,
  `levels.missing-bundle`, `levels.missing-file`, `levels.orphan-bundle`, `levels.roster-conflict`,
  `levels.shader-reference`, `levels.shaders-chunk`, `levels.texture-reference`, `levels.undeclared-map`.
  `levels.game-material`: collision faces made of a material `gamemtl.xr` does not define, or of a dynamic one; either
  stops the level from loading.
- **LTX:** `ltx.formatting`, `ltx.schema`, `ltx.verification`.
- **Materials:** `materials.engine`, `materials.library`, `materials.list`, `materials.mark`, `materials.pair`,
  `materials.reference`. This check reads the game material library, `gamemtl.xr`.
  - `materials.library`: the library is missing or does not read. The engine then loads no materials, and the other
    checks below cannot run.
  - `materials.engine`: a material the engine looks up by a name of its own (`default`, `default_object`,
    `objects\small_box`, `objects\bullet`, `objects\knife`) is missing, or `default_object` is not dynamic.
  - `materials.pair`: a pair names a material number the library does not define.
  - `materials.list`: a pair lists more than six sounds, or more than four particles or marks, in one list. The engine
    stops with an assertion while loading the library.
  - `materials.mark`: a wallmark texture a pair names is missing. The finding counts the pairs that name it.
  - `materials.reference`: a `material` key in a config, or a climable object in a spawn file, names a material the
    library does not define. Names match regardless of ASCII case, as in the engine.
- **Meshes:** `meshes.chunk-residue`, `meshes.game-material`, `meshes.motion-label`, `meshes.motion-read`,
  `meshes.motion-validation`, `meshes.read`, `meshes.shader-library`, `meshes.validation`. `meshes.game-material`: a
  skeleton bone made of a material the library does not define, or of a static one, which the engine asserts against.
- **Particles:** `particles.library`, `particles.texture`.
- **Particle usage:** `particles-usage.reference`, `particles-usage.spawn`, `particles-usage.spawn-custom-data`. The
  collide particles of material pairs count as references, reported once per name against `gamemtl.xr`.
- **Scripts:** `scripts.read`, `scripts.syntax`. `scripts.read`: the script does not read as Windows-1251 text.
  `scripts.syntax`: LuaJIT's parser rejects the script, and the finding gives the parser's message.
- **Shaders:** `shaders.include-cycle`, `shaders.include-missing`, `shaders.include-syntax`, `shaders.lua-syntax`,
  `shaders.renderer-root`, `shaders.source-read`.
- **Sounds:** `sounds.files`, `sounds.references`. The breaking, step and collide sounds of material pairs count as
  references, reported once per name against `gamemtl.xr`.
- **Spawns:** `spawns.read`.
- **Textures:** `textures.bump`, `textures.bump-companion`, `textures.bump-declaration`, `textures.chunk-residue`,
  `textures.read`, `textures.dds`.
- **Weapons:** `weapons.validation`, one finding per problem with a weapon section, each naming the section: a visual,
  HUD section, item visual or motion bank that is missing or does not read, a required sound that is not declared, a
  sound that does not resolve, a layered sound section that breaks its numbering or takes a volume or delay, and a
  launcher-capable weapon missing the launcher bores its `anm_bore` needs.

Without a readable `gamemtl.xr`, only `materials` fails; the levels, meshes, particle usage and sounds checks leave out
what they would resolve against the library.

Two checks always run and cannot be selected or suppressed with `--checks`: `collisions.unreachable` reports files no
lookup can reach, and `coverage.skipped-mount` reports declared sources that could not be opened. `checks.execution`
identifies a check that failed to execute.

A collision is two files of one source folding to a single engine identity, where nothing ranks them and one simply
cannot be read. It is not the same as an override: a patch volume or a loose `gamedata` file claiming a path a
lower-priority source also holds is the arrangement working as intended, has a defined winner, and never fails a
verdict. Use `gamedata list --shadowed` to see those.

### Interpret common findings

Animation validation allows missing item motions where the engine falls back to `idle`. Duplicate motion names across
banks in one HUD namespace are reported because lookup is ambiguous.

For `meshes.chunk-residue`, inspect the model and use [`ogf fix`](ogf.md#ogf-fix) for recognized unread tails.

For textures, distinguish four repairs:

| Rule                        | Meaning and action                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| `textures.bump`             | A declared bump does not resolve. Restore the file, repoint the descriptor, or disable the declaration. |
| `textures.bump-companion`   | The bump exists but its `#` companion is missing. Restore or generate the pair.                         |
| `textures.bump-declaration` | The descriptor carries a declaration the engine does not use. Correct the descriptor.                   |
| `textures.chunk-residue`    | A descriptor chunk is longer than its fields. The engine ignores the bytes; resave the descriptor.      |

Companion, unused-declaration and chunk-residue findings are reported in normal mode but fail verification only under
`--strict`. See [THM bump declarations](thm.md) for descriptor edits and
[DDS bump generation](dds.md#generate-a-bump-pair) for missing texture pairs.

## JSON report

The saved file uses the [shared report envelope](cli.md#reporting). Its `result` contains overall `status`, `checks`,
`duration`, `engine`, `cache`, and `skippedMounts`. `reads` is included only with `--trace-reads`. `engine` names the
engine the configs were read as and the evidence that decided it.

Each check is `{ id, status, duration, findings, summary }`. `id` is the check's group name, such as `textures`, and
`summary` is the check's one-line verdict. Each finding is `{ ruleId, severity, subject, message }`.

Example report finding — inspect a missing mesh dependency:

```json
{
  "message": "Mesh references missing motion 'dynamics\\devices\\dev_bolt\\dev_bolt_hud_animation'",
  "ruleId": "meshes.motion-validation",
  "severity": "failure",
  "subject": "meshes/ogf/dev_bolt_hud.ogf"
}
```

Exit code: `3`. The referenced animation bank is missing.

`subject` is relative to the verified root when the asset lies beneath it, and `null` when the finding has no asset
subject. `message` is human-readable; use `ruleId` for automated classification. `severity` is `failure` for what the
engine cannot work with and `warning` for what it tolerates; a check passes with warnings, and `--strict` fails it on
them. Findings are ordered by subject, rule, message, then severity.

Statuses are `passed`, `failed`, `error`, `incomplete`, or `skipped`; the overall status reflects the most severe check
result. A check's duration is `null` when it did not run; measured durations are whole milliseconds. `skippedMounts`
identifies declared sources omitted because they could not be opened.

### Inspect cache and read costs

`cache` reports retained entries and bytes, hits, misses, and refusals. Hits plus misses count parsed-asset requests,
including misses for asset kinds the cache does not retain. A non-zero `refused` count means the byte ceiling prevented
retention.

Add read tracing when investigating repeated I/O:

```powershell
xrf-cli gamedata verify ./target/gamedata --trace-reads --report ./read-report.json
```

`reads` reports `paths`, `reads`, `bytes`, `uniqueBytes`, and the 25 hottest paths. The difference between total and
unique bytes exposes repeated reads. The path count covers the whole run even though the hottest-path list is capped.
Tracing adds synchronization on the read path; compare timings with the same tracing setting.

## Result

A fully passed result exits 0. Invalid content exits 3; error, incomplete, and skipped results exit 1. In particular,
missing mounted sources cannot produce a clean verification verdict merely because the remaining assets passed.

Verification covers the resolved assets in the selected scope, including generated scripts and configs. It does not
validate source files omitted from the build or replace testing the resulting game behavior.

## Decompile and compile a whole gamedata

Three commands take a whole gamedata through its sources and back:

- `gamedata decompile` writes **rawdata**, the tree you edit: models, particles, spawns and levels as the sources the
  SDK and XRF's tools edit, and every other file as it is.
- `gamedata compile` builds rawdata into the gamedata the game loads.
- `gamedata compare` checks that two gamedata trees load the same.

From a directory holding a gamedata:

```powershell
xrf-cli gamedata decompile ./gamedata --dest ./rawdata
xrf-cli gamedata compile ./rawdata --dest ./compiled --profile dev
xrf-cli gamedata compare ./compiled --reference ./gamedata
```

Example output — a two-file gamedata compiled back unchanged, the worker lines left out:

```text
Decompiled ./gamedata into ./rawdata: 2 file(s) written, 0 unchanged, 0 excluded
Compiled ./rawdata into ./compiled: 2 file(s) written, 0 unchanged, 0 up to date
./compiled is the same as ./gamedata: 2 file(s)
```

Exit code: `0` for each.

The decompile also takes a game installation, reading its archives with its loose files. `--exclude levels/mp_*` leaves
the multiplayer levels out, and `--exclude shaders/r3/*.ps` every file below `shaders/r3` ending so.
`--keep particles.xr` holds the library as the game's own file instead of as its sources, for a kind you edit that way.
A later decompile into the same rawdata remembers both.

### What rawdata holds

| Gamedata                                    | Rawdata                                                                                                                 |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| A model, `meshes/**/*.ogf` or `*.dm`        | The object the SDK's Actor Editor opens, `objects/**/*.object`, with an `.xrf.json` sidecar                             |
| `particles.xr`                              | A directory `particles.xr/` holding `effects.ltx`, `groups.ltx` and `header.ltx`                                        |
| A spawn file, `*.spawn`                     | A directory named as the file, as [`spawn unpack`](spawn.md) writes it                                                  |
| A whole game's spawn, `spawns/*.spawn`      | A directory holding `game_spawn.ltx`, which names the levels it is built from                                           |
| A level, `levels/<name>/`                   | The Level Editor's scene: `levels/<name>.level`, its parts in `levels/<name>/`, its objects in `objects/levels/<name>/` |
| Any other file, such as configs and scripts | The same file                                                                                                           |

The decompile builds each file back from its source before writing it. A file that would not come back the same is kept
as it is and named in the report, so the rawdata always holds the whole gamedata. A level whose textures lack a `.thm`,
for example, is kept as its files.

A game spawn's recipe lists its levels, and may name the level the actor starts on:

```ini
[game_spawn]
levels = zaton, jupiter, pripyat, labx8, jupiter_underground
start = zaton
```

The compile builds the spawn from the levels it has just compiled. A level no file of the rawdata gives refuses the
spawn.

### Records and edits

Each tree keeps a record at its root, sorted one entry to a line so that a commit shows what changed:

- `rawdata.xrf.json`, written by the decompile, holds the SHA-256 of each file as it was decompiled.
- `build.xrf.json`, written by the compile, holds the profile and, for each file, what it was built from.

Both commands refuse a directory that holds files but not their record, so neither writes into a tree it did not make.

Decompiling again into the same rawdata updates only what nobody edited. An edited file is left alone while the gamedata
still gives what it gave; when the gamedata changed too, the file is refused by name:

```text
1 file(s) refused:
  configs\system.ltx: it was edited since it was decompiled, and the gamedata changed too
Decompiled ./gamedata into ./rawdata: 0 file(s) written, 1 unchanged, 0 excluded
Check failed: 1 finding(s)
```

Exit code: `3`. Add `--force configs/system.ltx` to overwrite that one file with the gamedata's.

### Profiles and partial compiles

`--profile` sets how much work a level's light is worth:

- `release`, the default, lights levels as their scenes ask and builds every file.
- `dev` lights levels by a quick estimate and leaves every file that is up to date since the last compile: its rule,
  everything it read, and everything it wrote are as the record says.

`dev` rebuilds a level in four parts: the build of its scene, the geometry with its light, the details' light, and the
AI map. Each part is rebuilt only where what it reads changed. Moving a spawn element rebuilds only the build, and
leaves the light baked as it was. To rebuild one part alone, a `dev` compile keeps the files its parts hand each other,
such as `build.prj`, in a `.xrf-build` directory at the gamedata's root. The game never reads that directory, and
deleting it only means the next compile rebuilds more.

A gamedata keeps the profile it was first compiled with. A compile with the other profile stops with exit code `1`;
compile it into another directory.

`--kinds` and `--levels` build only some files, such as `--kinds kept` or `--levels zaton,jupiter`. What they leave is
named stale where it is not up to date, and the next full compile builds it. `--check` builds and writes nothing, and
names what a compile would:

```text
1 file(s) left stale, which a compile of everything builds:
  configs\system.ltx: configs/system.ltx changed
Checked ./compiled against ./rawdata: 1 file(s) up to date
Check failed: 1 finding(s)
```

Exit code: `3`, so `--check` can guard a commit of a compiled gamedata.

A file of the gamedata that no file of the rawdata gives is an orphan: the compile names it, and deletes it only with
`--clean`. Compiling a game spawn over an older one is named too, because games saved with the old spawn do not load.

### What a comparison forgives

`gamedata compare` compares files byte for byte, except where two correct compiles may write the same content
differently:

| File                      | Counted the same where                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------- |
| A model, a breakable part | The engine reads the same of it                                                         |
| A game spawn              | A game starts from it the same way                                                      |
| `level.spawn`             | Its entities are alike, each held as a game spawn's                                     |
| A level's breakables      | Each part's glass stands where the reference's does in the world                        |
| `level.ai`                | Its nodes stand and link alike, and at most 15% have another cover                      |
| `level.cform`             | At most 3% of its faces are in one file alone, in any order                             |
| `level.details`           | It plants alike, and at most 1% of the planted slots are lit more than a step otherwise |
| `level.ltx`               | Its fields hold the same values, whatever the layout                                    |

A build cuts each breakable part into fragments at random and writes it in a frame of its own, so a part is placed in
the world where its `breakable_object` stands, and its faces are held to the reference's within a millimetre, their
normals within half a degree. Where the glass stands alike, the spawns are forgiven where those breakables stand.

A reference's file its game never reads is not missing: a breakable part no `breakable_object` places, which an earlier
build of the level left behind, is counted apart as `unread`. A decompile keeps its glass as an object the scene does
not place, `<level>_unplaced_breakable_<N>`.

A level's render geometry and light maps are compared byte for byte, and those that differ stay differences, but the
comparison also measures how far apart the two levels' light lies on their surfaces. Comparing their bytes says little:
a compile stores a chart of even light smaller, so one small change of light moves every chart after it in the
lightmaps. The first of the level's differing light files reports how much of its surface lies within 2, 8 and 32 steps
of 255 of the reference's light, and the farthest apart; its other light files point to that one:

```text
levels\labx8\level.geom: …; its lightmapped surfaces' light is the same at 78.3% of 622128 points, within 2 steps of
255 at 96.1%, 8 at 99.7%, 32 at 100.0%, the worst 30 apart
levels\labx8\lmap#1_1.dds: …; its level's light is measured on levels\labx8\level.geom
```

Two levels are not measured where their geometry differs, or where a surface is lit by its vertices in one and by
lightmaps in the other. Files of the repository or host a tree is kept in, such as `.git*`, `.idea`, `.DS_Store` and a
readme or licence at the root, are neither listed nor compared.

### Results and reports

Each command writes every file it can, then exits `3` where anything was refused, left stale or orphaned, or, for
`compare`, where the trees differ; `1` on an error such as an unreadable tree. With `--report`, the
[shared report envelope](cli.md#reporting) holds:

- for `decompile`, files written and unchanged per rule, `excluded`, `unconverted` (kept as they are, with the reason),
  `edited`, `refused` and `incomplete`;
- for `compile`, files `written`, `unchanged` and `current` (left up to date) per rule, `stale`, `refused`, `orphans`
  and `incomplete`;
- for `compare`, the `identical` and `equivalent` counts, and the `different`, `missing`, `unread` and `extra` files.

[XRF Editor](../editor/editor.md)'s gamedata decompiler and compiler run the same code.

## Command reference

{{#include reference/gamedata.md:commands}}

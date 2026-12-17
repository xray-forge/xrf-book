# Icon CLI

Icon commands draw inventory icons from models, so an item needs no hand-drawn picture on the equipment sheet. They open
no window, but they need a GPU. The first run compiles the renderer's shaders and can take some tens of seconds; later
icons take a fraction of a second each.

| Task                                          | Command                                          |
| --------------------------------------------- | ------------------------------------------------ |
| Draw one model with a view of your own choice | [`icon render`](#draw-one-model)                 |
| Draw the items a config tree declares         | [`icon render-items`](#draw-the-items-of-a-tree) |

An icon is sized in inventory cells. `--density` sets the pixels a cell is drawn with, 100 unless given. The original
equipment sheet has 50, and engines other than the native XRF game read that sheet at 50 only.

## Draw one model

```powershell
xrf-cli icon render ./meshes/dynamics/weapons/wpn_ak74/wpn_ak74.ogf `
  --columns 5 --rows 2 --dest ./wpn_ak74.png
```

The background is transparent. A `.png` destination writes a picture, and a `.dds` one a BC7 texture. Textures come from
the installation that holds the model, or from the root `--gamedata` names.

Turn the model with `--yaw`, `--pitch` and `--roll`. `--fov 0` draws it without perspective. `--look` chooses the light:
`neutral` keeps a texture's own colours, `warm` adds an orange edge, and `dark-metal` suits blackened guns but bleaches
pale items.

Repeat `--hide-bone` for each part to leave out, such as a scope that is an addon. Everything attached to that bone is
hidden too. A bone the model lacks is an error.

## Draw the items of a tree

```powershell
xrf-cli icon render-items ./gamedata --dest ./gamedata/textures/ui/item_icons
```

This draws every section with an inventory icon and a `visual`, each into `<section>.dds`, turned by its sort of item:
guns from the side, helmets from the front, small things from above. Weapons are drawn without their addons. The native
XRF game and the editor use the pictures in `textures/ui/item_icons` in place of the sheet's; delete a file to go back
to the sheet.

Narrow the run with `--section` and `--category`, each repeatable. `--format png` writes pictures to edit or to
[pack into a sheet](sprite.md#equipment-sprite).

An item whose model is missing or draws nothing is skipped with a warning, and the rest are still written. With
`--strict`, such an item fails the run and no icon is written. Existing icons are kept unless `--force` is given.

Outfits are drawn as the folded bundle that lies in the world, not as worn.

## Command reference

{{#include reference/icon.md:commands}}

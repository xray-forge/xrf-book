# Icon CLI

Icon commands draw inventory icons from models, so an item needs no hand-drawn picture on the equipment sheet. They open
no window, but they need a GPU. The first run compiles the renderer's shaders and can take some tens of seconds; later
icons take a fraction of a second each.

| Task                                          | Command                                          |
| --------------------------------------------- | ------------------------------------------------ |
| Draw one model with a view of your own choice | [`icon render`](#draw-one-model)                 |
| Draw the items a config tree declares         | [`icon render-items`](#draw-the-items-of-a-tree) |
| Make a whole equipment sheet from models      | [`icon render-sheet`](#make-an-equipment-sheet)  |

An icon is sized in inventory cells. `--density` sets the pixels a cell is drawn with, 100 unless given. The original
equipment sheet has 50, and engines other than the native XRF game read that sheet at 50 only, so a sheet is made with
what the configs say.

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

`--set` changes one value at a time, named as a [render section](#draw-as-the-configs-say) names it:
`--set rim_intensity=5 --set contrast=1.2`. It wins over every other flag.

Repeat `--hide-bone` for each part to leave out, such as a scope that is an addon. Everything attached to that bone is
hidden too. A bone the model lacks is an error.

## Draw the items of a tree

```powershell
xrf-cli icon render-items ./gamedata --dest ./gamedata/textures/ui/item_icons
```

This draws every section with an inventory icon and a `visual`, each into `<section>.dds`, turned by its sort of item:
guns from the side, outfits and helmets from the front, small things from above. Weapons are drawn without their addons.
The native XRF game and the editor use the pictures in `textures/ui/item_icons` in place of the sheet's; delete a file
to go back to the sheet.

Narrow the run with `--section` and `--category`, each repeatable. `--format png` writes pictures to edit or to
[pack into a sheet](sprite.md#equipment-sprite).

An item whose model is missing or draws nothing is skipped with a warning, and the rest are still written. With
`--strict`, such an item fails the run and no icon is written. Existing icons are kept unless `--force` is given.

Outfits are drawn as the folded bundle that lies in the world, not as worn, unless a render section names another model.
An outfit or helmet whose model lies on its back is seen from above, and one whose model stands from the side it faces.

### Draw as the configs say

An item can say how its icon is drawn by naming a section in `inv_icon_render`. Several items can share one, and
sections inherit as any others do.

```ini
[wpn_ak74]
inv_icon_render = icon_rifle_dark

[icon_rifle_dark]
look = dark_metal
yaw = 112
rim_intensity = 5
```

The native XRF game draws the item so. The command does only when asked:

```powershell
xrf-cli icon render-items ./gamedata --dest ./icons --use-config
```

Write `inv_icon_render = none` for an item that should keep the picture it has, such as ammo whose types share one
model. The game then never draws it from its model, and `--use-config` leaves it out. An item that says nothing is drawn
from the default view of its sort. Left empty, the key clears an inherited one.

Without `--use-config` the sections are left aside, and a warning counts the items that say something. The view and look
flags apply to every item drawn and win over its section.

| Key                                               | Value                                                     |
| ------------------------------------------------- | --------------------------------------------------------- |
| `visual`                                          | Model to draw in place of the item's own                  |
| `hide_bones`                                      | Bones to leave out, separated by commas                   |
| `yaw`, `pitch`, `roll`, `field_of_view`, `margin` | As the flags of `icon render`                             |
| `look`                                            | `neutral`, `warm` or `dark_metal`                         |
| `key_angle`, `key_elevation`                      | Where the main light stands, in degrees                   |
| `key_intensity`, `key_color`                      | Its strength, and its colour as three numbers from 0 to 1 |
| `fill_*`, `rim_*`                                 | The same for the soft light and the edge light            |
| `contrast`, `saturation`, `sharpness`             | How the picture is finished                               |
| `reflections`, `ambient_intensity`, `bounce`      | Light from the surroundings                               |

A key left out keeps the default of the item's sort. An unknown key or a value out of range stops the run. The editor's
Icon panel copies the icon on screen as such a section.

In the game, an icon comes from the first of these an item has: the texture `inv_icon` names, the file in
`textures/ui/item_icons`, its model, and its place on the sheet. An item drawn as a section says still needs
`inv_grid_width` and `inv_grid_height`.

## Make an equipment sheet

```powershell
xrf-cli icon render-sheet ./gamedata --dest ./ui_icon_equipment.dds --use-config
```

This writes the whole `ui_icon_equipment` sheet, so a game that reads only the sheet shows icons drawn from models too.
Every item keeps the cells its config gives it, so no config changes. A `.png` destination writes a picture to look at.

The run starts from the sheet the tree holds. Each slot then shows the first of these its item has: the texture
`inv_icon` names, the file in `textures/ui/item_icons`, and its model. A slot keeps its old picture where the item has
no model, where the model draws nothing, and where `--use-config` finds `inv_icon_render = none`. `--strict` fails the
run instead when a picture cannot be had.

Several items often share a slot. It shows the model more than half of them have, and a warning names the others. Where
no model is so common, the slot keeps its old picture. Give the odd ones `inv_icon_render = none` to have the rest
drawn.

Keep the original sheet: once a made one takes its place, the next run starts from that. `--section` and `--category`
draw only some of the items, and the rest keep their old pictures.

The sheet has the pixels a cell the configs say, 50 unless `icon_cell_size` is set. With another `--density`, set
`icon_cell_size` in `[inventory]` to the same number. Only the native XRF game reads it.

## Command reference

{{#include reference/icon.md:commands}}

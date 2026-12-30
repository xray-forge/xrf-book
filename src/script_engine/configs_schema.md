# LTX schemas

`src/engine/configs/$schema` contains the schemas of the game's LTX configs: which fields a section has, and what their
values are. `npm run cli verify ltx` checks each section that has a schema, and skips the others.

[Describe a section with a schema](https://xray-forge.github.io/xrf-tools/cli/guides/check-configs#describe-a-section-with-a-schema)
explains how to write one. This page covers what is particular to this project.

## Files

Each file covers one area, such as `weapons.schema.ltx`, `environment.schema.ltx`, `zone.schema.ltx`, or
`scripts.stalker.schema.ltx`. Fields that several areas share are in `base.schema.ltx`.

The files are read together, so a schema can inherit from one in another file. They do not include each other, and no
config includes them. A new `*.schema.ltx` file needs no registration.

## Example

This is part of the schema of weapons, from `weapons.schema.ltx`:

```ltx
[$item_weapon]:$item,$item_weapon_sounds,$item_weapon_attachable,$item_weapon_params
ammo_class = ?string[]
ef_weapon_type = u8
fire_modes = { items = { enum = [-1, 1, 2, 3] }, optional = true }
```

- `ammo_class` is an optional list of strings.
- `ef_weapon_type` is a required whole number from 0 to 255.
- `fire_modes` is an optional list of the listed values.

A weapon names the schema in its section with `$schema = $item_weapon`. Sections that inherit from it use the same
schema.

## Change a schema

A field that the schema does not have is an error, and so is a missing field that is not optional. When you add a field
to the game, add it to the schema too:

1. Find the schema that the section names in `$schema`. The field may belong to one of its parents. If the section names
   none, no check covers it: add a `$schema` line, and a schema if none fits.
2. Add the field with the narrowest type that fits what the engine reads.
3. Put a `?` before the type, or `optional = true` inside its braces, unless every section must have the field.
4. Run the check:

```powershell
npm run cli verify ltx
```

If a correct config fails, correct the field in its schema. Do not add `* = any`, which allows every field: use it only
for sections whose field names cannot be listed.

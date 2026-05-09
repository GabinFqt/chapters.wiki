# Datapack stages

## Location

Put JSON files here:

```
data/<namespace>/chapters/stages/<stage_name>.json
```

The stage’s full resource location is `<namespace>:<stage_name>` (filename without `.json`).  
Example: `data/tutorial/chapters/stages/intro_nether.json` → **`tutorial:intro_nether`**.

## JSON schema

Optional keys may be omitted as needed.

| Key | Purpose |
| --- | --- |
| `items` | Locked items: plain id, **`#`** item tag, **`@`** modid (whole namespace for items **and** fluids + Mekanism chemicals under that `@` prefix unless refined with other keys — see main mod README). |
| `fluids` | Fluids: id, **`#`** fluid tag, **`@`** whole mod (fluids only in this list). |
| `chemicals` | Mekanism chemicals: id, **`#`** tag, **`@`** mod. Unused if Mekanism is absent (accepted without failing load). |
| `recipes` | Recipe **holder** ids (`minecraft:diamond_pickaxe`). No `#` / `@`. |
| `namespaces` | Extra mod ids: like batch `**@**` for items + fluids + chemicals together. |
| `fluid_namespaces` | Additional namespaces (**fluids only**). |
| `chemical_namespaces` | Additional namespaces (**chemicals only**). |

## Prefixes (reference)

| Form | Meaning |
| --- | --- |
| `minecraft:iron_ingot` | Single id |
| `#minecraft:swords` | Everything in that tag (items / fluids / chemicals depending which list holds it) |
| `@create` | Whole mod (see combined rules with `fluid_namespaces` / `chemical_namespaces`) |

## Multiple definitions rule

If the same item (or fluid, etc.) appears across several JSON files or scripts, the player needs **at least one matching stage from every definition that mentions that resource** (logical conjunction described in the README). Lets you stack datapacks or KubeJS without one pack overwriting another’s semantics.

## Full example

```json
{
  "items": [
    "minecraft:netherite_ingot",
    "#minecraft:swords",
    "minecraft:enchanted_book"
  ],
  "fluids": [
    "minecraft:lava",
    "#minecraft:water"
  ],
  "chemicals": [
    "mekanism:hydrogen",
    "#mekanism:gases"
  ],
  "recipes": [
    "minecraft:diamond_pickaxe"
  ]
}
```

## Tutorial datapack in the repo

Ready-to-copy pack: [**examples/datapack/tutorial**](https://github.com/GabinFqt/chapters/tree/main/examples/datapack/tutorial) (`pack.mcmeta` + `data/tutorial/chapters/stages/`).

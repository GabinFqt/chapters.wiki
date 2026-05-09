# JEI & limitations

## With JEI installed

Chapters can sync stages to the client so **JEI** reflects **what this player may use now**:

- ingredients / outputs for locked content hide when applicable;
- recipes whose holder **id** is locked are hidden **where JEI lists them** for that viewer;
- when you regain stages, reconcile via the JEI APIs Chapters plugs into (`includeHidden()` on lookups when relevant).

Without JEI, you lose that UX layer — server guards (blocking, pickups, …) apply wherever mixins/commands are wired.

## Vanilla grid vs other crafting

Today’s crafting mixin targets **`CraftingMenu`** (player 2×2 + crafting table). That implies:

| Context | Typical locked-recipe behaviour |
| --- | --- |
| Inventory grid / crafting table | Result / crafting blocked server-side until a stage unlocks applies (for **`recipes:`** entries plus item/recipe rules). |
| Smithing forge / machines / mod stations | Not covered **the same way** by the mixin — production may bypass the grid guard; **JEI may still hide** the recipe on the client anyway. |

For modpack authors: tighten with fluid/item rules elsewhere, or gate access to workstations until players earn the chapter.

## Mekanism chemistry

When **JEI**, **Chapters**, and **Mekanism** coexist, Mekanism chemical-focused recipe flows use an appropriate focal type when needed (see changelog / README for **`TYPE_CHEMICAL`**).

## Quick sanity commands

- `/chapters list <player>` — current stages on the player.
- `/chapters reload` — reload Chapters after datapack/script changes affecting stages.
- `/reload` — broader vanilla datapack reload (operator).

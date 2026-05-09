# KubeJS

Chapters registers a KubeJS plugin — no separate config file; bindings are available when **KubeJS** and **Chapters** load together.

## `ChaptersEvents.defineStage(stageId, entries)`

- **`stageId`** — namespace string (`"mypack:tier2"`).
- **`entries`** — JavaScript string array using the same rules as datapack lists, but with **explicit prefixes** to avoid ambiguity:
  - item: `"minecraft:diamond"` or `"#minecraft:swords"` or `"@create"`
  - fluid: `"fluid:minecraft:lava"`
  - Mekanism chemical: `"chemical:mekanism:hydrogen"`
  - recipe holder id: `"recipe:minecraft:diamond_pickaxe"`

All **`defineStage` calls in the same server tick before tick end are batched: the stage index is rebuilt **once** per batch (performance).

Typical usage:

```js
ServerEvents.loaded((event) => {
  ChaptersEvents.defineStage('mypack:tier1', [
    'minecraft:netherite_ingot',
    '#minecraft:swords',
    'fluid:minecraft:lava',
    'recipe:minecraft:diamond_pickaxe',
    '@create'
  ])

  ChaptersEvents.defineStage('mypack:mek_early', ['chemical:mekanism:hydrogen'])
})
```

## `PlayerStages.of(player)`

Server-side helpers (player reference shape depends on your KubeJS / event context):

| Method | Behaviour |
| --- | --- |
| `.has(stageId)` | boolean |
| `.get()` | list of stage ids |
| `.add(stageId)` | grants a stage |
| `.remove(stageId)` | removes a stage |

Minimal sketch (wire to your own pack events):

```js
PlayerStages.of(player).add('mypack:tier1')

if (PlayerStages.of(player).has('mypack:tier2')) {
  // …
}
```

## Scripts in this repo

- [**examples/kubejs/server_scripts/main.js**](https://github.com/GabinFqt/chapters/blob/main/examples/kubejs/server_scripts/main.js) — sample test stages including one that targets **`@minecraft`** for experiments.

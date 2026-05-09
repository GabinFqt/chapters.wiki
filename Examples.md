# Examples

All snippets assume **NeoForge 1.21.1** + **Chapters**. Change namespaces (`mypack`, `tutorial`, etc.) as needed. After adding datapack definitions, `/reload`. To grant stages: `/chapters add <player> namespace:stage`.

The **`examples/datapack/tutorial`** pack mirrors several patterns as real files: [on GitHub](https://github.com/GabinFqt/chapters/tree/main/examples/datapack/tutorial).

---

## 1 — Tutorial: Netherite gated

**Datapack** — `data/tutorial/chapters/stages/intro_nether.json`:

```json
{
  "items": ["minecraft:netherite_ingot"]
}
```

Then: `/chapters check Steve tutorial:intro_nether` → `false`.  
After `/chapters add Steve tutorial:intro_nether`: ingot behaves normally again (no longer stripped from inventory).

**KubeJS** (same locking rules; stage id optional):

```js
ServerEvents.loaded(() => {
  ChaptersEvents.defineStage('tutorial:intro_nether', ['minecraft:netherite_ingot'])
})
```

---

## 2 — Three tiers you can combine

Grant multiple stages: `/chapters add Steve tutorial:tier_early`, then `tutorial:tier_mid`, etc.

**Datapack** — three files:

`data/tutorial/chapters/stages/tier_early.json`

```json
{ "items": ["minecraft:diamond"] }
```

`data/tutorial/chapters/stages/tier_mid.json`

```json
{ "items": ["minecraft:emerald"] }
```

`data/tutorial/chapters/stages/tier_late.json`

```json
{ "items": ["minecraft:golden_apple"] }
```

(A player **without any** of these stages cannot retain any of those items; with **only** `tier_early`, diamond is okay but emerald / golden apple stay locked.)

**KubeJS**:

```js
ServerEvents.loaded(() => {
  ChaptersEvents.defineStage('tutorial:tier_early', ['minecraft:diamond'])
  ChaptersEvents.defineStage('tutorial:tier_mid', ['minecraft:emerald'])
  ChaptersEvents.defineStage('tutorial:tier_late', ['minecraft:golden_apple'])
})
```

---

## 3 — Item tag vs entire mod (`@`)

| Goal | Datapack `items` snippet |
| --- | --- |
| All `#minecraft:swords` | `"#minecraft:swords"` |
| Everything `@create` exports (items + fluids/chemicals implications per `@` rules) | `"@create"` |

Illustrative **datapack**:

```json
{
  "items": ["#minecraft:swords", "@create"]
}
```

**KubeJS**:

```js
ChaptersEvents.defineStage('mypack:gated', ['#minecraft:swords', '@create'])
```

*(Restrict fluids/chemicals only with JSON `fluid_namespaces` / `chemical_namespaces` as documented in the main README.)*

---

## 4 — Fluids (water & lava)

**Datapack** — `data/tutorial/chapters/stages/fluides_base.json` (`tutorial:fluides_base`):

```json
{
  "fluids": [
    "minecraft:water",
    "minecraft:lava"
  ]
}
```

**KubeJS**:

```js
ChaptersEvents.defineStage('tutorial:fluides_base', [
  'fluid:minecraft:water',
  'fluid:minecraft:lava'
])
```

---

## 5 — Lock a recipe by id

Blocks vanilla crafting-grid behaviour for that recipe when locked (see [[JEI-and-limitations]]).

**Datapack**:

```json
{
  "recipes": ["minecraft:diamond_pickaxe"]
}
```

**KubeJS**:

```js
ChaptersEvents.defineStage('tutorial:recipe_pickaxe', [
  'recipe:minecraft:diamond_pickaxe'
])
```

---

## 6 — Mekanism (hydrogen) — optional

Without Mekanism, entries parse but chemicals are **not indexed**.

**Datapack**:

```json
{
  "chemicals": ["mekanism:hydrogen"]
}
```

**KubeJS**:

```js
ChaptersEvents.defineStage('tutorial:mek_h2', ['chemical:mekanism:hydrogen'])
```

*(External tube/pipe automation does **not** follow the same player-scoped guards — see main README regarding `AutomationType`.)*

---

## Sandbox

For heavier tests, copy [**examples/kubejs/server_scripts/main.js**](https://github.com/GabinFqt/chapters/blob/main/examples/kubejs/server_scripts/main.js) into your world/instance `kubejs/` — several preset stages live there — and see [**examples/README**](https://github.com/GabinFqt/chapters/tree/main/examples).

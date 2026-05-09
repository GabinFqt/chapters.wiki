# Troubleshooting

## Nothing locks

- Confirm **`chapters-<version>.jar`** is in **mods** on both client + dedicated server (or singleplayer instance).
- Ensure the datapack is **enabled** on the world (**Datapacks** screen) and **`/reload`** succeeded (operator).
- Stage JSON must live under **`data/<ns>/chapters/stages/*.json`** (note the **`stages`** folder name).

## Worked after `/reload`, then stopped

- **KubeJS** edits often need a **server restart** / world reopen per your KubeJS workflow; `ChaptersEvents.defineStage` in `ServerEvents.loaded` doesn’t rerun on every vanilla `/reload` like datapacks can.
- After big swings: **`/chapters reload`**, verify with **`/chapters check <player> ns:stage`**.

## Player has the stage yet items still purge

Intersecting-definition rule: stacked JSON / scripts can require **multiple stages**. See «Multiple definitions rule» under [[Stages-datapack]]. Use **`/chapters list <player>`** alongside every JSON / `defineStage` call touching that item/fluid/recipe.

## Mekanism chemicals do nothing

- Mod missing → chemistry index empty (no fatal error).
- Automated transfers without scoped player contexts differ from GUI moves (external pipes/tubes — read main README).

## JEI looks wrong / stale

Reconnect; match **client + server jar** versions for Chapters; toggling **`/chapters add/remove`** triggers another client reconcile so JEI can refresh overlays.

## Deep reference

Technical tables + mixin nuance live in the repo **[README.md](https://github.com/GabinFqt/chapters/blob/main/README.md)** (English).

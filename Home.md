**Chapters** is a progression mod for **NeoForge 1.21.1** (requires **Java 21**): items, fluids, Mekanism chemicals, and recipes (by id) can be locked behind named *stages* (“chapters”), with **datapack**, **KubeJS**, and optional **JEI** integration.

- [GitHub releases](https://github.com/GabinFqt/chapters/releases)
- [Source & issues](https://github.com/GabinFqt/chapters)
- Versioned datapack / KubeJS samples: repo [`examples/`](https://github.com/GabinFqt/chapters/tree/main/examples)

## Quick start

1. Add stage definitions (datapack and/or KubeJS — see the wiki pages below).
2. In-game (operator): `/reload` after datapack changes; KubeJS scripts follow normal KubeJS reload / server restart habits.
3. Check: `/chapters check <player> namespace:stage`.
4. Grant or revoke stages: `/chapters add|remove <player> namespace:stage`.

## Wiki pages

| Page | Content |
| --- | --- |
| [[Stages-datapack]] | JSON paths, `#tag`, `@mod`, namespaces |
| [[KubeJS]] | `defineStage`, `PlayerStages`, `fluid:`, `recipe:`, … |
| [[Examples]] | Copy-paste scenarios |
| [[JEI-and-limitations]] | JEI behaviour and server-side crafting limits |
| [[Troubleshooting]] | Reload order, `/chapters check`, common issues |

## Publishing this wiki from the repo

The `.md` files in this folder are [tracked in the main repo](https://github.com/GabinFqt/chapters/tree/main/wiki) under `wiki/`.

**Required GitHub step:** until **at least one wiki page** is created from the repo **Wiki** tab, the **`.wiki.git`** remote **does not exist** (`Repository not found` on clone/push — not an `gh` auth issue). Open **[Wiki › Create the first page](https://github.com/GabinFqt/chapters/wiki)**, use title `Home`, save once; after that you can **replace** content by pushing these `.md` files (see `./scripts/publish-wiki.sh` in the main repo).

Manual flow:

1. **Settings → General → Features** — **Wikis** enabled (`chapters` already has `has_wiki=true` via the API).
2. **First wiki page** on GitHub if clone still fails.
3. From a machine with [`gh`](https://cli.github.com/) logged into an account with push rights:
   ```bash
   gh auth login   # if needed
   ./scripts/publish-wiki.sh
   ```
   This clones `.wiki.git`, copies `wiki/*.md`, commits if there is a diff, and pushes to the wiki default branch.

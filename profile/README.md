# Constance Modding

Community tooling, library, and index for modding **Constance**.

This organization keeps everything a Constance modder needs in one place: a shared library, a
desktop mod manager, a public index of mods, and the reusable CI that turns a tagged repository
into a released, indexed mod.

## The ecosystem

| Repository | What it is |
| --- | --- |
| [ConstanceKit](https://github.com/constance-modding/ConstanceKit) | The shared BepInEx library mods build against: settings, events, localization, scene/UI helpers. Published as a NuGet package and as a mod the manager installs. |
| [Constance Mod Manager](https://github.com/constance-modding/mod-manager) | Desktop app (Windows / Linux) that installs, updates, and launches mods from the index. Built on Avalonia. |
| [mod-db](https://github.com/constance-modding/mod-db) | The public index. Each mod is an entry pointing at its releases; a builder turns them into [`database.json`](https://constance-modding.github.io/mod-db/database.json). |
| [ConstanceDifficultyTweaker](https://github.com/constance-modding/ConstanceDifficultyTweaker) | The reference mod: copy its structure to publish your own. |
| [.github](https://github.com/constance-modding/.github) | This repository: the org page, issue templates, and the reusable `package-mod` / `dotnet-build` workflows. |

`game-libs` is a private repository that produces reference-only game assemblies so CI can
compile mods without the game installed. Only organization repositories use it.

## Make a mod

1. **Create a repository** for your mod (any visibility).
2. **Target the game**: a `netstandard2.1` class library referencing `BepInEx.Core` and
   `ConstanceKit` with `ExcludeAssets="runtime"` (the manager installs those at runtime), plus the
   game assemblies via `ConstancePath` locally.
3. **Add the mod metadata**: a `manifest.json` (`id`, `name`, `author`, `version`, ...), a
   256x256 `icon.png`, and optionally an `assets/` folder.
4. **Add a release workflow** that calls the shared packaging workflow on a `v*` tag:

   ```yaml
   name: release
   on:
     push:
       tags: ['v*']
   jobs:
     release:
       permissions:
         contents: write
         packages: read
       uses: constance-modding/.github/.github/workflows/package-mod.yml@v1
       with:
         project: src/YourMod/YourMod.csproj
       secrets: inherit
   ```

   Outside the organization, set `use-game-libs: false` and `runs-on`/`constance-path` for a
   self-hosted runner with the game installed, or release by hand.

5. **Tag a release** `v<version>` where `<version>` matches `manifest.json`. The workflow builds,
   zips (`manifest.json` + `icon.png` + `plugins/` + `assets/`), publishes a GitHub release, and
   notifies the index.

See the [ConstanceDifficultyTweaker](https://github.com/constance-modding/ConstanceDifficultyTweaker)
repository for a complete, working example.

## Get indexed

A mod appears in the manager once it has an entry in [mod-db](https://github.com/constance-modding/mod-db):

1. Publish at least one GitHub release using the workflow above.
2. Open an **"add my mod"** issue in `mod-db` (or send a pull request adding
   `mods/<id>.json`, where `<id>` is your manifest `id`).
3. The hourly index run (or an immediate dispatch from your release) builds `database.json` and
   your mod shows up in the manager.

## Links

- Index: [`database.json`](https://constance-modding.github.io/mod-db/database.json)
- Mod manager releases: [mod-manager/releases](https://github.com/constance-modding/mod-manager/releases)
- Library docs: [ConstanceKit](https://github.com/constance-modding/ConstanceKit)

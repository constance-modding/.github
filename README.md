# .github

Organization-wide GitHub configuration for [constance-modding](https://github.com/constance-modding):
the community landing page, default issue templates, and the reusable workflows every mod and
library calls from its own repository.

```
.github/
├─ profile/README.md                   org landing page
├─ ISSUE_TEMPLATE/                     default bug / feature-request forms
├─ .github/workflows/
│   ├─ package-mod.yml                 reusable: build a mod, zip, release, notify mod-db
│   └─ dotnet-build.yml                reusable: restore, build Release, test
├─ LICENSE                             MIT
└─ README.md                           this file
```

The workflows are versioned by tag. Call a fixed major (`@v1`) so a change here does not break
callers pinned to an older version:

```yaml
uses: constance-modding/.github/.github/workflows/package-mod.yml@v1
```

---

## package-mod.yml

Builds a mod in Release, assembles its release zip, creates a GitHub release, and notifies
`mod-db`. Intended to be called by each mod repository on a `v*` tag.

### What it does

1. Checks the run is on a `v*` tag and that the tag (without the leading `v`) equals the
   `version` in `manifest.json`; warns when the project's `Version` property differs.
2. Validates `manifest.json` against `mod-db`'s `schema/manifest.schema.json`.
3. Builds a CI-owned NuGet config (nuget.org + BepInEx, plus the private `Constance.GameLibs`
   feed when `use-game-libs`), then restores and builds the project in Release with it.
4. Builds the release zip: `manifest.json`, `icon.png` (if present), `plugins/<built dll>`, and
   `assets/` (if present). Named `<RepoName>-<version>.zip`.
5. Creates the GitHub release (`--verify-tag`) with the zip and generated notes; prerelease
   versions (`1.2.0-beta.1`) are marked prerelease; re-running a job uploads to the existing
   release instead of failing.
6. If `MOD_DB_DISPATCH_TOKEN` is set, sends a `repository_dispatch` (`mod-released`) to `mod-db`
   with `{repo, version}`. A failing dispatch is a warning: the hourly run still picks the mod up.

### Inputs

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `project` | string | yes | | Path to the mod's `.csproj`. |
| `dotnet-version` | string | no | `10.0.301` | .NET SDK version to install. |
| `use-game-libs` | boolean | no | `true` | Add the private `Constance.GameLibs` feed. Set `false` when building against a local game install. |
| `runs-on` | string | no | `"ubuntu-latest"` | JSON runner label(s) for the package job, e.g. `'["self-hosted", "constance"]'`. |
| `constance-path` | string | no | `''` | Root of a Constance install on the runner, passed to restore/build as `-p:ConstancePath`. Leave empty when building against the `Constance.GameLibs` feed. |
| `mod-db-repo` | string | no | `constance-modding/mod-db` | Repo (owner/name) to notify with `repository_dispatch`. |

A Windows self-hosted runner (needed when the game must be installed locally) must have Git
Bash, `jq`, `zip` and `unzip` on PATH.

### Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GAME_LIBS_TOKEN` | no | PAT with `read:packages` for the private game-libs feed. Falls back to `GITHUB_TOKEN`. |
| `MOD_DB_DISPATCH_TOKEN` | no | Token allowed to send `repository_dispatch` to `mod-db`. Without it, the release is still published and indexed by the hourly run. Its token access must cover the public mod repos ("All repositories", or the selected public ones; the default "Private repositories" setting hides it from public mod repos). |

`GITHUB_TOKEN` (provided automatically) is used for the GitHub Packages feed and the release.
The workflow requests `contents: write` and `packages: read`. A called workflow can only keep or
reduce the caller's permissions, so **the caller must grant `contents: write` and
`packages: read`** at job level (see the example below); otherwise the run fails at startup under
the default read-only org token policy.

### Caller example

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
      project: src/ConstanceDifficultyTweaker/ConstanceDifficultyTweaker.csproj
    secrets: inherit
```

---

## dotnet-build.yml

Restores, builds in Release, and optionally tests a solution or project on one or more runners.
Intended to be called on push / pull request.

### Inputs

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `project` | string | yes | | Path to the solution (`.sln`/`.slnx`) or project (`.csproj`). |
| `dotnet-version` | string | no | `10.0.301` | .NET SDK version to install. |
| `use-game-libs` | boolean | no | `true` | Add the private `Constance.GameLibs` feed. |
| `run-tests` | boolean | no | `true` | Run `dotnet test` after building. |
| `os` | string | no | `["ubuntu-latest"]` | JSON array of runner labels. |

The workflow sets `env: CI: true` (so `Directory.Build.props` can treat warnings as errors in CI)
and requests `contents: read` and `packages: read`, which the default org token policy already
grants: no caller `permissions:` block is needed.

On `pull_request` events from forks, the private game-libs feed is never added and the
restore/build/test steps are skipped with a notice (see "Feeds and access" below).

### Caller example

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build:
    uses: constance-modding/.github/.github/workflows/dotnet-build.yml@v1
    with:
      project: ConstanceKit.sln
      run-tests: true
      os: '["ubuntu-latest", "windows-latest"]'
```

---

## Feeds and access

Both workflows build a CI-owned NuGet config in `$RUNNER_TEMP` (nuget.org, the official BepInEx
feed `https://nuget.bepinex.dev/v3/index.json`, and, when `use-game-libs` is true, the private
GitHub Packages feed `https://nuget.pkg.github.com/constance-modding/index.json`) and restore
with `--configfile` pointing at it only. The repository's own `nuget.config` is not used by these
workflows in CI, so conflicting or credential-less source declarations there cannot break the
build.

Feed authentication uses the `GAME_LIBS_TOKEN` secret when provided (a PAT with `read:packages`),
otherwise `GITHUB_TOKEN`. With `GITHUB_TOKEN`, the calling repository must be granted **Read**
under `Constance.GameLibs > Package settings > Manage Actions access`; a missed grant gives a
401/403 at restore. Alternatively set the org secret `GAME_LIBS_TOKEN`. See the `game-libs`
repository for the package contents and publishing steps.

**Fork pull requests.** A fork PR runs PR-author-controlled code; restoring the private game
assemblies for it would leak them. On `pull_request` events whose head repository is not the base
repository, the game-libs feed is therefore never added and the restore/build/test steps are
skipped with a notice; a maintainer must re-run from a branch in the base repository. Keep the
org setting **Settings > Actions > General > "Fork pull request workflows from outside
collaborators"** at "Require approval for all outside collaborators", and never use
`pull_request_target` with these workflows.

---

## Maintaining

Callers pin the workflows to a major tag. After merging a compatible change to a workflow:

```bash
git tag -f v1 && git push -f origin v1
```

For a breaking change (removed or renamed input, changed behavior), cut a new major tag (`v2`)
instead and let callers migrate. Until the `v1` tag exists, every `@v1` caller fails with
"unable to find reusable workflow".
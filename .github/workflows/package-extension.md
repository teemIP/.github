# Packaging of teemIP extensions

`package-extension.yml` is a reusable workflow: pushing a version tag on an extension repository builds the
installable zip of the extension and attaches it to a draft GitHub release.

## How it works

Each extension repository holds the same caller, `.github/workflows/package.yml`:

```yaml
name: Package extension

on:
  push:
    tags: ['*']

jobs:
  package:
    if: vars.TEEMIP_PACKAGE != 'false'
    uses: teemIP/.github/.github/workflows/package-extension.yml@main
    permissions:
      contents: write
```

On each tag push, `package-extension.yml`:

1. Checks that the tag equals the `<version>` of `extension.xml` (fails otherwise).
2. Computes the build number (see below).
3. Builds `<repository>-<tag>-<build>.zip` with `git archive` from the tag content, under a root folder
   `<repository>/`, without `.github/`, `.gitignore` and any `tests/` directory.
4. Attaches the zip to the release named after the tag: creates it as a draft if it does not exist, otherwise
   adds (or replaces) the zip.

The zip name follows the format required by the iTop Designer: `<extension code>-X.Y.Z-ABC.zip`, for instance
`teemip-zone-mgmt-3.3.2-712.zip`.

## Build number

The build number is a counter specific to each extension, increased by one at each release:

- If the release of the tag already holds a numbered zip (re-run), its number is reused.
- Otherwise: highest number among the zips attached to all releases of the repository (drafts included) and the
  repository variable `TEEMIP_BUILD`, plus one.
- If none is found, the workflow fails and asks for `TEEMIP_BUILD`.

`TEEMIP_BUILD` holds the last build number used before the workflow existed (zips published on SourceForge
only). It is only needed until a first numbered zip is attached to a GitHub release.

## Repository variables

Set in *Settings → Secrets and variables → Actions → Variables* of the extension repository, or with `gh`:

| Variable | Effect |
|---|---|
| `TEEMIP_BUILD` | Last build number used: the next zip gets this number plus one |
| `TEEMIP_PACKAGE` | `false` disables packaging for the repository (the workflow runs, the job is skipped) |

```bash
gh variable set TEEMIP_BUILD --body 130 -R teemIP/teemip-cable-mgmt
gh variable set TEEMIP_PACKAGE --body false -R teemIP/teemip-support
gh variable list -R teemIP/<repository>
```

## Releasing an extension

1. Set the version in `extension.xml` (and in the modules that changed), commit and push.
2. Create and push the tag from a local clone (or PhpStorm *Git → New Tag*, then push with *Push tags*):
   ```bash
   git tag X.Y.Z
   git push origin X.Y.Z
   ```
3. Follow the run in the *Actions* tab. A draft release `X.Y.Z` appears with the zip attached.
4. Download the zip (`gh release download X.Y.Z -R teemIP/<repository>`), upload it to SourceForge and / or the
   iTop Designer.
5. Complete the release notes and publish the release.

Do not create the tag from the GitHub release page: a draft release does not create the tag (no packaging), and
publishing it makes the release public before the zip is attached.

## Redoing a release

When the tag must be moved or the zip rebuilt:

1. Delete the zip from the release if its number must change (`gh release delete-asset X.Y.Z <zip> -R ...`).
2. Delete and push the tag again:
   ```bash
   git push origin :X.Y.Z
   git tag -f X.Y.Z          # only if the tag must point to another commit
   git push origin X.Y.Z
   ```

If the tag does not match `extension.xml`, nothing is created: delete the tag, fix the version, tag again.

## Adding a new extension

1. Copy `.github/workflows/package.yml` from another extension, commit and push.
2. Set `TEEMIP_BUILD` to the number preceding the first wanted build number (e.g. `399` for a first zip `-400`).

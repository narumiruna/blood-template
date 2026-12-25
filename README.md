# Blood template

This template includes two examples in one Blood workspace. You can run both without changing any files.

- **Single-package app:** `src/main.blood` is the default entry point. The root package has no dependencies on other workspace members.
- **Workspace CLI:** `apps/cli/main.blood` calls `helper.greet()` from `pkg/helper/`. The CLI declares this dependency in `apps/cli/package.blood`.

## Quick start

With Blood and Clang 16 or later installed, run these commands from the project root:

```sh
blood check
blood test
```

[CI](.github/workflows/ci.yml) runs these commands on pushes to `main` and on pull requests. Without Clang, use `blood test --engine vm` locally.

| Example | Build | Run | Output |
| --- | --- | --- | --- |
| Root app | `blood build` | `blood run` | `hello from blood_template` |
| Workspace CLI | `blood build cli.main` | `blood run cli.main` | `hello from helper` |

## Keep only one example

By default, `workspace.blood` includes the root package (`.`), apps (`apps/*`), and libraries (`pkg/*`). If you remove an example, also update `packages.blood_template` in [`.changenote/config.json`](.changenote/config.json).

1. **Single package only:** Keep `package.blood` and `src/`. Remove `workspace.blood`, `apps/`, and `pkg/`. Remove `version_outputs` from the Changenote configuration.
2. **Workspace only:** Remove the root `package.blood` and `src/`. In `workspace.blood`, set `members: ["apps/*", "pkg/*"]`. In Changenote, set `version_file` to `apps/cli/package.blood` and `version_outputs` to `["pkg/helper/package.blood"]`. Use `blood run cli.main` from the root or `blood run` from `apps/cli/`.

## Releases

[Changenote](https://github.com/changenote/changenote/blob/main/docs/blood.md) 0.17.0 or later reads the release version from the root `package.blood`. A release updates that file and both manifests listed in `version_outputs`, with one changelog and one Git tag for the repository.

Add a note for a user-facing change and preview the next version:

```sh
changenote add update-cli --package blood_template --bump patch --message "Update the CLI."
changenote status
```

Commit the note with your change. Do not bump the manifests by hand. When you add a package that shares the release version, set its initial version to match the root package and add its manifest to `version_outputs`.

On pushes to `main`, the [release workflow](.github/workflows/release.yml) opens or updates a Release PR for pending notes. Merge it without adding other changes: Changenote verifies the generated files before publishing the Git tag and GitHub Release. Manual runs on `main` manage the PR only. Allow GitHub Actions to create pull requests in the repository settings.

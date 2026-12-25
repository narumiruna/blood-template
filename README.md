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

By default, `workspace.blood` includes the root package (`.`), apps (`apps/*`), and libraries (`pkg/*`).

1. **Single package only:** Keep `package.blood` and `src/`. Remove `workspace.blood`, `apps/`, and `pkg/`.
2. **Workspace only:** Remove the root `package.blood` and `src/`. In `workspace.blood`, set `members: ["apps/*", "pkg/*"]`. Use `blood run cli.main` from the root or `blood run` from `apps/cli/`.

## Releases

[Changenote](.changenote/config.json) manages one release version for the whole repository in `VERSION`. Add a note for a user-facing change and preview the next version:

```sh
changenote add update-cli --package blood_template --bump patch --message "Update the CLI."
changenote status
```

Until Changenote supports Blood manifests, sync them **before** merging the change into `main`. For example, if the plan shows `0.0.1`, run `blood run scripts/sync-version.blood -- 0.0.1` and commit the manifest changes with the note. Recheck the plan if more notes land. Without an argument, the script copies the current `VERSION` instead. It expects the template's four-space-indented `version: "X.Y.Z"` line in the root, `apps/*`, and `pkg/*` manifests.

On pushes to `main`, the [release workflow](.github/workflows/release.yml) opens or updates a Release PR for pending notes. Merge it without adding other changes: Changenote verifies the generated files before publishing the Git tag and GitHub Release. Manual runs on `main` manage the PR only. Allow GitHub Actions to create pull requests in the repository settings.

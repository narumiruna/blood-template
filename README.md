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

## Record a change

[Changenote](https://github.com/changenote/changenote/blob/main/docs/blood.md) reads each package's version from its own `package.blood`. With [uv](https://docs.astral.sh/uv/) installed, use the latest Changenote release to record a fix for `helper` and preview the release plan:

```sh
uvx changenote@latest add fix-greeting --package helper --bump patch --message "Fix the greeting."
uvx changenote@latest status
```

Commit the generated Markdown file in `.changenote/` with the fix. A note for `helper` alone leaves `cli` and `blood_template` at their current versions.

## Keep only one example

By default, `workspace.blood` includes the root package (`.`), apps (`apps/*`), and libraries (`pkg/*`). If you remove a package, also remove its entry from [`.changenote/config.json`](.changenote/config.json).

1. **Single package only:** Keep `package.blood` and `src/`. Remove `workspace.blood`, `apps/`, and `pkg/`.
2. **Workspace only:** Remove the root `package.blood` and `src/`. In `workspace.blood`, set `members: ["apps/*", "pkg/*"]`. Use `blood run cli.main` from the root or `blood run` from `apps/cli/`.

## Releases

On pushes to `main`, the [release workflow](.github/workflows/release.yml) opens or updates a Release PR for pending notes. Merge it without adding other changes: Changenote verifies the generated files before publishing the Git tag and GitHub Release. Manual runs on `main` manage the PR only. Allow GitHub Actions to create pull requests in the repository settings.

# Blood template

Use this template as a workspace or as a single Blood package. Both layouts use `src/main.blood` as the entry point.

## Quick start

With Blood and Clang 16 or later installed, run these commands from the project root:

```sh
blood check
blood test
blood run
```

The app prints `hello from blood_template`. Without Clang, use `blood test --engine vm` to run the tests.

## Choose a layout

1. **Workspace (default):** Keep `workspace.blood`. Its members are the root app (`.`) and the packages directly under `pkg/` (`pkg/*`). `blood test` runs the app and `pkg/helper/` tests.
2. **Single package:** Remove `workspace.blood` and the example `pkg/helper/` directory. Keep `package.blood` and `src/`. The app does not depend on `helper`, so the same commands still work.

# shared-workflows

Reusable GitHub Actions workflows for donut-party Clojure libraries, replacing
the CircleCI config each repo used to carry on its own.

## clojure-lib.yml

Test + build on every push, deploy to Clojars on push to a release branch.
Expects the calling repo to look like the donut-party libraries generally do:

- `clojure -X:test` and (optionally) `clojure -X:test-cljs` aliases
- a `build.clj` with `jar` and `deploy` fns, wired up via a `:build` alias
  (see [tools.build](https://github.com/clojure/tools.build) and
  [deps-deploy](https://github.com/slipset/deps-deploy))

Usage, in the calling repo's `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, release]
  pull_request:
  workflow_dispatch:

jobs:
  ci:
    uses: donut-party/shared-workflows/.github/workflows/clojure-lib.yml@v1
    secrets: inherit
    with:
      test-cljs: false
```

Pin callers to the `v1` tag.
Private repos should trigger on `push: branches: [release]` instead of
`[main, release]` so routine pushes to main don't spend private-repo Actions
minutes.

All inputs are optional -- see the workflow file for the full list
(`clojure-version`, `jdk-version`, `test-clj`, `test-cljs`,
`working-directory`, `setup-command`, `release-branch`). Monorepos call the
workflow once per module with `working-directory` set to the module's
subdirectory. `setup-command` runs before the clj tests, e.g. to start a
database the tests connect to.

Deploy credentials: `CLOJARS_USERNAME` is an org-wide Actions *variable*
(no passthrough needed, `vars` resolves against the calling repo
automatically), `CLOJARS_PASSWORD` is an org-wide Actions *secret* (covered
by the caller's `secrets: inherit`).

## Migration status

`canary` (a minimal hello-world lib) is the first repo wired up to this
workflow, to prove out the test/build/deploy pipeline end to end before any
other donut-party library gets touched. See project-management's
`plans/gh-based/` for the migration plan.

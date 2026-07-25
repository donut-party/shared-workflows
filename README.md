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

on: [push]

jobs:
  ci:
    uses: donut-party/shared-workflows/.github/workflows/clojure-lib.yml@main
    secrets: inherit
```

All inputs are optional -- see the workflow file for the full list
(`clojure-version`, `jdk-version`, `test-cljs`, `release-branch`).

`secrets: inherit` covers `CLOJARS_USERNAME`/`CLOJARS_PASSWORD` if they're
configured as Actions secrets; if they're Actions *variables* instead, no
passthrough is needed since `vars` already resolves against the calling repo.
The deploy job checks both.

## Migration status

`canary` (a minimal hello-world lib) is the first repo wired up to this
workflow, to prove out the test/build/deploy pipeline end to end before any
other donut-party library gets touched. See project-management's
`plans/gh-based/` for the migration plan.

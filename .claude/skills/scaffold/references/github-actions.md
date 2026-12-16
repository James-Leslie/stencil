# GitHub Actions

## Fixed

Stencil's `.github/workflows/check.yml` runs the same `mise run check` a person runs,
and `skills.yml` opens a weekly pull request when claude-skills changes. Keep both, and
add any other job beside them. `skills.yml` can only open its pull request once the repo
lets GitHub Actions create one:

```sh
gh api -X PUT repos/<owner>/<repo>/actions/permissions/workflow \
  -f default_workflow_permissions=read -F can_approve_pull_request_reviews=true
```

Pin each action to the commit of its latest release, with the tag in a trailing comment,
looking both up when you write the job:

```sh
tag=$(gh api repos/<owner>/<action>/releases/latest --jq .tag_name)
gh api repos/<owner>/<action>/commits/"$tag" --jq .sha
```

```yaml
name: check

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<sha> # <tag>
      - uses: jdx/mise-action@<sha> # <tag>
        with:
          version: <min_version in mise.toml>
      - run: mise run check
```

`jdx/mise-action` runs `mise install`, whose `postinstall` installs the git hooks and
every part's dependencies.

## To discuss with the user

- **Runner**: GitHub's own, or a faster one such as Blacksmith. Blacksmith needs its app
  installed on the repo's organisation, and doesn't support personal accounts.
- **Dependency updates**: such as Dependabot, which is built into GitHub but leaves the
  pins in `mise.toml` alone, Renovate, which updates those too, or by hand with
  `mise up --bump`.
- **Anything else CI does**, such as deploying, settled in step 3.

---

Last updated December 2026. If that was more than a few months ago, research what has
changed in these tools before you follow this guide.

# GitHub Actions

## Fixed

Stencil's `.github/workflows/check.yml` runs the same `mise run check` a person runs, on
a Blacksmith runner. Keep it, and add any other job beside it. The Blacksmith GitHub app
must be installed on the account or organisation that owns the repo, or the job waits
forever. Pin each action to the commit of its latest release, with the tag in a trailing
comment, looking both up when you write the job:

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
    runs-on: blacksmith-2vcpu-ubuntu-2404
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<sha> # <tag>
      - uses: jdx/mise-action@<sha> # <tag>
      - run: mise run check
```

`jdx/mise-action` runs `mise install`, whose `postinstall` installs the git hooks and
every part's dependencies.

## To discuss with the user

- **Dependency updates**: such as Dependabot, which is built into GitHub but leaves the
  pins in `mise.toml` alone, Renovate, which updates those too, or by hand with
  `mise up --bump`.
- **Anything else CI does**, such as deploying, settled in step 3.

---

Last updated December 2026. If that was more than a few months ago, research what has
changed in these tools before you follow this guide.

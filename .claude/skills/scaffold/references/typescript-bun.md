# TypeScript with Bun

## Fixed

mise pins Bun, which is the package manager, the runtime and the test runner. There is
no Node. Set `"packageManager": "bun@<version>"` in `package.json` to the version mise
pins.

`mise install` installs the dependencies, through a provider in the root `mise.toml`:

```toml
[deps.bun]
dir = "<dir>"
auto = true
run = "bun install --frozen-lockfile"
```

`<dir>/bunfig.toml` refuses package versions less than a day old, which is when most
malicious releases are caught, fails an import of a package `package.json` doesn't
declare, and runs package scripts on Bun, since there is no Node to run them:

```toml
[install]
minimumReleaseAge = 86400
linker = "isolated"

[run]
bun = true
```

If it formats with oxfmt, use the one the root `mise.toml` pins, so the code and the
Markdown use the same version. Then keep the two configs apart: `<dir>/.oxfmtrc.json`
ignores Markdown, and the root `prek.toml`'s oxfmt hook gets `--disable-nested-config`,
or it skips this part's Markdown entirely.

```json
{
  "ignorePatterns": ["**/*.md"]
}
```

## To discuss with the user

Everything else is a choice. Offer options like these, then let `/codify` capture what
the project settles into:

- **Framework**: for a web app, such as SvelteKit, React with Vite, or Solid. For an
  API, such as Hono or Elysia.
- **Type checker**: `tsc`, or its native port where it's ready, with `strict` and
  `noUncheckedIndexedAccess` on.
- **Linter and formatter**: such as oxlint with oxfmt, or Biome.
- **What may import what**: lint rules on imports, such as `no-restricted-imports`. If
  it uses a UI library, only the shared components folder may import it, so new pages
  change the primitive rather than fork it.
- **Unused code**: such as Knip.
- **Tests**: such as `bun test`, with Testing Library on happy-dom for a UI. A browser
  won't start inside the 5-second ceiling.

---

Last updated December 2026. If that was more than a few months ago, research what has
changed in these tools before you follow this guide.

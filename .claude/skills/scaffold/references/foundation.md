# The foundation

The principles every project follows, whatever its stack. Stencil's own files already
follow them, so look there for the pattern and extend it to each part you add.

Stop each mistake as early as you can: first with the code's shape, then a check that
says how to fix it, then a test, and only last with written guidance. Each step down is
easier to ignore.

- **One step to set up.** mise is the only installer, and `mise install` sets up
  everything. See the root `mise.toml`: exact pins, a binary backend for oxfmt, and the
  git hooks installed by `postinstall`. A part's dependencies install the same way,
  through a `[deps.<name>]` provider reading a committed lockfile. Providers need
  `[settings] experimental = true`, and `postinstall` must run
  `prek install && mise deps install`, or a fresh clone's dependencies only arrive with
  the first task.
- **One command checks everything.** `mise run check` runs every check and test, the
  same on every machine and in CI. Each part adds its own `<name>:check` and
  `<name>:test` tasks to it.
- **Checks catch mistakes on commit, and say how to fix them.** See the em dash hook in
  `prek.toml`. Each part gets its own `prek.toml` with the strictest formatter, linter
  and type checker its stack has, checks on what may import what and on unused code, and
  every rule that catches comment slop. Run `prek list --refresh` after adding one.
  Prove each check fires: give it a deliberate mistake, watch it fail with a message
  that names the fix, then delete the mistake.
- **Formatting is never a choice.** See `.oxfmtrc.json` and `.editorconfig`: a formatter
  owns every kind of file.
- **The code is shaped by the domain.** Its nouns become types, and the boundaries
  agreed with the user become modules that a check keeps apart.
- **Tests are few and fast.** Each one times out after about a second, and each part's
  test task has `timeout = "5s"`, a ceiling only the user raises. The first test runs
  the first main flow through its real entry point.
- **Checks and tests need no secrets.** Tests use local stand-ins, so CI and a fresh
  clone pass without real keys. The app itself may need them: `.env.example` lists every
  variable, real values go in the gitignored `.env`, and the app says which is missing.
  Local services run in `docker-compose.yml`, listening only on `127.0.0.1`, and on a
  port other than the service's default, which another project may already hold.
- **Markdown fills the gaps.** See `CLAUDE.md`. A part gets its own `CLAUDE.md` only for
  what the root doesn't say, such as how its tests set up data. Delete any `CLAUDE.md`
  or `README.md` a generator wrote.

## Done when

- A fresh clone needs only `mise install`, and mise loads `.env`, so nothing else does.
- `mise run check` runs every part's checks and tests, and passes.
- Every part has its own `prek.toml`, and `<name>:check` and `<name>:test` tasks.
- Every test task has `timeout = "5s"`.
- The first test runs the first main flow, and isn't a placeholder.

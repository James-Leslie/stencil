# Python with uv

## Fixed

mise pins Python and uv, and uv never fetches a Python of its own. Write `<dir>/uv.toml`
before running `uv init`, or uv finds whichever Python is on `PATH`. It also refuses
package versions less than a day old, which is when most malicious releases are caught:

```toml
python-preference = "only-system"
python-downloads = "never"
exclude-newer = "1 day"
```

Run `uv init` with `--no-pin-python`, so `mise.toml` holds the only Python pin.

`mise install` installs the dependencies, through a provider in the root `mise.toml`:

```toml
[deps.uv]
dir = "<dir>"
auto = true
run = "uv sync --locked"
```

## To discuss with the user

Everything else is a choice. Offer options like these, then let `/codify` capture what
the project settles into:

- **Framework**: such as FastAPI, Litestar or Django.
- **Type checker**: such as ty, Pyright or mypy, in its strictest mode.
- **Linter and formatter**: such as Ruff. Skip its docstring rules (`D`), which demand
  the comments this template deletes, and its copyright header rule (`CPY`). With a
  framework that reads annotations at runtime, such as FastAPI or Pydantic, skip `TC001`
  to `TC003` too: they move imports where the framework can't see them.
- **What may import what**: such as import-linter or Tach.
- **Unused code**: such as Vulture.
- **Tests**: such as pytest, with pytest-timeout for the per-test limit and pytest-xdist
  to spread tests over CI's cores. Each process opens its own connections to any
  database, so name the number of processes rather than `auto`, which takes every core
  of a developer's machine.

---

Last updated December 2026. If that was more than a few months ago, research what has
changed in these tools before you follow this guide.

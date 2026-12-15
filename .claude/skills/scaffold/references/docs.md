# CLAUDE.md and README.md

## `CLAUDE.md`

Rewrite stencil's `CLAUDE.md` as the project's own, in the same shape. Stencil's version
is the pattern for each section:

- **Title and intro**: the project's name, then who it's for, what it does and who uses
  it, in one paragraph. Then the domain's words from step 1, and the words to avoid.
- **Where things are**: a row for each top-level path that matters, like stencil's,
  followed by the two paragraphs on nested `CLAUDE.md` files.
- **Tech stack**: keep the mise, prek and Dependencies bullets, and add one for each
  part, naming its language and framework, linked to its `llms.txt` where it has one.
  Keep the command table, and add the project's tasks.
- **How you work**: the same bullets as stencil's.

Keep the root `CLAUDE.md` to what every task needs. Anything for one part goes in that
part's own `CLAUDE.md`, a procedure that repeats goes in a skill, and a framework's docs
are linked, never copied. Each loads only when an agent needs it.

Stencil's wording for the nested `CLAUDE.md` paragraphs and "How you work" is a
convention every project shares. Show the user those parts and ask, in one question,
whether to keep them as they are.

## `README.md`

Rewrite it for people: what the project is, in one paragraph, then "Run it"
(`mise install`, `cp .env.example .env`, `mise run dev`), then each task a person runs.

# stencil

Stencil is a template, not a project: nothing here runs, and every file is copied into
each project made from it. A change here changes how agents work in all of them, so hold
it to the standard it sets.

Users create a repo from this template, and run `/scaffold` to set it up as their own.

## Where things are

| Where              | What is there                                           |
| ------------------ | ------------------------------------------------------- |
| `README.md`        | Human-friendly explanation of what this project _is_    |
| `prek.toml`        | Checks on every file, whatever its language             |
| `mise.toml`        | The tools every project starts with, and `check`        |
| `.claude/`         | Agent skills, hooks and settings                        |
| `.github/`         | CI: runs `mise run check` on every push                 |
| `skills-lock.json` | The commit of claude-skills each shared skill came from |

The table above lists only the root. For a subfolder, create a CLAUDE.md inside it:
agents find it as they work there.

Before working in a directory, read the nearest one above the files you'll touch. They
load on their own only when you open a file with Read or Edit, never through `cat`,
`grep` or `sed`, so read them with Read, and name them in a subagent's brief.

## Tech stack

- **[mise](https://mise.jdx.dev/llms.txt)** pins every tool in `mise.toml` and runs
  every task. Install nothing any other way. `mise tasks` lists the tasks.
- **[prek](https://prek.j178.dev/llms.txt)** runs the checks in each `prek.toml` on
  commit. `mise run check` runs every check on every file.
- **Dependencies** go in through each component's package manager, such as `uv add` or
  `bun add`, never by editing a manifest by hand, so the lockfile stays in step.
- **Skills always live in the repo**, in `.claude/skills/`, never as a plugin or a
  user-level install, so every clone, CI run and cloud session has the same ones. Those
  from [claude-skills](https://github.com/James-Leslie/claude-skills) are copies pinned
  in `skills-lock.json`: change them there, never here.

| Command                        | What it does                                                                                 |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| `mise install`                 | Installs every tool, the git hooks and every component's dependencies                        |
| `mise run check`               | Runs every check on every file                                                               |
| `mise use --pin <tool>@latest` | Adds a tool at its newest version, as an exact pin                                           |
| `mise outdated --bump`         | Lists the tools that are behind. Changes nothing                                             |
| `mise up --bump <tools>`       | Updates and re-pins the tools named. Without names it bumps your global tools too            |
| `mise run skills:update`       | Brings the skills from claude-skills up to date, as a weekly workflow does in a pull request |
| `mise run skills check`        | Fails if a skill from claude-skills is behind, or was changed here                           |

## How you work

Agents copy whatever they find in the code. A corner cut today becomes the pattern
tomorrow, and every copy makes the next one more likely, so build things right the first
time.

- **Code explains itself** through names, types and structure. Where it can't, because
  of something we can't change (a vendor quirk, a spec rule, a licence), a short comment
  says why. Never justify a workaround in a comment; fix its cause. `/prune` cleans up
  what slips through.
- **Markdown fills the gaps** the code leaves, and only those. Every line of a
  `README.md` or `CLAUDE.md` is read again and again, so it isn't a dumping ground:
  never write Markdown to record what you did or decided. Say what you think is missing
  and let the user decide. `/prune` cleans up what slips through.
- **Tests catch bugs**, not preferences: wrong data shown or saved, a broken permission,
  a crash. A test that could only fail through a deliberate change, such as a new title
  or label, guards a preference: don't write it. Test through the real entry points, so
  tests survive refactoring. `/prune` cleans up what slips through.
- **Test time limits are the user's budget**, and the brake on tests bloating. When the
  tests outgrow a limit, cut those that catch nothing, then make the slow ones faster.
  If they still don't fit, ask the user, with the times from CI. Never raise a limit
  yourself, least of all inside another change.
- **Change the primitive, don't fork it.** When something similar exists, such as a
  dropdown, a table or a database helper, redesign it to serve both uses, then build on
  it. A near-copy becomes two patterns for the next agent to choose between.
- **`/prune` every change before you push it**.

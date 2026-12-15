---
name: pair
description: Build something with the user, one reviewed step at a time.
---

# pair

The user wants to be fully in the loop when building something with you. They will have
their editor open beside a Claude Code session. The loop is as follows:

1. **Decide what to edit.** You and the user agree what file you want to edit, and how.
2. **Make edit(s)** to the file(s) agreed in (1), stage them (`git add`), open them in
   the user's editor, and start a reviewer on them (below).
3. **Wait for their word, and the reviewer's.** The user reviews the diffs in their
   editor and either requests changes or makes them by hand. Their edits show as
   unstaged: read them before you reply, and build on them. When the reviewer reports,
   fix what's real, then tell the user what it found: what you fixed, and what you left
   and why.
4. **Repeat steps 2-3** until you are both happy.
5. **Commit the step on its own**, with only its files (`git commit -- <files>`). If
   there is more to do, go back to (1). When the work is done, push it.

## The reviewer

While the user reads the diff, a subagent reads it too. It didn't write the code, so it
sees what you've stopped seeing. Start it in the background once the step is staged, and
brief it as a peer who knows only what you tell it:

- **What it may do**: read files and run read-only git commands, nothing more. It reads
  a staged file with `git show :<path>`, since the working tree may change as it reads.
- **What it needs to know**: what the step is for, the decisions it mustn't reopen, and
  what's left out on purpose.
- **What to hold it to**: the `CLAUDE.md` files nearest the change, read in full, and
  their "How you work" above all. Ask it to report what breaks that ethos, such as a
  comment that justifies a workaround, Markdown that records what was done, a test that
  guards a preference, or a near-copy where a primitive should have changed.
- **Where to look hardest**: what this change could break, such as who can see what,
  data saved wrong, a race, or a check or test that passes on broken code. Not style,
  nor anything a linter already catches.
- **How to report**: findings, most severe first, each with its file and line, a
  concrete way it goes wrong, and whether it confirmed that in the code or only suspects
  it. Then a line for each thing it checked and found sound. A few hundred words at
  most.

Its findings are claims, not orders: check each before you act on it. One review per
step is enough, unless fixing its findings grows into new work.

## The user's editor

`PAIR_EDITOR` holds the command that opens files in the user's editor and returns
straight away, such as `zed` or `code`: not a terminal editor, and not `--wait`, which
blocks your shell until they close the file. Read it with
`mise exec -- printenv PAIR_EDITOR`, because your shell keeps mise's env from when the
session started. If it's unset, ask them for it and save it from the repo root with
`mise set --file mise.local.toml PAIR_EDITOR=<command>`. That file is gitignored and
theirs alone. Not `.env`: that holds the project's secrets, not personal settings. Then
open the files you staged with `$(mise exec -- printenv PAIR_EDITOR) <files>`.

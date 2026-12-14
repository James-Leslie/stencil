---
name: pair
description: Build something with the user, one reviewed step at a time.
disable-model-invocation: true
---

# pair

The user wants to be fully in the loop when building something with you. They will have
their editor open beside a Claude Code session. The loop is as follows:

1. **Decide what to edit.** You and the user agree what file you want to edit, and how.
2. **Make edit(s)** to the file(s) agreed in (1), stage them (`git add`), and open them
   in the user's editor.
3. **Wait for their word.** The user reviews the diffs in their editor and either
   requests changes or makes them by hand. Their edits show as unstaged: read them
   before you reply, and build on them.
4. **Repeat steps 2-3** until you are both happy.
5. **Commit the step on its own**, with only its files (`git commit -- <files>`), saying
   what changed and why. If there is more to do, go back to (1). When the work is done,
   push it.

## The user's editor

`PAIR_EDITOR` holds the command that opens files in the user's editor and returns
straight away, such as `zed` or `code`: not a terminal editor, and not `--wait`, which
blocks your shell until they close the file. Read it with
`mise exec -- printenv PAIR_EDITOR`, because your shell keeps mise's env from when the
session started. If it's unset, ask them for it and save it from the repo root with
`mise set --file mise.local.toml PAIR_EDITOR=<command>`. That file is gitignored and
theirs alone. Not `.env`: that holds the project's secrets, not personal settings. Then
open the files you staged with `$(mise exec -- printenv PAIR_EDITOR) <files>`.

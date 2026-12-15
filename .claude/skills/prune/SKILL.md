---
name: prune
description: Cut comments, Markdown and tests that don't earn their place.
argument-hint: "[files or paths; default: changes since origin/main]"
---

# prune

Code explains itself. Comments and Markdown fill only the gaps it can't close, and a gap
is never a given: first ask whether better names, types or structure would close it. A
test earns its place only by catching a bug. Cut everything that doesn't earn its place.

## Scope

Work on the paths in `$ARGUMENTS`, or, if none are given, on everything that differs
from `origin/main`, committed or not, including untracked files. Leave skills alone. If
you spot clutter elsewhere, fix it afterwards in its own quick commits straight to
`main`. In a `CLAUDE.md`, propose your cuts and let the user decide, because those files
are their instructions in their voice. Never change behaviour, and run the project's
checks on whatever you touch.

## Comments

A comment stays only if it is one of these:

- A licence or copyright header.
- A constraint we can't change, such as a vendor quirk, a platform bug or a spec rule,
  with a link to the source.
- A doc comment on a public API that says what callers can rely on.
- A tool directive such as `# noqa` or `// @ts-expect-error`, where the rule is
  genuinely wrong for that line. If the rule catches real bugs, fix the code instead.
- In a config file, one line saying why a setting differs from its default.

Delete everything else, including:

- Narration, and anything that restates a name, signature or type.
- History such as "now uses X" or "previously", because git already holds it.
- Notes to reviewers or future agents, such as "as requested" or "note:".
- Banners, dividers and commented-out code.
- `TODO`s that name no ticket.
- Alibis such as "fine for now", "IMPORTANT: do not remove" or "a workaround for". Read
  the code they defend first: if the claim is a real external constraint, keep it as one
  short line.

## Markdown

A line stays only if it is one of these:

- Something the code can't say: why the project exists, who it is for, its vocabulary,
  how to run it.
- Where things are, at the level of a folder rather than a file.
- A judgment that no type, check or test can make.
- A link to where the detail lives, in place of the detail itself.

Delete everything else, including:

- Records of what an agent did or decided: plans, notes, summaries, progress logs and
  decision logs. Whole files go.
- Anything the code, config or a check already says, such as file listings, function
  lists, config values or a rule a hook enforces.
- History such as "we used to" or "previously", because git already holds it.
- The same thing said in two places. Keep it where readers look first.
- Instructions for one task that is already done.
- Filler: introductions, summaries of what follows, and capitals or bold that shout what
  the sentence already says.

When you're unsure whether a comment or a line qualifies, leave it and list it in your
report.

## Tests

A test stays only if it would catch a bug coming back: wrong data shown or saved, a
broken permission, a crash. Delete everything else, including:

- Tests of preferences, such as a title, a label, wording or a layout. If the only way a
  test fails is a deliberate change, it guards a preference.
- Tests that restate the code, or work out the expected value with the code's own
  helpers, constants or formula. They agree with the code whether it is right or not.
- Near-duplicates that drive the same path with different values.

Some tests are worth keeping but are written badly. Split one that checks several rules
into one test per rule, so a failure names the rule that broke. Move one that reaches
into internals to go through the real entry point, so it survives refactoring.

When you're unsure whether a test catches anything, don't guess: break the rule it
guards, run it, and restore the code. Keep it only if it failed.

## Clutter that points at a problem

A comment or a passage explaining surprising code we own means the code itself is wrong.
Make the code obvious instead, by renaming, extracting a function, or adding a type or a
named constant. If that would take more than a few lines, report it rather than doing
it.

A comment that guards something, such as "keep these in sync", or a rule in prose that a
check could enforce, is a rule nothing enforces yet. Delete it and run `/codify` on the
rule it stated.

## Report

Say what you cut, which tests you split or moved, which cuts you proposed in `CLAUDE.md`
files, which code you made obvious, which rules you passed to `/codify`, which code you
reported for reshaping, and what you were unsure about.

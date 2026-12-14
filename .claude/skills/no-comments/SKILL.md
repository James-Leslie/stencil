---
name: no-comments
description: Strip AI slop from comments in a diff or set of files.
argument-hint: "[files or paths; default: diff against main]"
---

# no-comments

Good code explains itself, so delete every comment that doesn't earn its place.

## Scope

Work on the paths in `$ARGUMENTS`, or on the diff against `main` if none are given,
including untracked files. If you spot slop elsewhere, fix it afterwards in its own
quick commits straight to `main`. Never change behaviour, and run the project's checks
on whatever you touch.

## Keep

A comment stays only if it is one of these:

- A licence or copyright header.
- A constraint we can't change, such as a vendor quirk, a platform bug or a spec rule,
  with a link to the source.
- A doc comment on a public API that says what callers can rely on.
- A tool directive such as `# noqa` or `// @ts-expect-error`, where the rule is
  genuinely wrong for that line. If the rule catches real bugs, fix the code instead.
- In a config file, one line saying why a setting differs from its default.

When you're unsure whether a comment qualifies, delete it.

## Delete

- Narration, and anything that restates a name, signature or type.
- History such as "now uses X" or "previously", because git already holds it.
- Notes to reviewers or future agents, such as "as requested" or "note:".
- Banners, dividers and commented-out code.
- `TODO`s that name no ticket.
- Alibis such as "fine for now", "IMPORTANT: do not remove" or "a workaround for". Read
  the code they defend first: if the claim is a real external constraint, keep it as one
  short line.

## Comments that point at a problem

A comment explaining surprising code we own means the code itself is wrong. Delete the
comment and make the code obvious instead, by renaming, extracting a function, or adding
a type or a named constant. If that would take more than a few lines, report it rather
than doing it.

A comment that guards something, such as "keep these in sync" or "don't call this from
the UI", is a rule that nothing enforces. Delete it and run `/codify` on the rule it
stated.

## Report

Say how many comments you deleted and kept, with the reason for each one kept, which
code you made obvious, which rules you passed to `/codify`, and which code you reported
for reshaping.

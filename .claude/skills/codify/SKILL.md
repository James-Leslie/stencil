---
name: codify
description: Make a preference stick when the user asks for it.
---

# codify

A preference or rule worth keeping, or something agents keep having to find out, belongs
where the next change can't miss it: in something that fails when it's broken, and in
prose only when nothing else can hold it. This skill decides whether it's worth keeping,
then proposes where it goes.

## 1. Decide

Most of the time, just do it the user's way. Codify only if all three hold:

- **It's for everyone who works here**: the code, or a way of working the project wants
  from every person and agent in it. A preference that is only the user's own, such as
  how much to explain or which editor to open, belongs in their own config, such as
  `~/.claude/CLAUDE.md`: offer to put it there instead.
- **It would come back.** A future agent, starting fresh in this codebase, would
  plausibly make the same choice, or dig for the same answer, again.
- **It applies everywhere**, not only to the change in front of you.

If any fails, do it the user's way and stop there. If you're unsure, ask in one sentence
whether they want it kept.

## 2. Place

Pick the highest place it fits:

1. **Make it impossible**: a type, an API, a name or a directory boundary that leaves no
   wrong choice.
2. **Make a check catch it**: a lint rule, a type check or a prek hook whose message
   names the fix. prek's built-ins (`deny-pattern`, `deny-filename-pattern`,
   `require-pattern`) cover many rules that apply to every file.
3. **Make a test catch it**, only if breaking the rule is a bug, such as wrong data or a
   broken permission. A test that guards a preference is clutter.
4. **Write it down**, only for what no tool can hold: a judgment, or a fact the code
   can't say, such as where something lives. One line in the nearest `CLAUDE.md` that
   `/prune` would keep, or a skill when it's a way of working with steps of its own.

## 3. Propose

Tell the user what you would add and where, and how many existing places break it. Wait
for their word.

## 4. Encode

Add it, in the user's wording if it's a line of prose. It's done when the check or test
fails on the mistake with a message that names the fix, passes on the fixed code, and no
copy of the mistake is left for the next agent to follow.

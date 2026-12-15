---
name: codify
description: Use when the user states a preference, or a comment or doc states a rule, that the repo could enforce.
---

# codify

A preference or rule worth keeping belongs where the next change can't miss it: in
something that fails when it's broken, and in prose only when nothing else can hold it.
This skill decides whether it's worth keeping, then proposes where it goes.

## 1. Decide

Codify only if all three hold:

- **It's about the codebase**, not about how the user likes to work with you. How to
  show your work, how much to explain, which tool to open: none of that belongs in the
  repo.
- **It would come back.** A future agent, starting fresh in this codebase, would
  plausibly make the same choice again.
- **It applies everywhere**, not only to the change in front of you.

If any fails, do it the user's way and stop there. If you're unsure, ask in one sentence
whether they want it kept.

## 2. Place

Pick the highest place it fits:

1. **Make it impossible**: a type, an API or a directory boundary that leaves no wrong
   choice.
2. **Make a check catch it**: a lint rule, a type check or a prek hook whose message
   names the fix. prek's built-ins (`deny-pattern`, `deny-filename-pattern`,
   `require-pattern`) cover many rules that apply to every file.
3. **Make a test catch it**, only if breaking the rule is a bug, such as wrong data or a
   broken permission. A test that guards a preference is clutter.
4. **Write it down**: one line in the nearest `CLAUDE.md`, or in a skill, only for
   judgment no tool can make.

## 3. Propose

Tell the user what you would add and where, and how many existing places break it. Wait
for their word.

## 4. Encode

Add it, in the user's wording if it's a line of prose. It's done when the check or test
fails on the mistake with a message that names the fix, passes on the fixed code, and no
copy of the mistake is left for the next agent to follow.

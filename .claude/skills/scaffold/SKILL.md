---
name: scaffold
description: Turn this template into a new project, from interview to green check.
argument-hint: "[what you're building]"
---

# scaffold

Work out the project's problem and solution with the user, choose a tech stack to match,
then build it. Stencil already contains some basic tooling, but more needs adding to
suit the stack: `references/` says what, so the project ships good code from the first
commit and doesn't bloat as it grows.

Don't overwhelm the user. Ask one short question at a time, with the answer you'd
recommend, then wait for theirs. Settle each decision before the ones that depend on it.

First, ask how much say the user wants, and work that way throughout:

- **Teach me**: explain each choice's options and trade-offs in plain terms, say which
  you'd pick and why, and let them decide. Sum up each of steps 1 to 3 in a few short
  lines before moving on, and build each piece with them as step 4 describes.
- **Let me pick**: the same, with a few options and your recommendation but little
  explanation.
- **Just tell me**: make the calls yourself, asking only what you can't work out, and
  say what you chose and why in a line each. Build piece by piece, committing as you go.
- **One plan**: ask only what you can't work out, then send the whole plan in one
  message. Once they say go, build it all, committing piece by piece, and walk them
  through the result at the end.

## 1. Understand the problem

Get the problem clear enough that a new teammate could explain why the project exists:

- **Who it's for**: the people who will use it day to day, and how and where they'll use
  it. If there's more than one kind, what each may see and do.
- **What's wrong today**, and what will be different once the project works. That
  difference is how you'll both know it's done.
- **The domain's words**: the nouns the users use, which become the code's types and
  names, and any words to avoid because they mean something else to the users.
- **What it must fit around**: systems it talks to, where it must be hosted, and rules
  on data such as where it may be stored.
- **What it won't do**, so the solution doesn't grow to fill the gap.

## 2. Shape the solution

Describe the solution in plain terms, before choosing any tools:

- **What users do**: the two or three things that matter most, the ones that bring about
  the change from step 1. The first becomes the first test.
- **How it looks and feels**, if it has a UI: the impression it should give, and an app
  or brand to take after, so its design isn't left to a styling library's defaults.
- **The components**: each piece that runs on its own, such as an API, a web app, a CLI,
  a worker or infrastructure. Say how they talk to each other, and which may depend on
  which.
- **Data and services**: what it stores and what it calls. Each needs a local stand-in,
  so its checks and tests run without real keys. Note the secrets it needs, and where
  their real values live.
- **What's costly to get wrong**: such as money, personal data, or systems that must
  stay read-only. These get stronger guarantees than the rest.
- **How far this session goes**: by default, the foundation plus the thinnest working
  slice of the first flow, through every component, with its test. That proves the
  components fit together and gives later sessions a pattern to copy. The other features
  come later, unless the user wants more now.

## 3. Choose the stack

The right stack is the one agents can build and maintain well, within what step 1 says
the project must fit around. Weigh each option on:

- **How well agents know it**: widely used, with good documentation agents can read,
  ideally an `llms.txt`, and idioms that haven't shifted under them lately.
- **How fast it says something's wrong**: strict types, and a fast type checker and
  linter whose errors say how to fix them.
- **How few ways there are to do a thing**: strong conventions and little magic, so
  every agent writes it the same way.
- **How fast it runs**: quick to install, start and test, so the suite fits a time limit
  of a few seconds, in CI as well as locally.

Tools change faster than your memory of them, so research before you recommend: what's
current, what's maintained, and how well agents get on with it now. Look too at what
people are building with agents lately, for novel approaches worth borrowing. For each
choice, offer the mainstream option first, then a newer one if it would suit agents
better, with a line on what each is good and bad at for this project. Recommend one, and
let the user decide.

Choose:

- **Each component**: its language, framework and toolchain. `references/` has guides
  for some popular toolchains. For any other, set it up with the same ethos, following
  `foundation.md`.
- **Data and services**: what runs each one, and its local stand-in.
- **CI**: it always runs `mise run check`. Settle what else it does, such as deploying,
  and where to.

Then have the whole plan reviewed before anything is built on it, since changing the
stack mid-build throws work away. Write it up: the problem, the solution, and each
choice in a line with its reason. Brief a subagent with steps 1 and 2 and the choices,
but not your case for them, so it judges them afresh. Have it read `CLAUDE.md` and
`references/foundation.md`, which hold stencil's ethos, then research each choice as it
stands today, and report:

- **Choices that fight the ethos**, such as a tool mise can't pin, a framework with many
  ways to do one thing, or tests that can't fit a few seconds.
- **Choices that don't fit together**, such as a formatter that can't read another
  tool's files, or a library with no release for the pinned language version.
- **Choices agents would handle worse** than an alternative, and why.
- **Gaps**: anything step 2 needs that no choice covers.

Show the user the plan, what the reviewer found, and what you'd change because of it.
Build once they agree.

## 4. Build it together

Build the project one piece at a time, following `/pair`. Start with the tools, and
finish with `CLAUDE.md` and `README.md`, which describe everything else. For each piece:

1. **Propose it**: what you'd build next and why, in a line or two. Let the user weigh
   in.
2. **Build it**, stage it, open it in the user's editor, and start its reviewer, who
   also holds it to `references/foundation.md` and the part's guide. If it has a UI,
   look at it in a browser too: tests can't tell you it's blank or ugly.
3. **Walk them through it**: what each part is for, not line by line, and how it keeps
   the project producing good code as it grows, such as the mistake it stops or the
   feedback it gives. Then what the reviewer found, and what you did about it.
4. **Commit it** once they're happy, then go back to 1.

`references/foundation.md` says what the root and every component need. Each component's
guide, `references/github-actions.md` and `references/docs.md` cover the rest.

## 5. Finish

Prove it's done: clone the repo into the scratchpad and confirm everything under "Done
when" in `references/foundation.md` there, since your own working tree hides missing
files and tools. Follow the README's steps there exactly as a person would, and use the
app they start: a step you only reasoned about is one nobody has run. Then prove it in
CI, which runs on another, often slower, machine and finds what a clone can't, such as a
test that only passes on a fast laptop: with the user's OK, push the branch, open a pull
request, and wait for CI to pass. Fix each failure at its cause, where every machine
gets the fix. Then set each test time limit from CI's times, as
`references/foundation.md` says, and show the user the times and the limits.

Then tell the user what's left: anything a person must install or sign in to outside
mise, and the features to build next.

This skill will self-destruct in five seconds: delete `.claude/skills/scaffold/` in the
last commit. The project never needs it again.

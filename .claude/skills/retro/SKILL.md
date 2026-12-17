---
name: retro
description: Find what keeps coming up across past sessions, and codify it.
argument-hint: "[how many recent sessions; default 30]"
---

# retro

Use subagents to mine this repo's recent Claude Code sessions, as many as `$ARGUMENTS`
says or 30 by default, for what the user keeps correcting, what agents keep tripping
over, and what they keep having to dig for. One session can hold days of work by many
agents, so something counts if it came up on at least two separate occasions, an agent's
retries being one, and the repo doesn't already prevent it.

Then read each `CLAUDE.md` against the code it describes, and add what it says that is
no longer true.

List what you find, most frequent first, each with how many times it came up and a short
quote. The user won't have seen most stumbles, so for each one say what agents tried,
what went wrong, what it cost them, and what you'd change. Ask the user which to take
further, then run `/codify` on each one they pick.

---
name: retro
description: Find what keeps coming up across past sessions, and codify it.
argument-hint: "[how many recent sessions; default 30]"
---

# retro

Use subagents to mine this repo's recent Claude Code sessions, as many as `$ARGUMENTS`
says or 30 by default, for what the user keeps correcting and what agents keep tripping
over. The transcripts live under `~/.claude/projects/`. Something counts only if it
shows up in at least two sessions and the repo doesn't already prevent it.

List what you find, most frequent first, each with how many sessions it appeared in and
a short quote. The user won't have seen most stumbles, so for each one say what agents
tried, what went wrong, what it cost them, and what you'd change. Ask the user which to
take further, then run `/codify` on each one they pick.

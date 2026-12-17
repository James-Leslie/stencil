# stencil

Stencil is the template every new project starts from: a foundation that sets agents up
for success. A project made from it produces good code from the first commit, doesn't
bloat itself with comments, docs or tests as it grows, and never gets in the way of
agents building beautiful things.

It prescribes no tech stack. Two tools are fixed: mise installs every other tool and
runs every task, and prek runs the checks on commit. So whatever a project becomes, it's
set up in one step on any machine: clone it, then `mise install`. The language,
framework and layout are decided per project by `/scaffold`.

## Start a project

You need mise, plus `gh` and Claude Code for the first and last steps. The rest comes
from `mise install`.

```sh
gh repo create <name> --template James-Leslie/stencil --private --clone
cd <name>
mise trust && mise install
claude
```

Then tell Claude what you're building. It finds `/scaffold` on its own, or you can start
it yourself with `/scaffold <what you're building>`.

`/scaffold` first asks how much say you want. Then it works out the problem, the
solution and a stack to match with you, builds it piece by piece, and proves that a
fresh clone installs and passes its checks. Along the way it rewrites this README and
`CLAUDE.md` for the new project, and at the end it deletes itself.

## Shared skills

The other skills, such as `/codify` and `/prune`, come from
[claude-skills](https://github.com/James-Leslie/claude-skills), so an improvement there
reaches every project. Each project keeps its own copy in `.claude/skills/`, and a
weekly workflow opens a pull request when claude-skills changes.

## Principles

1. **One step to set up.** Clone, then `mise install`, on any machine. mise is the only
   installer, every tool is pinned exactly, and no tool quietly needs a runtime nobody
   asked for. The same checks run on commit, in `mise run check` and in CI.
2. **Build it right the first time.** Agents copy whatever they find, so a corner cut
   today becomes tomorrow's pattern, and every bad pattern copied makes the next copy
   more likely.
3. **Code explains itself.** Names, types and structure carry the meaning. A comment
   only says why something we can't change forces our hand.
4. **Markdown fills the gaps** the code leaves, and only those. It is never a record of
   what an agent did or decided.
5. **A preference that will come back becomes a check**, whose message names the fix,
   rather than prose. `/codify` decides, and proposes before it changes anything.
6. **Guide, don't block.** Where a check can't tell what a person meant, guidance and a
   cleanup skill do the job instead, and an agent can always say what it thinks is
   missing and let you decide.

## References

- [mise](https://mise.jdx.dev)
- [prek](https://prek.j178.dev)
- [All Code Is Slop (Except Mine)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)

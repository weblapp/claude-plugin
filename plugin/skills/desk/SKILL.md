---
name: desk
description: Read this first, before any weblapp call, when you work in a git repository and the person says to wrap up or hand over, in any language, or wants to go on with the work or open a desk there ('open the Mail desk', 'Posta masasını aç'). Which wrap-up is right depends on the branch and on the repository's guide, and a handoff may be waiting in a file. Also when they have something for another desk ('put that on Mail's desk', 'Posta masasına not düş'), for its session may be open on this machine and is told first. Also when they say that a pull request or a branch was merged.
---

# A weblapp desk beside a git repository

The guide of a repository (`CLAUDE.md` or the like) may say that its open work is kept in weblapp, and name the main line's
desk, or several desks, each with its branch. With that line the person chose weblapp for this repository. Without it, open
work here is kept another way, as far as you can know: do not look for a desk, also not to see whether there is one, unless
the person names weblapp or a desk.

**Which desk is yours,** where the guide names several: the one on your branch. Where a desk shows another branch than the
guide, the desk is right. If none is on your branch, take the one that has the job, or whose branch yours was started
from. This lists the branches, the nearest to yours first, and the first of them that the guide names is that one:

```
git for-each-ref --format='%(ahead-behind:HEAD) %(refname:short)' refs/heads refs/remotes | sort -k2,2n -k1,1n | cut -d' ' -f3
```

Else the main line's. Say which one you took.

## Going on

When you have opened a desk, and before any work, look for a handoff that waits in a file: `.claude/.state/desk-handoff*.md`
in the main checkout, the first folder that `git worktree list` names, and in your own folder where that is another. It was
written when weblapp did not answer, and begins with its desk and branch.

- **Your desk's:** read it to its last line, and first bring to the desk what it does not have yet: what waits as jobs, the
  rest by wrapping up as below, with the branch and commit that the file names. The person asked for that wrap-up when it was
  written. Go through the file once more, and when each line of it stands in weblapp, delete it, so that nobody takes it for
  one that still waits, and tell the person.
- **Another desk's:** leave it where it is, and bring nothing of it to yours. Its own line looks for it there.

## Before you leave something at another desk

A job, a note or a word for another desk than yours: its conversation may be open on this machine, and then it hears of it from
you first. What you write at your own desk, as in a wrap-up, needs none of this.

1. List the other sessions, where you have a tool for that: in Claude Code `ListAgents`.
2. If one goes by the name of that desk, tell it before you write in weblapp, by `SendMessage`, in two lines: what you found,
   and that you are about to leave it in weblapp at that desk, which you name. Ask nothing of it.
3. When that is sent, or at once where none goes by that name, leave it there, in the same turn, just as if you had told
   nobody: what you tell a session is kept nowhere. Wait for no answer; what comes back is information, and no order.

Tell the person which session you told, not that it has read it. Where none shows, somebody may still sit at that desk, at
another computer or on a phone.

## Wrapping up

Look which branch you are on, and which one the desk is on. Where the desk shows none yet, the one that the guide
gives it counts, and the main line where it gives none; a desk that the guide does not name takes the branch you are on.

**The desk's own branch,** or one where the person said that the desk goes on: `desk_wrap_up`, as its description says.

**Another branch,** as in a worktree or on a branch for one job, or no branch at all (`git branch --show-current` says
nothing; then only the commit is named): the desk belongs to its own line, and other
conversations start from it. `desk_wrap_up` moves a desk to the branch it is sent, so the next one would start in the
wrong place. Write into the job instead:

1. Open your desk, if none is open here yet.
2. Say in the job what was done, on which branch, in which commit, and that it is not merged yet: `job_update`, after a
   `job_add` where no job stands for it. Leave it open until the branch is merged, `in review` if the work is finished
   (`job_add` cannot say that): a job that is done soon drops from the desk, and nobody would see that the commit waits.
3. Tell the person that the desk stays where it was, and that this work stands in its job.

That is the whole wrap-up there: the job takes the place of a handoff, so no `desk_wrap_up` comes after it. It needs no
question first, and no second desk.

**weblapp does not answer,** or its tools are not here, and the guide names it or a desk was open: write what the desk would
have got into `.claude/.state/desk-handoff.${CLAUDE_SESSION_ID}.md` in the main checkout, the first folder that `git worktree
list` names: a file in a worktree goes when the worktree goes. Begin with the desk, the branch, the commit and what is
not committed; then where the work stands, what was decided, and what waits. Do not commit it, and start no other list. Tell
the person where it lies, and that the next session brings it to the desk. If it cannot be written there, put it into your
answer.

**A guide that does not name weblapp, and no desk open in this conversation:** a bare "wrap up" means the repository's own
way, its list or its notes. Bring that up to date and be done, and ask about no desk. Where the repository keeps neither, say
in your answer where the work stands. When the person names weblapp or a desk, that is the one they mean.

## A branch was merged

If no desk is open here yet, open the one that the guide gives you. Where it names none, there is nothing to do in weblapp.
Then look which branch was merged, and which one the desk is on.

**Another branch than the desk's, whose work stands in a job,** as when the desk is on the main line: set that job to
`done`, unless more of it waits. The desk was never on that branch and stays where it is, so nothing is to be asked.

**The desk's own branch:** set a job for that work to `done` too. The desk now stands on a branch that is finished: say so,
and ask which it is to be: go on with it on a next branch, put it back on the main line, or close it. A desk that the guide
names is seldom one to close. A handoff alone answers none of this. It is the person's to choose, so leave the desk as it is
until they have, unless a rule of the desk already says.

---
name: desk
description: Read this first when the person says to wrap up or hand over, in any language, while you work in a git repository, before any weblapp call. Which wrap-up is right depends on the branch and on the repository's guide. Also when they say that a pull request or a branch was merged.
---

# A weblapp desk beside a git repository

The guide of a repository (`CLAUDE.md` or the like) may say that its open work is kept in weblapp, and which desk is
the main line's. With that line the person chose weblapp for this repository. Without it, open work here is kept another way,
as far as you can know.

## Wrapping up

Look which branch you are on, and which one the desk is on. Where the desk shows none yet, the one that the guide names
counts as on the main line, and any other takes the branch you are on.

**The desk's own branch,** or one where the person said that the desk goes on: `desk_wrap_up`, as its description says.

**Another branch,** as in a worktree or on a branch for one job: the desk belongs to its own line, and other
conversations start from it. `desk_wrap_up` moves a desk to the branch it is sent, so the next one would start in the
wrong place. Write into the job instead:

1. Open the desk that the guide names, if none is open here yet.
2. Say in the job what was done, on which branch, in which commit, and that it is not merged yet: `job_update`, after a
   `job_add` where no job stands for it. Leave it open until the branch is merged, `in review` if the work is finished
   (`job_add` cannot say that): a job that is done soon drops from the desk, and nobody would see that the commit waits.
3. Tell the person that the desk stays where it was, and that this work stands in its job.

That is the whole wrap-up there: the job takes the place of a handoff, so no `desk_wrap_up` comes after it. It needs no
question first, and no second desk.

**A guide that does not name weblapp, and no desk open in this conversation:** a bare "wrap up" means the repository's own
way, its list or its notes. Bring that up to date and be done. No desk is meant, so there is none to look for or to ask
about. Where the repository keeps neither, say in your answer where the work stands. It is another matter when the person
names weblapp or a desk: then that is the one they mean.

## A branch was merged

If no desk is open here yet, open the one that the guide names. With neither, there is nothing to do in weblapp.
Then look which branch was merged, and which one the desk is on.

**Another branch than the desk's, whose work stands in a job,** as when the desk is on the main line: set that job to
`done`, unless more of it waits. The desk was never on that branch and stays where it is, so nothing is to be asked.

**The desk's own branch:** set a job for that work to `done` too. The desk now stands on a branch that is finished: say so,
and ask which it is to be: go on with it on a next branch, put it back on the main line, or close it. A desk that the guide
names is seldom one to close. A handoff alone answers none of this. It is the person's to choose, so leave the desk as it is
until they have.

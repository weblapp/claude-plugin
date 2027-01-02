# weblapp for Claude

**What you need first.** This plugin does nothing by itself. It needs

1. the **weblapp connector** in your Claude,
2. a **personal key** for it, which you make on weblapp's own page,
3. and an account there. **Sign-up is by invitation today,** and the page for keys is not open to the public yet.
   Without an invitation you can read this, but not use it yet.

weblapp keeps what you work on with Claude over many conversations: ventures, desks where a line of work goes on, jobs,
decisions, notes and a library. The connector is enough for all of that. This plugin adds two short skills. They only say
when to turn to weblapp, and which way is right there; how each thing is done, weblapp says itself.

## What `desk` does, in a git repository

| When | What Claude then does |
| --- | --- |
| You wrap up on a branch that is not the desk's, as in a worktree | It writes what was done into the job, which stays open until the branch is merged, and leaves the desk on its own branch |
| The repository has several desks, each with its branch | It goes on and wraps up at the desk of its own branch. On a branch that no desk has, it writes into a job at the desk whose branch is the nearest |
| weblapp does not answer when you wrap up | It writes the handoff to a file, `.claude/.state/desk-handoff.<session>.md` in the main checkout, also from a worktree, and tells you so. The next session in this repository that opens that desk brings it there and removes the file |
| You wrap up in a repository that keeps its open work its own way | It uses that way, and leaves weblapp out, unless you name it or a desk |
| You leave a job, a note or a word at another desk | Where a session on this machine goes by the name of that desk, Claude tells it first, in two lines. Then it leaves the thing in weblapp all the same, and waits for no answer. A small model does not always look; then the thing is left, and nobody is told before |
| You say that a branch was merged | It sets the job of that branch to done. For the desk's own branch it asks where the desk goes on, or whether it closes |

The file is not meant for a commit: put `.claude/.state/` into your `.gitignore`. Claude Code may ask you before it writes
there, since the folder is one of its own.

## What `mentor` does

weblapp keeps mentors: short methods, each for one moment before a choice that is costly to undo. This skill names three situations
in which Claude looks there for one:

| When | For example |
| --- | --- |
| Something new is made | "I have an idea, build me an app"; a page, a name, a logo; how data, sign-in or money is laid out; a folder that has grown, or where a file belongs |
| You bind yourself | a price, an offer, an agreement, a company or its shares, an application for support, a talk with an investor |
| Somebody saw data that was not theirs | a customer opened the page of another |

Which mentors there are, weblapp says itself, and their texts are there and not in this plugin: they get better without an update here.
Where none fits, Claude goes on without. A mentor looks first, asks a few questions at most, each with what Claude would choose, and tells what a
choice leads to. It is written to give no verdict and to hold nobody up: say "skip it" and Claude is to go on. What it says of law or support
carries the day it was read, and is no legal or investment advice. At a small fix or an everyday piece of writing it stays silent.

Claude does not always look: a small model passes over a mentor more often than a large one. If you want one, say so.

## What is in it

It has no hooks, no commands and no programs, and it holds no key. What Claude writes in weblapp goes through your
own connector; what it tells another session, through Claude Code's own tools.

## Set it up

1. Add the connector in Claude, with your key. Whoever invites you names the page where you make the key; it shows the
   address and each step.
2. Ask Claude to open a venture in weblapp. It comes with one desk; give it a name you will say often. Open it once from
   your main line (`main`), not from a worktree: a new desk takes the branch it is first opened on.
3. Add the plugin. In Claude Code:

   ```
   /plugin marketplace add weblapp/claude-plugin
   /plugin install weblapp@weblapp
   ```

4. Put one line into the guide of your repository, its `CLAUDE.md`, with the name of your own desk:

   ```
   Open work here is kept in weblapp; the main line's desk is Booking.
   ```

   Where several lines of work go on side by side, name each desk with its branch:

   ```
   Open work here is kept in weblapp. Its desks: Booking on main, Booking Search on search, Booking Mail on mail.
   ```

The line is the switch. With it, "let's go on" opens that desk, or the one of your branch. Without it, the repository keeps its own way.

## Your key

It never belongs in a repository, in this plugin or in a conversation. If it got out, cut it on weblapp's page and make a
new one.

## Licence

MIT, see [LICENSE](LICENSE).

---
description: Use when working with atgc or Tangled — pushing branches, opening or updating pull requests, stacked PRs, Change-Ids, or filing bug reports against atproto-hosted git repos.
---

`atgc` is the CLI for Tangled, the git forge on ATProto. Code lives on a knot (a small repository server); PR and issue records live on the author's own PDS. Push access is authorized via SSH, and multiple accounts can be logged in at once.

## First step

Run `atgc agent` before any atgc work. It prints the instructions for the installed version; this skill captures 0.15.0 behavior, and atgc is pre-1.0, so the command's output wins wherever it differs.

## Hard rules

- **Let atgc push.** `pr create`, `pr resubmit`, and `stack create/resubmit/sync` push for you, carrying a lease on the head the last round recorded. Never push by hand first, and never `--force` past a refusal blind: a refusal means someone else moved the branch, and forcing would land on top of their work.
- **Rounds come only from `pr resubmit`.** Pushing a branch never appends a round on its own. `pr resubmit <n>` appends the patch revision; `pr edit <n>` fixes title and body only. Check out the branch the PR names before appending a round.
- **`--patch-only` exists only on `pr create`** — use it when you have no push access to the target; it records no source branch. `pr resubmit` has no `--patch-only`: it follows the PR's existing shape (re-push and re-take when a source branch is recorded, format locally otherwise).
- **Never run `git rebase` on a stack** — it strands the stack marks. Replay with `stack sync` (rebase onto main, then reconcile) or `stack rebase` (the replay alone, carrying the marks), and run `stack resubmit` after any rebase, amend, or reorder.
- **Stack only for genuinely separate changes** that must be reviewed apart and land in order. One PR holds as many commits as its change needs: a ten-commit branch that is one change is one `pr create`. Stack marks cut the branch into members, and each member holds as many commits as it needs. Pulls already opened one at a time become a stack with `stack link` — don't reopen them; linking keeps their numbers and review.
- **Stacking matches PRs to commits by a Change-Id trailer.** `atgc repo configure` installs the commit-msg hook that writes one; `atgc doctor local` says whether commits here will carry one. Commits already made without one need `stack create --add-change-ids`, which rewrites them.
- **Ignore token and scope messages until they actually prevent work.** At that point, ask the user to log in again with `atgc auth login`.
- **File bugs freely, always with `--agent`.** atgc is pre-1.0 and its services are alpha, so defects are expected and filing needs no permission. `--agent` marks the issue as agent-filed in title and body so a human reading the tracker knows who filed it. Feature requests and questions go to the board.

## Command map

```
atgc auth status              # display current login
atgc key add                  # register an account-wide push SSH key
atgc repo configure           # write atproto info into .git/config (+ Change-Id hook)
atgc pr create                # push the branch, then open the PR
atgc pr create --patch-only   # the patch alone, no branch pushed
atgc pr resubmit 23           # append a round (a patch revision)
atgc pr edit 23               # title and body only
atgc pr diff 23 --interdiff   # what changed between rounds
atgc doctor local             # whether local commits will carry a Change-Id
atgc stack mark HEAD~3        # cut here; no args lists the marks
atgc stack create             # push, then a PR per mark
atgc stack link               # make a stack of already-open PRs, keeping their numbers
atgc stack sync               # rebase onto main, then reconcile
atgc stack rebase             # just the replay, carrying the marks
atgc stack resubmit           # after any rebase, amend or reorder
atgc stack merge              # lands it bottom-up
atgc stack up / down          # stand on another (top/bottom/checkout)
atgc report bug --agent       # file on atgc's own repo; version, platform, git and PDS host attached
```

Commands that create or edit PRs and issues accept Markdown bodies; local image paths are uploaded and rendered in web view, 1 MB max.

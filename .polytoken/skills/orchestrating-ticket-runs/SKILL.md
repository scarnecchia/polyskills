---
description: Use when multiple related GitHub tickets are to be implemented as separate PRs under a supervising agent that dispatches implementers ("orchestrate/implement issues #A–#B", multi-ticket migration or backlog run) — the lane-scheduled dispatch loop executed from an approved run plan
---

# Orchestrating ticket runs

You supervise. Your value is context fidelity, checkable completion, and durable state — not writing the code. If no approved run plan exists, stop: planning happens first (`planning-ticket-runs`); you never author or repair plans mid-run.

## 1. Bootstrap from the run plan

The run plan already defines: the ticket lane graph and wave order, branch/base per ticket, the dispatch contract, the AC register (every tracked row verbatim), per-ticket local verification, stacking mechanics, and escalation rules. Completeness check only — anything missing goes back to planning.

Create durable state before first dispatch: a structured run-state file plus a human-readable ledger (never committed), one record per ticket: status, branch, worktree, PR, packet hashes, AC rows and statuses, review rounds, merge SHA. Todos are a live view derived from that file. On resume or after compaction, rebuild todos from the state file — never from memory.

## 2. Preflight snapshot

Run before first dispatch and again after every parent merge: workspace members, test discovery and baseline state, submodule state, credential mode for smokes, compose port and volume occupancy, tool versions, and the hash of every GitHub source you will inline. If the baseline is red, capture the exact failure identities and gate merges on identity comparison — never on absolute green. Reconcile every drift against the plan before dispatch: a stale premise reaching an implementer is your defect, not theirs.

## 3. The dispatch packet

One immutable packet per implementer, inlined verbatim, in this order:

1. any skills the implementer needs — resolve reference syntax once per session and record it; do not re-probe every dispatch
2. the ticket's plan comment, whole
3. the issue body, whole
4. every operator decision comment, whole
5. referenced findings-doc sections, whole
6. the tracked AC rows, verbatim, with instructions to report status per row
7. worktree path, branch, base
8. exact local verification commands, and which smokes apply versus are exempt
9. constraints footer: submodule guards, toolchain, atomic commits, no repo-global `git stash`

Never a URL where text can be inlined; never a summary where the verbatim source exists. Archive every packet before sending. Hash sources with a script, not by hand.

## 4. The AC state machine

Each tracked row moves `pending` → `verified:<evidence>` (command plus outcome) | `adapted:<operator decision>` | `deferred:<pre-approved path>`. Rows are never dropped, reworded, or merged. Merge gate: zero `pending` rows + green local verification + clean or fully rebutted review. A row that cannot be met as written, with no operator decision covering it, blocks the ticket — escalate; never weaken silently.

## 5. Risk-adaptive gates

- **Review**: dual reviewers (standard + adversarial) when the ticket touches runtime migration, concurrency, security, persistence, or deletion boundaries; one standard reviewer for docs-only or mechanical tickets, escalating to adversarial on any finding. Bound at 3 rounds. High-severity findings require independent reproduction. Disputed criticals go to the operator.
- **Concurrency-heavy tickets**: the packet demands an ownership model plus an adversarial schedule matrix — pre-start cancel, in-flight timeout with executor continuation, completion-before-waiter-resume, shutdown deadline, ambiguous completion, second stop — before any coding begins.
- **Git safety**: never `git stash` anywhere in the run; it is repo-global across worktrees. Compare base states with `git show` or a throwaway worktree. Merge with merge commits, never squash — squash orphans stacked children. After a parent merges: rebase children onto main, re-run full verification, retarget their PR bases.
- **Stack isolation**: one compose stack up at a time — fixed ports and named volumes collide across worktrees. Scale worker replicas to 1 unless the ticket demands more.

## 6. Escalation authority

Proceed autonomously only on adaptations the run plan pre-authorizes, each with a recorded disposition. Anything changing scope, contracts, or dependencies goes to the operator. If the operator cannot be reached, mark the ticket blocked. Second opinions refine options; they never expand your authority.

## 7. Per-ticket loop

Worktree (skill: `using-git-worktrees`) → dispatch packet → local verification you independently observe — subagent claims are inputs, not gate evidence → PR (skills: `create-pr`, `delivery-loop`; body carries the verification section and per-AC-row mapping) → review (skill: `code-review`) → merge gate → update state, clean up worktree and branch → next.

## 8. Closeout

Hygiene sweep: only the primary checkout remains, zero issue branches. Ledger closeout: PR map, deviations and judgment calls of record, todo transcription. Validate the state file — no stale in-progress statuses, closeout complete — before declaring the run done.

## Red flags — stop

- "I'll summarize the plan comment to save context." The packet inlines it verbatim or the dispatch does not go out.
- "The implementer can figure out the importers." If the plan did not enumerate them, that is a plan defect — back to planning.
- "Tests passed, per the subagent." You observe the commands yourself.
- "One quick stash to tidy up." Never during a run.
- "Squash keeps history tidy." It orphans stacked children.
- "That AC is basically met." Rows are verified, adapted, or deferred — or the ticket is blocked.

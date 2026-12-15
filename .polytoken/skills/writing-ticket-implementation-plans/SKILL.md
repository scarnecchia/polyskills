---
description: Use when a GitHub ticket needs a fully fleshed implementation plan before it is dispatched to an implementing agent or picked up in a later session — the per-ticket plan-comment authoring step of a planned ticket run, or standalone ("plan issue #N")
---

# Writing ticket implementation plans

A ticket plan is the spec an implementer works from alone. Its quality bar: an implementer given only the plan — with the issue body and decision comments inlined — asks zero clarifying questions. Every rule below serves that bar.

## 1. Gather every source

Fetch the issue body and every comment (`gh issue view N --json body`; `gh api repos/<owner>/<repo>/issues/N/comments`). Classify each comment: a dated **operator decision comment** outranks the issue body; discussion comments are context only. If a decision comment conflicts with the body, the plan resolves it and flags it in the preamble. If decisions conflict with each other, stop and ask the operator.

## 2. Verify before writing

Machine-check every factual claim against the repository before writing it down: paths exist (glob/read), importers enumerated in both directions (grep), workspace members, dependency versions, test baseline state, submodule state, upstream tags/releases. A plan citing an unverified path is a defect.

Where the ticket's assumptions are stale — the repo changed since it was written — record reality in the plan and convert each stale assumption into a named **preflight probe**: a check the orchestrator runs before dispatch. Never silently rewrite the ticket's intent.

## 3. Plan structure

Post one comment on the issue:

```markdown
# Plan: <title> (issue #N)

Preamble: explicit deviations from the issue body (or "none").

## Context — two or three sentences
## Verified inventory — what exists today, file by file, with how each fact was verified
## Tasks — ordered, file-level: exact files to change, importers to rewrite, commands to run
## Acceptance criteria
AC.1 <one checkable assertion> — verify: <exact command> → <expected outcome>
AC.2 ...
## Risks and escalation triggers
## Out of scope / guards (submodules, pinned decisions, do-not-touch lists)
```

### AC quality bar

- One AC = one checkable assertion with its exact command and expected outcome. "Works" is not an AC.
- Where the failure mode is a test passing vacuously, include a negative control: name the command that must FAIL when the guard is removed, and the failure it must produce.
- Every AC row is tracked verbatim by the orchestrator to `verified` / `adapted` / `deferred`. Write each row so its status is decidable from command output alone.

## 4. Post, hash, record

Post the plan comment; record its comment ID in the run plan or ledger. Re-fetch the comment and record its hash — dispatch integrity checks verify against it. Plans are append-only: substantive change is a new comment or an explicitly recorded edit, never a silent edit. An implementer dispatched from a stale plan is a lost handoff.

## Standalone shape (single-ticket planning session)

When invoked alone for one ticket — including as a session's entire goal — the procedure is the same, plus: run one `plan-reviewer` pass on the draft (fresh context; iterate to clean) before posting. The deliverable is the posted plan comment, not a facet handoff: report the comment ID and hash back to the operator or orchestrator and stop.

## Completion criterion

The plan comment exists; every path and claim was verified this session; each AC row carries command and expected outcome; deviations are flagged in the preamble; comment ID and hash are recorded.

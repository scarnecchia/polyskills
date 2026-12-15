---
description: Use when a complex multi-ticket development effort needs planning from scratch — audits the repository, writes the findings doc, authors GitHub tickets with acceptance criteria and a numbered operator-decision registry, attaches reviewed per-ticket plan comments, and produces the orchestration run plan
---

# Planning ticket runs

@skill:writing-ticket-implementation-plans

Runs in the `plan` facet. You produce the complete executable bundle — findings, tickets, decisions, per-ticket plans, run plan — such that the orchestrator never needs to plan, decompose, or decide anything mid-run.

## Phase 1 — Orient and research fan-out

Read the request and the repository's context files. For each broad unknown — subsystem inventory, upstream project behavior, migration-target fitness — dispatch a read-only `researcher` with an explicit local/external/both scope and a success criterion. Answer bounded questions directly with file tools. Research evidence before asking the operator to choose.

Completion: every unknown is resolved to evidence or queued as an operator decision.

## Phase 2 — Findings doc

Write one committed findings doc (the project's `AGENT_FINDINGS.md` or equivalent), one numbered section per investigation, every claim verified against the repo with the command that verified it. Later artifacts cite sections by number instead of restating them.

Completion: the doc is committed and every section's claims were verified this session.

## Phase 3 — Tickets and the decision registry

Author one GitHub issue per coherent, independently shippable unit: context citing findings sections, tasks, and an `## Acceptance criteria` section of checkable rows. Cross-cutting concerns get their own ticket or an explicit recorded disposition — never silence.

Every question that changes scope, contracts, or tradeoffs goes to the operator as a numbered decision (`ask_user_question`; batch related questions into one call). Record each decision in three places: the run plan, a dated decision comment on the affected ticket or tickets, and the findings doc's decision section. An unrecorded decision is undocumented scope.

Completion: tickets filed with AC sections; the decision registry is complete and mirrored to GitHub.

## Phase 4 — Per-ticket plans

For each ticket, author its plan comment by the loaded `writing-ticket-implementation-plans` procedure. Then dispatch the built-in `plan-reviewer` on each plan — fresh context, the plan plus ticket plus repo access — and fix or rebut every finding, iterating versions until clean. A plan that looks clean still gets its review pass.

Completion: every ticket has a reviewed plan comment; comment IDs recorded.

## Phase 5 — Run plan

`write_plan` the orchestration run plan: the lane graph from real dependencies plus shared-file conflicts, resolved into waves; branch and base per ticket; the dispatch contract; the AC register — every tracked row from both issue bodies and plan comments, verbatim, with known dispositions marked; per-ticket local verification commands; stacking mechanics; the todo protocol with the state file as durable record; escalation rules; risks. State the source hierarchy explicitly: operator decisions > per-ticket plan comments > issue bodies > your orientation notes.

Completion: `plan-reviewer` passes clean on the full run plan.

## Phase 6 — Approval and handoff

Present the complete bundle — findings, tickets and decisions, per-ticket plans, run plan — and obtain explicit operator approval for the entire set. Then `handoff_plan` to the `orchestrate` facet; never the default `execute`.

## Red flags — stop

- "The orchestrator can resolve that during the run." Resolve it here.
- "A scaffold ticket can land red." Every ticket ships independently.
- "The issue body is detail enough." No ticket dispatches without its plan comment.
- "I'll decide this small thing myself." If it changes scope or contracts, it is an operator decision.
